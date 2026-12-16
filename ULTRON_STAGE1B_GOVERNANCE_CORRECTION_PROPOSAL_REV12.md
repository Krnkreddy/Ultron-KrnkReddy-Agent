# ULTRON — STAGE 1B TARGETED GOVERNANCE CORRECTION PROPOSAL (REV12)

## 1. Document Identity, Baselines, and Authorization Scope

- **Proposal Identifier:** `STAGE1B-GOV-GCR-REV12` `[PROPOSED_CONTROL]`
- **Date:** `2026-12-16`
- **Repository:** `D:\Ultron-KrnkReddy-Agent` (`branch: ultron-safety-hardening`)
- **Parent Proposal (`REV11`):** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV11.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV11.md) — Commit `3ea6350f4ece72fb11b6a2751000e8033f291d26` (`24,932 B` \| `SHA-256: D66C9DCEA33DEAF9B163BA2CBA8D172DB2203291F6DD1AADADC3A60F5AB5282D`). `[VERIFIED_SOURCE_FACT]`
- **Triggering Independent Review (`IGR-REV11`):** [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV11.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV11.md) — Commit `39586b421f62dbb928e266d635599091c720fbef` (`16,325 B` \| `SHA-256: 30127E5D1E45B52B67D3CDA46FF760BB504C7C8513063B62FF7983A306F4D965`). `[VERIFIED_SOURCE_FACT]`
- **Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) `21,209 B`, [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py) `21,800 B`). Zero edits authorized. `[EXISTING_OPERATOR_SELECTION]`
- **Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**
- **Strict Documentation-Only Scope:** Corrects solely **`REV11-F1`**, **`REV11-F2`**, and editorial clarification **`REV11-N1`** while carrying forward **`REV10-SEC-01`** and **`REV10-SEC-02`** unchanged. Zero modifications to source, tests, configuration, CSV (`327` data rows), or prior governance baselines; zero Ultron launches or runtime integration tests; zero created or inferred operator decisions.

---

## 2. `IGR-REV11` Finding-to-`REV12` Correction Matrix

| `IGR-REV11` Finding & Severity | `REV11` Source Section | `REV12` Treatment & Target Section | Residual Status |
|---|---|---|---|
| **`REV11-F1`** (`MEDIUM` — Stage B `TimeoutError` vs Stage C `run_until_complete()` re-entrant `loop.stop()` race + unretrieved task exceptions) | `REV11 §3.1 L48–L60` | **Corrected in `§3`:** Single monotonic `RUNNING -> ASYNC_SHUTDOWN -> STAGE_C_CLEANUP -> CLOSED` state machine; single idempotent `_signal_loop_stop()` + `_stop_if_pre_stage_c()` loop-thread gate suppressing late stops once `STAGE_C_CLEANUP` begins; explicit `.exception()` draining & done callbacks across all waited/timed-out futures; `try/finally` Stage C cleanup wrapper preserving shared `6.0s` Qt ceiling. | Spec coherent (`REQUIRES P1.1/P4.3/P5.1 RUNTIME VALIDATION`; honest pending-task/OS-thread limits retained) |
| **`REV11-F2`** (`MEDIUM` — `urllib3.Retry(redirect=False)` retains `total=10` / `22.093s` / `MaxRetryError` + exception mismatch) | `REV11 §5.2 L112, L114` | **Corrected in `§4`:** Explicit zero-retry policy `urllib3.Retry(total=False, connect=0, read=0, redirect=False, status=0)` (`Session.trust_env = False`, `allow_redirects=False`); shared monotonic connect budget; strict POST-safe failure-class matrix allowing failover **only** on pre-request `ConnectTimeoutError` / `NewConnectionError` (`ConnectionRefusedError`) with explicit `Host` authority & distinct pool keys. | Spec coherent (`REQUIRES P4.1/P5.1 RUNTIME VALIDATION`) |
| **`REV11-N1`** (`LOW` — Ambiguous `"or"` in `gapless monotonic seg_seq` vs `DEC-10B` selective purge) | `REV11 §4 L78, L85–L86` | **Clarified in `§5`:** Unambiguous strict-order rule (`1 <= seg_seq[0] < ... <= index_seq`) distinguishing rollover (`manifest_id` unchanged) from atomic compaction / key rotation / `DEC-10B Option A` manual purge (`manifest_id` freshly minted). Explicitly reiterates UUID/HMAC do **not** defeat co-rollback. | Spec clear (`REV10-SEC-02` co-rollback remains blocker) |
| **`REV10-SEC-01`** (`HIGH` — Same-SID Main UI RCE & DPAPI unseal) | `REV11 §6 #1` | **Preserved & Carried Forward Unchanged (`§6`):** Neither U1 nor U3 chosen (`REV8-ARCH-01`). `REV12` corrections do **not** mitigate UI-RCE / DPAPI exposure. | **UNMITIGATED BLOCKER (`[UNRESOLVED_QUESTION]`)** |
| **`REV10-SEC-02`** (`HIGH` — Backup/VSS manifest + `trash_seq.json.dpapi` co-rollback) | `REV11 §6 #2` | **Preserved & Carried Forward Unchanged (`§6`):** No TPM NV or external trust anchor selected (`REV10 §4`). `REV12` corrections do **not** prevent co-rollback. | **UNMITIGATED BLOCKER (`[UNRESOLVED_QUESTION]`)** |

---

## 3. `REV11-F1` Correction — Single-Owner Shutdown State Machine, Loop-Stop Gate & Exception Draining

- **Target Replaced:** `REV11 §3.1 L48–L60` (grounded in baseline [main.py:3058-3071, 3324-3339](file:///D:/Ultron-KrnkReddy-Agent/main.py#L3324-L3339), [ui.py:6429-6445, 6630-6632](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L6429-L6445), [dashboard/server.py:1166-1216](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L1166-L1216)). `[VERIFIED_SOURCE_FACT]`
- **Reproduced Cause in `.venv` (`CPython 3.12.10`):** When Stage B timed out and invoked `loop.call_soon_threadsafe(loop.stop)` while `async_shutdown` remained pending/cancelling, Stage C entered `loop.run_until_complete(...)` (`REV11 L57–L59`), cancelled remaining tasks, executed `async_shutdown`'s `finally:` (`REV11 L51`), and fired a **second** `loop.stop()` mid-`run_until_complete()`, raising `RuntimeError('Event loop stopped before Future completed.')`. Unconsumed `done` tasks from `asyncio.wait(...)` also emitted `Task exception was never retrieved` and `Task was destroyed but it is pending!`.

### 3.1 Single Authoritative State Machine & Monotonic Deadline (`TOTAL_QT_SHUTDOWN_BUDGET = 6.0s` — `[PROPOSED_CONTROL]`)

All lifecycle transitions execute under `_state_lock = threading.Lock()` along the strict forward-only state machine **`PRE_LOOP -> RUNNING -> ASYNC_SHUTDOWN -> STAGE_C_CLEANUP -> CLOSED`** (no backward transitions permitted):

1. **Pre-Loop, Partial Init, & Repeated Shutdown Requests:**
   - First `coordinator.request_shutdown()` captures **`T_deadline = time.monotonic() + 6.0`** and allocates **`T_async_deadline = min(T_deadline - 1.5, T_start + 4.5)`** (`>= 1.5s` reserved inside the single `6.0s` Qt Main-Thread wall-clock ceiling for Stage C + `runner_thread.join(timeout=max(0.1, T_deadline - time.monotonic()))` — zero additive waits).
   - If `_shutdown_started` is already `True`, subsequent calls return `_done_event` immediately under `_state_lock` (idempotent).
   - If called in `PRE_LOOP` (before `loop` is created) or mid-`JarvisLive` startup: `stop_event.set()` unblocks `ui.wait_for_api_key(stop_event)` (`<= 0.1s`), prevents `DashboardServer.serve()` socket binding, transitions directly to `CLOSED` (via `STAGE_C_CLEANUP` if a loop was already instantiated), and sets `_done_event`.
   - If `request_shutdown()` arrives while another shutdown stage is already executing (`ASYNC_SHUTDOWN` or `STAGE_C_CLEANUP`), it joins `_done_event` without re-submitting `async_shutdown` or issuing an out-of-phase `loop.stop()`.
2. **Single Idempotent Loop-Stop Ownership (`_signal_loop_stop` + `_stop_if_pre_stage_c`):**
   - Neither Stage A (`async_shutdown`), Stage B (`Main Qt timeout`), nor Stage C may call `loop.stop()` directly.
   - All pre-Stage-C stop requests call **`coordinator._signal_loop_stop()`**, which under `_state_lock` checks `if self._phase in ("STAGE_C_CLEANUP", "CLOSED") or self._stop_dispatched: return`, sets `self._stop_dispatched = True`, and schedules **`loop.call_soon_threadsafe(self._stop_if_pre_stage_c)`** at most once.
   - **`_stop_if_pre_stage_c()` executes synchronously on the event-loop thread:** under `_state_lock`, if `self._phase not in ("STAGE_C_CLEANUP", "CLOSED")`, it executes `self.loop.stop()`.
   - **Critical Race Guard:** On the runner thread, the line immediately following `loop.run_forever()` return atomically sets **`self._phase = "STAGE_C_CLEANUP"`** under `_state_lock` **before** calling any Stage C `loop.run_until_complete(...)`. Consequently, any delayed `_stop_if_pre_stage_c` callback already queued in the loop, or any `finally:` invocation inside cancelling `async_shutdown` during Stage C, sees `_phase == "STAGE_C_CLEANUP"` and becomes a guaranteed **NO-OP** — Stage C `run_until_complete()` can never be interrupted by a second `loop.stop()`.
3. **Stage A (`async_shutdown`), Stage B Wait, & Mandatory Exception Draining:**
   - Main Qt thread submits `shutdown_fut = asyncio.run_coroutine_threadsafe(coordinator.async_shutdown(T_async_deadline), loop)`. On Stage B expiry (`shutdown_fut.result(timeout=rem_fut)` raising `TimeoutError`), Main thread runs `BrokerSupervisor.terminate_all()`, invokes `coordinator._signal_loop_stop()`, and **attaches `shutdown_fut.add_done_callback(_consume_future_exc)`** (retrieving `.exception()` when settled if not cancelled) before waiting in `runner_thread.join(timeout=max(0.1, T_deadline - time.monotonic()))`.
   - Inside Stage A (`ws.close(4001)`, `{_primary_server, _alias_server}` drain, remaining non-self tasks) and Stage C `(1)`/`(2)`:
     - Every `done, pending = await asyncio.wait(..., timeout=rem, return_when=ALL_COMPLETED)` batch **MUST** pass `done` through **`_drain_done_exceptions(done, stage_tag)`** (skip `t.cancelled()`, call `t.exception()`, and log sanitized `SHUTDOWN_TASK_ERROR` if non-`None`) so failed tasks never emit `Task exception was never retrieved`.
     - Every task in `pending` receives `t.cancel()`, attaches **`t.add_done_callback(_consume_late_task_exc)`**, and is recorded explicitly by task name as **`SHUTDOWN_DEGRADED_TASK_ABANDONED`** (never reported as cancelled or completed).
4. **Stage C (`STAGE_C_CLEANUP`) Protected Cleanup Order (`not loop.is_running()`):**
   - Wrapped in `try: ... finally:` on the runner thread so failure in any early step cannot skip loop closure or waiter release:
     - **(1) Leftover Non-Blocked Task Drain:** Cancel remaining `pending` tasks (`except async_shutdown` already finishing) and run one bounded `loop.run_until_complete(_wait_abandon(pending, timeout=min(0.25, rem_sync)))` draining `done` exceptions and logging `still_pending` as `SHUTDOWN_DEGRADED_TASK_ABANDONED`.
     - **(2) Bounded `shutdown_asyncgens()`:** Schedule `ag_task = loop.create_task(loop.shutdown_asyncgens())` wrapped in `asyncio.wait({ag_task}, timeout=min(0.25, rem_sync))`; drain `.exception()` if done, else cancel `ag_task` + attach done callback + log `SHUTDOWN_DEGRADED_ASYNCGEN_PENDING`.
     - **(3) Bounded `shutdown_default_executor(timeout=min(0.75, rem_sync))`:** CPython `3.12.10` joins executor threads up to timeout; on timeout / `RuntimeWarning`, log `SHUTDOWN_DEGRADED_EXECUTOR_THREADS_ALIVE` without claiming clean exit.
     - **(4) `finally:` Guaranteed Finalization (`_phase = "CLOSED"`):** Under `_state_lock`, set `_phase = "CLOSED"`; if `not loop.is_closed()`, assert `not loop.is_running()` and call `loop.close()`; clear `coordinator.loop = None`; set `_done_event.set()`.

### 3.2 Isolated `.venv` Verification & Honest Degraded-State Resource Disclosure

- **Verified Non-Mutating `.venv` (`CPython 3.12.10`) Simulation (`[VERIFIED_SOURCE_FACT]`):** Simulating Stage B `TimeoutError` (`0.03s`) while `async_shutdown` exited through `finally:` mid-Stage-C recorded `('stage_a_done', "RuntimeError('boom_ws')")`, `('async_shutdown_cancelled_cleanly', True)`, `('async_shutdown_finally_ran_during_stage_c', 'STAGE_C')`, `('stage_c_abandon', 1, 0)`, `('ag_pending', 0)`, `('executor_done', True)`, `DONE_EVENT: True`, `LOOP_NONE: True`, and **`EX_HANDLER_MSGS: []`** (`0` `RuntimeError('Event loop stopped...')` crashes, `0` unretrieved-exception warnings).
- **Explicit Degraded-State Limits (`[DESIGN_ASSUMPTION]` — `[REQUIRES P1.1/P4.3/P5.1 RUNTIME VALIDATION]`):**
  - Stopping and closing an asyncio event loop **does NOT terminate** arbitrary blocked OS worker threads (`ThreadPoolExecutor` / DNS / C-extension I/O) and **cannot** execute abandoned `pending` task / `ag_pending` `finally:` cleanups once `loop.close()` runs.
  - Genuinely pending tasks still alive at `loop.close()` GC may still emit `Task was destroyed but it is pending!`. Deterministic reclamation of child-process/OS handles in degraded shutdowns relies strictly on `BrokerSupervisor.terminate_all()` (`TerminateJobObject` on `UltronEphemeralJob` / `KILL_ON_JOB_CLOSE`) and OS process termination when `main()` exits.

---

## 4. `REV11-F2` Correction — Explicit Zero-Retry `urllib3` Policy & POST-Safe Bounded Dual-Stack Failover

- **Target Replaced:** `REV11 §5.2 L112, L114` (grounded in [memory/config_manager.py:156-166](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py#L156-L166), all `16` [core/llm_client.py](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L68-L160) `requests.get`/`requests.post` sites: `L76, 94, 159, 178, 198, 255, 295, 307, 353, 359, 397*, 524*, 693, 726, 749, 813`, and `.venv` `urllib3 2.8.0` / `requests 2.34.2`). `[VERIFIED_SOURCE_FACT]`
- **Reproduced `urllib3 2.8.0` Behavior (`[VERIFIED_SOURCE_FACT]`):**
  1. `urllib3.Retry(redirect=False)` evaluates to `Retry(total=10, connect=None, read=None, redirect=0, status=None)` — silently leaving **`total=10`**, blocking **`22.093s`** (`11` TCP attempts) on unbound `[::1]` (`timeout=2.0`) and raising **`MaxRetryError`** instead of `ConnectTimeoutError`.
  2. By contrast, `urllib3.Retry.from_int(False)` constructs `Retry(total=False, connect=None, read=None, redirect=0, status=None)`, and explicit **`urllib3.Retry(total=False, connect=0, read=0, redirect=False, status=0)`** constructs `Retry(total=False, connect=0, read=0, redirect=0, status=0)`. Testing **both** against unbound `[::1]` (`timeout=0.5s`) and unbound `127.0.0.1` (`timeout=0.5s`) confirmed **`1` single TCP attempt (`0.5s` / `0.516s`)** raising **`urllib3.exceptions.ConnectTimeoutError`** (`__cause__ = TimeoutError`). Testing a connected socket that hung after reading the HTTP `POST` body confirmed **`urllib3.exceptions.ReadTimeoutError`** (`accepted=True`, distinct exception class!).

### 4.1 Zero-Retry Transport Contract & Non-Amplification Guarantees (`[PROPOSED_CONTROL]`)

- **Explicit Pool Retry Policy (No Hidden Retries):** Direct pinned connections use `urllib3.HTTPConnectionPool(host=str(ip), port=11434, retries=urllib3.Retry(total=False, connect=0, read=0, redirect=False, status=0), ...)` (`0` connect retries, `0` read retries, `0` status retries, `0` redirects, `total=False`). If any `requests.Session` wrapper interfaces with this layer, `session.trust_env = False`, `session.mount("http://", HTTPAdapter(max_retries=Retry(total=False, connect=0, read=0, redirect=False, status=0)))`, and every call passes `allow_redirects=False` — guaranteeing zero retry amplification across `requests`, `HTTPAdapter`, `urllib3`, or the custom failover loop.
- **Preserved Pinned-IP / No-Proxy / Host-Header Rules (`REV11 §5.1–§5.2`):**
  - Semantic `ipaddress.ip_address()` canonicalization (`IPv4Address("127.0.0.1")` or `IPv6Address("::1")`, `getattr(ip, "ipv4_mapped", None) is None`, `"%"` zone ID rejected, port `== 11434`, zero credentials/paths/queries/fragments).
  - Single-shot `socket.getaddrinfo("localhost", 11434, AF_UNSPEC, SOCK_STREAM)` with fail-closed validation of **every** returned address and **zero** subsequent DNS lookups.
  - Separate pools keyed by `(scheme, ip.version, str(ip), 11434, authority)` with explicit `headers["Host"] = authority` (`f"[{str(ip)}]:11434"` for IPv6 literals, `f"{str(ip)}:11434"` for IPv4 literals, `"localhost:11434"` for `"localhost"`). Zero environment proxies; zero redirects.
- **Shared Monotonic Connect Deadline:** The dual-stack candidate loop across validated candidates (e.g., `[IPv6Address("::1"), IPv4Address("127.0.0.1")]`, max `2` candidates, max `1` attempt per approved family) shares **one monotonic budget** `T_conn_deadline = time.monotonic() + CONNECT_FAILOVER_BUDGET` (`<= 2.0s` total; `per_connect_timeout = min(1.0, max(0.1, T_conn_deadline - time.monotonic()))`) using explicit split timeouts `urllib3.Timeout(connect=per_connect_timeout, read=req_read_timeout)`.

### 4.2 POST-Safe Failure-Class Matrix (Allow / Prohibit Failover Decision)

| Failure Condition & Observed `urllib3 2.8.0` Type | Bytes Sent to Server? | Failover to Next Validated Loopback Family? | Technical Rationale |
|---|---|---|---|
| **TCP Connect Refused** (`urllib3.exceptions.NewConnectionError` wrapping `ConnectionRefusedError` / OS reset on `connect()`) | **NO** (`0` HTTP bytes written; SYN rejected before TCP ESTABLISHED) | **ALLOWED** (max `1` failover within remaining `T_conn_deadline`) | Guaranteed pre-request failure (`REV11` Windows dual-stack `localhost` when Ollama listens IPv4-only). |
| **TCP Connect Timeout** (`urllib3.exceptions.ConnectTimeoutError`, distinct from `ReadTimeoutError`) | **NO** (TCP 3-way handshake never completed) | **ALLOWED** (max `1` failover within remaining `T_conn_deadline`) | Safe pre-request socket setup failure before any HTTP payload leaves client. |
| **Read Timeout** (`urllib3.exceptions.ReadTimeoutError` — verified `accepted=True` in `.venv`) | **YES / AMBIGUOUS** (`POST /api/chat` transmitted; server stalled) | **PROHIBITED** (abort fail-closed) | Replaying `POST` after server acceptance risks duplicate LLM execution / non-idempotent side effects. |
| **Partial Write / Mid-Stream Drop** (`urllib3.exceptions.ProtocolError`, `IncompleteRead`, `BrokenPipeError`, `ConnectionResetError` after TCP connect) | **YES / PARTIAL** (`urlopen` already writing/reading) | **PROHIBITED** (abort fail-closed) | Ambiguous transmission state; silent replay violates POST safety. |
| **HTTP `3xx` / `4xx` / `5xx` Response** | **YES** (server parsed and responded) | **PROHIBITED** (`redirect=False`; fail closed) | Prevents redirect SSRF and non-idempotent POST replay on application errors. |
| **TLS Handshake / Cert / SNI Pin Error** (`urllib3.exceptions.SSLError`, hostname mismatch) | **POSSIBLE / UNTRUSTED PEER** | **PROHIBITED** (abort fail-closed) | Could indicate spoofing or misconfiguration; never downgrade/bypass across families. |

---

## 5. `REV11-N1` Clarification — Manifest Generation Identity vs Segment Rollover, Compaction & `DEC-10B` Purge

- **Target Clarified:** `REV11 §4 L78, L85–L86` (grounded in frozen [core/confirm.py:270-283, 571-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L270-L283)). `[VERIFIED_SOURCE_FACT]`
- **Strict State Transition Rules (`[PROPOSED_CONTROL]`) — Replaces ambiguous `"gapless monotonic seg_seq or 1 <= seg_seq <= index_seq"` phrasing:**

| Trash Operation | `manifest_id` Behavior | `seg_seq` & `index_seq` Invariant | Older Sealed Segments Rewritten? |
|---|---|---|---|
| **Ordinary Trash Append** *(new delete fits current active segment ceiling `< 900 KiB` / `<= 1,048,576 B` & `<= 10,000` items)* | **`manifest_id` UNCHANGED** | Current segment (`seg_seq == index_seq`) rebuilt/committed via temp+`fsync`+`os.replace`; prior sealed segments untouched (`1 <= seg_seq[0] < ... <= index_seq`). | **NO** |
| **Segment Rollover** *(current segment full -> seal & open next segment `manifest_seg_<n+1>.json`)* | **`manifest_id` UNCHANGED** | Previous sealed segments remain immutable (`seg_seq < new index_seq`); `index_seq` increments (`seg_seq` stays **strictly increasing** within `1..index_seq`: `1 <= seg_seq[0] < seg_seq[1] < ... <= index_seq`). | **NO** |
| **Manifest Compaction / Key Rotation (`kid`)** | **NEW `128`-bit CSPRNG `manifest_id` MINTED** | Active entries written cleanly as fresh epoch `seg_seq = 1..M`, `index_seq = M`; temp+`fsync`+`os.replace` swaps `manifest_index.json` **before** unlinking retired epoch segments. | **Retired & replaced by compact new epoch** |
| **`DEC-10B Option A` Manual Purge (HUD Confirm)** | **NEW `128`-bit CSPRNG `manifest_id` MINTED** | Treated identically to an atomic compaction epoch: remaining unpurged entries are re-packed into `seg_seq = 1..M`, `index_seq = M` under the fresh `manifest_id`, atomically committed via `os.replace`, and only then are purged payloads & retired segments unlinked. *(Zero post-purge `seg_seq` gaps exist inside any committed epoch!)* | **Retired & replaced by compact new epoch** |
| **Startup Recovery (`unseal -> index -> segments`)** | Must match `body.manifest_id == index.manifest_id` (`purpose="MANIFEST"`) | Verifies strict `1 <= seg_seq[0] < seg_seq[1] < ... <= index_seq` (no `"or"` ambiguity, no duplicates), `len(raw_bytes)`, `raw_sha256`, `body.seg_id`, and fail-safe halt (`0` destructive deletes) on missing/corrupt data. | **Read-only until verified** |

- **Non-Rollback Scope Clarification:** A fresh CSPRNG `manifest_id` + frozen Stage 1A `hmac_verify(..., purpose="MANIFEST")` prove **per-epoch integrity and cross-generation anti-mixing ONLY**; they provide **ZERO rollback resistance** against snapshot co-restoration (`REV10-SEC-02` preserved below).

---

## 6. Carried-Forward Unresolved High-Severity Security Blockers (`UNCHANGED`)

**Correcting `REV11-F1`, `REV11-F2`, and `REV11-N1` in `REV12` does NOT mitigate either high-severity architectural security blocker below.** Both remain **`HIGH` `[UNRESOLVED_QUESTION]`** items blocking Stage 1B implementation / architectural sign-off:

1. **`REV10-SEC-01` (`HIGH` — Same-SID Main UI RCE & DPAPI Unseal, `REV8-ARCH-01`):** Compromised Main UI or arbitrary code running under the same Windows User SID shares `Broker Owner SID` Named Pipe access and can call `CryptUnprotectData` directly on DPAPI blobs (`K_trash_mac`) or forge UI/approval triggers. `REV12` does **NOT** select `Option U1` or `Option U3`.
2. **`REV10-SEC-02` (`HIGH` — Manifest Backup / VSS Snapshot Co-Rollback & Missing Monotonic Anchor):** Restoring `.ultron_trash`, `trash_seq.json.dpapi`, and `trash_manifest.key.dpapi` together from a consistent older backup or VSS snapshot cleanly passes `manifest_id`, `1 <= seg_seq <= index_seq`, and `hmac_verify`. Neither `manifest_id`, UUID generation identity, HMAC, DPAPI, nor segment sequencing prevents snapshot co-rollback without an independent monotonic trust anchor (`REV10 §4`).

---

## 7. Governance Preservation Matrix

| Baseline / Decision | Authoritative Status | `REV12` Verification |
|---|---|---|
| **Stage 1A (`core/confirm.py`, `tests/test_crypto_foundation.py`)** | `FROZEN` (`DEC-01 Opt A`) | Preserved byte-for-byte (`0` edits); `purpose="MANIFEST"` & `MAX_PAYLOAD_BYTES = 1_048_576` respected. |
| **Stage 1B Implementation** | `NOT AUTHORIZED` | Preserved (`0` source/test/config/CSV changes; `0` Ultron/test execution). |
| **`DEC-06 Option A`** (`T2_REMOTE` `SAFE+L=NO`, no remote `/screen`/`/camera`) | `EXPLICIT_OPERATOR_SELECTION` | Preserved intact. |
| **`DEC-10A Option A`** (Per-volume `.ultron_trash` + `manifest.json`) | `EXPLICIT_OPERATOR_SELECTION` | Preserved intact. |
| **`DEC-10B Option A`** (Manual `purge_quarantine` w/ HUD confirm) | **`RESOLVED_BY_DELEGATION`** ([ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:40](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40)) | Preserved unchanged (`0` re-vote). |
| **`DEC-12 Option A`** (`logs/audit_stage1b.jsonl`, zero off-host sinks) | `RESOLVED_BY_DELEGATION` ([ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:43](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L43)) | Preserved intact. |
| **Phase 0 `§2.1` Mandatory Controls** | Mandatory ([ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md:35-41](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md#L35-L41)) | Preserved intact (`0` waivers). |
| **`102`-Row CSV Partition (`327` data rows)** | `31` Cat A + `2` `DEC-11B` + `12` Cat B + `57` Clean `READ_ONLY` = `102` | Preserved verbatim (`0` drift). |
| **Pending Operator Decisions (`[OPERATOR_DECISION_PENDING]`)** | `REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01` | All preserved pending (`0` inferred approvals, `0` new decisions added). |

---

## 8. Evidence Index, Unverified Runtime Limitations, and Stop Condition

- **Verified Evidence Sources (`[VERIFIED_SOURCE_FACT]`):** `REV11` (`3ea6350f`), `IGR-REV11` (`39586b42`), [core/confirm.py:270-283, 571-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L270-L283), [main.py:3058-3071, 3324-3339](file:///D:/Ultron-KrnkReddy-Agent/main.py#L3324-L3339), [ui.py:6429-6445, 6630-6632](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L6429-L6445), [dashboard/server.py:1166-1216](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L1166-L1216), [memory/config_manager.py:156-166](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py#L156-L166), [core/llm_client.py:76-813](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L76-L160) (`16` `requests` calls), `.venv` `CPython 3.12.10` isolated shutdown state-machine simulation (`EX_HANDLER_MSGS: []`), `.venv` `urllib3 2.8.0` `Retry(total=False, connect=0, read=0, redirect=False, status=0)` (`ConnectTimeoutError` in `0.5s`/`0.516s`, `ReadTimeoutError` with `accepted=True`).
- **Unverified Application Runtime Behavior (`0` Executions):** Full PyQt6 `aboutToQuit` + `uvicorn` drain + `shutdown_default_executor` lifecycle inside `main.py`, end-to-end `.ultron_trash` `DEC-10B` compaction/recovery, live Ollama dual-stack `localhost` failover, Win32 Named Pipe / AppContainer ACLs/`NUL`, DNS-pinned TLS SNI, and Chromium Playwright SSRF remain **`0%` application-runtime verified**.
- **Stop Condition:** Present `REV12` together with **`REV8-ARCH-01`**, **`REV10-SEC-02`**, **`REV7-RAT-01`–`REV7-RAT-04`**, and **`REV8-QUOTA-01`** for explicit operator decision / independent review if requested. **STOP** here — do NOT automatically create `IGR-REV12`, modify code/tests/config/CSV, launch Ultron, or infer operator approvals.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**
