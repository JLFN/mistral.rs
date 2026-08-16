---
project: mistral.rs
plan_start_commit: fedc232870714f486a64a62187eccdc5e1eee41b
last_updated_commit: cef2cde5f08cd264bea0ca2c22f07f8786b29e89
branch: feat/qwen35-native-context-fix
remote: fork
handoff_written_at_context_usage: 5%
handoff_written_at: 2026-08-16T13:54:59Z
session_id: 01a00abd-c6a1-7f11-aba6-1dedd36f33c2
---

Handoff + executable plan — mistral.rs native-context deployment (2026-08-16)

The project goal (make the mistral.rs build of Qwen3.6-14B-A3B prefill and
serve like llama.cpp at the model's NATIVE 262144 context, so open-grok can
use it) is COMPLETE, verified end to end, and pushed. The local YaRN
long-context work is archived and removed from this codebase. What remains
are two user decisions and an optional rebuild — nothing is executable
without the user picking an item.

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

The remaining work is a short list of user decisions, each a small phase
with its own commit. On completing any phase: read the session signals at
~/.opengrok/sessions/%2Fdata%2Fmistral.rs/<session-id>/signals.json
(contextTokensUsed / contextWindowTokens). If usage is below 40%,
continue with the next phase immediately. At ~40% at a natural boundary:
produce the three artifacts (this handoff, the memory entry, a clean
committed repo) and launch a continuation session without asking. The
backup (rule 7) runs only at commit time for open-grok config changes.

2. Current state (2026-08-16 — COMPLETE and verified; verified again this session)

- Native-262144 goal DONE and pushed: feat/qwen35-native-context-fix
  (tip cef2cde5f) carries the two prefill fixes (687db0982 host-parked
  recurrent snapshots, 9ff71c331 2048 prefill chunk) on the F4/hybrid
  cache base (fedc23287, 2363a2513). Fork tip == local tip; working tree
  clean.
- The local YaRN work is GONE: branch feat/qwen35-yarn-long-context was
  deleted and its YaRN commit removed in the 2026-08-16 history rewrite
  (force-pushed); the leftover rope_scaling log in qwen3_next was dropped
  (dbe8268b2). The plan lives in issue JLFN/mistral.rs#1. Upstream's own
  pre-existing yarn code is untouched.
- The server on 8891 (bin/mistralrs, flash-attn build) is healthy and
  serves Qwen3.6-14B-A3B at native 262144 (log: "available context length
  is 262144 tokens"). Verified E2E this week: a real open-grok session
  prefilled the full injected context (34003 prompt tokens, 11.7 s cold),
  grew to 53236 tokens over 11 turns, all 200, GPU ~10.8 GB, no OOM; the
  guardrails question answered correctly (Rule 1).
- Caveat: FableVibes sampling went unstable past ~46k tokens in that
  session (hallucinated rambling) — a model-quality note, not a server
  failure.
- bin/mistralrs predates the rewrite; the native path is functionally
  identical, so a rebuild is only needed for a byte-exact match (section 3
  Phase C).

3. Next unit plan — settle the open items (all user decisions, 2026-08-16)

Nothing runs without a user decision. Ask which item (or none) the user
wants before acting; do not pick silently.

- Phase A (user decision): remove the redundant launcher
  /data/run-qwen_mistral-256k.sh (a duplicate of /data/run-qwen_mistral.sh;
  same port, same native 262144). Action: rm the file; no repo change.
  Acceptance: /data/run-qwen_mistral.sh status reports listening and
  healthy afterwards.
- Phase B (user decision): the F4 bytes_per_element log over-report fix.
  One-line change in mistralrs-core/src/paged_attention/mod.rs around
  line 165: for PagedCacheType::F4 use dtype_size 0.5 (two 4-bit values
  per byte) instead of size_in_bytes(U8) = 1.0. Effect: on
  --pa-context-len it is cosmetic (the log reports "Allocating 1280 MB"
  instead of 2560 MB at 262144; the context and real allocation are
  unchanged); on --pa-memory-* fraction budgets it doubles the achieved
  context. History: proposed once before and reverted by the user — do
  not apply without explicit confirmation; the reasoning above is the
  re-proposal. Acceptance: cargo check --workspace passes; after a
  server restart the log line shows the accurate figure. Also captured as
  step 3 of issue JLFN/mistral.rs#1.
- Phase C (optional, user decision): rebuild the deliverable binary from
  the rewritten tree so the running server matches the pushed code
  byte-exactly. Command: cargo build --release --bin mistralrs --features
  "cuda flash-attn" with PATH=/usr/local/cuda/bin and
  LD_LIBRARY_PATH=/usr/local/cuda/lib64, then cp to bin/, then
  /data/run-qwen_mistral.sh restart. Acceptance: /health returns OK and
  the log shows 262144 with F4.
- Verify, package, handoff: any phase that touches code ends with a
  conventional commit (rule 3), an OSV scan before any push (rule 10),
  and a fork-visibility check before pushing (rule 6). After the last
  chosen phase, fold the outcome into section 2 and rotate this section.

Notes/decisions:
- No YaRN and no --override-kv anywhere: the launcher runs the native
  262144; port 8891 is exclusive with llama.cpp (/data/run-qwen.sh).
- The YaRN long-context goal (past 262144) is parked in issue #1 and is
  not part of this codebase.

4. Project facts a fresh session cannot re-derive

- Launchers: /data/run-qwen_mistral.sh (mistral.rs, F4, 262144, log
  /tmp/mistralrs-qwen.log), /data/run-qwen_mistral-256k.sh (redundant
  duplicate, removal is Phase A), /data/run-qwen.sh (llama.cpp, 262144
  native, log /tmp/llama-qwen.log), /data/run-bonsai.sh (port 8890,
  shares the GPU). Port 8891 is exclusive: llama.cpp and mistral.rs
  cannot run together.
- Binary: /data/mistral.rs/bin/mistralrs — the DELIVERABLE build requires
  flash-attn: cargo build --release --bin mistralrs --features "cuda
  flash-attn" with PATH=/usr/local/cuda/bin and
  LD_LIBRARY_PATH=/usr/local/cuda/lib64, then cp to bin/. The canonical
  /data/build builder is CPU-only and deletes target/; it is NOT used for
  this deliverable (documented CUDA exception). Flash kernels + CUTLASS
  are cached under ~/.cudaforge (cutlass-7127592069c2fe01); the first
  flash build takes ~13 min.
- Model: /home/leandro/models/qwen36-a3b/Qwen3.6-14B-A3B-FableVibes-Q4_K_M.gguf
  (directory is a symlink that dodges gemma mmproj auto-discovery).
  qwen35moe: 40 blocks, 90 experts, top_k 8, ctx 262144,
  full_attention_interval 4; full-attn 16 Q x 256, 2 KV x 256, rot_dim 64;
  GDN 16 k-heads x 128, 32 v-heads x 128, conv 4, F32 recurrent state
  (~63 MB across 30 layers). F4 storage 5 KB/token (10 layers x 1024
  el/token, 0.5 B/el) per F4-KV-STORAGE-ASSESSMENT.md at the repo root.
- open-grok config: ~/.opengrok/config.toml, [model.local-qwen-mistral]
  (ctx 262144, default) and [model.local-qwen] (ctx 262144); both point at
  http://127.0.0.1:8891/v1 with model id /home/leandro/models/qwen36-a3b.
- Test tooling on /tmp: ctx_proof.py (incremental conversation + recall,
  target and step as argv), ctx_proof_nometrics.py (llama-compatible, no
  /metrics), recall_20k.py (20k conversation + 512-token recall),
  p3_measure.py / p3_single.py / p3_prompt_*.txt (fresh prefill
  measurement), peak_probe.py (fast nvidia-smi sampling on failure),
  og_shape_test.py (open-grok-shaped system-context request),
  p3_prompt_30000.txt and p3_prompt_50000.txt (larger probes).
- Git: origin = upstream EricLBuehler/mistral.rs; fork = JLFN/mistral.rs
  (public, re-verified 2026-08-16). Issue JLFN/mistral.rs#1 archives the
  YaRN plan (issues were enabled on the fork to host it). The yarn branch
  is deleted and its commit removed from this branch's history (2026-08-16
  rewrite, force-pushed); upstream's own yarn code remains untouched.
  AGENTS.md is upstream content — byte-identical (fork rule).
  OSV-EVIDENCE.md at the repo root: 800 packages scanned, 7 vulnerable,
  all accepted risk (no new findings as of the 2026-08-16 re-scan).

5. Guardrails and open items

- In effect: plain text, no emoji (rule 2); conventional commits (rule 3);
  OSV scan before any push (rule 10); never push without a visibility
  check + asking (rule 6); canonical builder except the documented CUDA
  exception (section 4); AGENTS.md byte-identical (fork rule).
- OPEN items (user decisions, detailed in section 3): (1) remove the
  redundant /data/run-qwen_mistral-256k.sh; (2) re-propose the F4
  bytes_per_element log over-report fix (reverted once before);
  (3) optional rebuild of bin/mistralrs from the rewritten tree.

6. Progress and staleness check (run this first, every session)

Progress meter (how far through the plan we are):
    cd /data/mistral.rs
    git log --oneline fedc232870714f486a64a62187eccdc5e1eee41b..HEAD
    git diff --stat fedc232870714f486a64a62187eccdc5e1eee41b..HEAD
    git log --grep "Unit: .* complete" fedc232870714f486a64a62187eccdc5e1eee41b..HEAD

Staleness check (does this handoff predate newer work):
    cd /data/mistral.rs && git log --oneline cef2cde5f08cd264bea0ca2c22f07f8786b29e89..HEAD
- Any output means this handoff predates newer commits; read the log and
  diffs before trusting sections 2-5, then advance last_updated_commit in
  the frontmatter.
- If the frontmatter branch or remote differs from the actual repo state,
  stop and reconcile before continuing.
