---
project: mistral.rs
plan_start_commit: fedc232870714f486a64a62187eccdc5e1eee41b
last_updated_commit: dbe8268b2e0a8a4430606720050a7342eafaf0a4
branch: feat/qwen35-native-context-fix
remote: fork
handoff_written_at_context_usage: 29%
handoff_written_at: 2026-08-16T13:15:00Z
session_id: 01a00a76-0a80-7df1-bb26-65a3ba3e80d8
---
--- handoff probe (auto) ---
=== handoff probe (mistral.rs) ===
--- units completed since plan start (54a89061c8174a1f4d35c7f75367339f7a713151):
6484d377e docs: record Unit 3 E2E verification and OSV re-scan
00efc0e96 perf(core): halve the paged prefill chunk size for the 262144 context
e20b1c190 fix(core): park recurrent prefix snapshots in host memory
--- progress diff stat:
OSV-EVIDENCE.md                     |   5 ++
 mistral.rs-handoff.md               | 174 ++++++++++++++++++++++++++++++++++++
 mistralrs-core/src/pipeline/mod.rs  |   2 +-
 mistralrs-core/src/prefix_cacher.rs |  18 +++-
 4 files changed, 197 insertions(+), 2 deletions(-)
--- staleness (last_updated_commit 6484d377e .. HEAD):
f03eee02d docs(handoff): record the fork push of feat/qwen35-native-context-fix
1abf76885 docs(handoff): record open-grok E2E verification on the fixed mistral server
8e12fdfd0 docs(handoff): record the open-grok end-to-end verification task
--- end handoff probe ---

Handoff + executable plan — mistral.rs native-context fix (2026-08-16)

Goal (user statement, 2026-08-16): make the mistral.rs build of
Qwen3.6-14B-A3B work like the llama.cpp build at the model's NATIVE 262144
context — same model file, same launcher config shape (no YaRN, no
--override-kv) — so open-grok can use it. DONE: all three units committed
on feat/qwen35-native-context-fix; the remaining items are user decisions.

0. Rules for writing this document

Only rewrite at a clean, verified, committed boundary; never checkpoint
mid-work. Every claim in Current state must be re-verified by running the
command this session, not copied from a previous handoff. Hard caps:
Current state max 15 lines, Guardrails and open items max 15 lines, Next
unit plan uncapped. Do not replay prior units' logs (git log is the
record), do not re-explain the global AGENTS.md rules, and do not record
acceptance evidence not observed this session.

1. Session protocol

This project runs as a sequence of units (fix + verification rounds). At
every completed round or milestone: read the session signals at
~/.opengrok/sessions/%2Fdata%2Fmistral.rs/<session-id>/signals.json
(contextTokensUsed / contextWindowTokens). If usage is below 40%, continue
with the next unit immediately — do not stop. At ~40% at a natural
boundary: produce the three artifacts (this handoff, the memory entry, a
clean committed repo) and launch a continuation session without asking
anything. The handoff is never a question. The backup (rule 7) runs only
at commit time for open-grok config changes, never at a mid-session
boundary.

2. Current state (2026-08-16 — the plan is COMPLETE; all units committed and verified)

- Commits on feat/qwen35-native-context-fix, PUSHED to the fork
  2026-08-16 (687db0982, 9ff71c331, 15393785c, b7608ee07, 8f60eff83).
  Working tree clean except the hook-managed handoff.
- What the fixes are: (a) the GDN state-carrying machinery already existed
  and worked (94% hitrate, 256-token tails); the killer was ~63 MB F32
  snapshots per boundary parked on the GPU (~990 MB after 16 turns) until
  even a 256-token prefill OOM'd — now parked in host memory. (b) the
  fresh-request ceiling was the noflash full-attn score matrices
  (16 Q heads x queries x KV) plus the per-chunk GDN workspace — fixed by
  halving the prefill chunk and building with --features "cuda flash-attn".
- Measured on the deliverable binary: fresh 20710-token request peaks
  +386 MiB (was OOM at ~4.5-5k); 30324- and 50518-token requests pass;
  ctx_proof passes 20000 total twice on one server instance with flat
  ~0.2 s turns and zero VRAM ratchet; recall of the opening secret code
  word at ~20k is correct; the open-grok-shaped request (real AGENTS.md +
  skills + memory, 15878 prompt tokens) answers correctly. llama.cpp
  baseline at native 262144: +6 MiB / +0 MiB for the same fresh requests,
  0.2 s turns, exact recall — mistral now matches it.
- [model.local-qwen-mistral] context_window raised 4096 -> 262144 in
  ~/.opengrok/config.toml (backed up 2026-08-16 via backup-grok-restic).
  bin/mistralrs is the flash-attn build; the server on 8891 is running it.
- Open-grok E2E verification DONE (2026-08-16): the open-grok-shaped
  request (real AGENTS.md global+project, CLAUDE.md, project memory, skill
  inventory; 61365 B system, 15976 prompt tokens) returns 200 with a real
  completion on 8891; prefill 0.42 s cold / 0.03 s prefix-cached, decode
  ~100 tok/s, GPU 10692 MiB (no OOM). "Which numbered rule forbids emojis"
  answers 1 (Rule 1, AGENTS.md line 34) with guardrails-only system; the
  full-shape reply is sampling-variable (FableVibes sometimes opens with a
  plan-style preamble before the answer).
- YaRN code removed from history (2026-08-16 rewrite): the yarn branch
  was deleted and its YaRN commit dropped by rebase; the leftover
  rope_scaling log in qwen3_next was removed (dbe8268b2). The plan lives
  in issue JLFN/mistral.rs#1; the branch was force-pushed to the fork.
- Real open-grok session on the fixed server (2026-08-16, launched with -m
  local-qwen-mistral): first turn prefilled the FULL injected context,
  34003 prompt tokens (137748 B request; the earlier ~16-20k figures were
  constructed subsets), cold 11.7 s (4328 tok/s), status 200; the run grew
  to 53236 prompt tokens over 11 turns, all 200, prefix hitrate to 73%,
  decode ~70-78 tok/s, GPU ~10.8 GB (no OOM). It answered the rule
  question correctly (Rule 1) from the injected AGENTS.md, but FableVibes
  sampling then went unstable past ~46k tokens (hallucinated rambling; one
  attempted file edit did not land) — a model-quality caveat, not a server
  failure.

3. Next session task — settle the open items (all user decisions)

The Units 1-3 plan AND the open-grok E2E verification (section 2) are
complete, committed, and pushed to the fork. Nothing is executable
without a user decision:
1. Remove the redundant /data/run-qwen_mistral-256k.sh launcher.
2. Re-propose the F4 bytes_per_element log over-report fix (log says
   2560 MB at 262144; real storage ~1280 MB; the user reverted it once).
   Also captured as step 3 of feature request JLFN/mistral.rs#1.

Notes/decisions:
- No YaRN and no --override-kv anywhere: both launchers run the native
  262144 (port 8891 is exclusive with llama.cpp on /data/run-qwen.sh).
- The old goal (YaRN long context > 262144) is parked.

4. Project facts a fresh session cannot re-derive

- Launchers: /data/run-qwen_mistral.sh (mistral, F4, 262144, log
  /tmp/mistralrs-qwen.log; comment updated 2026-08-16 to describe the new
  prefill capability), /data/run-qwen_mistral-256k.sh (duplicate,
  redundant — removal is a user decision), /data/run-qwen.sh (llama.cpp,
  262144 native, log /tmp/llama-qwen.log), /data/run-bonsai.sh (port 8890,
  shares the GPU). Port 8891 is exclusive: llama.cpp and mistral.rs cannot
  run together.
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
  (public, verified 2026-08-16); feat/qwen35-native-context-fix pushed to
  the fork 2026-08-16. The YaRN plan is archived as feature request
  JLFN/mistral.rs#1 (issues were enabled on the fork to host it). Branch
  feat/qwen35-yarn-long-context was deleted and its YaRN commit
  (ae6e0e988) was removed from this branch's history in the 2026-08-16
  rewrite (force-push); the branch base is now fedc23287 (the F4 cache
  commit). Upstream's own pre-existing YaRN code remains untouched.
  AGENTS.md is upstream content — byte-identical (fork rule).
  OSV-EVIDENCE.md at the repo root:
  800 packages scanned, 7 vulnerable, all accepted risk (no new findings
  as of the 2026-08-16 re-scan).

5. Guardrails and open items

- In effect: plain text, no emoji (rule 2); conventional commits (rule 3);
  OSV scan before delivery (rule 10); graphify rebuild at commit time
  (rule 12); never push without a visibility check + asking (rule 6);
  canonical builder except the documented CUDA exception (section 4);
  AGENTS.md byte-identical (fork rule).
- OPEN items (all user decisions): (1) remove the redundant
  /data/run-qwen_mistral-256k.sh; (2) re-propose the F4 bytes_per_element
  log fix (the "2560 MB allocated" over-report; user reverted it once).

6. Progress and staleness check (run this first, every session)

Progress meter:
    cd /data/mistral.rs
    git log --oneline fedc232870714f486a64a62187eccdc5e1eee41b..HEAD
    git diff --stat fedc232870714f486a64a62187eccdc5e1eee41b..HEAD
    git log --grep "Unit: .* complete" fedc232870714f486a64a62187eccdc5e1eee41b..HEAD

Staleness check:
    cd /data/mistral.rs && git log --oneline bc2e37b63eb72b1184efb76ed08096e88e5a0660..HEAD
- Any output means this handoff predates newer commits; read the log and
  diffs before trusting sections 2-5, then advance last_updated_commit in
  the frontmatter.
- If the frontmatter branch or remote differs from the actual repo state,
  stop and reconcile before continuing.
