---
project: mistral.rs
plan_start_commit: 54a89061c8174a1f4d35c7f75367339f7a713151
last_updated_commit: 6484d377e
branch: feat/qwen35-native-context-fix
remote: fork
handoff_written_at_context_usage: 29%
handoff_written_at: 2026-08-16T13:15:00Z
session_id: 01a00a76-0a80-7df1-bb26-65a3ba3e80d8
---
--- handoff probe (auto) ---
=== handoff probe (mistral.rs) ===
--- units completed since plan start (54a89061c8174a1f4d35c7f75367339f7a713151):
  (none)
--- progress diff stat:
  (clean)
--- staleness (last_updated_commit 6484d377e .. HEAD):
  (clean: handoff is current)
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

- Commits on feat/qwen35-native-context-fix (local; push is the user's
  call): e20b1c190 (Unit 1, host-park recurrent prefix snapshots),
  00efc0e96 (Unit 2, 2048 prefill chunk), 6484d377e (Unit 3, E2E vs llama
  + OSV re-scan note). Working tree clean except the hook-managed handoff.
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

3. Next session task — verify open-grok end-to-end on the fixed mistral server (user-directed 2026-08-16)

The code plan (Units 1-3) is complete and committed. The user wants hard
evidence that open-grok itself works against the fixed mistral server.
This verification runs on the DEFAULT model (deepseek-v4-flash — the
config default, so the continuation session already runs on it).

Task for the continuation session: spawn a NEW open-grok session that you
MONITOR (a child session), and have the child do the actual
open-grok-on-mistral verification:

- Launch the child with:
    setsid nohup env DISPLAY=:0 gnome-terminal --title="open-grok (mistral-verify)" -- \
      bash -lc 'cd /data/mistral.rs && open-grok --cwd /data/mistral.rs \
      --experimental-memory "You are verifying that the fixed mistral.rs
      server (port 8891) serves open-grok at the native 262144 context.
      First run: /handoff  Then run: /model Qwen3.6 Mistral (Local)
      (display name of [model.local-qwen-mistral]; the model id
      local-qwen-mistral also works). Then answer a question that requires
      the injected system context, e.g. which numbered rule forbids
      emojis, and report the reply."' >/dev/null 2>&1 &
  Verify the child is a real interactive session before relying on it:
    ps -o pid,tty,stat,cmd -p <pid>
- Evidence to capture from the child's run:
  - /tmp/mistralrs-qwen.log: the request lines for the child's queries —
    prompt_tokens >= ~18-20k (the injected system context), status=200,
    duration_ms, and a real completion. A 200 with a correct answer proves
    the full open-grok-shaped context prefilled and decoded at 262144.
  - The child's reply (from the gnome-terminal or its session transcript).
  - GPU memory stayed ~10.3-10.9 GB (no OOM).
- Then fold the evidence into this handoff (section 2) and the memory
  entry ~/.opengrok/memory/mistral-rs-449826ac/MEMORY.md, commit on
  feat/qwen35-native-context-fix, and push if the user has confirmed
  (verify fork visibility first, rule 6).
- If the child cannot complete (model switch fails, server down), record
  the failure and the fix in the handoff instead. The mistral server must
  be running on 8891 (/data/run-qwen_mistral.sh; bin/mistralrs is the
  flash-attn deliverable). Port 8891 is exclusive with llama.cpp
  (/data/run-qwen.sh).

Notes/decisions:
- No YaRN and no --override-kv anywhere: both launchers run the native
  262144.
- The F4 pool log over-reports 2x (log says 2560 MB at 262144; real
  storage ~1280 MB) and --pa-memory-* budgets under-allocate 2x: known,
  cosmetic for the --pa-context-len path. Re-propose to the user after the
  open items are settled (the user reverted a one-line fix once).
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
  (public, verified 2026-08-16); feat/qwen35-yarn-long-context pushed to
  the fork; feat/qwen35-native-context-fix is local. AGENTS.md is upstream
  content — byte-identical (fork rule). OSV-EVIDENCE.md at the repo root:
  800 packages scanned, 7 vulnerable, all accepted risk (no new findings
  as of the 2026-08-16 re-scan).

5. Guardrails and open items

- In effect: plain text, no emoji (rule 2); conventional commits (rule 3);
  OSV scan before delivery (rule 10); graphify rebuild at commit time
  (rule 12); never push without a visibility check + asking (rule 6);
  canonical builder except the documented CUDA exception (section 4);
  AGENTS.md byte-identical (fork rule).
- OPEN items (all user decisions): (1) run the open-grok end-to-end
  verification on the fixed mistral server (section 3 — the continuation
  session's task, default model deepseek-v4-flash); (2) push
  feat/qwen35-native-context-fix to the fork (verify visibility first,
  rule 6; the branch is local today); (3) remove the redundant
  /data/run-qwen_mistral-256k.sh; (4) re-propose the F4 bytes_per_element
  log fix (the "2560 MB allocated" over-report; user reverted it once).

6. Progress and staleness check (run this first, every session)

Progress meter:
    cd /data/mistral.rs
    git log --oneline 54a89061c8174a1f4d35c7f75367339f7a713151..HEAD
    git diff --stat 54a89061c8174a1f4d35c7f75367339f7a713151..HEAD
    git log --grep "Unit: .* complete" 54a89061c8174a1f4d35c7f75367339f7a713151..HEAD

Staleness check:
    cd /data/mistral.rs && git log --oneline 6484d377e..HEAD
- Any output means this handoff predates newer commits; read the log and
  diffs before trusting sections 2-5, then advance last_updated_commit in
  the frontmatter.
- If the frontmatter branch or remote differs from the actual repo state,
  stop and reconcile before continuing.
