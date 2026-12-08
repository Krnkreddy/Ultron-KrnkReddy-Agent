# ULTRON — INDEPENDENT GOVERNANCE REVIEW OF CORRECTION PROPOSAL REV9

**Review Identifier:** `STAGE1B-GOV-IGR-REV9`  
**Review Date:** `2026-12-08`  
**Repository:** `D:\Ultron-KrnkReddy-Agent` (`branch: ultron-safety-hardening`)  
**Target Reviewed:** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV9.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV9.md)  
**Target Proposal Commit:** `a8cc5cf50ab698c2ba3ea76c3099c58f42e80561` (`IGR-REV8` `6a8b7c35f2111b9f7738b803ea1a0f7d2588aa07` & `REV8` `75c68ed1558c3b6f5ad4b5b5acafe53d164bde36` verified)  
**Verified Proposal Size & SHA-256 (Local == Commit-Pinned Raw URL):** `33,125 B` (`191` lines) \| `SHA-256: ABE1B28A3F229AE4AE217742A9936782E8BDCF91CD108099355F80CBB49AE0D6`  
**Review Scope & Non-Execution Statement:** Strict read-only inspection of source files, `.venv` library internals (`CPython 3.12.10`, `urllib3 2.8.0`, `requests 2.34.2`, `httpcore 1.0.9`, `httpx 0.28.1`, `aiohttp 3.14.5`), `core/confirm.py`, decision registers, and CSV baselines, plus targeted non-destructive Python API/AST reproductions. Zero source/test/config/CSV/prior-governance files modified; Ultron was **NOT** launched; `D0.3`, `P1.1`, `P3`, `P4`, `P5.1`, and runtime integration tests were **NOT** executed.  
**Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py), [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py))  
**Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**

---

## 1. Executive Verdict

### **VERDICT: `FAIL` — Residual Anti-Rollback Co-Restoration Gap, Unbounded Executor Shutdown, IPv6 `[::1]` URL Parse Bug, and `llm_client.py` Evidence Errors**

`REV9` cleanly resolves **`REV8-F4`** (`87` active files, `43`-file AST union, exact `229` OS Process & `11` Browser/GUI counts, and accurate 6-way Named Pipe / same-SID distinctions), resolves `DEC-10B Option A` (`RESOLVED_BY_DELEGATION`), reconciles unambiguous per-volume quotas (`10+5=15 GiB` / `4+2=6 GiB`), fixes `Session.trust_env = False`, separates `loop.close()` out of `async_shutdown()`, and correctly verifies `purpose="MANIFEST"` on frozen Stage 1A.

**However, independent adversarial verification identified `1` `HIGH`, `2` `MEDIUM`, and `1` `LOW` defects that block a `PASS` specification verdict:**

1. **`REV9-F3` (`HIGH` — Co-Rollback Defect & `manifest_index` Order):** Host `%LOCALAPPDATA%\Ultron\data\trash_seq.json.dpapi` lives on the same local NTFS profile under User-SID DPAPI (`REV9 §6 L104`) and is itself rollbackable if an older backup/VSS snapshot of *both* `.ultron_trash` and `%LOCALAPPDATA%\Ultron\data\` (or same-user copy) restores matching `seq` values (`0` hardware TPM monotonic counter specified). Additionally, `REV9 §6 L106` omits requiring `manifest_index.json` itself to be verified (`purpose="MANIFEST"`, `seq >= min_seq`, `<= 10,000` container items) *before* reading any `manifest_seg_*.json` path.
2. **`REV9-F1` (`MEDIUM` — Unbounded Task & Executor Drain):** `REV9 §4 L46, L48` run `asyncio.gather(...)` and `loop.shutdown_default_executor()` with **zero timeout** (`.venv` `CPython 3.12.10` `BaseEventLoop.shutdown_default_executor(timeout=None)` waits indefinitely on stuck threads), blocking `runner()` past `runner_thread.join(timeout=6.0)` (`L54`) and leaving `loop.close()` unreached.
3. **`REV9-F2` (`MEDIUM` — IPv6 `[::1]` URL Parse Bug & `llm_client.py` `16` vs `11` Calls):** `.venv` `urllib.parse.urlparse("http://[::1]:11434").hostname` returns **`"::1"` (unbracketed)**, so `REV9 §5 L72` matching `{"localhost", "127.0.0.1", "[::1]"}` rejects IPv6 loopback; `§5 L67` misstates `core/llm_client.py` as `11` `requests` calls (`actual: 16`, omitting streaming `L524`) and omits explicit coverage of all streaming/retry/external provider paths.
4. **`REV9-F4` (`LOW` — `requests` Import vs Active Call Sites):** `REV9 §5 L78` lists `13` "`requests` active modules", whereas `actions/bounty_hunter.py:19` is import-only (`0` `requests.*` call sites; **`12`** modules actively invoke `requests`).

> [!CAUTION]
> **STAGE 1A REMAINS FROZEN. STAGE 1B IMPLEMENTATION REMAINS NOT AUTHORIZED.**

---

## 2. Finding Table (`REV9-F1`–`REV9-F4`)

| Finding ID & Severity | `REV9` Section / Line(s) | Independent Evidence | Impact | Required Correction |
|---|---|---|---|---|
| **`REV9-F1`** (`MEDIUM`) | `REV9 §4 L46, L48, L54` | `.venv` CPython `3.12.10` confirms `async_shutdown -> stop() -> finally: shutdown_asyncgens() -> shutdown_default_executor() -> close()` works cleanly **only when loops/executors exit**. However, `BaseEventLoop.shutdown_default_executor(timeout=None)` waits indefinitely on blocked threads (`L48`), and `L46` `asyncio.gather(...)` has no `wait_for` cap — stalling past `runner_thread.join(timeout=6.0)` (`L54`). | Hung executor/task leaves `runner_thread` blocked past Qt exit timeout and skips `loop.close()`. | Apply bounded `asyncio.wait_for(..., timeout=1.0)` around Stage 4 task gather AND explicit `timeout=1.5` (`loop.shutdown_default_executor(timeout=1.5)` in Python `3.12+` / bounded fallback) in `runner()` `finally:` before `loop.close()`. |
| **`REV9-F2`** (`MEDIUM`) | `REV9 §5 L67, L72–L73` | (1) Python `3.12.10` `urlparse("http://[::1]:11434").hostname` yields **`"::1"`** (no brackets), failing `L72` `{"localhost", "127.0.0.1", "[::1]"}` check; raw `f"{orig_host}:11434"` (`L73`) omits `[::1]:11434` brackets for IPv6 `Host` header.<br>(2) AST scan of [core/llm_client.py](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L76) counts **`16`** bare `requests.get`/`post` calls (`L76, 94, 159, 178, 198, 255, 295, 307, 353, 359, 397, 524, 693, 726, 749, 813`), **not `11`**, omitting streaming `L524`. | Rejects valid `[::1]` IPv6 loopback Ollama URLs & misstates `llm_client.py` migration call sites (`16` incl. streaming/retry paths). | Parse `hostname` cleanly as `{"localhost", "127.0.0.1", "::1"}`, format `[::1]:{port}` in `Host` header, route all `16` call sites (incl. `L524` streaming + `openai` retry paths) through `trust_env=False` / pinned pool transport. |
| **`REV9-F3`** (`HIGH`) | `REV9 §6 L103–L107` | (1) `trash_seq.json.dpapi` (`L104`) is a local profile file under User-SID DPAPI (`%LOCALAPPDATA%\Ultron\data\`). Same-user access (`CryptUnprotectData`) OR full backup/VSS snapshot co-restoration of *both* `.ultron_trash` + `trash_seq.json.dpapi` passes `seq >= persisted_min_seq` identically (`0` TPM NV monotonic counter specified!).<br>(2) `L106` does not explicitly specify `manifest_index.json` authentication (`purpose="MANIFEST"`), `seq >= min_seq`, and `MAX_CONTAINER_ITEMS = 10,000` (`core/confirm.py:276`) *before* parsing segment paths. | Overclaims anti-rollback against same-host snapshot/profile restoration; leaves index validation order underspecified. | Retain host/snapshot **anti-rollback as `[UNRESOLVED_QUESTION]`** unless hardware TPM 2.0 NV monotonic counter (`TBS`/`NCrypt`) or external WORM anchor is added; mandate authenticating `manifest_index.json` (`purpose="MANIFEST"`, `<=10,000` items, `<=900 KiB`) *before* loading any `manifest_seg_*.json`. |
| **`REV9-F4`** (`LOW`) | `REV9 §5 L78` | Direct AST scan confirms **`13`** modules *import* `requests`, **but** [actions/bounty_hunter.py:19](file:///D:/Ultron-KrnkReddy-Agent/actions/bounty_hunter.py#L19) only sets `_REQUESTS = True` (`0` `requests.*` call sites); **`12`** modules actively call `requests.*` (`9` `actions/` + `3` `core/`). | Minor inaccuracy blurring import presence vs live network call sites. | Record **`13` imports (`12` active call-site modules + `1` unused import `actions/bounty_hunter.py:19`)** explicitly. |

---

## 3. Detailed Topic Verification (`REV9-F1`–`REV9-F4`)

### 3.1 `REV9-F1` Verification — Asyncio Shutdown Lifecycle (`REV9 §4`)

- **Confirmed CPython `3.12.10` Verification:** Direct execution on `.venv` (`loop = asyncio.new_event_loop()`, `run_forever()`, task calling `loop.call_soon_threadsafe(loop.stop)`) proves `loop.is_running()` becomes `False` cleanly after `run_forever()` returns, permitting synchronous `loop.run_until_complete(loop.shutdown_asyncgens())`, `loop.run_until_complete(loop.shutdown_default_executor())`, and `loop.close()` (`is_closed() == True`). `async_shutdown()` performs strictly async cleanup on the loop (`0` `loop.close()` inside coroutine); pre-loop `stop_event` unblocks `ui.wait_for_api_key`, repeated calls are idempotent under `_state_lock`, and startup exception paths reach `finally:`.
- **Remaining Defect (`REV9-F1`):** `REV9 §4 L46, L48` lack bounded wait timeouts on Stage 4 pending-task gather and Stage 6 `BaseEventLoop.shutdown_default_executor(timeout=None)`, risking indefinite block past `runner_thread.join(timeout=6.0)` (`L54`) if an executor thread (`prefetch` / DNS / `_local_ip`) is stuck.

### 3.2 `REV9-F2` Verification — HTTP Proxies, Ollama Pinning, & Import Inventory (`REV9 §5`)

- **Proxy Behavior (`PASS`):** Verified in `.venv`: `Session.trust_env = False` (`requests 2.34.2`), `httpx.Client(trust_env=False, follow_redirects=False)` (`httpx 0.28.1`, default was `True`), `aiohttp.ClientSession(trust_env=False)` (`aiohttp 3.14.5`, default `False`), and direct `urllib3.PoolManager` / `HTTPConnectionPool` (verified non-proxy) completely block env-proxy leaks (unlike `proxies={}` alone). `4` `urllib.request` callers migrate to `HostProxyHttpClient`.
- **Ollama Pinning (`PARTIAL` — `REV9-F2`):** Single-shot `getaddrinfo` -> `127.0.0.1` / `::1` check -> direct `urllib3.HTTPConnectionPool(host=pinned_ip, port=11434)` (`http` vs `https` pools properly distinguished!), `retries=Retry(redirect=False)`, and isolated `(scheme, pinned_ip, port, orig_host)` pools eliminate hostname rebinding. **Fails cleanly on two points:** (1) `L72` checks `"[::1]"` whereas Python `urlparse("http://[::1]:11434").hostname` returns `"::1"` without brackets; (2) `L67` miscounts `core/llm_client.py` calls (`11` vs **`16`** incl. streaming `L524` + `L693-813`) and needs explicit coverage across streaming/retry/external provider paths (`trust_env=False` / Host Proxy SSRF).
- **Import Inventory (`PASS` with `REV9-F4` precision):** Independently reproduced over `87` active `.py` files: **`4`** `urllib.request` (`actions/desktop.py`, `actions/file_controller.py`, `actions/game_updater.py`, `dashboard/server.py`), **`7`** `urllib.parse` (`file_controller`, `game_updater`, `video_player`, `weather_report`, `web_autopilot`, `workspace_matrix`, `youtube_video`), and **`13`** `requests` imports (`12` active call-site modules + unused import `actions/bounty_hunter.py:19`).

### 3.3 `REV9-F3` Verification — DPAPI Anti-Rollback, Stage 1A Envelope, & Quotas (`REV9 §6`)

- **DPAPI & Anti-Rollback (`FAIL` — `REV9-F3`):**
  - `REV9 §6 L103` accurately states User-SID DPAPI cannot isolate `K_trash_mac` from same-user malware (`CryptUnprotectData`), keeping Same-SID Main UI RCE (`REV8-ARCH-01`) unresolved.
  - **Core Anti-Rollback Challenge:** Because `trash_seq.json.dpapi` (`L104`) is stored on local disk (`%LOCALAPPDATA%\Ultron\data\`) protected only by User-SID (or Service-SID) DPAPI, **restoring an older host snapshot / profile backup (or same-user file copy) containing BOTH older `manifest` (`seq=4`) AND matching older `trash_seq.json.dpapi` (`min_seq=4`) completely bypasses `seq >= persisted_min_seq`**! `REV9` specifies no hardware TPM 2.0 NV monotonic counter or external append-only WORM anchor; therefore host-level rollback protection is **NOT** established and must be retained as `[UNRESOLVED_QUESTION]`.
- **Frozen Stage 1A Envelope (`core/confirm.py`, `PASS` + `manifest_index` Order Fix):** Direct `.venv` verification of frozen [core/confirm.py:275-283, 530-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L530-L607) confirms `ucaf_serialize()` + `hmac_sign(..., purpose="MANIFEST")` / `hmac_verify(..., purpose="MANIFEST")` works natively without editing `core/confirm.py` (`purpose="TICKET"` rejects `"MANIFEST"` signatures!), and `900 KiB` fits inside `MAX_PAYLOAD_BYTES = 1,048,576`. `L106` only needs explicit statement that `manifest_index.json` itself is signed with `purpose="MANIFEST"`, checked for `<= 10,000` container items (`L276`), and verified *before* touching any segment path (`REV9-F3 #2`).
- **Quota Arithmetic & Ledger Recovery (`PASS`):** `10 + 5 = <= 15 GiB` (multi-volume), `4 + 2 = <= 6 GiB` + `max(15 GiB, 15%)` OS floor (single-volume `C:\`), `512 MiB` Host SQLite/WAL, per-volume isolation, single-count accounting of `.worker_tmp`/extract staging/`QuotaLedger` reservations, and fail-closed read-only rebuild on corrupt `quota_ledger.json` are algebraically sound; all numeric values remain unapproved (`REV8-QUOTA-01`).

### 3.4 `REV9-F4` Verification — AST Inventory & Named Pipe Boundaries (`REV9 §7`) — **`PASS`**

- **AST Inventory (`100% EXACT MATCH`):** Independently reproduced via non-nested `direct_callee(node)` AST scan across all **`87`** active `.py` files: **`43` unique union**, **`229`** OS Process / **`37`** files (confirming removal of `6` chained `.stdout` double-counts), **`12`** Shell / **`7`** files, **`2`** Dynamic Python / **`1`** file (`actions/desktop.py:97`), **`6`** Dynamic Module Load / **`3`** files, **`11`** Browser/GUI / **`8`** files (confirming removal of nested `async_playwright().start()` double-count), and **`39`** Indirect Script Helpers / **`13`** files, with explicit non-exclusive overlap rules.
- **Named Pipe Trust Boundary (`PASS`):** `REV9 §7 L128–L135` cleanly drops any same-SID `FILE_CREATE_PIPE_INSTANCE` isolation overclaim (`Option U1` vs distinct Broker Service SID `Option U3`), correctly separates all 7 identity/authorization/interference layers, and retains `REV8-ARCH-01` explicitly unresolved.

---

## 4. Governance Preservation Audit (`[VERIFIED_SOURCE_FACT]`)

Cross-checked against [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md) (`14` decisions), [ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md) (`§2.1`), and `ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv` (`327` data rows):
- Stage 1A **FROZEN** (`0` edits); Stage 1B implementation **NOT AUTHORIZED**.
- `DEC-06 Option A`, `DEC-10A Option A`, **`DEC-10B Option A` (`RESOLVED_BY_DELEGATION`, `L40`)**, `DEC-12 Option A`, Phase 0 `§2.1` mandatory controls, `102`-row partition (`31 + 2 + 12 + 57 = 102`), `REV7-RAT-01..04`, `REV8-ARCH-01` (`UNRESOLVED`), and `REV8-QUOTA-01` (`PENDING` for numbers only) are **all faithfully preserved** with zero inferred approvals (`PASS`).

---

## 5. Runtime Behaviors Remaining Unverified & Residual Risks

- **Unverified Runtime Behaviors (`0` Execution Runs):** `LifecycleCoordinator` shutdown timing with PyQt6 `aboutToQuit` + `uvicorn` drain + `shutdown_default_executor`; `.venv` `AppContainer` `RX` ACLs (`C:\Python315\` / `.venv\`); `S:(ML;;NW;;;LW)` Worker pipe + `FILE_FLAG_FIRST_PIPE_INSTANCE` (`0` vs `1..3`); `GIT_CONFIG_GLOBAL=NUL` inside AppContainer; `urllib3`/`httpcore` pinned-IP+SNI client (`IPv4`, `IPv6`, SAN wildcards) + migration of `4` `urllib.request` modules; Chromium `playwright` SSRF interception; and DPAPI `.ultron_trash` segmented recovery + `Option U3` Service-SID prompt boundary.
- **Residual Risks Retained (`[UNRESOLVED_QUESTION]`):** Same-SID Main UI RCE (`REV8-ARCH-01`), Same-SID DPAPI unseal (`REV9 §6 L103`), **Host/Snapshot Manifest Co-Rollback** (`REV9-F3` — requires hardware TPM NV monotonic counter or external anchor if host rollback threat applies), `GET /auto-login` LAN URL history & reverse proxies, and `openai`-mode local LLM port allowlist (`REV9 §11 #3`).

---

## 6. Pending Operator Decisions (Zero Inferred Approvals)

`REV7-RAT-01` (`DEC-04` pairing limits/manual PIN/TLS), `REV7-RAT-02` (`DEC-04` `1h`/`7d` TTLs), `REV7-RAT-03` (`DEC-07` `EXCLUDED` + off-repo workspace), `REV7-RAT-04` (`DEC-06` optional Category C restrictions), `REV8-ARCH-01` (`Option U1` vs `Option U3` UI-RCE trust boundary), and `REV8-QUOTA-01` (proposed numeric workspace/trash ceilings only; `DEC-10B Opt A` remains `RESOLVED_BY_DELEGATION`).

---

## 7. Protected Baseline & Working-Tree Preservation Results

- **Protected Baseline Integrity:** All **`21`** protected source, test, config, CSV, and prior governance files (including `REV9` `a8cc5cf5`) verified unchanged byte-for-byte (`ALL_21_PROTECTED_OK: True`).
- **Working Tree:** `5` pre-existing tracked modifications and pre-existing untracked files untouched; only `ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV9.md` added.

---

## 8. Exact Recommended Next Documentation-Only Task & Stop Condition

- **Exact Next Documentation-Only Task:** Author a narrow **`REV10`** delta resolving strictly `REV9-F1`–`REV9-F4`: (1) bounded `wait_for` + `shutdown_default_executor(timeout=1.5)` in Stage 4/Stage 6; (2) `hostname in {"localhost", "127.0.0.1", "::1"}`, bracketed IPv6 `Host`, and all `16` `core/llm_client.py` calls (`incl. L524`) + `13` import vs `12` call-site `requests` distinction; and (3) explicitly qualifying host/backup co-rollback of `trash_seq.json.dpapi` as `[UNRESOLVED_QUESTION]` without TPM NV monotonic state + `manifest_index.json` auth-first / `10,000`-item cap.
- **Stop Condition:** Present this review verdict and findings to the operator and **STOP**. Do NOT create `REV10`, modify source/tests/config/CSV, launch Ultron, or ratify pending decisions.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**