# ULTRON — STAGE 1B TARGETED GOVERNANCE CORRECTION PROPOSAL (REV9)

## 1. Document Identity, Version, and Status

- **Proposal Identifier:** `STAGE1B-GOV-GCR-REV9` `[PROPOSED_CONTROL]`
- **Date:** `2026-12-08`
- **Repository:** `D:\Ultron-KrnkReddy-Agent` (`branch: ultron-safety-hardening`)
- **Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) `21,209 B` \| `SHA-256: 111C805C...`, [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py) `21,800 B` \| `SHA-256: 60460DFE...`) `[EXISTING_OPERATOR_SELECTION]`
- **Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**
- **Nature of Revision:** Targeted delta specification resolving solely **`REV8-F1`**, **`REV8-F2`**, **`REV8-F3`**, and **`REV8-F4`** from [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV8.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV8.md). Unchanged `REV8` controls remain baseline-adopted as proposals subject to `§8`–`§12` bounds.

---

## 2. Exact Parent Proposal and Review Commit Hashes

- **Parent Proposal (`REV8`):** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV8.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV8.md) — Commit `75c68ed1558c3b6f5ad4b5b5acafe53d164bde36` (`72,363 B` \| `436` lines \| `SHA-256: EEFC9C8F137CB1657E2285C94B85B93F0465A7602FF7CC7E54764D66CB0D99C4`). `[VERIFIED_SOURCE_FACT]`
- **Triggering Independent Review (`IGR-REV8`):** [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV8.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV8.md) — Commit `6a8b7c35f2111b9f7738b803ea1a0f7d2588aa07` (`26,598 B` \| `159` lines \| `SHA-256: 4F66D3DDEDE928D1679704FD8972694F0CA73EE05DF763ADA2644396FF36A628`). `[VERIFIED_SOURCE_FACT]`

---

## 3. Scope and Authorization Boundary

- **Strict Documentation-Only Boundary:** Zero modifications to source files, tests, configuration, CSV (`327` data rows), or prior governance baselines (`REV1`–`IGR-REV8`). Zero Ultron launches, zero `D0.3`/`P1.1`/`P3`/`P4` executions, zero runtime integration tests, and zero independent `REV9` review authoring in this task.
- **No Decision Reopening or Silent Approvals:** `DEC-06 Option A`, `DEC-10A Option A`, **`DEC-10B Option A` (`RESOLVED_BY_DELEGATION`)**, `DEC-12 Option A`, and Phase 0 `§2.1` mandatory controls remain untouched; all pending operator items (`REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01`) remain **`[OPERATOR_DECISION_PENDING]`** without inferred approval.
- **Label Discipline:** Every substantive claim distinguishes `[VERIFIED_SOURCE_FACT]`, `[EXISTING_OPERATOR_SELECTION]`, `[PROPOSED_CONTROL]`, `[DESIGN_ASSUMPTION]`, `[UNRESOLVED_QUESTION]`, and `[OPERATOR_DECISION_PENDING]`.

---

## 4. `REV8-F1` Correction — Asyncio Lifecycle Shutdown & Runner Ownership

- **Original Defect (`HIGH`):** Executing `loop.shutdown_asyncgens() + loop.close()` inside `coordinator.async_shutdown()` while scheduled via `asyncio.run_coroutine_threadsafe(..., loop)` on the active event loop.
- **Exact `REV8` Section & Lines:** `REV8 §11.2 L270–L271` (`Phase 5` & `Phase 6(e)` under **`Asyncio Loop`**).
- **Evidence Supporting Correction (`[VERIFIED_SOURCE_FACT]`):**
  - `.venv` (`CPython 3.12.10`) reproduction confirms calling `loop.close()` inside a coroutine executing on `loop` raises **`RuntimeError: Cannot close a running event loop`**.
  - Baseline source [main.py:3058-3071, 3324-3339](file:///D:/Ultron-KrnkReddy-Agent/main.py#L3324-L3339), [ui.py:6429-6445, 6630-6632](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L6429-L6445), and [dashboard/server.py:1166-1216](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L1166-L1216) run Qt `self._app.exec()` on the main thread, start `runner()` with `daemon=True`, construct `JarvisLive` *after* `ui.wait_for_api_key()`, and keep both `uvicorn.Server` objects as unstored locals inside `serve()` / `_serve_alias()`.
  - `.venv` confirms `AbstractEventLoop.shutdown_default_executor(self)` is supported in CPython `3.12.10`.
- **Revised Technical Rule (`[PROPOSED_CONTROL]` — Replacing `REV8 §11.2 Phases 3–6`):**
  1. **Pre-Qt Ownership (`Main Thread`):** Construct `LifecycleCoordinator` (`stop_event = threading.Event()`, `_state_lock = threading.Lock()`, `_shutdown_started = False`, `_done_event = threading.Event()`, `loop = None`, `dashboard_server = None`, `broker_supervisor = None`) and connect `QApplication.aboutToQuit` (plus `SIGINT`/`SIGTERM` handler) **before** starting `runner_thread` (`daemon=False`) or `ui.root.mainloop()`.
  2. **Stage 1 — Asynchronous Shutdown Coroutine (`async_shutdown`, runs ON the Event Loop):** When `loop` exists and is running, `coordinator.request_shutdown()` schedules **ONLY** `shutdown_fut = asyncio.run_coroutine_threadsafe(coordinator.async_shutdown(), loop)`.
  3. **Stage 2 — Asynchronous Cancellation & Bounded Drain (inside `async_shutdown`):**
     - Terminate active Worker `UltronEphemeralJob` handles via `BrokerSupervisor.terminate_all()` + cancel pending pipe I/O (`CancelIoEx`).
     - Mark `_ws_registry` closing, gracefully cancel `_reaper_task`, run bounded `await asyncio.gather(*(asyncio.wait_for(ws.close(code=4001), timeout=2.0) for ws in active_ws), return_exceptions=True)`.
     - Set `should_exit = True` on **BOTH** `self._primary_server` and `self._alias_server`, await server tasks up to bounded deadline (`<= 2.0s`), cancel `_cmd_task` / remaining non-self tasks cleanly (`asyncio.gather(..., return_exceptions=True)`), and zero RAM credentials (`K_boot`, `K_*`, `_tokens`, `_device_sessions`). **NEVER call `loop.close()` or `loop.shutdown_asyncgens()` inside `async_shutdown()`.**
  4. **Stage 3 — `loop.stop()` Signaling & Loop Runner Exit:** Upon completion of `async_shutdown()` (OR inside its `finally:` block), execute `loop.call_soon_threadsafe(loop.stop)` (when driving via `loop.run_forever()`) so `loop.run_forever()` unwinds cleanly and returns control synchronously to `runner()` on the worker thread. *(Alternative equivalent: exit the single top-level main coroutine awaited by `loop.run_until_complete()` once shutdown finishes.)*
  5. **Stage 4 — Synchronous Post-Exit Cleanup (`Runner Thread` ONLY, after `run_forever()` returns):** Inside `runner()`'s outer `try ... finally:` block **after verifying `not loop.is_running()`**:
     - Cancel any leftover pending `asyncio.all_tasks(loop)` and wait once via `loop.run_until_complete(asyncio.gather(..., return_exceptions=True))` if needed.
  6. **Stage 5 — `loop.shutdown_asyncgens()` (`Runner Thread`, synchronous):** Execute `loop.run_until_complete(loop.shutdown_asyncgens())` while the loop is no longer running `run_forever()`.
  7. **Stage 6 — `loop.shutdown_default_executor()` (`Runner Thread`, synchronous):** Execute `loop.run_until_complete(loop.shutdown_default_executor())` (`CPython 3.12.10` supported; catches/logs timeout/exception cleanly) so thread-pool executors (`_local_ip` / DNS / audio prefetch) drain before exit.
  8. **Stage 7 — `loop.close()` (`Runner Thread` ONLY):** Call `loop.close()` inside `runner()`'s final cleanup block ONLY after Steps 4–6 succeed, then clear `coordinator.loop = None` and set `_done_event`.
- **Mandatory Edge-Case Contracts (`[PROPOSED_CONTROL]`):**
  - *Shutdown requested before loop startup / exit while initialization is incomplete:* `stop_event.set()` unblocks `ui.wait_for_api_key(stop_event)` (`ui.py:6630-6632`) within `<= 0.1s`; `runner()` checks `stop_event.is_set()` and returns cleanly **without** instantiating `JarvisLive`, creating a loop, or binding sockets.
  - *Shutdown requested during startup:* `coordinator` holds `_state_lock` when assigning `coordinator.loop` and before `DashboardServer.serve()` binds ports; if `stop_event.is_set()` is observed, skip socket bind and jump directly to cleanup.
  - *Repeated shutdown requests:* Protected by `_state_lock`; `if self._shutdown_started: return self._done_event` guarantees idempotence across multiple signals (`aboutToQuit` + `SIGINT` + `atexit`).
  - *Timeout during task draining:* Calling thread awaits `shutdown_fut.result(timeout=5.0)` **outside** the event loop; on `TimeoutError` or `concurrent.futures.CancelledError`, `request_shutdown()` forces `BrokerSupervisor.terminate_all()` synchronously, invokes `loop.call_soon_threadsafe(loop.stop)`, and proceeds to `runner_thread.join(timeout=6.0)`.
  - *Runner thread failure:* Any unhandled exception in `JarvisLive.__init__` / `run()` still enters `runner()`'s `finally:` block, runs synchronous `terminate_all()` + Steps 4–7 (`shutdown_asyncgens` -> `shutdown_default_executor` -> `loop.close`), and sets `_done_event` so main thread `join(6.0)` never hangs.
- **Remaining Limitations & Validation Classification:** Compatible with `main.py`/`ui.py`/`dashboard/server.py` structure; **REQUIRES FUTURE RUNTIME VALIDATION (`P1.1`/`P4.3`/`P5.1`)** — `0` runtime execution proof exists for Qt `aboutToQuit` re-entrancy or Uvicorn drain timing on Windows.

---

## 5. `REV8-F2` Correction — Proxy Inheritance, Ollama Loopback Pinning, & `urllib.request` Scope

- **Original Defect (`MEDIUM`):** (1) Specifying `proxies={}` as equivalent to disabling env proxies; (2) validating `getaddrinfo("localhost")` then letting `core/llm_client.py` reconnect by hostname unpinned; (3) misstating `urllib.request` imports as `7` active modules (`REV8 §8.1 L182`, `§12.3 L312`).
- **Exact `REV8` Section & Lines:** `REV8 §8.1 L182, L188`, `§8.2 L207–L210`, `§12.3 L312`.
- **Evidence Supporting Correction (`[VERIFIED_SOURCE_FACT]`):**
  - Direct `.venv` (`requests 2.34.2`) test with `HTTPS_PROXY=http://127.0.0.1:9999` proves `Session().merge_environment_settings(..., proxies={})` **STILL returns `OrderedDict({'https': 'http://127.0.0.1:9999'})`** because `trust_env` defaults to `True`; **only `Session.trust_env = False`** clears it (`OrderedDict()`).
  - `.venv` defaults inspected: `httpx.Client(..., trust_env=True)` inherits env proxies unless `trust_env=False`; `aiohttp.ClientSession` defaults `trust_env=False` (still enforce explicitly); `urllib3.PoolManager` / `HTTPSConnectionPool` does not read env proxies (never use `ProxyManager`/`proxy_from_url()`).
  - [core/llm_client.py:68-397, 736-815](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L68-L160) invokes bare `requests.get`/`requests.post` (`11` call sites) on unvalidated `llm_url`.
  - Independent AST import scan across all **`87`** active `.py` files proves **`4`** active modules import `urllib.request` vs **`7`** importing `urllib.parse` (`13` import `requests`).
- **Revised Technical Rules (`[PROPOSED_CONTROL]`):**
  1. **Universal No-Proxy Transport Rule:** Every Host Proxy and `core/llm_client.py` HTTP client **MUST** set **`Session.trust_env = False`** (`requests`), **`trust_env = False` & `follow_redirects = False`** (`httpx`), **`trust_env = False`** (`aiohttp`), or instantiate **`urllib3.PoolManager` / `HTTPSConnectionPool` / `HTTPConnectionPool`** directly without `ProxyManager`. Passing per-request `proxies={}` alone is **PROHIBITED** as an env-proxy defense.
  2. **Ollama & Local `llm_url` Connection-Time Destination Pinning (Zero Re-Resolution):**
     - **Canonical Host & Port Gate (`memory/config_manager.py:157` & `core/llm_client.py`):** Restrict `ollama` `llm_url` strictly to scheme `http` (`https` forbidden unless explicit operator CA/cert pin is enabled), canonical hostname in `{"localhost", "127.0.0.1", "[::1]"}` (strip brackets for IP parse; reject empty host, `@` userinfo, path/query/fragment, decimal/octal/hex IP obfuscation, `0.0.0.0`, `::ffff:127.0.0.1`), and **exact port `11434`** (`:8000` & `:8001` Dashboard ports unconditionally forbidden; `openai`-mode local endpoints e.g. LM Studio `:1234` require a separate explicit operator-configured loopback port allowlist excluding `:8000`/`:8001`).
     - **Single-Shot Resolve + Pinned Socket Connect:** Resolve `socket.getaddrinfo(host, port, type=SOCK_STREAM)` **once** at request boundary -> **abort fail-closed** if empty, error, or if **ANY** returned address is NOT strictly `127.0.0.1` or `::1` -> establish TCP strictly to the **selected pinned loopback IP** (`urllib3.HTTPConnectionPool(host=pinned_ip, port=11434)` formatting IPv6 `[::1]`, setting explicit `Host: {orig_host}:11434`, OR `httpcore.NetworkBackend.connect_tcp(pinned_ip, 11434)`). **NEVER pass `"localhost"` into bare `requests.get`/`requests.post` (`fail closed`).**
     - **Redirect, Proxy & Pool Isolation:** Set `retries=Retry(redirect=False)` / `allow_redirects=False` (`0` redirects permitted for `llm_url`), `trust_env=False`, and isolate connection pools cleanly by `(scheme, pinned_ip, port, orig_host)` so pools are never shared across validated targets. If explicit TLS pinning is configured later, pass `server_hostname=orig_host`, `assert_hostname=orig_host`, and `cert_reqs="CERT_REQUIRED"`.
  3. **Corrected HTTP Import Inventory Across All `87` Active `.py` Files (`[VERIFIED_SOURCE_FACT]`):**
     - **`urllib.request` (`4` active modules ONLY — migrates to `HostProxyHttpClient`):** `actions/desktop.py`, `actions/file_controller.py`, `actions/game_updater.py`, `dashboard/server.py`.
     - **`urllib.parse` ONLY (`7` active modules, distinct from `urllib.request`):** `actions/file_controller.py`, `actions/game_updater.py`, `actions/video_player.py`, `actions/weather_report.py`, `actions/web_autopilot.py`, `actions/workspace_matrix.py`, `actions/youtube_video.py`. *(Replaces `REV8 §8.1 L182` `7`-module claim and `REV8 §12.3 L312` `urllib` note on `actions/video_player.py`, which uses `webbrowser.open` only.)*
     - **`requests` (`13` active modules — enforces `trust_env=False` + SSRF adapter):** `actions/bounty_hunter.py`, `actions/cloud_watchtower.py`, `actions/drone_swarm.py`, `actions/iot_overlord.py`, `actions/meeting_scribe.py`, `actions/network_auditor.py`, `actions/network_scanner.py`, `actions/sentry_protocol.py`, `actions/web_autopilot.py`, `actions/youtube_video.py`, `core/llm_client.py`, `core/telegram_bot.py`, `core/tts.py`.
- **Remaining Limitations & Validation Classification:** AST import count is verified deterministic documentary evidence; `trust_env=False` verified against `.venv`; **full `HostProxyHttpClient` IPv4/IPv6 pinned-connect & `core/llm_client.py` migration REQUIRES `P4.1`/`P5.1` RUNTIME VALIDATION** (`playwright` Chromium SSRF interception remains separate).

---

## 6. `REV8-F3` Correction — `DEC-10B` Status, Unambiguous Trash Quotas, & Persistent Manifest Security

- **Original Defect (`MEDIUM`):** (1) Labeling `DEC-10B Option A` as `[OPERATOR_DECISION_PENDING]` (`REV8 §9 L226`, `§14 L379`); (2) omitting an explicit `.ultron_trash` sub-cap between `10 GiB`/`15 GiB` (`4 GiB`/`6 GiB`) and ledger failure behavior; (3) omitting same-SID DPAPI unseal risk, anti-rollback `seq` floor persistence, `purpose="MANIFEST"`, and `MAX_PAYLOAD_BYTES = 1,048,576` handling (`REV8 §7.2`).
- **Exact `REV8` Section & Lines:** `REV8 §7.2 L157–L165`, `§9 L220, L226`, `§14 L379`.
- **Evidence Supporting Correction (`[VERIFIED_SOURCE_FACT]`):**
  - [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:40](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40) records **`DEC-10B Option A`** (*explicit manual `purge_quarantine` with local HUD confirmation only*) as **`RESOLVED_BY_DELEGATION`** (`DELEGATED_SAFEST_OPTION_SELECTION`), `0` pending vote required.
  - [core/confirm.py:280-283, 551-585](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L551-L585) freezes `ALLOWED_PURPOSES = frozenset({"TICKET", "APPROVAL", "MANIFEST"})`, defaults `hmac_sign(..., purpose="TICKET")`, and enforces `1 <= len(payload) <= 1,048,576` (`MAX_PAYLOAD_BYTES`).
- **Revised Governance & Technical Rules:**
  1. **`DEC-10B Option A` Governance Correction (`[EXISTING_OPERATOR_SELECTION]`):** Remove `[OPERATOR_DECISION_PENDING]` from `REV8 §9 L226`. Record **`DEC-10B Option A`** strictly as **`RESOLVED_BY_DELEGATION`** (manual `purge_quarantine` with local HUD confirmation only; unchanged & NOT reopened). Update pending **`REV8-QUOTA-01`** (`§14 L379`) to cover **solely unapproved numeric byte caps** below (`0` vote on `DEC-10B` policy!).
  2. **Unambiguous Per-Volume Workspace + Trash Quota Arithmetic (`[PROPOSED_CONTROL]` / `[OPERATOR_DECISION_PENDING]` under `REV8-QUOTA-01`):**

| Accounting Partition (Tracked **Per Mounted Volume**) | Multi-Volume (`<SecondaryFixedNTFS>\UltronWorkspace`) | Single-Volume Fallback (`%SystemDrive%\UltronWorkspace`) | What Counts & Hard Failure Rule (`[PROPOSED_CONTROL]`) |
|---|---|---|---|
| **1. Active Workspace Cap (`W_max`)** | **`10 GiB`** (`10,737,418,240 B`) *(proposed)* | **`4 GiB`** (`4,294,967,808 B`) *(proposed)* | Counts all workspace user files, **`<Workspace>\.worker_tmp`**, active **`archive` extraction staging**, and **`QuotaLedger` active pre-write reservations** (`<= 256 MiB`/file, `<= 128 MiB`/archive member, `<= 512 MiB` uncompressed). **Excludes** `.ultron_trash` and Host SQLite/WAL. |
| **2. Dedicated `.ultron_trash` Sub-Cap (`T_max`)** | **`5 GiB`** (`5,368,709,120 B`) *(proposed)* | **`2 GiB`** (`2,147,483,904 B`) *(proposed)* | Counts only quarantined payloads + manifests in that volume's `.ultron_trash`. Because `T_max` and `W_max` are enforced independently, trash can **never** starve active workspace down to `0 B`, and workspace writes cannot consume trash headroom. On `used_trash + req > T_max`: **fail closed (`TRASH_QUOTA_FULL`)**, preserve files, prompt user per **`DEC-10B Opt A`** (zero silent auto-delete!). |
| **3. Combined Volume Total (`W_max + T_max`)** | **`<= 15 GiB`** exact algebraic sum (`10 GiB + 5 GiB`) | **`<= 6 GiB`** exact algebraic sum (`4 GiB + 2 GiB`) **+** fail-closed **`max(15 GiB, 15%)` OS free-space floor** | Enforced per volume (`0` global pool across drives). |
| **4. Host SQLite & `-wal`/`-shm`** | Host `%LOCALAPPDATA%\Ultron\data\` separate **`512 MiB`** ceiling *(proposed)* | Same Host **`512 MiB`** ceiling + OS headroom check | Never inside Worker-writable quota; triggers `PRAGMA wal_checkpoint(TRUNCATE)` at `64 MiB` WAL. |
| **5. Concurrent `QuotaLedger` Reservation & Corruption Policy** | Per-volume `quota_ledger.json` (temp+`os.replace`) guarded by Broker `threading.Lock` | Same | Pre-write `reserve(bytes)` increments `reserved_bytes` atomically before dispatch; `finally:` reconciles actual file size or releases `0` delta. **If `quota_ledger.json` is missing/corrupt/unreadable:** fail closed (`QUOTA_LEDGER_UNAVAILABLE`), block new writes/extracts, run synchronous read-only size walk under Broker lock to rebuild; if rebuild fails, keep writes **`BLOCKED`** until `T1` manual recovery. |

  3. **Persistent `.ultron_trash/manifest.json` Security Corrections (`[PROPOSED_CONTROL]` — Stage 1A Frozen):**
     - **Same-SID DPAPI Exposure (`§7.2 L157`):** Explicitly qualify that sealing `K_trash_mac` via User-SID DPAPI (`CryptProtectData`, non-`LOCAL_MACHINE`) protects against **AppContainer Worker** and other OS users, **but CANNOT isolate `K_trash_mac` from malware running under the same Windows User SID** (same-user processes can call `CryptUnprotectData` with matching entropy). Only a dedicated Broker Service SID (`REV8-ARCH-01 Option U3`) isolates DPAPI from same-user malware. Same-SID Main UI RCE remains an **explicit `[UNRESOLVED_QUESTION]`** (`REV8-ARCH-01`).
     - **Anti-Rollback Monotonic `seq` Floor:** Broker persists the last committed `min_manifest_seq` per volume inside Host **`%LOCALAPPDATA%\Ultron\data\trash_seq.json.dpapi`** (DPAPI-sealed under Broker/Operator SID outside `<Workspace>`). Any `.ultron_trash` manifest whose authenticated `seq < persisted_min_seq` is **rejected (`TRASH_ROLLBACK_DETECTED`)**. *Limitation:* Prevents disk-level manifest rollback by Worker or stale workspace backups; does not stop arbitrary code running inside the same SID holding DPAPI rights (`Option U1`).
     - **Stage 1A Envelope `purpose="MANIFEST"` Binding (No `core/confirm.py` Edits):** Explicitly pass **`purpose="MANIFEST"`** to frozen `core/confirm.py:571-604` (`hmac_sign(K_trash_mac, canonical_bytes, purpose="MANIFEST")` & `hmac_verify(..., purpose="MANIFEST")`), utilizing `ALLOWED_PURPOSES` (`core/confirm.py:280`) directly so trash manifests never collide with default `"TICKET"` or `"APPROVAL"` domains!
     - **`MAX_PAYLOAD_BYTES = 1,048,576` Rollover (`core/confirm.py:283`):** Bound each signed manifest segment cleanly to `<= 900 KiB` canonical UCAF bytes via **segmented manifests** (`manifest_seg_0001.json`, `manifest_index.json` tracking sealed segment hashes + `seq`, each individually `ucaf_serialize`d and `hmac_sign(..., purpose="MANIFEST")`ed). If an entry/segment violates `1,048,576 B` or `MAX_TOTAL_NODES`, **fail closed (`MANIFEST_SIZE_EXCEEDED`)** — never truncate or omit HMAC.
     - **Authentication-Before-Path Recovery & Safe Failure Ordering:** Startup/restore MUST **(1)** unseal `K_trash_mac`, **(2)** authenticate raw manifest JSON bytes via `hmac_verify(..., purpose="MANIFEST")`, and **(3)** verify `seq >= persisted_min_seq` **BEFORE** parsing or touching ANY filesystem path/entry field! Key loss, DPAPI failure, corrupt ledger, rollback fault, or HMAC failure aborts recovery safely (`QUARANTINE_INTEGRITY_FAULT`), keeps all quarantined blobs untouched, and rejects partial `.tmp` artifacts without deleting user files.
- **Remaining Limitations & Validation Classification:** Governance & math are verified documentary fixes; **`.ultron_trash` crash recovery, `ucaf_serialize` segmentation, and DPAPI lifecycle REQUIRE `P4.2`/`P5.1` RUNTIME VALIDATION**.

---

## 7. `REV8-F4` Correction — Reproducible Execution Inventory & Same-SID Pipe Limits

- **Original Defect (`MEDIUM`):** (1) Nested `Call` AST matching inflated OS Process (`235` vs `229`) and Browser/GUI (`12` vs `11`) call counts (`REV8 §12.2 L289, L297`); (2) claiming `~FILE_CREATE_PIPE_INSTANCE` blocks same-host rogue server instances (`REV8 §4.1 L60`) when `L64` DACL grants `Broker Owner SID == UI User SID` `FILE_ALL_ACCESS`.
- **Exact `REV8` Section & Lines:** `REV8 §4.1 L60, L64`, `§12.2 L289, L297`.
- **Evidence & Documented AST Method (`[VERIFIED_SOURCE_FACT]`):**
  - **Scan Scope:** All **`87`** active `.py` files (`3` `<root>`, `54` `actions/`, `1` `config/`, `20` `core/`, `2` `dashboard/`, `4` `memory/`, `2` `plugins/`, `1` `tests/test_crypto_foundation.py`; excluding `.venv/` and `safety_patch_backups/`).
  - **Non-Nested AST `direct_callee(node)` Classification Rule:** Inspect only the callable target directly bound by each `ast.Call.func` (`Name` or pure `Attribute` chain on `Name`/`Attribute`, stopping if base `cur` is another `ast.Call`!). Why: chained attribute calls such as `subprocess.run(...).stdout.lower()` (`actions/browser_control.py:326, 336`, `actions/computer_settings.py:137, 139`, `actions/game_updater.py:180, 755` = `6` occurrences) and `async_playwright().start()` (`actions/browser_control.py:481` = `1` occurrence) produce **two** nested `ast.Call` nodes (`outer` method call + `inner` target invocation), so naive `ast.unparse(node.func)` substring matching double-counted one real invocation!
  - **Reproduced Totals (Do NOT Sum Categories As Mutually Exclusive):**
    1. **OS Process Creation:** **`229` direct calls** across **`37` unique files** (replaces `235`).
    2. **Shell Command Execution:** **`12` calls** across **`7` unique files** (`shell=True` or `os.system`).
    3. **Dynamic Python Execution:** **`2` calls** across **`1` unique file** (`actions/desktop.py:97` `exec` + `compile`).
    4. **Dynamic Module Loading:** **`6` calls** across **`3` unique files** (`actions/self_evolution.py:166, 170`, `core/action_loader.py:191, 197`, `core/plugin_loader.py:251, 257`).
    5. **Browser / GUI Launch:** **`11` calls** across **`8` unique files** (replaces `12`).
    6. **Indirect Child-Process / OS Scripting Helpers:** **`39` calls** across **`13` unique files** (sub-subset of OS process/shell calls targeting `wscript.exe`/`.vbs`, `.bat`, `powershell`, `schtasks`, `osascript`, `xdotool`).
    - **Deduplicated Union Across All 6 Categories:** **`43` unique Python files** (`REV8 §12.3` `43` rows preserved verbatim with `L312` `urllib` ref removed per `REV8-F2`). *Overlapping multi-category modules (e.g., `actions/browser_control.py` in Cat 1 & Cat 5; `dashboard/server.py` in Cat 1, 2, 5, 6; `actions/desktop.py` in Cat 1, 3, 6; `actions/workspace_matrix.py` in Cat 1, 2, 5, 6) are NEVER summed across categories (`37+7+1+3+8+13 = 69` is non-disjoint).*
- **Revised Named Pipe Same-SID Qualification (`REV8 §4.1 L60, L64` — `[PROPOSED_CONTROL]`):**
  - Qualify `REV8 §4.1 L60`: `~FILE_CREATE_PIPE_INSTANCE` (`FILE_ALL_ACCESS` withheld on client ACEs) blocks rogue server pipe instances **ONLY when Broker runs under a distinct Windows Owner / Service SID (`REV8-ARCH-01 Option U3`)**! When Broker Owner SID and UI User SID are the **same Windows User SID (`Option U1`)**, `L64`'s DACL granting `FILE_ALL_ACCESS` to `Broker Owner SID` grants every same-SID process full owner rights (`FILE_CREATE_PIPE_INSTANCE`, `WRITE_DAC`, `OpenProcess` injection).
  - **Explicit Six-Way Distinction:**
    1. *Process Authentication:* Verifying peer PID/image/creation-time/Job status via `GetNamedPipeClientProcessId` (stops Worker or accidental non-UI process).
    2. *User / SID Authentication:* Windows kernel verifying client token User SID + Mandatory Label (`S:(ML;;NW;;;ME)`).
    3. *Pipe-Object Access Rights:* DACL + `FILE_FLAG_FIRST_PIPE_INSTANCE` (stops instance `0` squatting & low-privilege SIDs, **not** same-owner processes).
    4. *Operation Authorization:* Broker validating single-use signed `OperationGrant` + `ApprovalReceipt` + `ReplayCache`.
    5. *Protection Against Same-User Process:* **NONE in same-SID `Option U1`**; requires distinct OS account (`Option U3`).
    6. *Protection Against Compromised Main UI:* **UNRESOLVED (`REV8-ARCH-01` `[UNRESOLVED_QUESTION]`)** — neither pipe DACL nor same-SID Ed25519 prevents a compromised Main UI from forging/triggering approvals; `REV9` makes no silent choice between `U1` and `U3`.
- **Remaining Limitations & Validation Classification:** AST arithmetic is fully verified documentary truth; **pipe DACL/SACL + `FILE_FLAG_FIRST_PIPE_INSTANCE` runtime enforcement REQUIRES `P4.3`/`P5.1` WINDOWS VALIDATION**.

---

## 8. Governance Preservation Matrix

| Item | Authoritative Baseline Status | `REV9` Verification |
|---|---|---|
| **Stage 1A (`core/confirm.py`, `tests/test_crypto_foundation.py`)** | `FROZEN` (`DEC-01 Opt A`) | Preserved byte-for-byte (`0` edits); `purpose="MANIFEST"` & `1 MiB` respected in `§6`. |
| **Stage 1B Implementation** | `NOT AUTHORIZED` | Preserved intact (`0` source/test/config edits). |
| **`DEC-06 Option A`** | `EXPLICIT_OPERATOR_SELECTION` | Preserved intact (`T2_REMOTE` `SAFE + L=NO`, remote `/screen` & `/camera` off). |
| **`DEC-10A Option A`** | `EXPLICIT_OPERATOR_SELECTION` | Preserved intact (per-volume `.ultron_trash` + atomic `os.replace()` + `manifest.json`). |
| **`DEC-10B Option A`** | **`RESOLVED_BY_DELEGATION`** (`ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:40`) | **Restored & preserved** (`REV8 §9` erroneous pending label removed; `0` re-vote). |
| **`DEC-12 Option A`** | `RESOLVED_BY_DELEGATION` | Preserved intact (local `logs/audit_stage1b.jsonl`, zero off-host sinks). |
| **Phase 0 `§2.1` Mandatory Controls** | Mandatory baseline (`ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md:35-41`) | Preserved intact (`0` waivers). |
| **`102`-Row CSV Partition (`327` data rows)** | `31` Cat A + `2` `DEC-11B` + `12` Cat B + `57` Clean `READ_ONLY` = `102` | Preserved verbatim (`0` drift, verified disjoint against CSV). |
| **Pending Operator Decisions (`[OPERATOR_DECISION_PENDING]`)** | `REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01` *(minus `DEC-10B`)* | All preserved genuinely open (`0` inferred approvals). |

---

## 9. Updated Residual-Risk Register (`[UNRESOLVED_QUESTION]`)

1. **Same-SID Main UI RCE vs Broker Trust (`REV8-ARCH-01`):** Compromised Main UI or same-SID malware can inspect User-SID DPAPI keys (`K_trash_mac`), hijack `UI/PEP Control Pipe` (when `Broker Owner == UI User`), or forge grants; blocks `DEC-07`/`P3`/`P4` architectural sign-off under compromised-UI threat model.
2. **Untested Windows OS & HTTP Runtime Boundaries (`§12`):** Zero runtime execution proof for `LifecycleCoordinator`, `S:(ML;;NW;;;LW)` pipes, `.venv` AppContainer `RX` ACLs, `GIT_CONFIG_GLOBAL=NUL`, `urllib3`/`httpcore` pinned-IP+SNI+`trust_env=False` client, or Chromium `playwright` SSRF guard.
3. **`GET /auto-login?pid=...&key=...` History Exposure & Reverse Proxies:** Preserved unresolved (`REV7 §15 #4`, `REV8 §17 #3`).
4. **Segmented `.ultron_trash` `1 MiB` Rollover & Per-Volume `QuotaLedger` Rebuild:** Unimplemented design awaiting `P4.2` / `P5.1` adversarial fault-injection tests.

---

## 10. Evidence and Source-Reference Index (`[VERIFIED_SOURCE_FACT]`)

- **Baselines Verified:** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV8.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV8.md) (`75c68ed1`), [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV8.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV8.md) (`6a8b7c35`), [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md) (`L40`), [ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md), [ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv) (`327` data rows).
- **Verified Source & `.venv` References:** [core/confirm.py:270-283, 551-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L551-L607), [memory/config_manager.py:156-189](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py#L156-L189), [core/llm_client.py:68-397, 736-815](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L68-L160), [main.py:3058-3071, 3324-3339](file:///D:/Ultron-KrnkReddy-Agent/main.py#L3324-L3339), [ui.py:6429-6445, 6630-6632](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L6630-L6632), [dashboard/server.py:1166-1216](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L1166-L1216), [actions/browser_control.py:326, 336, 481](file:///D:/Ultron-KrnkReddy-Agent/actions/browser_control.py#L481), [actions/computer_settings.py:137, 139](file:///D:/Ultron-KrnkReddy-Agent/actions/computer_settings.py#L137-L139), [actions/game_updater.py:180, 755](file:///D:/Ultron-KrnkReddy-Agent/actions/game_updater.py#L180), [actions/video_player.py:257](file:///D:/Ultron-KrnkReddy-Agent/actions/video_player.py#L257), [actions/weather_report.py:2, 25](file:///D:/Ultron-KrnkReddy-Agent/actions/weather_report.py#L2), [actions/youtube_video.py:10, 25](file:///D:/Ultron-KrnkReddy-Agent/actions/youtube_video.py#L10-L25), `.venv\Lib\site-packages\requests\sessions.py` (`merge_environment_settings` / `trust_env`), `.venv\Lib\site-packages\urllib3\poolmanager.py`, `.venv\Lib\site-packages\httpcore\_sync\connection.py`.

---

## 11. Explicit Unresolved Questions (`[UNRESOLVED_QUESTION]`)

1. **`REV8-ARCH-01` (Same-SID Main UI RCE Trust Boundary):** Should Stage 1B target Trusted Host `T1` UI (`Option U1`) OR require Multi-Account Broker + Isolated Approval Boundary (`Option U3`) before `P3`/`P4`?
2. **`REV8-QUOTA-01` (Proposed Numeric Quota Values):** Should the proposed `10 GiB`+`5 GiB` (`4 GiB`+`2 GiB` `C:\` + `15 GiB`/`15%` floor) + `512 MiB` Host DB thresholds be adopted or modified?
3. **`openai`-Mode Loopback `llm_url` Allowlist:** Which exact local ports (e.g. `:1234`, excluding `:8000`/`:8001`) are permitted if `llm_provider="openai"` local inference is used?
4. **Chromium (`playwright`) SSRF Interception Mechanism:** Local validating proxy vs CDP `route`/`Request` filtering inside Host Proxy (`P4.1`).

---

## 12. Validation Limitations

This document establishes **static source, library-API, AST, and governance coherence only**. None of the runtime Windows kernel, Qt event-loop, `uvicorn` drain, `.venv` `urllib3`/`httpcore` TLS SNI/IPv6, AppContainer `RX`/pipe/NUL ACL, or `.ultron_trash` DPAPI rollback controls have been executed (`WINDOWS_RUNTIME_TESTED = 0`). Implementation phases (`P1`–`P5`) remain **NOT AUTHORIZED** regardless of specification maturity.

---

## 13. Exact Next Recommended Task

Publish **`ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV9.md`** (`IGR-REV9`) via a separate independent review invocation to verify whether `REV9` cleanly closes `REV8-F1`–`REV8-F4`, before presenting pending operator choices (`REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01`) to the operator.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**