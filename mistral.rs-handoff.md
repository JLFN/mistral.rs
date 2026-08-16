---
project: mistral.rs
plan_start_commit: fedc232870714f486a64a62187eccdc5e1eee41b
last_updated_commit: 96a1073da63a138be6552bcbb0afd508234e1302
branch: feat/qwen35-native-context-fix
remote: fork
handoff_written_at_context_usage: 7%
handoff_written_at: 2026-08-16T14:10:00Z
session_id: 01a00adb-8b34-71f0-b50c-b21163a6feb0
---

Handoff + executable plan — mistral.rs native-context deployment (2026-08-16)

The project goal (make the mistral.rs build of Qwen3.6-14B-A3B prefill and
serve like llama.cpp at the model's NATIVE 262144 context, so open-grok can
use it) is COMPLETE, verified end to end, and pushed. This session settled
the Phase B and Phase C user decisions (B declined, C done). The only
remaining item is Phase A, a user decision — nothing is executable without
the user picking it.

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

The remaining work is a single user decision (Phase A). On completing any
phase: read the session signals at
~/.opengrok/sessions/%2Fdata%2Fmistral.rs/<session-id>/signals.json
(contextTokensUsed / contextWindowTokens). If usage is below 40%, continue
with the next phase immediately. At ~40% at a natural boundary: produce the
three artifacts (this handoff, the memory entry, a clean committed repo)
and launch a continuation session without asking. The backup (rule 7) runs
only at commit time for open-grok config changes.

2. Current state (2026-08-16 — goal COMPLETE; verified again this session)

- Native-262144 goal DONE and pushed: feat/qwen35-native-context-fix
  (tip 96a1073da) carries the prefill fixes (687db0982 host-parked
  recurrent snapshots, 9ff71c331 2048 prefill chunk) on the F4/hybrid
  cache base (fedc23287). Fork tip == local tip; working tree clean.
- Phase C DONE this session: bin/mistralrs rebuilt from the rewritten tree
  (82 s with cached ~/.cudaforge kernels, sha256 bin == target/release),
  server restarted 2026-08-16 14:03; /health OK, log shows F4 + 8192
  blocks + "available context length is 262144 tokens"; smoke completion
  200 (232 tok/s). Running binary now matches the pushed code.
- Phase B DECLINED (again, by the user this session): the F4
  bytes_per_element fix is purely cosmetic for this launcher — it runs
  --pa-context-len (no --pa-memory-* fraction budget), so the only effect
  would be the "Allocating 2560 MB" log line (real pool ~1.28 GB, 5
  KB/token; the launcher header documents this). The log line and the
  budget math share one dtype_size variable, so they cannot be separated.
  No code change made.
- The server on 8891 (bin/mistralrs, flash-attn build) is healthy and
  serves Qwen3.6-14B-A3B at native 262144. Prior E2E evidence (this week's
  real open-grok session: 34003-token cold prefill in 11.7 s, 11 turns to
  53236 tokens, all 200, GPU ~10.8 GB) stands; FableVibes sampling went
  unstable past ~46k tokens — a model-quality note, not a server failure.

3. Next unit plan — Phase A (user decision, 2026-08-16)

Nothing runs without a user decision. Ask before acting; do not pick
silently. The user declined Phase A in the 2026-08-16 session.

- Phase A (user decision): remove the redundant launcher
  /data/run-qwen_mistral-256k.sh (a duplicate of /data/run-qwen_mistral.sh;
  same port, same native 262144). Action: rm the file; no repo change.
  Acceptance: /data/run-qwen_mistral.sh status reports listening and
  healthy afterwards.
- Closed: Phase B (declined twice; cosmetic-only for the --pa-context-len
  launcher, inseparable from the budget math) and Phase C (done this
  session, see section 2).
- Verify, package, handoff: any phase that touches code ends with a
  conventional commit (rule 3), an OSV scan before any push (rule 10), and
  a fork-visibility check before pushing (rule 6). After the last chosen
  phase, fold the outcome into section 2 and rotate this section.

Notes/decisions:
- No YaRN and no --override-kv anywhere: the launcher runs the native
  262144; port 8891 is exclusive with llama.cpp (/data/run-qwen.sh).
- The YaRN long-context goal (past 262144) is parked in issue JLFN/mistral.rs#1
  and is not part of this codebase.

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
  are cached under ~/.cudaforge (cutlass-7127592069c2fe01); an incremental
  flash rebuild with the cache takes ~1.5 min (measured this session).
  bin/ is untracked + gitignored.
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
- OPEN item (user decision, detailed in section 3): (1) remove the
  redundant /data/run-qwen_mistral-256k.sh.
- CLOSED this session: F4 bytes_per_element log over-report fix (declined
  twice — cosmetic-only for the --pa-context-len launcher); rebuild of
  bin/mistralrs (done, running).

6. Progress and staleness check (run this first, every session)

Progress meter (how far through the plan we are):
    cd /data/mistral.rs
    git log --oneline fedc232870714f486a64a62187eccdc5e1eee41b..HEAD
    git diff --stat fedc232870714f486a64a62187eccdc5e1eee41b..HEAD
    git log --grep "Unit: .* complete" fedc232870714f486a64a62187eccdc5e1eee41b..HEAD

Staleness check (does this handoff predate newer work):
    cd /data/mistral.rs && git log --oneline 96a1073da63a138be6552bcbb0afd508234e1302..HEAD
- Any output means this handoff predates newer commits; read the log and
  diffs before trusting sections 2-5, then advance last_updated_commit in
  the frontmatter.
- If the frontmatter branch or remote differs from the actual repo state,
  stop and reconcile before continuing.
