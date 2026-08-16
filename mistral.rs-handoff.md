---
project: mistral.rs
plan_start_commit: f93428e54215ef618af1a3cb15fcf27a76efb9f5
last_updated_commit: 3d26c32f37bdf011799b36b091c1be83c8615344
branch: feat/qwen35-yarn-long-context
remote: fork
handoff_written_at_context_usage: 17%
handoff_written_at: 2026-08-16T15:27:20Z
session_id: 01a00b20-7b68-7253-bb75-328d730d6779
---

Handoff + executable plan — mistral.rs YaRN long-context (2026-08-16)

The YaRN branch was re-created on 2026-08-16: feat/qwen35-yarn-long-context,
based on the verified native-262144 tip (f93428e54, itself carrying the
prefill fixes 687db0982 + 9ff71c331, the hybrid cache 2363a2513 and the F4
cache fedc23287), with the archived YaRN commit ae6e0e988 cherry-picked
cleanly on top as 3d26c32f3. The feature request JLFN/mistral.rs#1 is the
record of the plan; the target is serving a 320000-token context with YaRN
beyond the native 262144 on the 12 GB GPU.

0. Rules for writing this document

Only write or replace this file at a clean, verified, committed, pushed
boundary. Every claim in Current state must be re-verified by running the
command this session, not copied from a previous handoff; if it cannot be
re-run, mark it unverified. Hard caps: Current state max 15 lines,
Guardrails and open items max 15 lines, Next unit plan uncapped. Do not
replay prior units' logs (git log is the record), do not re-explain the
global AGENTS.md rules, and do not record acceptance evidence not
observed this session.

1. Session protocol

This project is a sequence of phases; each phase ends with a verified,
pushed commit set. On completing any phase: read the session signals at
~/.opengrok/sessions/%2Fdata%2Fmistral.rs/<session-id>/signals.json
(contextTokensUsed / contextWindowTokens). If usage is below 40%, continue
with the next phase immediately. At ~40% at a natural boundary: produce the
three artifacts (this handoff, the memory entry, a clean committed repo)
and launch a continuation session without asking. The backup (rule 7) runs
only at commit time for open-grok config changes.

2. Current state (2026-08-16 — branch created and verified)

- Branch feat/qwen35-yarn-long-context created from the native-262144 tip
  f93428e54; the YaRN commit from the archived branch (ae6e0e988) was
  cherry-picked with no conflicts and committed as 3d26c32f3. The native
  path (no YaRN) remains the production deployment, untouched by this branch.
- YaRN surface verified this session AFTER the cherry-pick: the 19-file
  YaRN diff is intact (rope_override.rs, yarn_rotary.rs test, GGUF
  normal_config synthesis, new_partial_yarn rotary, CLI flags);
  cargo check -p mistralrs-core passes; all 3 yarn_rotary golden tests
  pass (matches llama.cpp at position 262145, extrapolation pairs scaled
  by mscale, table extends to 320000).
- Deployment values for the 320000 target: scale 1.220703125
  (320000/262144), orig 262144, beta_fast 32, beta_slow 1 (llama.cpp yarn
  defaults). Model: Qwen3.6-14B-A3B FableVibes Q4_K_M, 40 blocks, 90
  experts, full-attn 16 Q x 256 / 2 KV x 256, GDN recurrent layers.
- The bin/mistralrs deliverable binary on disk predates this branch (was
  rebuilt from the native tip); a rebuild with --features "cuda flash-attn"
  is required before the serve verification phases.

3. Next unit plan — YaRN 320000-token serve verification (source of truth:
   feature request JLFN/mistral.rs#1, opened 2026-08-16)

Status: branch + YaRN code reconstruction DONE (3d26c32f3). The five
feature-request items below are the remaining work, in the order they must
be done. Acceptance criteria from the request: a request past 262144
(target 320000) prefills and decodes with correct recall of early content;
VRAM stays within the 12 GB card across incremental turns with no OOM and
no ratchet; the startup log reports the real cache footprint (~1.6 GB at
320000, not the 2x figure); golden rotary vectors match llama.cpp beyond
262144 (already proven by the passing yarn_rotary test).

Phase 0 — rebuild the deliverable binary with YaRN on the branch.

- Rebuild: PATH=/usr/local/cuda/bin LD_LIBRARY_PATH=/usr/local/cuda/lib64
  cargo build --release --bin mistralrs --features "cuda flash-attn"
  then cp target/release/mistralrs bin/. Flash kernels cached under
  ~/.cudaforge; expect ~1.5-13 min. Do NOT use /data/build (CPU-only).
- Verify: bin/mistralrs --help shows --rope-scaling yarn, --rope-scale,
  --yarn-orig-ctx, --override-ctx.
- Acceptance: the binary accepts the YaRN flags (exit 0 on --help).

Phase A — full serve verification at 320000 (feature request item 1).

- Stop any server on 8891 (llama.cpp /data/run-qwen.sh stop, or the
  mistral launcher). Discipline: port 8891 is exclusive; Bonsai on 8890
  must be stopped first (single 12 GB GPU).
- Start the YaRN server with the exact requested flags:
    bin/mistralrs serve -m /home/leandro/models/qwen36-a3b \
      -f /home/leandro/models/qwen36-a3b/Qwen3.6-14B-A3B-FableVibes-Q4_K_M.gguf \
      --port 8891 --host 0.0.0.0 --max-seqs 1 \
      --paged-attn on --pa-context-len 320000 --pa-cache-type f4 \
      --rope-scaling yarn --rope-scale 1.220703125 --yarn-orig-ctx 262144
  (no --override-ctx: RopeOverride resolves target = round(orig * scale) =
  320000). Log to /tmp/mistralrs-qwen-yarn.log.
- Verify in the startup log: available context length 320000, F4 cache
  active, and the rope_scaling config synthesized into the GGUF config
  (rope_type yarn, factor 1.220703125, original_max_position_embeddings
  262144).
- Run the incremental context proof to 320000 (ctx_proof.py on /tmp, target
  320000) with an early-content recall probe; confirm every turn returns
  200, recall of early tokens is correct, and nvidia-smi peak stays under
  12 GB with no VRAM ratchet across turns.
- Acceptance: a request past 262144 (at or near 320000) prefills and
  decodes with correct recall; GPU peak < 12 GB; zero OOM.

Phase B — seeded F4-vs-BF16 logit comparison at scale (item 2).

- The F4 commit (54a89061c) lists this as a known limitation: verify
  dequantized F4 attention logits match the BF16 reference within
  tolerance on the yarn path. Seed the same prompt; compare the F4-cached
  logits against a --pa-cache-type bf16 run of the same request.
- Acceptance: max logit delta within tolerance (1e-2 or the tolerance
  derived from the F4 storage assessment) at positions beyond 262144.
- Known risk: this requires two full serve runs on the same seed; VRAM is
  the constraint. Use a representative long request (target >= 300000).

Phase C — F4 cache sizing fix, cosmetic, ONLY after A and B settle (item 3).

- The paged-attention sizing math counts the U8 storage as 1 byte per
  element; real packed F4 is 0.5 bytes/element. The startup log
  over-reports the pool 2x ("Allocating 2560 MB" vs ~1280 MB real at
  262144; ~1.6 GB real at 320000) and --pa-memory-* budgets under-allocate
  2x. One-liner at mistralrs-core/src/paged_attention/mod.rs (F4 dtype
  size = 0.5). NOTE: proposed twice before and declined by the user each
  time (cosmetic-only, log line and budget math share one dtype_size
  variable); re-propose only after A and B are done, and do not apply it
  without the user's explicit approval for a third proposal.

Phase D — verified launcher variant for the over-native context (item 4).

- Create /data/run-qwen_mistral-320k.sh modeled on /data/run-qwen_mistral.sh
  (same structure, port 8891, the YaRN flags and --pa-context-len 320000).
  Remove the redundant /data/run-qwen_mistral-256k.sh only with the user's
  decision (it is a duplicate of the native launcher; declined removal once).
- Optionally register an open-grok model config
  ([model.local-qwen-320k] or similar) in ~/.opengrok/config.toml if the
  over-native context is wanted in the UI; otherwise skip.
- Acceptance: the launcher starts, serves 320000, /health OK; open-grok
  config (if added) points at the right model id and context_window.

Phase E — optional upstream (item 5): upstream the YaRN support to
EricLBuehler/mistral.rs with tests (golden rotary vectors past the native
context, GGUF rope-override round-trip, serve smoke test). Only after the
fork-side verification is complete; needs a visibility check (rule 6) and
the upstream branch policy.

Verify, package, handoff: every phase that touches code ends with a
conventional commit (rule 3), an OSV scan before any push (rule 10), and a
fork-visibility check before pushing (rule 6). After the last chosen
phase, fold the outcome into section 2 and rotate this section.

Notes/decisions:
- No YaRN and no --override-kv in the native production launcher; the
  native path is unchanged and must remain the default on 8891.
- The YaRN commit was reconstructed from the archived object ae6e0e988;
  the original deletion was a user-requested history rewrite on
  2026-08-16, recorded in bc2e37b63 and cef2cde5f.

4. Project facts a fresh session cannot re-derive

- Launchers: /data/run-qwen_mistral.sh (native 262144, F4, port 8891, log
  /tmp/mistralrs-qwen.log), /data/run-qwen_mistral-256k.sh (redundant
  duplicate, removal declined once), /data/run-qwen.sh (llama.cpp, 262144,
  log /tmp/llama-qwen.log), /data/run-bonsai.sh (port 8890, shares GPU).
  Port 8891 is exclusive: llama.cpp and mistral.rs cannot run together.
- Binary: /data/mistral.rs/bin/mistralrs. Deliverable build requires
  flash-attn (see handoff section 0 of native: PATH=/usr/local/cuda/bin,
  LD_LIBRARY_PATH=/usr/local/cuda/lib64, --features "cuda flash-attn",
  kernels cached under ~/.cudaforge; /data/build is CPU-only and NOT used).
  bin/ is untracked + gitignored.
- Model: /home/leandro/models/qwen36-a3b/Qwen3.6-14B-A3B-FableVibes-Q4_K_M.gguf
  (dir is a symlink to dodge mmproj auto-discovery). qwen35moe: 40 blocks,
  90 experts, top_k 8, ctx 262144, full_attention_interval 4; full-attn 16
  Q x 256, 2 KV x 256, rot_dim 64; GDN 16 k-heads x 128, 32 v-heads x 128,
  conv 4. F4 storage 5 KB/token (10 layers x 1024 el/token, 0.5 B/el).
- open-grok config: ~/.opengrok/config.toml, [model.local-qwen-mistral]
  (ctx 262144, default) and [model.local-qwen] (ctx 262144); both point at
  http://127.0.0.1:8891/v1 with model id /home/leandro/models/qwen36-a3b.
- Test tooling on /tmp: ctx_proof.py (incremental + recall, target and
  step argv), ctx_proof_nometrics.py, recall_20k.py, p3_measure.py,
  peak_probe.py, og_shape_test.py, p3_prompt_*.txt probes.
- Git: origin = upstream EricLBuehler/mistral.rs; fork = JLFN/mistral.rs
  (public, re-verified 2026-08-16). Issue JLFN/mistral.rs#1 is the plan
  record. AGENTS.md is upstream content — byte-identical (fork rule).
  OSV-EVIDENCE.md at repo root: 800 packages scanned, 7 vulnerable, all
  accepted risk.

5. Guardrails and open items

- In effect: plain text, no emoji (rule 2); conventional commits (rule 3);
  OSV scan before any push (rule 10); never push without a visibility
  check + asking (rule 6); canonical builder except the documented CUDA
  exception (section 4); AGENTS.md byte-identical (fork rule).
- OPEN: Phase 0 rebuild, then Phase A-C of section 3 (the feature-request
  work). Phase A (serve verification) is the first executable step.
- OPEN (user decision): the F4 sizing fix (declined twice; re-propose only
  after A and B settle); the redundant /data/run-qwen_mistral-256k.sh
  removal (declined once).
- CLOSED: branch re-creation and YaRN commit reconstruction (3d26c32f3,
  verified this session).

6. Progress and staleness check (run this first, every session)

Progress meter (how far through the plan we are):
    cd /data/mistral.rs
    git log --oneline f93428e54215ef618af1a3cb15fcf27a76efb9f5..HEAD
    git diff --stat f93428e54215ef618af1a3cb15fcf27a76efb9f5..HEAD
    git log --grep "Unit: .* complete" f93428e54215ef618af1a3cb15fcf27a76efb9f5..HEAD

Staleness check (does this handoff predate newer work):
    cd /data/mistral.rs && git log --oneline 3d26c32f37bdf011799b36b091c1be83c8615344..HEAD
- Any output means this handoff predates newer commits; read the log and
  diffs before trusting sections 2-5, then advance last_updated_commit in
  the frontmatter.
- If the frontmatter branch or remote differs from the actual repo state,
  stop and reconcile before continuing.