# ULTRON — STAGE 1B TARGETED GOVERNANCE CORRECTION PROPOSAL (REV11)

## 1. Document Identity, Baselines, and Authorization Scope

- **Proposal Identifier:** `STAGE1B-GOV-GCR-REV11` `[PROPOSED_CONTROL]`
- **Date:** `2026-12-08`
- **Repository:** `D:\Ultron-KrnkReddy-Agent` (`branch: ultron-safety-hardening`)
- **Parent Proposal (`REV10`):** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV10.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV10.md) — Commit `823fca77d9b0a6ee9201d0926a46171d5a77fe73` (`30,937 B` \| `SHA-256: 2210AC95DEA8DDF5BAD92EC31287938DF91CE78DDE05F73B72F4D3BB7A673453`). `[VERIFIED_SOURCE_FACT]`
- **Triggering Independent Review (`IGR-REV10`):** [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV10.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV10.md) — Commit `eafbdcf03de56b9f946a706b05b18886362ec3a2` (`17,299 B` \| `SHA-256: DEB04304186BE76C81CE138B3723F63926C9E5DA3AEA4D4301AFE8C71570198D`). `[VERIFIED_SOURCE_FACT]`
- **Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) `21,209 B`, [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py) `21,800 B`). Zero edits authorized. `[EXISTING_OPERATOR_SELECTION]`
- **Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**
- **Strict Documentation-Only Scope:** Corrects solely **`REV10-F1`** and **`REV10-F2`** while carrying forward **`REV10-SEC-01`** and **`REV10-SEC-02`** unchanged. Zero modifications to source, tests, configuration, CSV (`327` data rows), or prior governance baselines; zero Ultron launches or runtime integration tests; zero created or inferred operator decisions.

---

## 2. `IGR-REV10` Finding-to-`REV11` Correction Matrix

| `IGR-REV10` Finding & Severity | `REV10` Source Section | `REV11` Treatment & Target Section | Residual Status |
|---|---|---|---|
| **`REV10-F1`** (`MEDIUM` — `asyncio.wait_for` cancellation blocking + `3s+6s` additive Qt join) | `REV10 §6 L75–L81` | **Corrected in `§3`:** Replaces `wait_for` with cancel + bounded non-blocking `asyncio.wait(..., ALL_COMPLETED)` across async stages & wrapped `shutdown_asyncgens()`; replaces `3s+6s` additive waits with one shared monotonic `TOTAL_QT_SHUTDOWN_BUDGET = 6.0s` (`0` overclaim on stuck Python threads). | Spec coherent (`REQUIRES P1.1/P4.3/P5.1 RUNTIME VALIDATION`) |
| **`REV10-F2` (Part A)** (`MEDIUM` — `seg_seq == index_seq` breaks incremental multi-segment rollover) | `REV10 §5 L58` | **Corrected in `§4`:** Defines `manifest_id` (generation UUID) + `seg_id` + `seg_seq` (`1 <= seg_seq <= index_seq`) bound by complete authenticated `manifest_index.json` SHA-256 segment list (`purpose="MANIFEST"`). Immutable old segments need no rewrite. | Spec coherent (`REQUIRES P4.2/P5.1 RUNTIME VALIDATION`; co-rollback stays `REV10-SEC-02`) |
| **`REV10-F2` (Part B)** (`MEDIUM` — raw `"::1"` string check + dual-stack `localhost` single-IP failure) | `REV10 §7 L99, L101` | **Corrected in `§5`:** Semantic `ipaddress.ip_address()` canonicalization (`IPv4Address("127.0.0.1")` or `IPv6Address("::1")`, `ipv4_mapped is None`), plus deterministic bounded dual-stack failover across `[::1, 127.0.0.1]` when `localhost` resolves both families. | Spec coherent (`REQUIRES P4.1/P5.1 RUNTIME VALIDATION`) |
| **`REV10-SEC-01`** (`HIGH` — Same-SID Main UI RCE & DPAPI unseal) | `REV10 §11 #1, §13 #1` | **Preserved & Carried Forward Unchanged (`§6`):** Neither U1 nor U3 chosen; stays blocking `[UNRESOLVED_QUESTION]` (`REV8-ARCH-01`). | **UNMITIGATED BLOCKER (`[UNRESOLVED_QUESTION]`)** |
| **`REV10-SEC-02`** (`HIGH` — Backup/VSS manifest + `trash_seq.json.dpapi` co-rollback) | `REV10 §4, §11 #2, §13 #2` | **Preserved & Carried Forward Unchanged (`§6`):** No TPM NV or external trust anchor selected; stays blocking `[UNRESOLVED_QUESTION]`. | **UNMITIGATED BLOCKER (`[UNRESOLVED_QUESTION]`)** |

---

## 3. `REV10-F1` Correction — Single-Deadline Bounded Asyncio Shutdown & Non-Blocking Abandonment

- **Target Replaced:** `REV10 §6 L72–L81` (grounded in baseline [main.py:3058-3071, 3324-3339](file:///D:/Ultron-KrnkReddy-Agent/main.py#L3324-L3339), [ui.py:6429-6445, 6630-6632](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L6429-L6445), [dashboard/server.py:1166-1216](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L1166-L1216)). `[VERIFIED_SOURCE_FACT]`
- **Verified CPython `3.12.10` Semantics (`[VERIFIED_SOURCE_FACT]`):**
  1. Direct `.venv` inspection confirms `asyncio.wait_for(fut, timeout)` executes `async with timeouts.timeout(timeout): return await fut` — **waiting synchronously for inner task cancellation cleanup *after* timeout** (`0.953s` elapsed on `timeout=0.1s` when cleanup slept `0.8s`).
  2. Direct `.venv` inspection of `asyncio.wait(fs, *, timeout=..., return_when=ALL_COMPLETED)` confirms it **neither cancels tasks nor waits past `timeout`**: it returns `(done, pending)` immediately when `timeout` expires (`0.125s` measured on `timeout=0.1s` with `0.8s` cleanup task returned in `still_pending`).
  3. Direct inspection of `BaseEventLoop.shutdown_asyncgens()` confirms it runs `await asyncio.gather(*[ag.aclose() ...])` sequentially/concurrently inside a coroutine (so wrapping it in `asyncio.wait_for` can also block on slow asyncgen cleanup!).
  4. `BaseEventLoop.shutdown_default_executor(timeout=...)` schedules `threading.Thread` join up to `timeout`; on `TimeoutError`, it emits `RuntimeWarning` and calls `self._default_executor.shutdown(wait=False)` — **Python cannot forcibly kill blocked OS worker threads!**

### 3.1 Single Shared Monotonic Shutdown Deadline (`TOTAL_QT_SHUTDOWN_BUDGET = 6.0s` — `[PROPOSED_CONTROL]`)

Let `T_deadline = time.monotonic() + 6.0` be captured **once** inside `coordinator.request_shutdown()` on the Main Qt thread (`aboutToQuit` / `SIGINT` / `SIGTERM`), and allocate a sub-budget `T_async_deadline = min(T_deadline - 1.5, T_start + 4.5)` strictly to all asynchronous loop/finally work so **`>= 1.5s` (or exact remaining budget before `6.0s`)** remains strictly inside the single `6.0s` Main-Thread ceiling for executor timeout + `runner_thread.join(timeout=rem_main)`. *Every helper below computes `rem = max(0.05, deadline - time.monotonic())` — zero additive timeouts!*

1. **Idempotence, Pre-Loop Exit, & Startup Races (`REV10` preserved):**
   - Protected by `_state_lock`: `if self._shutdown_started: return self._done_event` avoids duplicate runs.
   - `stop_event.set()` unblocks `ui.wait_for_api_key(stop_event)` (`<= 0.1s`) before `JarvisLive` / `loop` exists; if shutdown arrives mid-init under `_state_lock`, `runner()` skips `DashboardServer.serve()` socket binding and jumps directly to `finally:`.
2. **Stage A — Asynchronous Shutdown Coroutine (`async_shutdown`, inside `Asyncio Loop`):**
   - `coordinator.request_shutdown()` submits `shutdown_fut = asyncio.run_coroutine_threadsafe(coordinator.async_shutdown(T_async_deadline), loop)`.
   - Inside `async_shutdown`:
     - **(a) Process Containment:** `BrokerSupervisor.terminate_all()` synchronously calls `TerminateJobObject` + `CloseHandle` on `UltronEphemeralJob` & `CancelIoEx` on pending Broker Named Pipes (`0` dependence on Python threads/coroutines).
     - **(b) Bounded Non-Blocking WS Close:** Create `ws_tasks = {asyncio.create_task(ws.close(code=4001)) for ws in active_ws}`. If `ws_tasks`, call **`done, ws_still_pending = await asyncio.wait(ws_tasks, timeout=min(1.0, rem), return_when=ALL_COMPLETED)`**. Cancel any `ws_still_pending`, close underlying socket/transports where exposed cleanly, and record `len(ws_still_pending)` as unclosed-pending (`0` false "cancelled" claim!).
     - **(c) Dual Uvicorn Drain:** Set `should_exit = True` on `_primary_server` and `_alias_server`, wrap `{_primary_task, _alias_task}` in `asyncio.wait(..., timeout=min(1.2, rem))`; cancel any `still_pending`, zero RAM secrets (`K_boot`, `K_*`, `_tokens`, `_device_sessions`).
     - **(d) Cancel Remaining Non-Self Loop Tasks (Non-Blocking):** Issue `.cancel()` on active remaining tasks (`_cmd_task`, `_reaper_task`, etc.), then call **`done, abandoned_tasks = await asyncio.wait(pending, timeout=min(0.4, rem), return_when=ALL_COMPLETED)`**. Any task in `abandoned_tasks` **MUST be logged by task name as `SHUTDOWN_DEGRADED_TASK_ABANDONED` (`NOT` reported as cancelled or finished)**.
     - **(e) `loop.stop()` Signaling:** In `async_shutdown`'s `finally:`, call `loop.call_soon_threadsafe(loop.stop)` so `loop.run_forever()` exits back to `runner()`. *(Never call `loop.close()` inside `async_shutdown`!)*
3. **Stage B — Main-Thread Wait Budget (`No 3s+6s=9s Additive Stall`):**
   - Main Qt thread waits on `shutdown_fut` ONLY until `rem_fut = max(0.05, T_async_deadline - time.monotonic())`. If `shutdown_fut.result(timeout=rem_fut)` raises `TimeoutError`, Main thread synchronously executes `BrokerSupervisor.terminate_all()` and `loop.call_soon_threadsafe(loop.stop)`.
   - Main thread immediately proceeds to **`runner_thread.join(timeout=max(0.1, T_deadline - time.monotonic()))`**, guaranteeing the entire Qt Main-Thread `request_shutdown()` call never exceeds the single **`6.0s`** monotonic wall-clock deadline!
4. **Stage C — Synchronous Runner `finally:` Cleanup (`not loop.is_running()`):**
   - Runs regardless of normal exit or unhandled `JarvisLive` startup exception:
     - **(1) Leftover Tasks (via `asyncio.wait`, NOT `wait_for`):** If uncancelled `pending` tasks remain after `run_forever()`, issue `.cancel()` and drive one tiny non-blocking drain `loop.run_until_complete(_wait_abandon(pending, timeout=min(0.25, rem_sync)))` which uses `asyncio.wait(...)` cleanly without awaiting cancellation hangs.
     - **(2) Bounded `shutdown_asyncgens()`:** Schedule `ag_task = loop.create_task(loop.shutdown_asyncgens())` inside a runner helper `done, ag_pending = await asyncio.wait({ag_task}, timeout=min(0.25, rem_sync))`; if `ag_task in ag_pending`, `ag_task.cancel()`, log `SHUTDOWN_DEGRADED_ASYNCGEN_PENDING`, and return immediately without blocking on slow asyncgen `aclose()`.
     - **(3) Bounded Executor Shutdown (`CPython 3.12.10`):** Call `loop.run_until_complete(loop.shutdown_default_executor(timeout=min(0.75, rem_sync)))`. Catch/detect timeout (`RuntimeWarning` / elapsed): log **`SHUTDOWN_DEGRADED_EXECUTOR_THREADS_ALIVE`** and **NEVER report clean executor exit if threads remain running**!
     - **(4) Final `loop.close()`:** Verify `not loop.is_running()`, call `loop.close()`, clear `coordinator.loop = None`, set `_done_event`.

### 3.2 Honest Architectural Bounds & Limitations (`[DESIGN_ASSUMPTION]` / Unresolved Thread Containment)

- Once `loop.close()` runs on a stopped event loop, no Python coroutine in `abandoned_tasks` or `ag_pending` can ever resume execution (`0` further event-loop callbacks fire).
- **Explicit Limitation:** Stopping and closing the asyncio event loop **CANNOT** kill a blocked OS thread inside `ThreadPoolExecutor` (`_local_ip`, DNS lookup, C-extension I/O) and **CANNOT** automatically reclaim kernel handles held by an abandoned coroutine whose `finally:` never executed before loop closure unless explicitly closed (`BrokerSupervisor` / socket cleanup) or reclaimed by OS process exit when `main()` terminates. Therefore, **deterministic OS resource cleanup of tool workloads relies on `UltronEphemeralJob` (`KILL_ON_JOB_CLOSE`) and OS process teardown**, NOT Python thread cancellation (`REQUIRES P1.1/P4.3/P5.1 RUNTIME VALIDATION`).

---

## 4. `REV10-F2` (Part A) Correction — Manifest Segment Sequence & Cross-Generation Binding

- **Target Replaced:** `REV10 §5 L57–L58` (`seg_seq == index_seq` overclaim). Grounded in [core/confirm.py:275-283, 530-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L530-L607). `[VERIFIED_SOURCE_FACT]`
- **Why `seg_seq == index_seq` Fails vs How `1 <= seg_seq <= index_seq` Works Safely (`[PROPOSED_CONTROL]`):**
  - During incremental appends (`delete #1` seals `manifest_seg_0001.json` with `seg_seq = 1`; later `delete #2` appends `manifest_seg_0002.json` with `seg_seq = 2` and bumps `manifest_index.json` `index_seq = 2`), keeping `manifest_seg_0001.json` immutable avoids rewriting potentially thousands of old entries on every delete. Requiring `seg_seq == index_seq` would wrongly reject valid immutable `manifest_seg_0001.json` (`1 != 2`).
  - **HOWEVER**, `1 <= seg_seq <= index_seq` is safe **ONLY** when combined with full generation + segment binding in **both** the authenticated index and each segment (`purpose="MANIFEST"` via frozen `core/confirm.py:571-604`, `0` Stage 1A edits!):

| Manifest Artifact | Mandatory Authenticated Envelope Fields (`hmac_sign(K_trash_mac, ucaf_serialize(body), purpose="MANIFEST")`) | Binding & Tamper-Rejection Guarantee (`[PROPOSED_CONTROL]`) |
|---|---|---|
| **`manifest_index.json`** *(Bounded `<= 1,048,576 B`, target `<= 900 KiB`, `MAX_CONTAINER_ITEMS <= 10,000`)* | `"schema": 1`, **`"manifest_id"`** (`128`-bit CSPRNG generation UUID), `"kid"`, `"index_seq"` (`int >= 1`), **`"segments"`** (ordered list of `{ "seg_id", "filename", "seg_seq", "raw_bytes", "raw_sha256" }`, zero duplicates, gapless monotonic `seg_seq` or `1 <= seg_seq <= index_seq`) | Authenticated **first** from non-reparse open file handle before reading any segment path (`REV10 §5 Steps 1–4`). Authorizes the **complete exact segment set**: **omitted** or **extra** segment files on disk are ignored/flagged (`UNTRACKED_ORPHAN`); missing declared files fail recovery cleanly (`QUARANTINE_SEGMENT_MISSING`). |
| **`manifest_seg_<n>.json`** *(Each `<= 1,048,576 B`, target `<= 900 KiB`, canonical `ucaf_serialize`)* | `"schema": 1`, **`"manifest_id"`**, `"kid"`, **`"seg_id"`**, **`"seg_seq"`**, `"entries": [...]` | Read once via non-reparse handle (`FILE_FLAG_OPEN_REPARSE_POINT`, reject `nNumberOfLinks != 1` / ADS) -> verify exact `len(raw_bytes) == index_entry.raw_bytes` AND `sha256(raw_bytes) == index_entry.raw_sha256` -> verify `hmac_verify(..., purpose="MANIFEST")` -> verify: **`body.manifest_id == index.manifest_id`**, **`body.seg_id == index_entry.seg_id`**, and **`body.seg_seq == index_entry.seg_seq`** with **`1 <= body.seg_seq <= index.index_seq`**. |

- **Proof Against Replay, Duplication, Substitution, Omission, & Cross-Generation Attacks:**
  1. *Stale/Rolled-Back Segment Within Same Generation:* Rejected because `manifest_index.json` pins the exact latest `raw_sha256` and `seg_seq` for each `filename`.
  2. *Renamed / Swapped / Reordered Segments (`seg_0002` copied over `seg_0001`):* Rejected BOTH by `index_entry.raw_sha256` mismatch AND `body.seg_id != index_entry.seg_id` / `body.seg_seq != index_entry.seg_seq`.
  3. *Duplicated or Omitted Segments:* `manifest_index.json` validates unique `seg_id`/`filename` keys cleanly; omission triggers `QUARANTINE_SEGMENT_MISSING`.
  4. *Cross-Generation Substitution (Segment from prior key rotation / compaction epoch even sharing `seg_seq = 1`):* Rejected by `index_entry.raw_sha256` AND explicit **`body.manifest_id != index.manifest_id`** (plus `"kid"` mismatch on key rotation). New `manifest_id` is generated cleanly when compacting/rotating all active entries into a fresh segment epoch via temp+`os.replace` commit (`manifest_index.json.tmp` -> `fsync` -> `os.replace`) before unlinking retired segments!
  5. *Old Segments Never Need Rewrite:* Unchanged immutable segments keep their creation `seg_seq` (`1 <= seg_seq <= index_seq`) until explicit compaction/purge (`DEC-10B Option A`).
  6. *Missing / Corrupt / Failsafe Rule:* Any failure across index or segment halts automated recovery cleanly (`0` destructive deletion of blobs or user files) and emits `CRITICAL` audit telemetry. *Co-rollback of the entire host folder pair (`REV10-SEC-02`) remains explicitly unresolved in `§6`.*

---

## 5. `REV10-F2` (Part B) Correction — Canonical `ipaddress` IPv6 Loopback & Deterministic Dual-Stack Policy

- **Target Replaced:** `REV10 §7 L98–L101` (`"::1"` textual equality + single-IP connect assumption). Grounded in [memory/config_manager.py:156-166](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py#L156-L166), [core/llm_client.py:68-397, 508-525, 736-815](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L68-L160), `.venv` `CPython 3.12.10` `urllib.parse.urlsplit` & `ipaddress.ip_address`. `[VERIFIED_SOURCE_FACT]`

### 5.1 Canonical Parsing & Strict Loopback Semantics (`[PROPOSED_CONTROL]`)

1. **Syntax & Structural Rejection:** `urllib.parse.urlsplit(raw_url)` inside `try/except ValueError` (rejecting malformed IPv6 brackets `[::1`). Unconditionally reject non-`http` schemes (unless explicit TLS cert pin active), `username`/`password` (`@`), `path` not in `("", "/")`, non-empty `query` or `fragment`, `"%"` anywhere in `netloc`/`hostname` (zone IDs rejected!), and `parsed.port` unless omitted/`None` (defaults `11434`) or **`parsed.port == 11434`** (`:8000`/`:8001` Dashboard and alternate ports forbidden; `openai` local ports stay open under `REV11 §8`).
2. **Semantic Canonical Loopback Check (`ipaddress`, NOT String Match):**
   - Extract `raw_host = (parsed.hostname or "").strip().lower()`.
   - If `raw_host == "localhost"`: resolve via single-shot `socket.getaddrinfo("localhost", 11434, family=socket.AF_UNSPEC, type=socket.SOCK_STREAM)`!
   - Otherwise, parse `ip = ipaddress.ip_address(raw_host)` (`try/except ValueError` — rejects non-IP hostnames, octal/hex/decimal integer obfuscations not parsed cleanly by `ipaddress` or invalid domains).
   - **Strict Semantic Predicate:** Accept ONLY addresses satisfying **`getattr(ip, "ipv4_mapped", None) is None` AND (`ip == ipaddress.IPv4Address("127.0.0.1")` OR `ip == ipaddress.IPv6Address("::1")`)**!
     - *Why not raw `.is_loopback` alone:* Verified in Python `3.12.10` that `ipaddress.ip_address("::ffff:127.0.0.1").is_loopback` and `IPv4Address("127.0.0.2").is_loopback` are both `True`! Checking exact canonical `IPv4Address("127.0.0.1")` / `IPv6Address("::1")` with `ipv4_mapped is None` accepts `[0:0:0:0:0:0:0:1]` (which `ipaddress` normalizes to `IPv6Address("::1")`) while cleanly rejecting `::ffff:127.0.0.1`, `127.0.0.2`, `0.0.0.0`, `::`, and all non-loopback IPs!

### 5.2 Deterministic Dual-Stack Windows Failover Without Re-Resolution (`[PROPOSED_CONTROL]`)

On Windows hosts, `getaddrinfo("localhost", 11434)` frequently returns **`[::1, 127.0.0.1]`** (IPv6 first) even when local Ollama listens **only on `127.0.0.1:11434`**:
1. Validate **EVERY** address returned by `socket.getaddrinfo("localhost", 11434, ...)` using the exact semantic predicate above (`0` mixed/non-loopback tolerance: if ANY non-allowed IP appears, abort entire request fail-closed!).
2. Deduplicate validated candidates preserving OS order cleanly (up to max `2` distinct families: e.g., `[IPv6Address("::1"), IPv4Address("127.0.0.1")]` or singleton `[IPv4Address("127.0.0.1")]` for literal IP URLs).
3. **Host Authority Formatting & Distinct Pool Keys:**
   - If original host was an IP literal or formatting Host header: `authority = f"[{str(ip)}]:11434"` for IPv6 (`str(ip)` = `"::1"`), else `f"{hostname}:11434"`.
   - Maintain completely separate pools keyed by **`(scheme, ip.version, str(ip), 11434, authority)`** (`urllib3.HTTPConnectionPool(host=str(ip), port=11434, ...)` — never `HTTPSConnectionPool` for `http`, `Session.trust_env = False`, `retries=Retry(redirect=False)`, zero env proxies, zero redirects).
4. **Bounded Deterministic Failover Rule (Pre-Request Connect Errors Only):**
   - For `"localhost"` returning both `["::1", "127.0.0.1"]`, attempt TCP connect strictly across the **already-validated candidate list** (at most `1` attempt per family, `<= 2` attempts total, short connect timeout e.g. `1.0s` on first family) **ONLY on TCP connection-level failure (`ConnectTimeoutError` / `ConnectionRefusedError`) before any HTTP request bytes receive a response**.
   - **Never** perform a second `getaddrinfo()` DNS lookup, **never** fail over on HTTP `4xx/5xx` or TLS errors, **never** fall back to `0.0.0.0` or non-loopback IPs, and cover all **`16`** `core/llm_client.py` HTTP call sites (including streaming `L397` & `L524`) (`REQUIRES P4.1/P5.1 RUNTIME VALIDATION`).

---

## 6. Carried-Forward Unresolved High-Severity Security Blockers (`UNCHANGED`)

Neither `REV10-F1` nor `REV10-F2` fixes mitigates either high-severity architectural security blocker below. Both remain **`HIGH` `[UNRESOLVED_QUESTION]`** items blocking Stage 1B implementation / architectural sign-off:

1. **`REV10-SEC-01` (`HIGH` — Same-SID Main UI RCE & DPAPI Unseal, `REV8-ARCH-01`):**
   - Compromised Main UI or arbitrary malware running under the same Windows User SID shares `Broker Owner SID` Named Pipe access and can call `CryptUnprotectData` directly on DPAPI blobs (`K_trash_mac`) or forge approval/UI triggers. `REV11` does **NOT** select between `Option U1` (trusted host `T1` boundary) and `Option U3` (multi-account Broker + isolated confirmation UI).
2. **`REV10-SEC-02` (`HIGH` — Manifest Backup / VSS Snapshot Co-Rollback & Missing Monotonic Anchor):**
   - Restoring `.ultron_trash`, `trash_seq.json.dpapi`, and `trash_manifest.key.dpapi` together from a consistent older backup or VSS snapshot passes `1 <= seg_seq <= index_seq` and `hmac_verify` cleanly. No hardware TPM 2.0 NV counter or remote monotonic notary is provisioned or selected (`REV10 §4`).

---

## 7. Governance Preservation Matrix

| Baseline / Decision | Authoritative Status | `REV11` Verification |
|---|---|---|
| **Stage 1A (`core/confirm.py`, `tests/test_crypto_foundation.py`)** | `FROZEN` (`DEC-01 Opt A`) | Preserved byte-for-byte (`0` edits); `purpose="MANIFEST"` & `MAX_PAYLOAD_BYTES` respected. |
| **Stage 1B Implementation** | `NOT AUTHORIZED` | Preserved (`0` source/test/config/CSV changes; `0` Ultron/test execution). |
| **`DEC-06 Option A`** (`T2_REMOTE` `SAFE+L=NO`, no remote `/screen`/`/camera`) | `EXPLICIT_OPERATOR_SELECTION` | Preserved intact. |
| **`DEC-10A Option A`** (Per-volume `.ultron_trash` + `manifest.json`) | `EXPLICIT_OPERATOR_SELECTION` | Preserved intact. |
| **`DEC-10B Option A`** (Manual `purge_quarantine` w/ HUD confirm) | **`RESOLVED_BY_DELEGATION`** (`ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:40`) | Preserved unchanged (`0` re-vote). |
| **`DEC-12 Option A`** (`logs/audit_stage1b.jsonl`, zero off-host sinks) | `RESOLVED_BY_DELEGATION` | Preserved intact. |
| **Phase 0 `§2.1` Mandatory Controls** | Mandatory ([ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md:35-41](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md#L35-L41)) | Preserved intact (`0` waivers). |
| **`102`-Row CSV Partition (`327` data rows)** | `31` Cat A + `2` `DEC-11B` + `12` Cat B + `57` Clean `READ_ONLY` = `102` | Preserved verbatim (`0` drift). |
| **Pending Operator Decisions (`[OPERATOR_DECISION_PENDING]`)** | `REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01` | All preserved pending (`0` inferred approvals, `0` new decisions added). |

---

## 8. Evidence Index, Unverified Runtime Limitations, and Stop Condition

- **Verified Evidence Sources (`[VERIFIED_SOURCE_FACT]`):**
  - `REV10` (`823fca77`) & `IGR-REV10` (`eafbdcf0`); [core/confirm.py:270-283, 530-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L530-L607); [main.py:3058-3071, 3324-3339](file:///D:/Ultron-KrnkReddy-Agent/main.py#L3324-L3339); [ui.py:6429-6445, 6630-6632](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L6429-L6445); [dashboard/server.py:1166-1216](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L1166-L1216); [memory/config_manager.py:156-166](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py#L156-L166); [core/llm_client.py:68-397, 508-525, 736-815](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L68-L160); `.venv` CPython `3.12.10` `asyncio.wait`, `asyncio.BaseEventLoop.shutdown_asyncgens`, `asyncio.BaseEventLoop.shutdown_default_executor`, `urllib.parse.urlsplit`, and `ipaddress.ip_address`.
- **Unverified Runtime Limitations (`0` Execution Runs):** All PyQt6 `aboutToQuit` + `uvicorn` drain + executor timeout behavior, segmented `.ultron_trash` `manifest_id` compaction/recovery, Windows dual-stack `localhost` failover (`[::1, 127.0.0.1]`), Win32 Named Pipe/AppContainer ACLs/`NUL`, DNS-pinned TLS SNI, and Chromium Playwright SSRF remain **`0%` runtime verified**.
- **Exact Next Recommended Step & Stop Condition:** Present `REV11` together with **`REV8-ARCH-01`**, **`REV10-SEC-02`** (co-rollback anchor decision), **`REV7-RAT-01`–`REV7-RAT-04`**, and **`REV8-QUOTA-01`** for independent review (`IGR-REV11` if requested) / explicit operator decision. **STOP** here — do NOT auto-generate an independent review, implement source changes, launch Ultron, or infer operator approvals.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**