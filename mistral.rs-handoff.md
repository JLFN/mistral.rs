---
project: mistral.rs
plan_start_commit: f93428e54215ef618af1a3cb15fcf27a76efb9f5
last_updated_commit: 7578edeb3a116462bb5c51d2f603ff4ba4a1173a
branch: feat/qwen35-yarn-long-context
remote: fork
handoff_written_at_context_usage: 10%
handoff_written_at: 2026-08-16T15:58:00Z
session_id: 01a00b20-7b68-7253-bb75-328d730d6779
boundary_state: clean
---

Handoff + executable plan — mistral.rs YaRN long-context (2026-08-16, handoff 3)

The YaRN branch feat/qwen35-yarn-long-context exists with the YaRN
implementation restored (commit 3d26c32f3 = cherry-pick of the archived
ae6e0e988 onto the native-262144 tip f93428e54). The KEY correction from
this session: the FIRST task is to FIX/verify the YaRN implementation
against the source of truth (llama.cpp source at /data/llama.cpp and the
in-repo DeepSeek YaRN reference), NOT to rebuild or serve-verify. A build
was started in a previous session and the user explicitly stopped it with
the direction "fix the yarn first, check the source, they use this for
other examples like deepseek".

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
only at commit time for open-grok config changes. The user's standing
direction: fix the yarn FIRST against source of truth, then build, then
serve-verify; never jump to serving before the implementation is pinned
to the reference.

2. Current state (2026-08-16 — branch created; YaRN implementation RESTORED but NOT yet source-fixed)

- Branch feat/qwen35-yarn-long-context created from the native-262144 tip
  f93428e54; YaRN commit ae6e0e988 cherry-picked cleanly as 3d26c32f3
  (19 files, +513/-32). Native production deployment at 262144 is
  untouched (separate launcher /data/run-qwen_mistral.sh).
- Verified this session: cargo check -p mistralrs-core PASSES; all 3
  yarn_rotary golden tests PASS (llama.cpp reference at position 262145,
  mscale-scaled extrapolation pairs, table extends to 320000).
- Source-of-truth findings THIS session (evidence below in section 3):
  the model's GGUF has NO rope.scaling metadata at all (only
  dimension_count=64, dimension_sections=[11,11,10,0], freq_base=1e7);
  llama.cpp QWEN35MOE uses LLAMA_ROPE_TYPE_IMROPE but broadcasts the
  same position to all 4 sections for TEXT batches (llama-batch.cpp
  line 781-785), so IMROPE reduces to NEOX partial rotation on text;
  llama.cpp qwen35moe attention keeps kq_scale = 1/sqrt(head_dim)
  (qwen35moe.cpp line 344) with the yarn attn factor folded into the
  rope tables; mistral.rs new_partial_yarn bakes effective_mscale into
  sin/cos and leaves softmax at 1/sqrt(head_dim) — consistent with
  llama.cpp. DeepSeek in-repo (deepseek2.rs), by contrast, multiplies
  the attention softmax_scale by mscale*mscale because DeepSeek's GGUF
  carries yarn_log_multiplier; Qwen3.5's does not, so the DeepSeek
  pattern must NOT be blindly copied here.
- bin/mistralrs on disk predates the YaRN branch (no yarn flags); rebuild
  is Phase B, AFTER the source-fix phase, per the user's direction.

3. Next unit plan — fix/verify the YaRN implementation against source
   of truth (the immediately next work, before any rebuild/serve)

Ground truth order (rule 15): (1) the llama.cpp source at /data/llama.cpp
(the exact kernel this model already runs on via /data/run-qwen.sh);
(2) the in-repo DeepSeek YaRN implementation as the project's own
reference pattern; (3) the HF modeling_rope_utils yarn formulas cited in
llama.cpp comments. Never invent yarn math from memory.

Phase A — pin the rotary formulas to llama.cpp, fix divergences.

- Files to study (source of truth):
  /data/llama.cpp/src/llama-context.cpp:172-213 (yarn factor resolve:
  get_mscale / log_mul branch / the 1.0/(1+0.1*log(factor)) cancellation)
  /data/llama.cpp/ggml/src/ggml-cpu/ops.cpp:5820-5930 (rope_yarn and
  ggml_mrope_cache_init: theta_interp = freq_scale*theta_extrap,
  ramp_mix = rope_yarn_ramp(corr_dims,i0)*ext_factor, the mscale *
  (1+0.1*log(1/freq_scale)) fold)
  /data/llama.cpp/src/models/qwen35moe.cpp:320-350 (IMROPE applied via
  ggml_rope_multi with sections=[11,11,10], n_rot=64, and kq_scale =
  1/sqrt(head_dim))
  /data/llama.cpp/src/llama-batch.cpp:781-785 (text positions broadcast
  across all 4 sections -> IMROPE == NEOX partial on text)
- Our side to compare, in mistralrs-core/src/layers.rs new_partial_yarn
  and mistralrs-core/src/models/qwen3_next.rs (rot_dim =
  head_dim*0.25 = 64, is_gpt_neox=true partial, mscale/mscale_all_dim
  from the GGUF-synthesized rope_scaling = 1.0/1.0, beta 32/1).
- Concrete checks to run and record as evidence:
  1. Verify the corr_dim(0)/corr_dim(1) low/high clamp math matches
     llama.cpp rope_yarn_corr_dim + floor/ceil (ops.cpp corr range).
  2. Verify the inv_freq ramp reproduces llama.cpp for the low range
     (below corr_dims[0] -> pure extrapolation scaled by
     get_mscale(factor,1)/(get_mscale(factor,1)) ratio), i.e. the
     synthesized config mscale=1.0, mscale_all_dim=1.0 must collapse to
     llama.cpp's no-log-mul branch. The passing golden test at position
     262145 already proves this for 3 pairs; strengthen with a value
     probe at position 319999 (last valid) and at 262144 (last native).
  3. Confirm the RopeOverride -> normal_config.rs apply_rope_override
     produces rope_type yarn, factor 1.220703125, orig 262144, and
     that the loader accepts it (supports_rope_override for qwen35).
     The existing unit tests qwen35moe_yarn_override_* cover this;
     re-run them: cargo test -p mistralrs-core
     qwen35moe_yarn_override qwen35moe_yarn_extends.
  4. Confirm IMROPE-reduces-to-NEOX claim end to end: llama.cpp code
     path is text-only, single freq_base 1e7, n_rot=64, sections sum
     32. If llama.cpp ever sets section theta bases differently for
     text, divergence appears only for n_rot > sections*2; Qwen3.5 has
     64 = 2*32 so nothing to diverge. Record this arithmetic as the
     evidence.
- Fix anything the checks expose, with a conventional commit
  fix(qwen35): ... and re-run the yarn test. If checks expose nothing,
  record "no divergence found, pinned to llama.cpp" in the evidence
  file and move to Phase B.
- Do NOT copy the DeepSeek attention-scale pattern into qwen3_next:
  that pattern exists only because DeepSeek's GGUF carries
  rope.scaling.yarn_log_multiplier (mscale_all_dims != 1). Qwen3.5's
  GGUF has no scaling metadata, so the mscale*mscale attention fold
  would be WRONG here. Record this decision with the source cited.

Phase B — rebuild the deliverable binary with YaRN (only after A).

- Rebuild: PATH=/usr/local/cuda/bin LD_LIBRARY_PATH=/usr/local/cuda/lib64
  cargo build --release --bin mistralrs --features "cuda flash-attn"
  then cp target/release/mistralrs bin/. Do NOT use /data/build (CPU-only).
- Verify: bin/mistralrs --help | grep -i rope shows --rope-scaling,
  --rope-scale, --yarn-orig-ctx, --override-ctx.
- Note the serve launch does NOT pass --override-ctx (resolved target =
  round(orig*scale) = 320000), per the feature request.

Phase C — serve verification at 320000 (feature request item 1).

- Port discipline: 8891 exclusive. Stop /data/run-qwen.sh (llama.cpp,
  currently runs on 8891) then /data/run-bonsai.sh check (8890).
- Start the YaRN server:
    bin/mistralrs serve -m /home/leandro/models/qwen36-a3b \
      -f /home/leandro/models/qwen36-a3b/Qwen3.6-14B-A3B-FableVibes-Q4_K_M.gguf \
      --port 8891 --host 0.0.0.0 --max-seqs 1 \
      --paged-attn on --pa-context-len 320000 --pa-cache-type f4 \
      --rope-scaling yarn --rope-scale 1.220703125 --yarn-orig-ctx 262144
  Log to /tmp/mistralrs-qwen-yarn.log.
- Verify in log: available context length 320000, F4 cache active, rope
  scaling synthesized (rope_type yarn, factor 1.220703125, orig 262144).
- Run ctx_proof.py (/tmp, target 320000) with early-content recall;
  nvidia-smi peak under 12 GB, no OOM, no VRAM ratchet across turns.
- Acceptance: request past 262144 (toward 320000) prefills and decodes
  with correct early recall; GPU < 12 GB.

Phase D — seeded F4-vs-BF16 logit comparison at scale (item 2).

- Same seed request, compare --pa-cache-type f4 vs bf16 logits; max delta
  within the F4 tolerance from F4-KV-STORAGE-ASSESSMENT.md.
- This requires two serve runs (the yanr run above, then a bf16 run) on
  the same frozen prompt; VRAM is the constraint - use one long seeded
  request >= 300000 tokens.

Phase E — cosmetic F4 sizing fix (item 3) ONLY after C and D, and ONLY
with the user's explicit third approval (declined twice before). One-liner
at mistralrs-core/src/paged_attention/mod.rs (F4 dtype size = 0.5).

Phase F — launcher variant /data/run-qwen_mistral-320k.sh (item 4) and
optional open-grok [model.local-qwen-320k] config (item 4b); optional
upstream to EricLBuehler/mistral.rs (item 5) only after fork-side
verification.

Verify, package, handoff: every phase that touches code ends with a
conventional commit (rule 3), an OSV scan before any push (rule 10), and
a fork-visibility check before pushing (rule 6). Write the evidence file
at the repo root (extend F4-KV-STORAGE-ASSESSMENT.md or a new
YARN-SOURCE-VERIFICATION.md) recording Phase A's checks and exact expected
vs actual numbers. After the last chosen phase, fold the outcome into
section 2 and rotate this section. When a unit completes, commit with the
trailer "Unit: <N> complete" as the last body line.

Notes/decisions:
- The user's explicit direction: fix the yarn (against source) FIRST,
  then build, then serve. Do not rebuild or serve before Phase A evidence
  is recorded.
- The DeepSeek comparison is a reference PATTERN, not a template to copy.
- bin/ is untracked + gitignored; /data/build is CPU-only; the deliverable
  binary needs the CUDA flash-attn build (documented exception in this
  handoff's section 4 below).

4. Project facts a fresh session cannot re-derive

- Launchers: /data/run-qwen_mistral.sh (mistral.rs, native 262144, F4,
  port 8891, log /tmp/mistralrs-qwen.log), /data/run-qwen_mistral-256k.sh
  (redundant duplicate, removal declined once), /data/run-qwen.sh
  (llama.cpp, 262144 native, log /tmp/llama-qwen.log), /data/run-bonsai.sh
  (port 8890, shares the GPU). Port 8891 is exclusive between llama.cpp and
  mistral.rs.
- Binary: /data/mistral.rs/bin/mistralrs. Deliverable build requires
  flash-attn: PATH=/usr/local/cuda/bin LD_LIBRARY_PATH=/usr/local/cuda/lib64
  cargo build --release --bin mistralrs --features "cuda flash-attn", then
  cp to bin/. Flash kernels cached under ~/.cudaforge; incremental flash
  rebuild ~1.5 min (measured 2026-08-16).
- Model: /home/leandro/models/qwen36-a3b/Qwen3.6-14B-A3B-FableVibes-Q4_K_M.gguf
  (dir is a symlink to dodge mmproj auto-discovery). qwen35moe: 40 blocks,
  90 experts, top_k 8, ctx 262144, full_attention_interval 4; full-attn 16
  Q x 256, 2 KV x 256, rot_dim 64, dimension_sections [11,11,10,0]; GDN
  16 k-heads x 128, 32 v-heads x 128, conv 4. No rope.scaling in the GGUF.
- llama.cpp source of truth: /data/llama.cpp (the exact build the model
  runs on natively via /data/run-qwen.sh). Key files and lines cited in
  section 3 Phase A.
- open-grok config: ~/.opengrok/config.toml, [model.local-qwen-mistral]
  (ctx 262144, default) and [model.local-qwen] (ctx 262144); both point
  at http://127.0.0.1:8891/v1 with model id /home/leandro/models/qwen36-a3b.
- Test tooling on /tmp: ctx_proof.py (incremental + recall, target and
  step argv), ctx_proof_nometrics.py, recall_20k.py, p3_measure.py,
  peak_probe.py, og_shape_test.py, p3_prompt_*.txt probes.
- Git: origin = upstream EricLBuehler/mistral.rs; fork = JLFN/mistral.rs
  (public, re-verified 2026-08-16). Feature request JLFN/mistral.rs#1 is
  the plan record. AGENTS.md is upstream content - byte-identical (fork
  rule). OSV-EVIDENCE.md at the repo root: 800 packages scanned, 7
  vulnerable, all accepted risk (re-scan before any push).
- graphify-rs graph: graphify-rs-out/graph.json exists (AST-only build,
  2026-08-16); output dir is gitignored.

5. Guardrails and open items

- In effect: plain text, no emoji (rule 2); conventional commits (rule 3);
  OSV scan before any push (rule 10); never push without a visibility
  check + asking (rule 6); canonical builder except the documented CUDA
  exception (section 4); AGENTS.md byte-identical (fork rule); source of
  truth first (rule 15): llama.cpp code and in-repo DeepSeek reference
  before any guess.
- OPEN: Phase A (source-fix) is the first executable step; then B-D.
- OPEN (user decision): the F4 sizing fix (declined twice; re-propose only
  after C and D settle, third approval required); the redundant
  /data/run-qwen_mistral-256k.sh removal (declined once).
- CLOSED: branch re-creation and YaRN commit reconstruction (3d26c32f3,
  verified this session); the build was STOPPED on the user's direction
  and must NOT be restarted before Phase A evidence.

6. Progress and staleness check (run this first, every session)

Progress meter (how far through the plan we are):
    cd /data/mistral.rs
    git log --oneline f93428e54215ef618af1a3cb15fcf27a76efb9f5..HEAD
    git diff --stat f93428e54215ef618af1a3cb15fcf27a76efb9f5..HEAD
    git log --grep "Unit: .* complete" f93428e54215ef618af1a3cb15fcf27a76efb9f5..HEAD

Staleness check (does this handoff predate newer work):
    cd /data/mistral.rs && git log --oneline 7578edeb3a116462bb5c51d2f603ff4ba4a1173a..HEAD
- Any output means this handoff predates newer commits; read the log and
  diffs before trusting sections 2-5, then advance last_updated_commit in
  the frontmatter.
- If the frontmatter branch or remote differs from the actual repo state,
  stop and reconcile before continuing.