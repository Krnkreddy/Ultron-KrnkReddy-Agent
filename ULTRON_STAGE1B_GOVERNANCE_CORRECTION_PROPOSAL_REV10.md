# ULTRON — STAGE 1B TARGETED GOVERNANCE CORRECTION PROPOSAL (REV10)

## 1. Document Identity and Status

- **Proposal Identifier:** `STAGE1B-GOV-GCR-REV10` `[PROPOSED_CONTROL]`
- **Date:** `2026-12-08`
- **Repository:** `D:\Ultron-KrnkReddy-Agent` (`branch: ultron-safety-hardening`)
- **Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) `21,209 B` \| `SHA-256: 111C805C...`, [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py) `21,800 B` \| `SHA-256: 60460DFE...`) `[EXISTING_OPERATOR_SELECTION]`
- **Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**
- **Nature of Revision:** Strictly targeted correction resolving solely **`REV9-F1`**, **`REV9-F2`**, **`REV9-F3`**, and **`REV9-F4`** from [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV9.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV9.md). Zero edits to frozen Stage 1A or prior baselines.

---

## 2. Exact Parent Proposal and Independent-Review Commits

- **Parent Proposal (`REV9`):** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV9.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV9.md) — Commit `a8cc5cf50ab698c2ba3ea76c3099c58f42e80561` (`33,125 B` \| `191` lines \| `SHA-256: ABE1B28A3F229AE4AE217742A9936782E8BDCF91CD108099355F80CBB49AE0D6`). `[VERIFIED_SOURCE_FACT]`
- **Triggering Independent Review (`IGR-REV9`):** [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV9.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV9.md) — Commit `407e3bac8844f7b3dd53d7cd380c57f355a36f88` (`17,688 B` \| `105` lines \| `SHA-256: 70C54DC26AFA5E23C99BB692FDB4D2CD59EFDA1967E2C41029DCB5E6A3EFFDB2`). `[VERIFIED_SOURCE_FACT]`

---

## 3. Scope and Authorization Boundary

- **Documentation-Only Boundary:** Zero changes to source code, tests, configuration, CSV (`327` data rows), or prior governance baselines (`REV1`–`IGR-REV9`). Zero Ultron launches, zero `D0.3`/`P1.1`/`P3`/`P4`/`P5.1` runs, zero runtime integration tests, and zero independent `REV10` review authoring in this task.
- **No Inferred Operator Approvals or Reopened Selections:** Preserves `DEC-06 Option A`, `DEC-10A Option A`, **`DEC-10B Option A` (`RESOLVED_BY_DELEGATION`)**, `DEC-12 Option A`, Phase 0 `§2.1` mandatory controls, and all open operator items (`REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01`) without creating a new decision or selecting any unapproved threshold/architecture.

---

## 4. `REV9-F3` Manifest Anti-Rollback Correction (`HIGH`)

- **Original Defect:** `REV9` claimed host-local `%LOCALAPPDATA%\Ultron\data\trash_seq.json.dpapi` provides monotonic `seq` anti-rollback (`min_manifest_seq`), overlooking co-restoration of *both* `.ultron_trash` and `%LOCALAPPDATA%\Ultron\data\` from an older backup/VSS snapshot as well as same-user DPAPI `CryptUnprotectData` exposure.
- **Exact `REV9` Section & Lines:** `REV9 §6 L103–L104`.
- **Evidence Supporting Correction (`[VERIFIED_SOURCE_FACT]`):** Windows User-SID DPAPI seals blobs under the logged-in user's credentials; any same-user process can call `CryptUnprotectData`, and `%LOCALAPPDATA%\Ultron\data\trash_seq.json.dpapi` is an ordinary local NTFS file without any hardware/external monotonic counter.
- **Corrected Anti-Rollback Specification (`[PROPOSED_CONTROL]` + `[UNRESOLVED_QUESTION]`):**
  1. **Scope of User-SID DPAPI:** Same-user DPAPI protects `K_trash_mac` (`trash_manifest.key.dpapi`) and local `trash_seq.json.dpapi` at rest against other non-admin OS user accounts and the capability-isolated `AppContainer` Worker; it **DOES NOT** isolate keys or sequence state from malware running under the **same Windows User SID**.
  2. **Co-Restoration Attack Surface:** If an older disk backup, VSS shadow copy, or same-user filesystem operation restores matching older copies of **(i) `.ultron_trash` manifest/index**, **(ii) `trash_seq.json.dpapi` (`min_seq = N`)**, and **(iii) `trash_manifest.key.dpapi`**, `seq >= persisted_min_seq` (`N >= N`) passes silently. Adding another DPAPI-sealed local file does **not** establish true rollback resistance!
  3. **Integrity Authentication vs Freshness & Rollback Resistance:** HMAC-SHA256 (`K_trash_mac`, `purpose="MANIFEST"`) proves *integrity and origin* given key secrecy; it proves neither *freshness* nor *non-rollback* against stale signed state.
  4. **Required Properties of a Genuine Anti-Rollback Trust Anchor:** Must enforce strictly monotonic state updates **outside** the filesystem tree/privilege domain of both the workspace and rollbackable local app-data directories, surviving file/volume snapshots and atomic-write power loss without silent counter rewind.
  5. **Conceptual Trust-Anchor Classes *(Evaluated Without Selection — No Silent Choice)*:**
     - **Class A — Hardware TPM 2.0 NV Monotonic Counter (`TBS`/`NCrypt`):** Hardware-enforced increment-only NV index (`TPMA_NV_COUNTER`); survives OS volume/profile backup co-restoration, **but** depends on TPM 2.0 presence, OS admin provisioning/ownership (`TBS`), VM/hardware-swap absence, strict write-budget / NV wear limits, and recovery planning if motherboard/TPM clears.
     - **Class B — Dedicated Privileged Service Account (`Option U3`) + Protected Registry/Service ACL:** Blocks standard-user same-SID co-rollback of sequence state, **but** still fails against local Administrator / full OS disk-snapshot restores (`0` hardware guarantee).
     - **Class C — Remote Trusted Append-Only Authority / Notary:** Stops local disk/admin snapshot rollback cleanly, **but** conflicts with `DEC-12 Option A` zero off-host sink posture and offline single-host availability requirements.
  6. **Operational Lifecycle Considerations Across Anchor Classes:** Any future anchor must explicitly specify one-time provisioning/ACL setup, hardware failure or motherboard-replacement recovery (distinguishing legitimate operator reset from attack without auto-discarding quarantined user files), counter exhaustion/rollover handling, backup-restoration conflict reconciliation, and fail-closed startup behavior when unavailable (`QUARANTINE_FRESHNESS_UNVERIFIED` -> manual `T1` inspection only).
  7. **Explicit Anti-Rollback Resolution Status:** Because no TPM NV counter or external monotonic trust anchor is currently provisioned, verified, or selected on target Windows hosts, **co-rollback resistance against host/snapshot restoration remains an explicit `[UNRESOLVED_QUESTION]`** (`0` claim that `trash_seq.json.dpapi` solves rollback). `trash_seq.json.dpapi` is downgraded to a **best-effort local cache against Worker/workspace-only rollback ONLY**.
- **Remaining Limitations & Validation Classification:** Documentary classification & trust-model fix; **`[UNRESOLVED_QUESTION]`** for genuine rollback resistance + **REQUIRES FUTURE `P4.2`/`P5.1` RUNTIME VALIDATION** for DPAPI & quarantine lifecycle.

---

## 5. `REV9-F3` Index Authentication and Recovery Correction (`HIGH`)

- **Original Defect:** `REV9 §6 L106` omitted specifying that `manifest_index.json` itself must be read as untrusted input and authenticated (`purpose="MANIFEST"`, `MAX_CONTAINER_ITEMS = 10,000`, `MAX_PAYLOAD_BYTES = 1,048,576`) *before* deriving or opening any `manifest_seg_*.json` path.
- **Exact `REV9` Section & Lines:** `REV9 §6 L105–L107`.
- **Evidence Supporting Correction (`[VERIFIED_SOURCE_FACT]`):** Direct inspection and `.venv` check of frozen [core/confirm.py:275-283, 530-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L530-L607) confirms `ucaf_serialize()` + `hmac_sign(key, canonical_bytes, purpose="MANIFEST")` / `hmac_verify(..., purpose="MANIFEST")` works natively without touching Stage 1A (`ALLOWED_PURPOSES = frozenset({"TICKET", "APPROVAL", "MANIFEST"})`), isolates `"MANIFEST"` from default `"TICKET"`, and enforces `MAX_OUTPUT_BYTES = 1_048_576`, `MAX_CONTAINER_ITEMS = 10_000`, `MAX_TOTAL_NODES = 50_000`, `MAX_DEPTH = 32`, and `MAX_PAYLOAD_BYTES = 1_048_576` (`11,252 B` measured for `100` sample entries).
- **Corrected Strict Index-First Authentication & Recovery Order (`[PROPOSED_CONTROL]` — Stage 1A Frozen):**
  1. **Unseal `K_trash_mac` First:** Unseal `%LOCALAPPDATA%\Ultron\keys\trash_manifest.key.dpapi` (`32` bytes `>= MIN_KEY_BYTES`); on missing/corrupt/unseal error -> **halt recovery fail-closed (`TRASH_KEY_UNAVAILABLE`)**, preserving blobs untouched.
  2. **Bounded Untrusted Index Read:** Open `manifest_index.json` inside `.ultron_trash` using handle-safe non-reparse open (`FILE_FLAG_OPEN_REPARSE_POINT`, reject if symlink/junction/ADS/`nNumberOfLinks != 1`) with hard raw byte read cap `<= 1,048,576 B` (`MAX_PAYLOAD_BYTES`, zero unbounded read into RAM!).
  3. **Canonical Parse & Stage 1A HMAC Authentication Before Any Path Use:** Parse the bounded envelope separating `"hmac_sha256"` tag from `"body"`, re-serialize `"body"` via frozen `core/confirm.py:ucaf_serialize()` (checking `<= 900 KiB` target <= `1,048,576 B`, `MAX_CONTAINER_ITEMS <= 10,000`, `MAX_TOTAL_NODES <= 50,000`), and verify via **`core/confirm.py:hmac_verify(K_trash_mac, canonical_index_bytes, tag, purpose="MANIFEST")`**. Any verification failure immediately halts recovery (`QUARANTINE_TAMPER_OR_CORRUPT`) — zero path strings inside `"body"` are parsed or accessed prior to HMAC verification!
  4. **Index Structural & Segment Validation:** After authentication passes cleanly, validate index schema (`"schema": 1`, `"kid"`, monotonic best-effort `"seq"`, segment count `<= 10,000`, strict basename regex `^manifest_seg_[0-9]{4,8}\.json$`, no `/` or `\` or `..` or `:`, declared segment byte size `<= 1,048,576`, declared SHA-256 hash). Check best-effort `seq >= cache_min_seq` (`TRASH_ROLLBACK_DETECTED` if violated; co-rollback remains `[UNRESOLVED_QUESTION]`, `§4`).
  5. **Independent Per-Segment Authentication:** Only after Steps 1–4 pass, open each declared `manifest_seg_<n>.json` cleanly using handle-safe non-reparse read (`<= 1,048,576 B`), verify exact raw SHA-256 against authenticated `manifest_index.json`, verify per-segment HMAC via `hmac_verify(..., purpose="MANIFEST")` + `ucaf_serialize` bounds (`<= 900 KiB` canonical target), and verify matching `seg_seq == index_seq` before exposing quarantined entry records.
  6. **Quarantine Blob Path & FS Safety:** Reject any entry path containing `..`, UNC/DOS device prefixes (`\\?\`, `\\.\`), alternate data streams (`:`), symbolic links, junctions (`FILE_ATTRIBUTE_REPARSE_POINT`), hard links (`nNumberOfLinks != 1`), or missing blob SHA-256 match.
  7. **Safe Failure Policy:** Missing/corrupt/oversized/inconsistent index, segment, or DPAPI key aborts automated `undo`/`restore`/`purge_quarantine`, discards incomplete `.tmp` staging files, leaves all user quarantine blobs intact (`0` destructive cleanup), and emits `CRITICAL` audit event (`logs/audit_stage1b.jsonl`).
- **Remaining Limitations & Validation Classification:** Frozen Stage 1A compatibility (`ucaf_serialize`, `hmac_sign`/`verify`, `purpose="MANIFEST"`) verified statically & via `.venv` check; **runtime crash/segmentation fault-injection REQUIRES `P4.2`/`P5.1` VALIDATION**.

---

## 6. `REV9-F1` Bounded Asyncio Shutdown Correction (`MEDIUM`)

- **Original Defect:** `REV9 §4 L46, L48` called `loop.run_until_complete(asyncio.gather(...))` and `loop.run_until_complete(loop.shutdown_default_executor())` **without explicit timeouts**, permitting hung executor threads (`BaseEventLoop.shutdown_default_executor(timeout=None)`) or unresponsive tasks to exceed `runner_thread.join(timeout=6.0)` (`L54`) and skip `loop.close()`.
- **Exact `REV9` Section & Lines:** `REV9 §4 L46, L48, L54`.
- **Evidence Supporting Correction (`[VERIFIED_SOURCE_FACT]`):** Direct inspection of `.venv` CPython `3.12.10` `BaseEventLoop.shutdown_default_executor(self, timeout=None)` proves: (1) default `timeout=None` waits indefinitely; (2) passing finite `timeout` invokes `async with timeouts.timeout(timeout): await future` and on `TimeoutError` emits `RuntimeWarning`, calls **`self._default_executor.shutdown(wait=False)`**, and returns — **Python CANNOT forcibly kill blocked OS worker threads!** (3) Calling `loop.close()` inside `runner()`'s `finally:` after `not loop.is_running()` passes cleanly once `run_forever()` exits.
- **Corrected Unified-Deadline Shutdown Architecture (`[PROPOSED_CONTROL]` — Replacing `REV9 §4` Timeouts):**

| Shutdown Phase (`T_start = time.monotonic()`, **`TOTAL_BUDGET = 5.0s`** -> **`T_deadline = T_start + 5.0`**) | Owner Thread | Remaining Budget Slice (`rem = max(0.05, T_deadline - time.monotonic())`) & Explicit Behavior |
|---|---|---|
| **0. Pre-Loop / Early Quit (`stop_event`)** | Main -> Runner | `QApplication.aboutToQuit` (plus `SIGINT`/`SIGTERM`) sets `stop_event`; unblocks `ui.wait_for_api_key(stop_event)` (`<=0.1s`) cleanly without constructing `JarvisLive`/`loop`. Idempotent under `_state_lock` (`if _shutdown_started: return _done_event`); startup check aborts socket bind if `stop_event` set. |
| **1. `async_shutdown()` Dispatch (`shutdown_fut`)** | Main -> Loop | If `loop` is active (`loop.is_running()`), `coordinator.request_shutdown()` awaits `shutdown_fut.result(timeout=min(3.0, remaining))` (`never` inside loop!). |
| **2. Bounded Async Task & Server Drain (inside `async_shutdown`)** | Asyncio Loop | **(a)** `BrokerSupervisor.terminate_all()` (`TerminateJobObject` + `CancelIoEx`, `0.2s` sync); **(b)** Concurrent WS close `await asyncio.wait_for(asyncio.gather(*(ws.close(4001) for ws in active_ws), return_exceptions=True), timeout=min(1.2, rem))` (shared deadline, zero per-WS sequential accumulation!); **(c)** `should_exit = True` on `_primary_server` + `_alias_server`, await tasks under shared `wait_for(..., timeout=min(1.2, rem))`; **(d)** cancel `_cmd_task`/remaining non-self tasks cleanly (`<= 0.4s`) and zero RAM secrets; **(e)** `finally:` calls `loop.call_soon_threadsafe(loop.stop)`. *(On `shutdown_fut` `TimeoutError`: main thread calls `terminate_all()` synchronously and triggers `loop.call_soon_threadsafe(loop.stop)`!)* |
| **3. Loop Exit (`not loop.is_running()`)** | Runner Thread | `loop.run_forever()` returns to `runner()`'s outer `try ... finally:`. Verify `not loop.is_running()`. |
| **4. Bounded Leftover-Task Drain (`finally:`)** | Runner Thread | Gather any surviving `asyncio.all_tasks(loop)`, cancel, await `loop.run_until_complete(asyncio.wait_for(asyncio.gather(*pending, return_exceptions=True), timeout=min(0.4, rem)))`. On `TimeoutError`, log stuck task names/coros and flag `shutdown_degraded = True` cleanly. |
| **5. Bounded `shutdown_asyncgens()` (`finally:`)** | Runner Thread | `loop.run_until_complete(asyncio.wait_for(loop.shutdown_asyncgens(), timeout=min(0.4, rem)))`; log `TimeoutError`/errors without masking `finally:` progress. |
| **6. Bounded `shutdown_default_executor(timeout=...)` (`finally:`)** | Runner Thread | Call **`loop.run_until_complete(loop.shutdown_default_executor(timeout=min(1.0, rem)))`** (`CPython 3.12.10` native parameter, catching `RuntimeWarning` or tracking timeout completion). **Explicit Thread-Containment Truth:** Because CPython `ThreadPoolExecutor.shutdown(wait=False)` cannot kill hung Python OS-thread calls (`_local_ip`/blocking C calls), if executor timeout fires, `runner()` logs **`SHUTDOWN_DEGRADED_EXECUTOR_THREADS_ALIVE`** and **MUST NOT claim clean/complete thread shutdown**! Worker subprocesses remain independently terminated by Win32 **`UltronEphemeralJob` (`KILL_ON_JOB_CLOSE` + `TerminateJobObject`)**, while detached Python daemon executor threads terminate on OS process exit (`QApplication` return). |
| **7. Final `loop.close()` & Thread Join** | Runner -> Main | Runner executes `loop.close()` unconditionally after Steps 4–6 (`is_closed() == True`), clears `coordinator.loop = None`, sets `_done_event`. Main thread executes **`runner_thread.join(timeout=6.0)`** — mathematically consistent (`TOTAL_BUDGET = 5.0s` single shared monotonic deadline `< 6.0s` join + `1.0s` OS buffer; zero additive stage blowup!). |

- **Remaining Limitations & Validation Classification:** Validated statically against CPython `3.12.10` `BaseEventLoop` internals; **Qt `aboutToQuit` + `uvicorn` drain + executor timeout behavior REQUIRES `P1.1`/`P4.3`/`P5.1` RUNTIME VALIDATION**.

---

## 7. `REV9-F2` IPv6 URL Parsing Correction (`MEDIUM`)

- **Original Defect:** `REV9 §5 L72` checked `urllib.parse.urlparse()`'s `.hostname` against `{"localhost", "127.0.0.1", "[::1]"}` (with brackets) and L73 interpolated `Host: {orig_host}:11434` unbracketed.
- **Exact `REV9` Section & Lines:** `REV9 §5 L72–L73`.
- **Evidence Supporting Correction (`[VERIFIED_SOURCE_FACT]`):** Direct `.venv` `CPython 3.12.10` check confirms:
  - `urlparse("http://[::1]:11434").hostname == "::1"` (brackets **stripped** by stdlib!).
  - `urlparse("http://[::1%25eth0]:11434").hostname == "::1%25eth0"` (zone ID present if `%` is not rejected).
  - `urlparse("http://[::1")` raises `ValueError: Invalid IPv6 URL`.
  - `urlparse("http://user@[::1]:11434").username == "user"`.
  - `urllib3.HTTPConnectionPool(host="::1", port=11434)` stores unbracketed `::1` cleanly (`pool.host == '::1'`).
- **Corrected Canonical Validation & Socket Connection Rule (`[PROPOSED_CONTROL]`):**
  1. **Parse & Syntax Rejection:** Wrap `urllib.parse.urlsplit(raw_url)` in `try/except ValueError` (rejecting malformed IPv6 brackets cleanly). Reject immediately if `username` or `password` (`@`) is present, if `scheme != "http"` (or `"https"` only when explicit cert pin active), if `path` not in `("", "/")`, or if `query` or `fragment` is non-empty, or if `%` zone identifier appears in host/netloc.
  2. **Unbracketed Host Check & Normalization:** Compare parsed `parsed.hostname.lower()` against canonical **`{"localhost", "127.0.0.1", "::1"}`** (**NOT `"[::1]"`**!). Reject octal/hex/decimal integer IP tricks (`0177.0.0.1`, `2130706433`), `0.0.0.0`, `::`, and IPv4-mapped `::ffff:127.0.0.1`.
  3. **Strict Port Validation:** Validate `parsed.port` separately; require **`parsed.port == 11434`** (or default `None` only if normalized to `11434`; explicitly reject `:8000`, `:8001`, or arbitrary ports; `openai`-mode non-`11434` local ports remain gated under `§13 #3` explicit operator allowlist).
  4. **Pinned Socket Connect + Bracketed IPv6 `Host` Header:** Resolve `socket.getaddrinfo(hostname, 11434, type=SOCK_STREAM)` once -> fail closed unless all returned IPs are strictly `127.0.0.1` or `::1` -> pick `pinned_ip` -> format HTTP **`Host`** header cleanly (`f"[{hostname}]:{port}"` when `":" in hostname`, else `f"{hostname}:{port}"`). Instantiate distinct transport pools by `(scheme, ip_family, pinned_ip, port, host_header)` (`urllib3.HTTPConnectionPool(host=pinned_ip, port=11434, ...)` — never `HTTPSConnectionPool` for `http://`, never passing `"localhost"` into unpinned `requests`, `Session.trust_env = False`, `retries=Retry(redirect=False)`). If explicit HTTPS cert pinning is ever configured, use `HTTPSConnectionPool(host=pinned_ip, port=port, server_hostname=hostname, assert_hostname=hostname, cert_reqs="CERT_REQUIRED")`.
- **Remaining Limitations & Validation Classification:** `urlparse`/`urllib3` API semantics verified statically; **IPv6 `[::1]` pool behavior against local Ollama REQUIRES `P4.1`/`P5.1` RUNTIME VALIDATION**.

---

## 8. `REV9-F2` `requests` Call-Site Inventory Correction (`MEDIUM`)

- **Original Defect:** `REV9 §5 L67` misstated `core/llm_client.py` (`L68-397, 736-815`) as having `11` bare `requests.*` calls instead of **`16`**, omitting streaming `L524` (`with requests.post(..., stream=True)`).
- **Exact `REV9` Section & Lines:** `REV9 §5 L67`.
- **Evidence Supporting Correction (`[VERIFIED_SOURCE_FACT]`):** AST inspection across all **`87`** active `.py` files (resolving imported module bindings `mod_names` cleanly per file) verifies **`16`** distinct bare `requests.get`/`requests.post` call expressions in [core/llm_client.py](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L76) and **`41`** across the entire active codebase:
  - **All `16` `core/llm_client.py` Call Sites Covered (`0` Streaming/Retry Bypass Allowed):**
    - `ollama` / `openai` startup & health (`L76, L94, L198`)
    - warmup & non-streaming inference / tool retry fallbacks (`L159, L178, L255, L295, L307, L353, L359, L749`)
    - **streaming inference (`stream=True`):** **`L397`** (`openai`/compatible streaming) and **`L524`** (`ollama` native `/api/chat` streaming!)
    - external provider endpoints (`L693` Gemini HTTP, `L726` Claude, `L813` OpenAI-compat unified path).
  - All **`16`** call sites (plus `actions/network_scanner.py:224` streaming `requests.get(..., stream=True)`) **MUST** migrate to the single `trust_env=False` / no-redirect / SSRF-validated or Ollama-pinned HTTP client so zero streaming, retry, or fallback call inherits env proxies or bypasses destination pinning!
- **Remaining Limitations & Validation Classification:** Static AST inventory verified 100%; migration + streaming drain **REQUIRES `P4.1`/`P5.1` IMPLEMENTATION & RUNTIME VALIDATION**.

---

## 9. `REV9-F4` Import-Versus-Usage Classification Correction (`LOW`)

- **Original Defect:** `REV9 §5 L78` grouped `actions/bounty_hunter.py` together with the `12` actively calling `requests` modules (`13` active modules), conflating unused module import with active HTTP API call sites.
- **Exact `REV9` Section & Lines:** `REV9 §5 L78`.
- **Evidence & Complete Audited HTTP Library Classification Table (`[VERIFIED_SOURCE_FACT]` across all `87` active `.py` files):**

| HTTP / URL Library | Importing Modules (`87` files) | Active Call-Site Modules | Distinct Call Expressions | Unused Imports | Streaming (`stream=True`) Calls | Indirect / Dynamic / Notes |
|---|---|---|---|---|---|---|
| **`requests`** | **`13`** (`10` `actions/`, `3` `core/`) | **`12`** (`9` `actions/`, `3` `core/`) | **`41`** (`core/llm_client.py` `16`, `telegram_bot.py` `5`, `cloud_watchtower.py` `4`, `network_scanner.py` `3`, `web_autopilot.py` `3`, `youtube_video.py` `3`, `drone_swarm.py` `2`, `iot_overlord.py` `1`, `meeting_scribe.py` `1`, `network_auditor.py` `1`, `sentry_protocol.py` `1`, `core/tts.py` `1`) | **`1`** ([actions/bounty_hunter.py:19](file:///D:/Ultron-KrnkReddy-Agent/actions/bounty_hunter.py#L19) sets `_REQUESTS = True`, `0` calls) | **`3`** (`core/llm_client.py:397`, `core/llm_client.py:524`, `actions/network_scanner.py:224`) | `0` `Session()` objects; `0` dynamic `getattr(requests, ...)`; exception catches excluded from call count. |
| **`urllib.request`** | **`4`** | **`4`** | **`6`** (`desktop.py:245`, `file_controller.py:700, 701`, `game_updater.py:503, 504`, `dashboard/server.py:316`) | **`0`** | `0` (`urlopen` / `urlretrieve` migrate to `HostProxyHttpClient`) | Zero unused imports; distinct from `urllib.parse`. |
| **`urllib.parse`** | **`7`** | **`7`** | **`10`** (`file_controller.py:667, 672, 706`, `game_updater.py:501`, `video_player.py:167`, `weather_report.py:22`, `web_autopilot.py:286`, `workspace_matrix.py:386`, `youtube_video.py:83, 304`) | **`0`** | `N/A` | String URL encoding/parsing only (**zero network I/O**). |
| **`playwright`** | **`1`** (`actions/browser_control.py`) | **`1`** | **`1`** browser launch (`async_playwright().start()` `L481`, counted `2` if nested `.start()` AST nodes counted separately) | **`0`** | `N/A` | Chromium native DNS/network; separate SSRF guard (`§13 #4`). |
| **`httpx` / `httpcore` / `aiohttp`** | **`0`** | **`0`** | **`0`** | **`0`** | `0` | Present only in `.venv` site-packages (`0` active codebase imports). |

- **Remaining Limitations & Validation Classification:** Deterministic static AST audit (`0` runtime check needed for import/call inventory; client migration validation required under `P4.1`).

---

## 10. Governance Preservation Matrix

| Item | Authoritative Baseline Status | `REV10` Verification |
|---|---|---|
| **Stage 1A (`core/confirm.py`, `tests/test_crypto_foundation.py`)** | `FROZEN` (`DEC-01 Opt A`) | Preserved byte-for-byte (`0` edits); `purpose="MANIFEST"` & `MAX_PAYLOAD_BYTES` verified untouched. |
| **Stage 1B Implementation** | `NOT AUTHORIZED` | Preserved intact (`0` source/test/config/CSV changes). |
| **`DEC-06 Option A`** | `EXPLICIT_OPERATOR_SELECTION` | Preserved (`T2_REMOTE` strict `SAFE + L=NO`, remote `/screen` & `/camera` off). |
| **`DEC-10A Option A`** | `EXPLICIT_OPERATOR_SELECTION` | Preserved (per-volume `.ultron_trash` + atomic `os.replace()` + `manifest.json`). |
| **`DEC-10B Option A`** | **`RESOLVED_BY_DELEGATION`** ([ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:40](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40)) | Preserved unchanged (manual `purge_quarantine` w/ HUD confirm; `0` re-vote). |
| **`DEC-12 Option A`** | `RESOLVED_BY_DELEGATION` | Preserved (`logs/audit_stage1b.jsonl`, zero off-host sinks). |
| **Phase 0 `§2.1` Mandatory Controls** | Mandatory baseline ([ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md:35-41](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md#L35-L41)) | Preserved (`0` waivers). |
| **`102`-Row CSV Partition (`327` data rows)** | `31` Cat A + `2` `DEC-11B` + `12` Cat B + `57` Clean `READ_ONLY` = `102` | Preserved verbatim (`0` drift). |
| **Pending Operator Decisions (`[OPERATOR_DECISION_PENDING]`)** | `REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01` | All preserved pending (`0` inferred approvals, `0` new operator decisions added). |

---

## 11. Updated Residual-Risk Register (`[UNRESOLVED_QUESTION]`)

1. **Same-SID Main UI RCE vs Broker Trust (`REV8-ARCH-01`):** User-SID DPAPI, `UI/PEP Control Pipe` (`Broker Owner == UI User`), and same-SID Ed25519 keys do not isolate against Main UI RCE / same-user malware (`blocks` `DEC-07`/`P3`/`P4` sign-off under compromised-UI threat model).
2. **Manifest Backup / VSS Co-Rollback (`REV9-F3` -> `REV10 §4`):** Without an unrollbackable hardware TPM 2.0 NV counter or remote WORM notary, restoring matching older copies of `.ultron_trash`, `trash_seq.json.dpapi`, and `K_trash_mac` defeats sequence-based rollback detection (`[UNRESOLVED_QUESTION]`).
3. **Untested Windows Named Pipe & AppContainer Runtime Behavior:** `.venv\`/`C:\Python315\` `RX` ACLs, `S:(ML;;NW;;;LW)` Worker pipe + `FILE_FLAG_FIRST_PIPE_INSTANCE` (`0` vs `1..3`), and `GIT_CONFIG_GLOBAL=NUL` device access inside AppContainer remain **`0%` runtime verified**.
4. **Untested DNS-Pinned HTTP & Chromium SSRF Controls:** Centralized `urllib3`/`httpcore` pinned-IP+SNI+`trust_env=False` client (across `IPv4`, `IPv6 [::1]`, SAN wildcards, `4` `urllib.request` modules, `12` active `requests` modules) and `actions/browser_control.py` (`playwright`) SSRF proxy/CDP interception remain runtime unverified.
5. **Dashboard / WebSocket / Lifecycle Shutdown Risks:** `GET /auto-login` query history exposure, reverse proxies, Starlette pre-accept `1006` + `ws-ticket` retry, and `LifecycleCoordinator` `aboutToQuit` + `shutdown_default_executor(timeout=...)` timing under real PyQt6 + Uvicorn remain runtime unverified.

---

## 12. Evidence and Source-Reference Index (`[VERIFIED_SOURCE_FACT]`)

- **Governance Baselines:** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV9.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV9.md) (`a8cc5cf5`), [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV9.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV9.md) (`407e3bac`), [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:40](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40), [ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md:35-41](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md#L35-L41), [ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv) (`327` data rows).
- **Verified Source & `.venv` References:** [core/confirm.py:270-283, 530-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L530-L607), [memory/config_manager.py:156-189](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py#L156-L189), [core/llm_client.py:76, 94, 159, 178, 198, 255, 295, 307, 353, 359, 397, 524, 693, 726, 749, 813](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L508-L525), [actions/bounty_hunter.py:19](file:///D:/Ultron-KrnkReddy-Agent/actions/bounty_hunter.py#L19), [actions/desktop.py:245](file:///D:/Ultron-KrnkReddy-Agent/actions/desktop.py#L245), [actions/file_controller.py:667, 700, 701](file:///D:/Ultron-KrnkReddy-Agent/actions/file_controller.py#L700-L701), [actions/game_updater.py:501, 503, 504](file:///D:/Ultron-KrnkReddy-Agent/actions/game_updater.py#L503-L504), [dashboard/server.py:316](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L316), [actions/network_scanner.py:224](file:///D:/Ultron-KrnkReddy-Agent/actions/network_scanner.py#L224), [actions/browser_control.py:481](file:///D:/Ultron-KrnkReddy-Agent/actions/browser_control.py#L481), [main.py:3324-3339](file:///D:/Ultron-KrnkReddy-Agent/main.py#L3324-L3339), [ui.py:6429-6445, 6630-6632](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L6630-L6632), `.venv` `CPython 3.12.10` `asyncio.BaseEventLoop.shutdown_default_executor` & `urllib.parse.urlparse`.

---

## 13. Unresolved Questions (`[UNRESOLVED_QUESTION]`)

1. **`REV8-ARCH-01` (`Same-SID Main UI RCE`):** Trusted Host `T1` UI (`Option U1`) scope vs Multi-Account Broker + Isolated Approval Boundary (`Option U3`).
2. **`Manifest Backup / Snapshot Co-Rollback Anchor` (`§4`):** Selection & hardware/operational feasibility of TPM 2.0 NV monotonic counter (`Class A`), separate-account ACL (`Class B`), or external notary (`Class C`) if host backup co-rollback is within threat scope.
3. **`REV8-QUOTA-01`:** Proposed workspace (`10 GiB`/`4 GiB` + OS floor) and `.ultron_trash` (`5 GiB`/`2 GiB`) + `512 MiB` Host DB thresholds.
4. **`openai`-Mode Loopback `llm_url` Ports & `playwright` Chromium SSRF Guard (`P4.1`).**

---

## 14. Validation Limitations

All `REV10` findings and fixes rest on **static AST analysis, source/library-API inspection, and isolated CPython `3.12.10` stdlib/library checks (`0` runtime Ultron execution, `0` Win32/DPAPI/AppContainer/PyQt6 integration runs)**. Specification coherence does **NOT** substitute for Phase 5 (`P5.1`) empirical verification.

---

## 15. Exact Next Recommended Task

Publish **`ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV10.md`** (`IGR-REV10`) via an independent review turn to verify closure of `REV9-F1`–`REV9-F4` cleanly before operator ratification of pending decision slots (`REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01`).

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**