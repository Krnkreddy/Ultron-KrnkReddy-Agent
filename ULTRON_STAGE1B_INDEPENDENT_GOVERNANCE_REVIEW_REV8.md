# ULTRON — INDEPENDENT GOVERNANCE REVIEW OF CORRECTION PROPOSAL REV8

**Review Identifier:** `STAGE1B-GOV-IGR-REV8`  
**Review Date:** `2026-12-08`  
**Repository:** `D:\Ultron-KrnkReddy-Agent` (`branch: ultron-safety-hardening`)  
**Target Reviewed:** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV8.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV8.md)  
**Target Commit:** `75c68ed1558c3b6f5ad4b5b5acafe53d164bde36` (`IGR-REV7` `f89a80409824fed7317805aa9e8a0d87af3e94f1` ancestor verified)  
**Verified Proposal Size & SHA-256 (Local == Commit-Pinned Raw URL):** `72,363 B` (`436` lines) | `SHA-256: EEFC9C8F137CB1657E2285C94B85B93F0465A7602FF7CC7E54764D66CB0D99C4`  
**Review Scope & Non-Execution Statement:** Strict read-only inspection of source files, `.venv` library implementations (`CPython 3.12.10`, `urllib3 2.8.0`, `requests 2.34.2`, `httpcore 1.0.9`), decision registers, and CSV baselines plus targeted non-destructive Python API/AST reproductions. Zero source/test/config/CSV/prior-doc files modified; Ultron was **NOT** launched; `D0.3`, `P1.1`, `P3`, `P4`, and runtime integration tests were **NOT** executed.  
**Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py), [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py))  
**Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**

---

## 1. Executive Review Verdict

### **VERDICT: `FAIL` — Confirmed Asyncio Shutdown Exception, Proxy Bypass, Settled-Decision Contradiction, and Evidence/Inventory Errors**

`REV8` makes substantial technical progress: it cleanly resolves the `REV7` Named Pipe UI lockout (`§§4–5`), fixes `FILE_FLAG_FIRST_PIPE_INSTANCE` to instance `0` only, properly separates persistent `K_trash_mac` from boot-scoped `K_boot` (`§7`), honestly retains Same-SID Main UI RCE as an unresolved architectural blocker (`§6`, `REV8-ARCH-01`), audits repo-local `.git/config` hook hazards (`§10`), and recovers the `4` omitted execution modules (`actions/self_evolution.py`, `core/action_loader.py`, `core/plugin_loader.py`, `setup.py`) for the `43`-file union (`§12`).

**However, independent adversarial verification identified `1` `HIGH` defect and `3` `MEDIUM` defects across runtime lifecycle design, HTTP transport guarantees, decision-register fidelity, and AST/import evidence (`FAIL` until fixed):**

1. **`REV8-F1` (`HIGH`):** `REV8 §11.2 L271` schedules `loop.close()` inside `coordinator.async_shutdown()` running on the **`Asyncio Loop`**. Empirical test in `.venv` confirms `loop.close()` inside a running coroutine raises **`RuntimeError: Cannot close a running event loop`**.
2. **`REV8-F2` (`MEDIUM`):** `REV8 §8.1 L188` & `§8.2 L209` treat `proxies={}` as disabling env proxies, **but** `.venv` (`requests 2.34.2`) still inherits `HTTP_PROXY`/`HTTPS_PROXY` unless `Session.trust_env = False`; `§8.2 L207` checks `getaddrinfo("localhost")` then leaves `core/llm_client.py` connecting by hostname without IP pinning (TOCTOU gap); and `§8.1 L182` & `§12.3 L312` falsely state `7` active modules import `urllib.request` (actual count: **`4`**).
3. **`REV8-F3` (`MEDIUM`):** `REV8 §9 L226` labels **`DEC-10B Option A`** as `[OPERATOR_DECISION_PENDING]` (and `§14 L379` folds it into `REV8-QUOTA-01`), contradicting [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:40](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40) (`RESOLVED_BY_DELEGATION`) and `REV8 §2 L26`; `§9 L220, L226` omits an explicit `.ultron_trash` sub-cap between `10 GiB`/`15 GiB` (`4 GiB`/`6 GiB`); and `§7.2` omits same-SID DPAPI unseal exposure, manifest `seq` rollback prevention, and `core/confirm.py:571-585` `purpose="MANIFEST"` / `1 MiB` envelope bounds.
4. **`REV8-F4` (`MEDIUM`):** Independent non-nested AST reproduction proves `REV8 §12.2` double-counted `async_playwright().start()` (`11` Browser/GUI calls, **NOT `12`**) and `6` chained `.stdout` calls on `subprocess.run(...)` (`229` OS Process calls, **NOT `235`**), while `§4.1 L60, L64` overstates `~FILE_CREATE_PIPE_INSTANCE` isolation under same-SID UI/Broker deployment.

> [!CAUTION]
> **STAGE 1A REMAINS FROZEN. STAGE 1B IMPLEMENTATION REMAINS NOT AUTHORIZED.**  
> Neither `REV8` nor this review authorizes `REV9` automatically without operator awareness, code edits, `D0.3`, `P1.1`, `P3`, `P4`, or runtime tests.

---

## 2. Master Finding Table

| Finding ID & Severity | `REV8` Section / Line(s) | Independent Evidence | Impact | Required Correction |
|---|---|---|---|---|
| **`REV8-F1`** (`HIGH`) | `REV8 §11.2 L270–L271` (`Phase 5` & `Phase 6(e)`) | `L271` executes `(e) loop.shutdown_asyncgens() + loop.close()` under `Asyncio Loop` via `run_coroutine_threadsafe(async_shutdown(), loop)` (`L270`). `.venv` Python `3.12.10` test confirms calling `loop.close()` inside a coroutine raises **`RuntimeError: Cannot close a running event loop`**. Also omits `loop.call_soon_threadsafe(loop.stop)` (for `run_forever`) and pre-loop `wait_for_api_key` `runner_thread` exit clarity. | Shutdown crashes or skips loop cleanup, blocking `P1.1` / `P4.3` lifecycle readiness. | Keep `async_shutdown()` solely for Jobs, pipes, WS close, servers, and RAM zeroing; exit `run_forever`/`run_until_complete`, then execute `loop.run_until_complete(loop.shutdown_asyncgens())`, `shutdown_default_executor()`, and **`loop.close()` synchronously in `runner()`'s `finally:` block**. |
| **`REV8-F2`** (`MEDIUM`) | `REV8 §8.1 L182, L188`, `§8.2 L207–L210`, `§12.3 L312` | (1) Direct test on `requests 2.34.2` proves `Session().merge_environment_settings(..., proxies={})` with `HTTPS_PROXY` set returns `OrderedDict({'https': 'http://127.0.0.1:9999'})` — ONLY **`trust_env = False`** clears it (`OrderedDict()`).<br>(2) `§8.2 L207` resolves `getaddrinfo("localhost")` then lets `core/llm_client.py` connect unpinned (`localhost` TOCTOU) & leaves `openai` port allowlist parenthetical (`L210`).<br>(3) AST import scan proves only **`4`** active modules import `urllib.request` (`actions/desktop.py`, `actions/file_controller.py`, `actions/game_updater.py`, `dashboard/server.py`); `actions/video_player.py`, `actions/weather_report.py:2`, `actions/youtube_video.py:10,25` import **`urllib.parse.quote_plus`** (`0` `urllib.request`!). | `proxies={}` pitfall leaks proxy traffic; `llm_url` retains hostname-rebind gap; misstates transport migration scope (`4` vs `7`). | Mandate **`Session.trust_env = False`** (remove `proxies={}` equivalence); require pinned-IP connect for validated loopback `llm_url` + formal `openai`-mode port rule; correct `urllib.request` module count from `7` to **`4`** (`§8.1` & `§12.3`). |
| **`REV8-F3`** (`MEDIUM`) | `REV8 §7.2 L157–L165`, `§9 L220, L226`, `§14 L379` | (1) [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:40](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40) already records **`DEC-10B Option A`** as `RESOLVED_BY_DELEGATION`, yet `REV8 §9 L226` labels it `[OPERATOR_DECISION_PENDING]` and `§14 L379` folds it into `REV8-QUOTA-01`.<br>(2) `§9 L220` (`10 GiB`/`4 GiB` workspace) vs `L226` (`15 GiB`/`6 GiB` combined) lacks an explicit `.ultron_trash` cap (`<= 5 GiB` / `<= 2 GiB`).<br>(3) `§7.2 L157` DPAPI User-SID sealing can be unsealed by same-SID malware; `seq` (`L160`) lacks out-of-band/DPAPI anti-rollback monotonic floor across restarts; `L160` omits `purpose="MANIFEST"` on `core/confirm.py:571` (`TICKET` default, `1 MiB` max `L283`). | Reopens settled `DEC-10B`; leaves trash-vs-workspace starvation ambiguous; omits rollback/same-SID DPAPI & `1 MiB` UCAF constraints. | Restore `DEC-10B Opt A` strictly as `[EXISTING_OPERATOR_SELECTION]` (`RESOLVED_BY_DELEGATION`) separate from proposed numeric quota cap `REV8-QUOTA-01`; specify explicit `.ultron_trash` ceiling; document same-SID DPAPI caveat, persisted anti-rollback `seq` floor, `purpose="MANIFEST"`, and `1 MiB` manifest limit. |
| **`REV8-F4`** (`MEDIUM`) | `REV8 §4.1 L60, L64`, `§12.2 L289, L297` | (1) Independent non-nested AST scan across all `87` active `.py` files confirms `43` unique files, **but** proves **`11` Browser/GUI AST calls** (not `12` — `actions/browser_control.py:481` `async_playwright().start()` double-counted) and **`229` direct OS Process calls** (not `235` — `6` chained `.stdout.lower()`/`.strip()` calls double-counted at `actions/browser_control.py:326`, `336`, `actions/computer_settings.py:137`, `139`, `actions/game_updater.py:180`, `755`).<br>(2) `§4.1 L60` claims `~FILE_CREATE_PIPE_INSTANCE` blocks rogue server instances, while `L64` DACL grants `Broker Owner SID == UI User SID` `FILE_ALL_ACCESS` in same-SID topology. | Misreports reproduced AST call counts (`235`/`12` vs `229`/`11`) and overstates same-SID pipe squatting resistance. | Replace `235` -> **`229`** and `12` -> **`11`** in `§12.2`; explicitly qualify `§4.1 L60` that `~FILE_CREATE_PIPE_INSTANCE` isolates same-host rogue servers **only** when Broker runs under a distinct OS/Service SID (`Option U3`). |

---

## 3. Section-by-Section Independent Assessment

### 3.1 `REV7-F1` Resolution Review (`REV8 §§4–6` — Dual Named Pipes & Trust Boundary)

1. **Contract Separation & `FILE_FLAG_FIRST_PIPE_INSTANCE` (`PASS` on core design, `1` qualification in `REV8-F4`):**
   - `UI/PEP Control Pipe` (`\\.\pipe\ultron_ui_control_{boot_nonce}`, `Medium IL` `S:(ML;;NW;;;ME)`, `Broker Owner` + `UI Caller SID`) and `Worker Task Pipe` (`\\.\pipe\ultron_worker_task_{boot_nonce}_{worker_nonce}`, `Low IL` `S:(ML;;NW;;;LW)`, `Broker Owner` + exact `Worker AppContainer Package SID`) are cleanly separated. `FILE_FLAG_FIRST_PIPE_INSTANCE` (`0x00080000`) is correctly confined to instance `0` (`ERROR_ACCESS_DENIED = 5` fail-closed on squat), omitted on instances `1..3` (`nMaxInstances = 4`).
   - Worker is strictly a responder (`TaskAssignment` -> `TaskResult`), barred from opening the UI Control Pipe by both MIC (`Medium` vs `Low`/`AppContainer`) and DACL (`0` Worker SID, `0` `S-1-15-2-1`), with `SECURITY_IDENTIFICATION` QoS and zero `ImpersonateNamedPipeClient`.
   - **Verified Gap (`REV8-F4 #2`):** `REV8 §4.1 L60` states `~FILE_CREATE_PIPE_INSTANCE` blocks unauthorized server instances. When Broker & UI share the **same Windows User SID** (pre-service separation), `L64` gives `Broker Owner SID` `FILE_ALL_ACCESS`, so any same-SID process shares that owner privilege (`§4.2 L77` admits same-SID `OpenProcess`/pipe limits, and `§6` properly flags UI RCE, so `§4.1 L60` simply needs explicit distinct-Service-SID qualification).
2. **Process Auth vs User Auth & Same-SID Main UI RCE (`PASS` — Correctly Retained Blocked):**
   - `REV8 §4.2` cleanly distinguishes transport peer authentication (`GetNamedPipeClientProcessId`, creation timestamp, image path, non-Job check) from operation authorization (`OperationGrant` + `ApprovalReceipt` + `ReplayCache`).
   - `REV8 §6` thoroughly analyzes Same-SID Main UI RCE, session/key reuse, and Ed25519 limitations (showing both in-process and external same-SID signers fail if compromised UI controls prompt/sign triggers) and **correctly retains `[UNRESOLVED_QUESTION]` (`REV8-ARCH-01`) blocking final `DEC-07` / Stage 1B sign-off**.

### 3.2 `REV7-F2` Resolution Review (`REV8 §§7–9` — Manifest Key, DNS Pinning, Ollama, Quotas)

1. **Persistent `.ultron_trash/manifest.json` (`K_trash_mac`, `REV8 §7` — `PARTIAL` / `REV8-F3`):**
   - **Strengths:** Correctly separates `K_boot` -> HKDF (`K_grant`, `K_manifest_ephemeral`, `K_approval`), ephemeral `K_dash`, and persistent DPAPI-sealed `K_trash_mac` (`%LOCALAPPDATA%\Ultron\keys\trash_manifest.key.dpapi`, non-`LOCAL_MACHINE` DPAPI, `icacls /inheritance:r`, explicit `DENY` for Worker SID), keeping `DEC-10A Opt A` functional across restarts and rejecting unauthenticated `manifest.json` / missing-key states fail-closed (`0` untrusted path parsing before HMAC verify!).
   - **Verified Gaps (`REV8-F3 #3`):**
     - **Same-SID DPAPI Unseal:** Under same-SID host execution, same-user malware can call `CryptUnprotectData` with the same user token/entropy and forge `manifest.json` (only distinct Broker Service SID DPAPI isolates `K_trash_mac` from user malware).
     - **Rollback / Replay of Older Valid Manifest (`seq`):** Incrementing `seq` inside `manifest.json` (`L160–L165`) does not stop an attacker or failed disk snapshot from rolling back to an older HMAC-valid `seq = N-1` manifest unless the Broker persists an out-of-band monotonic minimum `seq` floor (inside Host DB or DPAPI-protected counter outside `<Workspace>`).
     - **Frozen Stage 1A (`core/confirm.py`) Interface (`L160`):** Inspected `core/confirm.py:280-283, 551-585`: `hmac_sign(key, payload, *, purpose="TICKET", version="1.0")` defaults to **`purpose="TICKET"`** and enforces `1 <= len(payload) <= 1,048,576` (`MAX_PAYLOAD_BYTES`). `REV8 L160` must specify `purpose="MANIFEST"` explicitly and document the `1 MiB` manifest ceiling / rotation split.
2. **DNS-Pinned TLS & HTTP Clients (`REV8 §8.1` — `PARTIAL` / `REV8-F2`):**
   - **Verified `.venv` Capabilities (`urllib3 2.8.0`, `httpcore 1.0.9`):** Directly confirmed `urllib3.connection.HTTPSConnection.connect()` -> `_ssl_wrap_socket_and_match_hostname()` supports TCP connect to `pinned_ip` with `server_hostname=orig_host` (SNI) and `assert_hostname=orig_host` (`hostname_checks_common_name=False` SAN match), and `httpcore 1.0.9` supports `sni_hostname` / `NetworkBackend.connect_tcp`. `REV8` properly marks centralized adapter implementation + IPv4/IPv6/SAN tests and `playwright` interception as separate unverified validation tasks (`§17 #2`).
   - **Confirmed Defects (`REV8-F2 #1 & #3`):**
     - **Proxy Env Leak:** Empirical test in `.venv` (`requests 2.34.2`) proved `requests.Session().merge_environment_settings(..., proxies={})` **STILL returns `HTTPS_PROXY`** unless **`Session.trust_env = False`**!
     - **`urllib.request` Inventory Error:** Only **`4`** active modules (`actions/desktop.py`, `actions/file_controller.py`, `actions/game_updater.py`, `dashboard/server.py`) import `urllib.request`, **NOT `7`** (`actions/video_player.py`, `actions/weather_report.py:2`, and `actions/youtube_video.py:10, 25` use `urllib.parse.quote_plus` and/or `requests`!).
3. **Ollama / `llm_url` Restrictions (`REV8 §8.2` — `PARTIAL` / `REV8-F2 #2`):**
   - Correctly identifies [memory/config_manager.py:156-189](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py#L156-L189) and [core/llm_client.py:42-160](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L42-L160), blocks `:8000`/`:8001` Dashboard ports and private/obfuscated IPs, and pins `:11434`. However, checking `getaddrinfo("localhost")` and then passing `"localhost"` unpinned into `requests.get`/`post` leaves a residual resolution gap (plus `proxies={}` pitfall applies identically here, and `openai`-provider local server ports require an explicit non-parenthetical rule).
4. **Workspace Quotas (`REV8 §9` — `PARTIAL` / `REV8-F3 #2`):**
   - **Verified Arithmetic:** Multi-volume `10 GiB` workspace limit includes `.worker_tmp` (`L222`) and `QuotaLedger` reservations (`L224`); single-volume `C:\` fallback applies `4 GiB` workspace limit + `max(15 GiB, 15%)` OS free-space floor; Host `%LOCALAPPDATA%\Ultron\data\` SQLite/WAL (`512 MiB`) is strictly external. All numeric limits remain properly marked proposed (`REV8-QUOTA-01`).
   - **Apparent `10 GiB` vs `15 GiB` (`4 GiB` vs `6 GiB`) Gap:** Because `L226` gives only the combined cap `workspace + .ultron_trash <= 15 GiB` (`6 GiB` on `C:\`) without an explicit `.ultron_trash` ceiling (`<= 5 GiB` / `<= 2 GiB`), `.ultron_trash` could grow to `15 GiB` (`6 GiB` on `C:\`) when workspace usage is near `0`, leaving workspace unusable under `DEC-10B Opt A` manual purge! Explicit separate `.ultron_trash` sub-caps resolve this cleanly.

### 3.3 `REV7-F3` Resolution Review (`REV8 §§10–11` — Worker Env & LifecycleCoordinator)

1. **Worker Runtime Environment (`REV8 §10` — `PASS`):**
   - Accurately evaluates the `5` proposed env vars (`PYTHONDONTWRITEBYTECODE=1`, `PYTHONNOUSERSITE=1`, `GIT_CONFIG_NOSYSTEM=1`, `GIT_CONFIG_GLOBAL=NUL`, `GIT_TERMINAL_PROMPT=0`), flags `NUL` AppContainer device access as runtime-unverified (`dummy empty.gitconfig` fallback noted), adds zero-inheritance allowlist env, `PYTHONSAFEPATH=1`, `NODE_OPTIONS` stripping, and explicit `git -c credential.helper= -c core.hooksPath= -c core.fsmonitor=false -c protocol.file.allow=never` overrides against repo-local `.git/config` execution hooks, without overclaiming env vars as a standalone sandbox.
2. **`LifecycleCoordinator` Startup/Shutdown (`REV8 §11` — `FAIL` / `REV8-F1`):**
   - Source inspection of `main.py:3058-3071, 3324-3339`, `ui.py:6429-6445, 6630-6632`, and `dashboard/server.py:1166-1216` is accurate. Moving `stop_event` + `LifecycleCoordinator` pre-Qt (`daemon=False` thread, `wait_for_api_key(stop_event)`, stored `_primary_server`/`_alias_server`) fixes the pre-key quit hazard.
   - **Fatal Defect (`REV8-F1`):** Placing `loop.shutdown_asyncgens() + loop.close()` inside `async_shutdown()` running on the **Asyncio Loop** (`L271`) raises **`RuntimeError: Cannot close a running event loop`**! Loop stop (`loop.call_soon_threadsafe(loop.stop)` or task return) and synchronous `runner()` `finally:` teardown (`loop.run_until_complete(loop.shutdown_asyncgens())`, `shutdown_default_executor()`, `loop.close()`) are required, alongside bounded `request_shutdown()` timeout guarantees on Qt `aboutToQuit`.

### 3.4 `REV7-F4` Resolution Review (`REV8 §12` — Execution Inventory)

- **Reproduced AST Facts (`REV8-F4 #1`):** Across all **`87`** active `.py` files (`86` non-test + `tests/test_crypto_foundation.py`), the **`43`-file union** (zero duplicates, zero missing files vs `43` table rows in `§12.3`), `6`-category separation, and boundary classifications (`Worker`, `Host Proxy`, `Host T1`, `Excluded`) are sound! **However**, naive nested-`Call` AST matching caused `REV8 §12.2` to inflate two call totals (`12` vs **`11`** Browser/GUI calls; `235` vs **`229`** OS Process calls — details in `§4` below). Additionally, `§12.3 L312` repeats the wrong `urllib` claim for `actions/video_player.py`.

### 3.5 Governance & Decision-Register Integrity (`PASS` on core mandates, `1` Finding `REV8-F3 #1`)

- **Verified Preserved:** Stage 1A FROZEN (`0` edits); Stage 1B NOT AUTHORIZED; `DEC-06 Option A`, `DEC-10A Option A`, `DEC-12 Option A`, Phase 0 `§2.1` mandatory controls, `REV7-RAT-01..04`, `REV8-ARCH-01`, `102`-row CSV partition (`31 + 2 + 12 + 57 = 102`, disjoint & verified against `327` CSV rows), and honest `§16` readiness statuses (`P1.1`/`P3`/`P4` NOT marked ready!) all match baselines cleanly.
- **Confirmed Governance Contradiction (`REV8-F3 #1`):** `REV8 §9 L226` (`Under DEC-10B Opt A ([OPERATOR_DECISION_PENDING]):`) contradicts [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md:40](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40) (`RESOLVED_BY_DELEGATION` / `DELEGATED_SAFEST_OPTION_SELECTION`) and `REV8 §2 L26`. Furthermore, `§14 L379` (`REV8-QUOTA-01`) conflates already-selected `DEC-10B Opt A` manual-purge semantics with the newly proposed numeric `.ultron_trash` byte cap.

### 3.6 Residual Risks & Unsupported Source Claims

- `GET /auto-login?pid=...&key=...` URL history exposure and reverse-proxy trust remain cleanly flagged (`REV8 §16 L406`, `§17 #3`).
- Spot-checked line references across `core/confirm.py`, `memory/config_manager.py`, `core/llm_client.py`, `main.py`, `ui.py`, `dashboard/server.py`, `actions/desktop.py`, `actions/self_evolution.py`, `core/action_loader.py`, `core/plugin_loader.py`, and `setup.py` resolve accurately (`0` missing lines), **aside from** the `requests`/`urllib.request` module miscounts (`§8.1 L181–L182`, `§12.3 L312`) and AST nested-call double-counts (`§12.2 L289, L297`).

---

## 4. Independent Inventory Arithmetic & Reproducibility Results

Reproduced directly from all **`87`** active `.py` files (excluding `.venv/` and `safety_patch_backups/`) and `ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv` (`327` rows):

| Audit Metric | `REV8` Claimed Value | Independent Reproduction | Match / Discrepancy Note |
|---|---|---|---|
| **Active `.py` File Scope** | `87` (`86` non-test + `1` test) | **`87`** (`3` root + `54` `actions` + `1` `config` + `20` `core` + `2` `dashboard` + `4` `memory` + `2` `plugins` + `1` `tests`) | **EXACT MATCH** |
| **Unique Execution File Union** | `43` (`§12.3` `43` rows) | **`43`** unique files (`0` duplicates, `0` omissions) | **EXACT MATCH** |
| **Cat 1: OS Process Creation** | `235` calls / `37` files | **`229` direct calls / `37` files** | **`-6` calls (`REV8-F4`):** chained `.stdout.lower()`/`.strip()` on `subprocess.run(...)` double-counted at `actions/browser_control.py:326`, `336`, `actions/computer_settings.py:137`, `139`, `actions/game_updater.py:180`, `755` |
| **Cat 2: Shell Command Execution** | `12` calls / `7` files | **`12` calls / `7` files** | **EXACT MATCH** |
| **Cat 3: Dynamic Python (`exec`/`compile`)** | `2` calls / `1` file | **`2` calls / `1` file** (`actions/desktop.py:97`) | **EXACT MATCH** |
| **Cat 4: Dynamic Module Loading** | `6` calls / `3` files | **`6` calls / `3` files** (`self_evolution.py`, `action_loader.py`, `plugin_loader.py`) | **EXACT MATCH** |
| **Cat 5: Browser / GUI Launch** | `12` calls / `8` files | **`11` calls / `8` files** | **`-1` call (`REV8-F4`):** nested `async_playwright().start()` at `actions/browser_control.py:481` double-counted |
| **Cat 6: Indirect OS Script Helpers** | `39` calls / `13` files | **`39` calls / `13` files** | **EXACT MATCH** |
| **HTTP `requests` Imports** | `13` active files | **`13` active files** | **EXACT MATCH** (`REV8 §8.1 L181`) |
| **HTTP `urllib.request` Imports** | `7` active files | **`4` active files** (`desktop.py`, `file_controller.py`, `game_updater.py`, `dashboard/server.py`) | **`-3` files (`REV8-F2`):** `video_player`, `weather_report`, `youtube_video` import `urllib.parse`, NOT `urllib.request` |
| **HTTP `playwright` Imports** | `1` file | **`1` file** (`actions/browser_control.py`) | **EXACT MATCH** |
| **CSV `102`-Row Partition** | `31 + 2 + 12 + 57 = 102` (`327` total rows) | **`31 + 2 + 12 + 57 = 102`** disjoint (`327` CSV rows) | **EXACT MATCH** (`0` drift) |

---

## 5. Runtime Behaviors Remaining Unverified (`0` Runtime Execution)

The following Windows and Python runtime behaviors remain **untested experimentally** (`0%` runtime proof; cannot certify `P1.1` / `P4.x` implementation readiness regardless of spec detail):
1. `CreateAppContainerProfile` package SID `RX` NTFS ACLs across `.venv\` / `C:\Python315\` vs parent `DENY` ACL boundaries.
2. `S:(ML;;NW;;;LW)` Low-IL Worker Task Pipe `CreateNamedPipeW` + `FILE_FLAG_FIRST_PIPE_INSTANCE` (instance `0` vs `1..3`) + `GetNamedPipeClientProcessId` under `CREATE_SUSPENDED` & `UltronEphemeralJob`.
3. `GIT_CONFIG_GLOBAL=NUL` device access (`\\.\NUL`) inside zero-capability `AppContainer`.
4. Starlette pre-accept `1006` + `ws-ticket` `401` retry convergence + `LifecycleCoordinator` shutdown timing with `aboutToQuit` & `runner_thread.join()`.
5. Centralized `urllib3`/`httpcore` pinned-IP + SNI (`server_hostname` / `assert_hostname`) HTTP client across IPv4, IPv6 `[::]`, wildcard SANs, and `urllib.request` replacement (`4` modules).
6. Chromium (`playwright`) proxy/CDP SSRF interception & AppContainer loopback blocking.
7. Same-SID `CryptProtectData` vs isolated Broker Service SID DPAPI / UI (`Option U3`).

---

## 6. Pending Operator Decisions (Zero Inferred Approvals)

- **Existing Settled Selections Preserved (`0` Re-Votes Needed):** `DEC-01`..`DEC-10A`, **`DEC-10B Option A`** (`RESOLVED_BY_DELEGATION`), `DEC-11A Opt A`, `DEC-11B Opt A`, `DEC-12 Option A`, and mandatory Phase 0 `§2.1` controls.
- **Unratified Pending Operator Choices (`[OPERATOR_DECISION_PENDING]`):**
  - `REV7-RAT-01` (`DEC-04` pairing limits, manual PIN policy, TLS-only transport)
  - `REV7-RAT-02` (`DEC-04` `1h` / `7d` proposed TTL values)
  - `REV7-RAT-03` (`DEC-07` `EXCLUDED` + off-repo portable workspace, contingent on `REV8-ARCH-01`)
  - `REV7-RAT-04` (`DEC-06` optional Category C narrowings)
  - `REV8-ARCH-01` (Main UI RCE trust boundary: `U1` trusted host UI scope vs `U3` multi-account Broker + isolated confirmation UI)
  - `REV8-QUOTA-01` (Workspace & separate `.ultron_trash` numeric byte caps / OS headroom floor — decoupled from settled `DEC-10B Opt A` manual-purge selection)

---

## 7. Protected Baseline & Working-Tree Preservation Results

- **Protected Baseline Verification:** All **`18`** prior protected baseline files (`core/confirm.py`, `tests/test_crypto_foundation.py`, `core/telegram_bot.py`, `main.py`, `memory/config_manager.py`, `ui.py`, `dashboard/server.py`, `dashboard/static/app.html`, `dashboard/static/login.html`, `ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv`, `ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md`, `ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md`, `REV5`, `IGR-REV5`, `REV6`, `IGR-REV6`, `REV7`, `IGR-REV7`) PLUS **`REV8`** (`19` total) verified byte-for-byte unchanged via SHA-256 (`ALL_PROTECTED_OK: True`).
- **Pre-Existing Working Tree Status:** `5` pre-existing tracked modifications and all pre-existing untracked files remain completely untouched; only `ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV8.md` added.

---

## 8. Exact Next Recommended Documentation-Only Task & Stop Condition

- **Recommended Next Documentation-Only Task:** Author a narrow, targeted **`ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV9.md`** (`REV9`) that strictly resolves **`REV8-F1`–`REV8-F4`** (`runner()` `finally:` loop close + `loop.stop`, `Session.trust_env = False` + `llm_url` IP pinning + `4` `urllib.request` modules, restoring `DEC-10B Opt A` as `RESOLVED_BY_DELEGATION` + explicit `.ultron_trash` cap + DPAPI/rollback/`1 MiB`/`purpose="MANIFEST"` details, `229`/`11` non-double-counted AST totals, and distinct-Service-SID pipe qualification), without reopening any settled decision or starting implementation.
- **Stop Condition:** Present this review verdict and findings to the operator and **STOP**. Do NOT automatically generate `REV9`, alter source/tests/config/CSV, launch Ultron, or ratify pending decisions.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**