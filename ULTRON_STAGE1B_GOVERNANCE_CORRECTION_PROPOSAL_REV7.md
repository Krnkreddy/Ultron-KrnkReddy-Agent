# ULTRON — STAGE 1B GOVERNANCE CORRECTION PROPOSAL (REV7)

## 1. Purpose and Scope

- **Proposal Identifier:** `STAGE1B-GOV-GCR-REV7` `[VERIFIED_SOURCE_FACT]`
- **Date:** `2026-12-08`
- **Baseline Commits:** `REV6` `af91b883811e04ed04c9b05c9010f3912b1ae34a` (`98,752 B` \| `SHA-256: 9665AAAE...`) and `IGR-REV6` `9427e1eabfaf352ae038779400ce3f97bf79e6cc` (`23,147 B` \| `SHA-256: 9DDA51DC...`) on branch `ultron-safety-hardening`. `[VERIFIED_SOURCE_FACT]`
- **Scope:** Resolves **`REV6-F1`**, **`REV6-F2`**, and **`REV6-F3`** from [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV6.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV6.md) via documentation-only engineering and governance specifications without altering existing source, tests, configuration, historical CSV (`327` data rows), or prior reports.
- **Label Discipline:** Every substantive assertion carries explicit provenance: `[VERIFIED_SOURCE_FACT]`, `[EXISTING_OPERATOR_SELECTION]`, `[PROPOSED_CONTROL]`, `[DESIGN_ASSUMPTION]`, `[UNRESOLVED_QUESTION]`, or `[OPERATOR_DECISION_PENDING]`.

---

## 2. Governance Status and Authorization Boundary

- **Stage 1A Cryptographic Foundation:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) `21,209 B` \| `SHA-256: 111C805C...`, [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py) `21,800 B` \| `SHA-256: 60460DFE...`). No edits authorized.
- **Preserved Prior Selections (Zero Silent Changes):**
  - `DEC-06 Option A` (`T2_REMOTE` strict `SAFE + L=NO`, zero remote writes, `/screen` & `/camera` disabled remotely): `[EXISTING_OPERATOR_SELECTION]`
  - `DEC-12 Option A` (`logs/audit_stage1b.jsonl`, zero off-host sinks): `[EXISTING_OPERATOR_SELECTION]` (`DELEGATED_SAFEST_OPTION_SELECTION`) — preserved intact, NOT reopened.
  - `DEC-01`..`DEC-05`, `DEC-08`..`DEC-11B`: Preserved verbatim from [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md).
  - Phase 0 `§2.1` Mandatory Controls ([ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md:35-41](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md#L35-L41)): Mandatory non-configurable baseline, NOT optional operator votes.
- **Unratified Pending Items (`[OPERATOR_DECISION_PENDING]`):** `DEC-07 EXCLUDED` (`REV7-RAT-03`), `DEC-04` numeric rate limits / `1h` & `7d` TTLs (`REV7-RAT-01/02`), and `DEC-06` optional Category C restrictions (`REV7-RAT-04`).
- **Stage 1B Implementation Status:** **NOT AUTHORIZED.** Expanding technical design in `REV7` does NOT constitute runtime verification or implementation readiness.

---

## 3. `REV6` Review Findings & Resolution Mapping

| Review Finding | Independent Validation Against Source & OS Rules | `REV7` Target Section(s) & Resolution |
|---|---|---|
| **`REV6-F1`** (`HIGH` — Pipe SACL/lifecycle, HKDF key split, AppContainer toolchain feasibility & `D:\` drive assumption) | **Validated (`4/4` sub-items real).** AppContainer client `CreateFileW` on a Medium-IL pipe fails MIC (`ERROR_ACCESS_DENIED`) without `S:(ML;;NW;;;LW)`; shared raw `32`B key lacked domain subkeys; AppContainer cannot write `.venv` (`pip install` excluded) or read user-profile Python without narrow `RX` ACLs, nor invoke GUI/Gemini inside networkless container; `D:\`/`E:\` is absent on `C:\`-only hosts. | **Resolved in `§§4–8`, `§12`:** Adds Low-IL SACL + DACL MIC analysis, Broker/Job/pipe crash recovery (`§4`), HKDF-SHA256 subkey separation (`§5`), strict Worker vs Host Broker vs Host Proxy vs Excluded 8-tool partition (`§6`), portable multi/single-volume workspace rules (`§7`), and honest AppContainer vs Restricted Token network bounds (`§8`). |
| **`REV6-F2`** (`MEDIUM` — Pre-`accept()` WS `1006`, XHR `401`, unbounded `ws.close()`, daemon shutdown, `_local_ip()` UDP probe, `str(e)` errors, multi-tab) | **Validated (`Starlette websockets.py:186-193` confirmed in `.venv`).** Starlette pre-accept `close()` rejects handshake HTTP `403`, surfacing `e.code === 1006` in browsers; `_uploadFile()` (`app.html:1224`) uses `XMLHttpRequest`; `§11 L192` lacked `timeout=2.0`; `main.py:3335` uses `daemon=True`; `server.py:489` runs `_local_ip()` (`8.8.8.8`); `server.py:657, 986` return `str(e)`; Row 7 `localStorage` wipe conflicted across tabs. | **Resolved in `§§9–10`:** Separates HTTP pre-handshake `401` (`ws-ticket`) + bounded `1006` retry from post-accept `4001`; shares `_handleUnauthorized()` across `fetch` + XHR; adds `wait_for(timeout=2.0)` + `main.py` explicit `DashboardServer.shutdown()`; defers `_local_ip()` off loopback `__init__`; sanitizes HTTP errors; defines multi-tab `BroadcastChannel` + linked-token logout without clobbering manual PIN sessions. |
| **`REV6-F3`** (`LOW` — Nonexistent `UI Reset` button, `BURN_MANUAL_15` state, `_history` `ts_mono`, subprocess inventory) | **Validated (`4/4` accurate).** `ui.py:3512-3542` lacks Reset UI; `server.py:556` `_history` stores dicts without `ts_mono`; full static scan locates process execution across **`39`** non-venv Python files (`271` pattern hits incl. `file_processor.py:468`, `core/llm_client.py:106`, `installer.py`, `tts.py:580`, `wake_word.py:82`, `workspace_recall.py:192`, `ui.py:4346`). | **Resolved in `§9.1`, `§9.4`, `§11`:** Defines explicit `RemoteKeyOverlay` Reset Lockouts proposal (`ui.py`), `_manual_fail_state` counter schema, internal `_HistoryItem(ts_mono, payload)` wrapper leaving wire JSON unchanged, and the complete `39`-file subprocess/external-exec classification table (`§11`). |

---

## 4. Named Pipe and Broker Architecture (`REV6-F1` §3.1)

*Status: `[PROPOSED_CONTROL]` (`0%` implemented in current source).*

### 4.1 Pipe Identity, DACL, Mandatory Integrity SACL & Connection Direction

1. **Per-Boot Randomized Pipe Name & Anti-Squatting:** Broker creates `\\.\pipe\ultron_broker_{boot_nonce}` (`128`-bit CSPRNG hex) using `FILE_FLAG_FIRST_PIPE_INSTANCE | PIPE_ACCESS_DUPLEX | PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT | PIPE_REJECT_REMOTE_CLIENTS` (`MAX_PIPE_INSTANCES = 4`).
   - `FILE_FLAG_FIRST_PIPE_INSTANCE` guarantees creation fails closed if any pre-existing squat instance holds the name (`0` hijack).
   - `PIPE_REJECT_REMOTE_CLIENTS` blocks remote SMB clients (`LAN`/`UNC`), **NOT local same-host processes**.
2. **Broker vs Worker Integrity Levels & Mandatory Integrity Control (MIC):**
   - **Broker runs at Medium IL** (`operator user SID` or dedicated Broker service account); **Worker runs inside a restricted `AppContainer` (`AppContainer` / `Low` IL boundary)**.
   - **Why SACL Is Required Alongside DACL:** Windows MIC prevents a Low/AppContainer-IL Worker from opening a Medium-IL Named Pipe handle (`FILE_WRITE_DATA`) unless the pipe descriptor carries a **Low Mandatory Label SACL (`S:(ML;;NW;;;LW)`)** (`NO_WRITE_UP` enforcement on objects, allowing AppContainer/Low-IL client read/write to that specific handle).
   - **Why `S:(ML;;NW;;;LW)` Does NOT Grant Excessive Access:** Mandatory labels **cannot grant access denied by the DACL**. The pipe's **DACL strictly permits ONLY `(Broker Owner SID: FILE_ALL_ACCESS)` and `(Exact Per-Worker AppContainer Package SID: FILE_GENERIC_READ | FILE_GENERIC_WRITE)`** — **NEVER** `ALL APPLICATION PACKAGES` (`S-1-15-2-1`) and **NEVER** `Everyone` / `Authenticated Users`. Therefore, any unrelated Low-IL or unrelated AppContainer process fails DACL evaluation (`ERROR_ACCESS_DENIED`), while ONLY the specific spawned Worker SID connects to issue IPC replies / receive Broker grants.
3. **Server-Side Identity & Non-Impersonation Check:** Immediately on `ConnectNamedPipe`, Broker retrieves `GetNamedPipeClientProcessId` -> opens process -> `GetTokenInformation(TokenUser, TokenAppContainerSid, TokenIntegrityLevel)`. Connection is closed immediately unless PID matches an active registered child PID inside `UltronEphemeralJob` AND `TokenAppContainerSid` equals the Broker-created Worker AppContainer SID. Broker sets `SECURITY_IDENTIFICATION` QoS and **never calls `ImpersonateNamedPipeClient`**.

### 4.2 Message Framing, Malformed Input, Timeouts & Broker/Worker Lifecycle

- **Framing & Bounds:** 4-byte unsigned little-endian length prefix strictly rejecting `len == 0` or `len > MAX_IPC_FRAME_BYTES` (`1,048,576` bytes), strict flat UCAF/JSON validation (`core/confirm.py:270-283` depth `<=32`, nodes `<=50,000`), and per-connection `5.0s` read/write I/O timeouts + cancellation propagation (`CancelIoEx`). Malformed/oversized frames immediately drop the pipe handle, audit-log the fault, and kill the offending Worker Job.
- **Broker Lifecycle, Job Ownership & Crash Recovery (`[DESIGN_ASSUMPTION]`):**
  - Host supervisor spawns Broker first (`boot_nonce` pipe created) -> Broker exclusively owns Win32 `UltronEphemeralJob` (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE | JOB_OBJECT_LIMIT_ACTIVE_PROCESS | JOB_OBJECT_LIMIT_DIE_ON_UNHANDLED_EXCEPTION`) -> Broker spawns Worker `CREATE_SUSPENDED` (`AssignProcessToJobObject` + AppContainer `UpdateProcThreadAttribute` before `ResumeThread`).
  - **Worker Crash / Timeout:** Broker calls `TerminateJobObject(hJob, 1)` + waits on IOCP drain + generates fresh per-task/per-worker handle (`0` zombie children).
  - **Broker Crash / Restart:** Because Broker owns `hPipe` and `hJob` with `KILL_ON_JOB_CLOSE`, OS kernel **automatically terminates all orphan Worker processes and destroys the old `{boot_nonce}` pipe object immediately on Broker handle closure** (`0` stale pipes or orphan workers survive crash). Supervisor restarts Broker with a fresh CSPRNG `{boot_nonce}` and rotated `ENG-05` master key (`0` prior grants valid).

---

## 5. Cryptographic Key Architecture (`REV6-F1` §3.2)

- **Distinction Between Stage 1A Primitives & Proposed Key Architecture:**
  - *Existing Stage 1A Verified Primitives (`FROZEN`):* [core/confirm.py:530-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L530-L607) provides deterministic `ucaf_serialize()` + `hmac_sign(key, canonical_bytes)` + `hmac_verify(...)` (`MIN_KEY_BYTES = 32`), and `core/confirm.py:91, 167, 195, 233` uses `time.monotonic()` solely for UI prompt expiry (`0%` master-key generation or storage in `confirm.py`).
  - *Proposed Key Architecture (`[PROPOSED_CONTROL]` — `0%` implemented):*
    1. **Master Key Generation & Storage:** At process boot, generate one `32`-byte CSPRNG `ENG-05` root secret `K_boot = secrets.token_bytes(32)` kept strictly in host process RAM (`0` disk persistence, `0` copy in Worker memory or env). If Main UI and Broker ever run under separate OS accounts, Broker owns `K_boot` cleanly or signs/verifies via asymmetric Ed25519 (`[UNRESOLVED_QUESTION]`: see UI-RCE caveat in `§15`).
    2. **Explicit HKDF-SHA256 Domain Separation (`RFC 5869`):** Never feed raw `K_boot` directly into multiple protocols. Derive independent `32`-byte subkeys via `HKDF-SHA256(ikm=K_boot, salt=boot_nonce_bytes, info=context_label)`:
       - `K_grant = HKDF(..., info=b"ultron.stage1b.eng05.operation_grant.v1")` -> signs/verifies Broker `OperationGrant` (`TICKET`).
       - `K_manifest = HKDF(..., info=b"ultron.stage1b.eng05.composite_manifest.v1")` -> signs/verifies `P3.4` aggregate `MANIFEST` (`SubactionSlot` chain).
       - `K_approval = HKDF(..., info=b"ultron.stage1b.eng05.hud_approval.v1")` -> signs/verifies `CONFIRM_REQUIRED` approval receipts.
       - `K_dash = HKDF(..., info=b"ultron.stage1b.dashboard.ws_ticket.v1")` -> binds internal dashboard WS/download tickets.
    3. **Grant Binding, Single-Use Replay & Rotation:** UCAF `OperationGrant` binds `{purpose="TICKET", grant_id, boot_nonce, caller_tier, session_id, tool_name, op_name, canonical_args_sha256, issued_mono, exp_mono (<=120s), nonce (16B)}` signed by `hmac_sign(K_grant, ucaf_serialize(grant))` (`core/confirm.py` unchanged!). Broker verifies HMAC, `boot_nonce == current_boot`, `time.monotonic() < exp_mono`, atomically marks `(grant_id, nonce)` consumed in `ReplayCache` under lock before dispatch. Worker holds **zero** `K_boot` / `K_*` material and cannot mint/alter grants. Boot-scoped keys wipe automatically on restart/Broker crash; long-term persistent cryptographic identity does **not** exist in Stage 1B (`0` persisted HMAC keys).

---

## 6. AppContainer & Toolchain Access Model (`REV6-F1` §3.3)

### 6.1 Required Worker Toolchain ACLs (`Read/Execute Only — Zero Write`)

Running code/git workloads inside a zero-network `AppContainer` (`0` network capabilities, `0` loopback exemption) requires explicit narrow NTFS **Read & Execute (`RX`)** ACEs for the **specific Worker AppContainer Package SID** (NEVER write ACLs on toolchains!):
- **OS System Libraries (`S-1-15-2-1` default):** `C:\Windows\System32`, WinSxS runtime DLLs (`vcruntime140.dll`).
- **Python Runtime & `.venv` (`[VERIFIED_SOURCE_FACT]` host env observed at `C:\Python315\python.exe` + `.venv/`):** Grant Worker SID read/execute (`RX`) ONLY on resolved host Python stdlib/DLL root + `.venv\Scripts\` / `.venv\Lib\` — **STRICT `DENY Write/Delete` on `.venv\`** so Worker code cannot backdoor Ultron's Python environment! *(`D:\Ultron-KrnkReddy-Agent\` source folders `core/`, `actions/`, `config/`, `memory/`, `dashboard/`, `main.py`, `ui.py` remain strictly `DENY Read/Write/Execute` — if `.venv` sits at `D:\Ultron-KrnkReddy-Agent\.venv`, `DEC-07` relocation or explicit sibling placement e.g. `C:\UltronRuntime\.venv` avoids `DENY` parent-ACL conflict under `Option A1`!)*
- **Git / Node / Optional CLI Binaries:** `RX`-only ACL on `Program Files\Git\` (`cmd`/`mingw64` binaries without credential-manager/SSH keys) and `Program Files\nodejs\` if enabled; Worker `TEMP`/`TMP`/`HOME`/`USERPROFILE` point strictly inside `<Workspace>\.worker_tmp` (`0` read on operator `%USERPROFILE%`).

### 6.2 Strict Four-Tier Operation Partition (All Toolchains Classified)

| Operation / Tool | Verified Behavior `[VERIFIED_SOURCE_FACT]` | Required Boundary Classification (`[PROPOSED_CONTROL]`) | Can Run in AppContainer Worker Unchanged? |
|---|---|---|---|
| **1. `code_helper:run` (`L211-245`), `file_processor:code:run` (`L468`)** | Spawns `python`, `node`, `ts-node`, `powershell`, `bash` on target file. | **Restricted Worker** (`code:run` offline inside Workspace ACL + `RX` runtime; `powershell`/`bash` shells **Blocked** for `T2`/untrusted). | **Yes (local offline scripts only)** with `.venv` off repo & `RX`-only ACL. |
| **2. `git_sentinel` local (`status`, `diff`, `log`, local commit `L28`)** | Runs local `git` CLI against repo path (`_BASE_DIR` fallback `L49` removed). | **Restricted Worker** on `authorized_external_repos` ONLY (`0` access to `D:\Ultron-KrnkReddy-Agent\`). | **Yes (local git only)**; `git fetch/pull/push/clone` **Blocked** in networkless Worker. |
| **3. `file_processor` archive/data/PDF/office (`L595-708`)** | Reads/writes files, extracts archives (`zipfile`/`tarfile`). | **Restricted Worker** (`0` network, strict handle FS + Python `3.12` `filter="data"`, bounded temp). | **Yes** inside Worker workspace ACLs. |
| **4. `code_helper` write/fix/explain (`L184, 247`) & `file_processor` AI explain (`L504`)** | Reads file AND calls `gemini` cloud HTTPS API (`config/api_keys.json`). | **Split: Broker reads bounded verified workspace bytes -> Host Proxy calls Gemini -> Host/Broker writes output.** | **NO** — Worker lacks network & API keys; **Host Proxy performs Gemini API call**. |
| **5. `pip install` (`dev_agent.py:263`, `core/installer.py:71, 130`, `core/tts.py:580`, `core/wake_word.py:82`)** | Downloads & modifies `.venv` / Python packages over PyPI/HTTPS. | **EXCLUDED FROM WORKER (`FORBIDDEN` in code agent).** `core/installer.py` / setup tools run solely via explicit Host `T1` setup flow, NEVER inside sandboxed Worker (`[FAIL_CLOSED]`). | **NO** — requires network + `.venv` write access; **must stay excluded from Worker**. |
| **6. Host System/UI Composites (`open_app`, `war_room`, `workspace_matrix`, `macro_protocol`, `desktop_control`)** | Launches GUI apps, VS Code, `wt.exe`, `pyautogui` (`17` modules), `webbrowser`. | **Host Broker / Host `T1` Only** (`CONFIRM_REQUIRED` where permitted; `D:\Ultron-KrnkReddy-Agent\` targets & shell escapes **Blocked**). | **NO** — GUI desktop actions cannot run inside headless AppContainer; stays strictly gated in `T1` Host PEP. |
| **7. Playwright / Browser Automation (`actions/browser_control.py`, `web_autopilot.py`)** | Chromium (`async_playwright`), `os.startfile(url)`, `webbrowser.open`. | **Host Proxy / Dedicated Network Tier** (`T1` / read-only `DEC-06` queries; `file://`, loopback, & private IPs **Blocked**). | **NO** — requires browser UI / network; runs outside AppContainer Worker under Host URL/SSRF filter. |
| **8. `cloud_watchtower`, `web_search`, `youtube_video`, `network_scanner`** | Outbound HTTPS APIs, `config/api_keys.json`, local socket scans. | **Host Proxy** (zero secrets/sockets in Worker; Host SSRF DNS-pinning guard on user-supplied URLs `§8`). | **NO** — stays in Host Proxy network tier (`DEC-06 Opt A` read-only where allowed). |

---

## 7. Portable Workspace & Filesystem Isolation (`REV6-F1` §3.4)

- **Portable Volume Resolution (`No Hardcoded D:\ / E:\` Required):**
  1. Probe `GetDriveTypeW` + `GetVolumeInformationW`: select configured **`authorized_workspace_root`** ONLY if hosted on **`DRIVE_FIXED` NTFS volume** (`0` `DRIVE_REMOVABLE`, `DRIVE_REMOTE` SMB, `SUBST`, or junction root).
  2. **Multi-Volume Preference (`EXDEV` Hardlink Isolation):** When a secondary fixed NTFS volume exists distinct from OS `%SystemDrive%` and Ultron repo volume (e.g., `E:\UltronWorkspace` or `D:\UltronWorkspace` when repo is elsewhere), recommend `<SecondaryFixedDrive>\UltronWorkspace`.
  3. **Single-Volume `C:\`-Only Windows Fallback:** Place at **`%SystemDrive%\UltronWorkspace`** (e.g. `C:\UltronWorkspace` — **NEVER `%USERPROFILE%\...`**, NEVER `%TEMP%`, NEVER `%LOCALAPPDATA%\Ultron\data`, NEVER `D:\Ultron-KrnkReddy-Agent\`), and fail closed (`BLOCKED` workspace ops) if selected volume is offline/unmounted/non-NTFS.
- **Why `icacls /inheritance:r` Alone Is Insufficient — Complete Hardening Chain (`[PROPOSED_CONTROL]`):**
  1. Set **Owner = Operator/Admin SID** (`0` Worker `WRITE_DAC` or `WRITE_OWNER` rights, stopping Worker from editing its own ACL!).
  2. Apply `icacls /inheritance:r` to sever permissive drive-root `Authenticated Users` ACEs; grant ONLY `(Operator SID: Full)` and `(Worker AppContainer Package SID: Modify/RW without WRITE_DAC)`.
  3. Grant explicit `DENY Read/Write/Execute` for Worker SID on `D:\Ultron-KrnkReddy-Agent\`, `%USERPROFILE%`, `%LOCALAPPDATA%\Ultron\`, `%TEMP%`, and removable drives.
  4. Enforce handle-level I/O (`FILE_FLAG_OPEN_REPARSE_POINT` segment walk, `FILE_ATTRIBUTE_REPARSE_POINT == 0`, `GetFinalPathNameByHandleW` prefix match, `nNumberOfLinks == 1` against NTFS hardlinks on single-volume `C:\`/`D:\`, `msvcrt.open_osfhandle`).
  5. Keep SQLite DBs (`cerebro_graph.db`, `workspace_recall.db` + `-wal`/`-shm`) inside Host `%LOCALAPPDATA%\Ultron\data\` (`0` Worker access); confine Worker `TEMP`/`TMP` strictly to `<Workspace>\.worker_tmp`; enforce Python `3.12` `tarfile(filter="data")` + zip-bomb/symlink scan on extraction; move deletion to per-volume `.ultron_trash` (`DEC-10A Opt A`) using atomic `temp + os.replace()` staging (`0` cross-volume `EXDEV`).

---

## 8. Network Isolation & Host-Proxy SSRF Defense (`REV6-F1` §3.5)

- **Honest AppContainer vs Restricted Token Statement:**
  - Mandatory **Win32 `AppContainer` WITHOUT `internetClient`, `internetClientServer`, or `privateNetworkClientServer` capabilities AND WITHOUT any Loopback Exemption** enforces kernel isolation blocking **IPv4 `127.0.0.1` (`DashboardServer :8000/8001`, Ollama `:11434`), IPv6 `::1`, LAN subnets, and external Internet** inside the Worker AND its child processes.
  - Standard Windows Defender Firewall (`netsh advfirewall`) rules **DO NOT reliably block host loopback (`127.0.0.1`/`::1`) on a plain Restricted Token or standard user account** (`ultron_worker`) without custom WFP ALE callouts; therefore fallback non-AppContainer modes **MUST NOT claim loopback isolation**.
  - **What AppContainer Does NOT Block:** Broker IPC over the explicit DACL/Low-IL SACL Named Pipe (`§4`), and network fetches executed by **Host Proxy** tools outside the AppContainer!
- **Worker Env & Host-Proxy SSRF Guard (`P4.1` Target):**
  - Worker `env` strips `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, `NO_PROXY`, `GIT_SSH_COMMAND`.
  - Host Proxy HTTP clients (`web_search`, `web_autopilot`, `download`, `cloud_watchtower`, `ollama` client URL config `memory/config_manager.py:157`) **must enforce** on every request & every redirect hop (`allow_redirects=False` explicit loop `<=5` hops):
    1. Parse URL strictly (`http`/`https` scheme only; reject `file://`, `ftp://`, embedded credentials).
    2. Normalize obfuscated IP literals (octal/hex/decimal integer IPv4, `::ffff:127.0.0.1` mapped IPv6, `[::1]`, `0.0.0.0`).
    3. Resolve DNS via `socket.getaddrinfo(host, port)` **before connect**; abort if **any** returned address is loopback (`127.0.0.0/8`, `::1/128`), unspecified (`0.0.0.0/8`, `::/128`), RFC1918 private, CGNAT (`100.64.0.0/10`), link-local/IMDS (`169.254.0.0/16`, `fe80::/10`), or unique-local (`fc00::/7`) — except explicit operator-configured local Ollama endpoint (`http://127.0.0.1:11434` ONLY for `core/llm_client.py` inference, never reachable from user/LLM-supplied `web_search`/`download` URLs!).
    4. **DNS Pinning at Connect:** Connect socket directly to the validated resolved IP address while passing original `server_hostname` (TLS SNI) & `Host` header, eliminating TOCTOU DNS rebinding (`0` second DNS lookup inside HTTP library). Reject any redirect (`301/302/307/308`) resolving to blocked ranges (`302 -> http://127.0.0.1:8000` blocked).

---

## 9. Browser, Device & WebSocket Authentication (`REV6-F2` + Pairing UI Fixes)

### 9.1 Pre-`accept()` WS Rejection (`1006` vs `4001`), XHR `401` & Pairing UI Controls (`§4.1`, `§4.2`, `§5`)

- **Empirical Starlette Behavior (`[VERIFIED_SOURCE_FACT]` `.venv\Lib\site-packages\starlette\websockets.py:186-193`):** Calling `await websocket.close(code=4001)` *before* `await websocket.accept()` causes ASGI/Uvicorn to reject the WebSocket Upgrade with **HTTP `403`** (`websocket.http.response` `send_denial_response` returns HTTP `401` if supported). In browsers, pre-accept rejection always fires `ws.onclose` with **`e.code === 1006` (Abnormal Closure), NEVER `4001`**!
- **Coherent Client + Server WS Auth Flow:**
  1. Shared helper `_handleUnauthorized()` in `app.html` clears `sessionStorage`, halts WS timers, broadcasts `REV7` tab sign-out if explicit logout, and navigates `location.replace('/login')`.
  2. **`_authFetch()` AND `_uploadFile()` (`app.html:1224-1270` `XMLHttpRequest`)** check `status === 401` (`xhr.onload`: `if (xhr.status === 401) { _handleUnauthorized(); return; }`) — zero silent expired uploads or send calls!
  3. **`connectWs()` (`app.html:1072`) & `startPhoneMic()` (`app.html:1525`):** Always fetch fresh `30s` single-use ticket via `_authFetch('/api/ws-ticket', {method:'POST'})` before opening WebSocket (`401` triggers immediate `_handleUnauthorized()`).
  4. **`ws.onclose(e)`:** On post-accept **`e.code === 4001 || e.code === 4003`**, call `_handleUnauthorized()` immediately (`0` retry). On **`e.code === 1006`** (network drop OR pre-accept `ws-ticket` expiry), increment `wsRetryCount`; if `wsRetryCount > 3`, redirect `/login`; otherwise schedule reconnect which MUST call `POST /api/ws-ticket` again (`401` breaks retry loop cleanly in `<=1` attempt instead of looping every `2s` forever!).
- **Pairing UI & Counter Additions (`REV6-F3` Fixes):**
  - Add proposed **`RESET LOCKOUTS`** button (`_reset_lockouts_btn`) on `RemoteKeyOverlay` ([ui.py:3512-3542](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L3512-L3542)) wired via `MainWindow` to `DashboardServer.reset_ip_lockouts()` (acquires `_auth_state_lock`, clears `_ip_failures` ONLY for local recovery without touching `_tokens` or `_ws_registry`).
  - Define explicit `DashboardServer._manual_fail_state = {"count": 0}` under `_auth_state_lock` (inactive under recommended `IP-ONLY`; resets on valid `POST /login` or `new_pairing_slot()`, burns active manual-eligible slots at `15` only if operator selects `BURN_MANUAL_15`).

### 9.2 Multi-Tab Device-Token & Bearer Behavior (`§4.5`)

- **Problem Solved:** Manual `POST /login` (`login.html`) must NOT destroy another active paired tab's `localStorage.ultron_device_token`, yet explicit `POST /logout` MUST prevent immediate auto-re-login across all tabs!
- **Exact Cross-Tab Contract (`[PROPOSED_CONTROL]`):**
  1. **Explicit `POST /logout` (Global Browser Sign-Out):** Current tab sends Bearer + optional `localStorage.ultron_device_token` to `POST /logout` -> Server pops Bearer, pops linked `device_token` (`_device_sessions`), pops **every sibling Bearer minted by that `device_token`**, and closes all matching WS sockets (`4001`). Browser clears `sessionStorage` + `localStorage` (`ultron_device_token`, `jarvis_device_token`), broadcasts `ultron_auth_logout` via `BroadcastChannel` / `localStorage` `storage` event so any other open tabs clear `sessionStorage` and navigate `/login?logged_out=1`.
  2. **Manual `POST /login` (PIN Entry):** Mints `1h` Bearer (`device_token_id = None`), writes ONLY `sessionStorage.ultron_token`, and **leaves `localStorage.ultron_device_token` untouched** (preserving concurrent paired tabs!). `login.html` shows a clickable `"Use PIN instead"` toggle and suppresses auto-redeem when `?logged_out=1` is present in query string.
  3. **Bearer `1h` Expiry (`401` / WS `4001`) Across Tabs:** Tab clears its own `sessionStorage` and goes to `/login` (`Opt A`: auto-redeems valid `<7d` `device_token` within Bucket C `12/24h`; `Opt B`: prompts QR/PIN).

### 9.3 Deferred Initialization & Safe Error Responses (`§4.4`)

- Defer BOTH module-import calls (`_make_uploads_dir()` `server.py:59` and `_ensure_crypto_js()` `server.py:323`) AND `self._ip = _local_ip()` (`server.py:489`, which runs `8.8.8.8`/`1.1.1.1` UDP probes!) out of import & `__init__`: `self._ip` stays `"127.0.0.1"` in `DEC-04 Opt A` loopback mode (`_local_ip()` invoked ONLY when `allow_lan = True` is enabled!).
- Sanitize `tts_stream` (`server.py:657`) and `phone_vision_ep` (`server.py:986`) error responses to return generic static JSON error codes/messages (`"Internal synthesis error"`, `"Invalid upload payload"`) while logging detailed tracebacks locally with bearer tokens redacted.

### 9.4 Bounded Reaper, `_history` Wrapper & Shutdown Lifecycle (`§4.3` & `REV6-F3`)

- Update `REV6 §11 L192` so `reaper_task` executes **`await asyncio.wait_for(ws.close(code=4001), timeout=2.0)`** symmetrically with `L193` (catching `TimeoutError`/`Exception`, setting `entry.close_done.set()`, and removing `ws` from `_ws_registry` unconditionally under `_auth_state_lock`).
- **Actual `_history` Schema (`[VERIFIED_SOURCE_FACT]`):** Baseline `self._history` (`server.py:494, 556`) stores raw wire dicts (`{"type": ..., "text": ...}`) with **no `ts_mono` key**. Store internal `_HistoryEntry(ts_mono=time.monotonic(), payload=msg)` inside `_history` (list capped at `300`), filtering on `entry.ts_mono >= token_rec.issued_mono` and sending ONLY `entry.payload` over WS (`0` wire format change!).

---

## 10. Process Ownership & Shutdown Lifecycle (`REV6-F2` / `REV6-F3`)

- **Pre-Init OS Ownership -> Singleton -> Uvicorn `workers=1`:**
  1. `main.py` acquires OS kernel mutex `Local\UltronDashboardSingleInstance` (`CreateMutexW`, checking `ERROR_ALREADY_EXISTS = 183`; POSIX `fcntl.flock(LOCK_EX | LOCK_NB)`) **before** `JarvisUI` or `DashboardServer.__init__()` runs (OS kernel releases mutex automatically on process exit/crash).
  2. `DashboardServer.__init__()` enforces single in-process instance (`_GLOBAL_DASHBOARD`), keeps auth dicts empty until `start()`, asserts `WEB_CONCURRENCY == 1`, and passes `workers=1` to `uvicorn.Config`.
- **Thread-Safe UI Signal + Explicit Graceful Shutdown (`main.py:3331-3336` Fix):**
  - `_phone_connected_sig = pyqtSignal()` (`QueuedConnection`) replaces direct off-thread calls (`ui.py:3595-3613, 6607-6608`), always emitted *after* `_auth_state_lock` release.
  - Because `main.py:3335` currently spawns `runner()` on a `daemon=True` thread (terminating asyncio ungracefully when Qt exits), specify explicit `ultron.request_shutdown()` wired to `QApplication.aboutToQuit` (`ui.py`), signaling `DashboardServer.shutdown()` (`asyncio.run_coroutine_threadsafe(..., self._loop).result(timeout=3.0)`), which atomically sets `closing` across `_ws_registry`, runs bounded `wait_for(ws.close(4001), 2.0)` + `reaper_task` gather, drains both primary `uvicorn.Server` and `_serve_alias` (`should_exit = True`), wipes RAM credentials, and terminates any active `UltronEphemeralJob` before exit (idempotent on repeated invocation).
---

## 11. Complete Subprocess & External Execution Inventory (`39` Verified Modules)

Static repository audit across all `84` non-venv Python modules (`271` pattern hits, `[VERIFIED_SOURCE_FACT]`) — covering `shell=False` argument-list calls, `shell=True`, `os.system`, `os.startfile`, `webbrowser.open`, `async_playwright`, and runtime `pip`:

| Scope / Class | Exact File & Line Refs `[VERIFIED_SOURCE_FACT]` | Execution Risk & Proposed Boundary (`[PROPOSED_CONTROL]`) |
|---|---|---|
| **Worker Code & External CLIs (`4` modules)** | `actions/code_helper.py:226` (`python`/`node`/`powershell`/`bash`); `actions/dev_agent.py:249, 263, 285, 305, 343` (`pip install`, `code` VSCode `shell=True`, target run); `actions/file_processor.py:468, 595-708` (`python`, `ffmpeg`, `pdftoppm`, `tesseract`); `actions/git_sentinel.py:28` (`git`) | **High:** Run offline scripts/local `git`/transforms ONLY in AppContainer Worker inside `UltronEphemeralJob` (`§4`–`§7`); **EXCLUDED from Worker:** `pip install` (`L263`), VSCode launch (`L285`), `powershell`/`bash` shells (`code_helper:216-217`), & remote `git` sync. |
| **Runtime Self-Installers (`3` core modules)** | `core/installer.py:71, 130` (`pip install` & `playwright install chromium`); `core/tts.py:580` (`pip install kokoro>=0.9 --upgrade`); `core/wake_word.py:82` (`pip install openwakeword`) | **High:** Silent runtime PyPI downloads/upgrades (`shell=False` does not reduce risk). Strictly **EXCLUDED** from Worker & agent tools (`T1` explicit local maintenance only). |
| **Core Local LLM Server (`1` core module)** | `core/llm_client.py:106` (`subprocess.Popen(["ollama", "serve"])`) | **Medium:** Starts host daemon outside Worker (`localhost:11434`); AppContainer Worker blocked from `11434`. |
| **`shell=True` / `os.system` / Elevation (`7` files)** | `actions/macro_protocol.py:97, 261`; `actions/open_app.py:86, 97`; `actions/system_command.py:40` (`PowerShell`/`cmd`); `actions/war_room.py:151`; `actions/workspace_matrix.py:326, 349, 352`; `actions/computer_settings.py:204, 233`; `dashboard/server.py:185-204, 1103` (UAC `.bat`, `os.system`) | **Critical:** `system_command` (`DEC-05 Opt A`) & `macro_protocol:261` (`PROHIB-03`) **permanently `BLOCKED`**; `server.py:185, 1103` disabled under loopback/`§2.1`; convert remaining OS commands to typed `shell=False` allowlists in Host `T1` (`0` repo targeting). |
| **OS ShellExecute / Shortcut / Browser Launchers (`11` files)** | `actions/browser_control.py:16, 326, 336, 397, 411, 426, 428, 430, 437, 481` (`playwright`, `os.startfile`, `webbrowser`); `actions/flight_finder.py:285, 287, 289` (`notepad.exe`); `actions/send_message.py:81-120`; `actions/system_utility.py:162-166` (`os.startfile`); `actions/video_player.py:257`; `actions/weather_report.py:25`; `actions/web_autopilot.py:308`; `actions/workspace_matrix.py:388, 464`; `actions/youtube_video.py:68-72, 214-218` (`cmd /c start`, `notepad.exe`); **`ui.py:4346, 4415`** (`wscript.exe` executing `.vbs` shortcut helper, `xdg-user-dir`) | **High:** `os.startfile` / `cmd /c start` / `webbrowser.open` invoke desktop handlers (`file://`, `ms-*`, executable associations); exclude from `T2_REMOTE` (`DEC-06 Opt A`) & Worker, and enforce `http://`/`https://` scheme + `PROHIB-04` path validation in Host PEP (`ui.py:4346` runs solely via desktop menu click). |
| **Host System / Hardware / Media / Telemetry CLIs (`13` action files)** | `actions/airspace_sentinel.py:111-251` (`netsh`/PowerShell BLE); `actions/android_bridge.py:82, 274, 292` (`adb`, `scrcpy`); `actions/chronos_predictive.py:66-172` (`powercfg`, `git` on `_BASE_DIR` `L172`); `actions/computer_control.py:264-300`; `actions/desktop.py:182-280`; `actions/game_updater.py:128-927` (`Steam`/`Heroic`/`open`); `actions/gesture_control.py:95`; `actions/iot_overlord.py:154-160`; `actions/media_controller.py:72`; `actions/network_auditor.py:125-624` (`netstat`); `actions/network_scanner.py:76-384` (`ping`/`netsh`); `actions/process_manager.py:136`; `actions/purge_protocol.py:136` (`pip cache purge`); `actions/reminder.py:73-275` (`msg`, `schtasks`, `at`); `actions/workspace_recall.py:192, 201` (`osascript`, `xdotool`) | **Mixed:** Strip `_BASE_DIR` `git` probe (`chronos_predictive:172`); remove `shell=True`/`cmd /c` wrappers; disable all mutating CLIs remotely under `DEC-06 Opt A` (`Cat A`); allow strictly audited read-only local CLIs (`adb devices`, `netsh wlan` -> `Cat C4`, `psutil`/`netstat`) under PEP `UltronEphemeralJob` (`P4.3`). |

*(Total `39` unique files across `core/` [`4`], `dashboard/` [`1`], `ui.py` [`1`], and `actions/` [`33`].)*

---

## 12. `DEC-07` Implications, `102`-Row Partition & Unresolved Operator Decisions

### 12.1 Preserved `102`-Row CSV Partition (`31 + 2 + 12 + 57 = 102` Verified Disjoint Match)

Direct cross-check against `ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv` (`327` data rows) confirms ZERO drift from `REV6 §14`:
- **Category A (`31` rows — `DEC-06 Option A` non-configurable block on `T2_REMOTE`):** `R004, R026, R027, R028, R101–R109, R155, R210, R234–R241, R274, R291, R297–R300, R305, R325` (+ remote `/screen` & `/camera` disabled).
- **`DEC-11B Option A` (`2` rows — Permanently `BLOCKED` everywhere):** `R278` (`self_evolution:list`), `R279` (`self_evolution:inspect`).
- **Category B (`12` rows — `DEC-07 + PROHIB-04` confinement keeping `R=YES` on valid targets):** `R063, R070, R072, R173, R183, R184, R185, R187, R217, R218, R222, R229`.
- **Clean `READ_ONLY` (`57` rows — `DEC-06 Option A` `SAFE + L=NO` kept, incl. `R065`, `R096`, `R099`):** `R001, R005, R010, R012, R016, R017, R029, R032, R036, R038, R051, R058, R061, R062, R065, R096, R099, R160, R163, R164, R169, R170, R172, R204–R206, R211, R231, R244–R246, R249, R250, R255, R256, R258, R266, R268, R270, R285, R293, R294, R301, R303, R308, R310–R315, R317, R319, R322, R323, R326, R327`.
- **Optional Category C (`REV7-RAT-04`, NOT double-counted):** `C1` (`R319, R322`), `C2` (`R323`), `C3` (`R217, R218, R222`), `C4` (`11` `CONFIDENTIAL_USER` read rows incl. `R065 chronos_predictive:predict`).

### 12.2 Explicit Operator Decision Slots (`[OPERATOR_DECISION_PENDING]` — Zero `§2.1` or `DEC-12` Votes)

| Ratification ID | Proposed Decision Scope (`DEC-04` / `DEC-07` / `DEC-06` Cat C Only) | Operator Choice Slot |
|---|---|---|
| **`REV7-RAT-01`** (`DEC-04`) | **Pairing Limits, Manual PIN Policy, TLS-Only & Global Logout:** Bucket A (`5/15m` IP/`/64`, fail-closed at `MAX_TRACKED_IPS = 1024`), QR `15`-try cap on `pid` ONLY, Bucket C (`5/15m` + `12/24h`), global `POST /logout` + `BroadcastChannel` tab clear (`REV7 §9`).<br>- *Manual PIN without `pid`:* `[ ] IP-ONLY (Recommended)` vs `[ ] BURN_MANUAL_15`<br>- *Transport:* `[ ] TLS-ONLY + BEARER (Recommended)` vs `[ ] RANDOM PER-SESSION enc_key` | Limits: `[ ] APPROVE` \| `[ ] MODIFY: ___`<br>Manual: `[ ] IP-ONLY` \| `[ ] BURN_MANUAL_15`<br>Crypto: `[ ] TLS-ONLY` \| `[ ] RANDOM enc_key` |
| **`REV7-RAT-02`** (`DEC-04`) | **Proposed Token Lifetimes (`UNRATIFIED` Today):** `1h` (`3,600s`) non-sliding `bearer_ttl` + `7d` (`604,800s`) process-ephemeral `device_ttl` (`time.monotonic()`). | `[ ] OPT A: 1h/7d + BOUNDED DEVICE-LOGIN` \| `[ ] OPT B: 1h ONLY (NO DEVICE-LOGIN)` \| `[ ] OPT C: DEFER` |
| **`REV7-RAT-03`** (`DEC-07`) | **Ultron Source `EXCLUDED` + Portable Workspace + `AppContainer`/Pipe Boundary:** Resolve `DEC-07 Opt A` to **`EXCLUDED`** (contingent on `§§4–8` Broker + AppContainer Worker + Host Proxy split), with portable `<SecondaryFixedNTFS>\UltronWorkspace` (fallback `%SystemDrive%\UltronWorkspace`) vs in-repo leaf. | `[ ] OPT A1: EXCLUDED + PORTABLE OFF-REPO WORKSPACE (Recommended)` \| `[ ] OPT A2: EXCLUDED + IN-REPO LEAF` \| `[ ] REJECT` |
| **`REV7-RAT-04`** (`DEC-06` Cat C) | **Optional Category C Restrictions (`DEC-06 Opt A` Base Unaffected):** Choose only optional narrowing on `C1` (`R319/R322`), `C2` (`R323`), `C3` (external `git_sentinel`), and/or `C4` (`11` `CONFIDENTIAL_USER` rows). | C1: `[ ] L=YES` \| `[ ] R=YES+FILTER`<br>C2–C4: `[ ] KEEP R=YES` \| `[ ] RESTRICT: ___` |

---

## 13. Evidence and Source References

- **Inspected Read-Only:** [dashboard/server.py](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py), [dashboard/static/login.html](file:///D:/Ultron-KrnkReddy-Agent/dashboard/static/login.html), [dashboard/static/app.html](file:///D:/Ultron-KrnkReddy-Agent/dashboard/static/app.html), `.venv\Lib\site-packages\starlette\websockets.py:186-193`, [main.py](file:///D:/Ultron-KrnkReddy-Agent/main.py), [ui.py](file:///D:/Ultron-KrnkReddy-Agent/ui.py), [core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py), [core/installer.py](file:///D:/Ultron-KrnkReddy-Agent/core/installer.py), [core/tts.py](file:///D:/Ultron-KrnkReddy-Agent/core/tts.py), [core/wake_word.py](file:///D:/Ultron-KrnkReddy-Agent/core/wake_word.py), [core/llm_client.py](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py), [core/telegram_bot.py](file:///D:/Ultron-KrnkReddy-Agent/core/telegram_bot.py), all **`33`** subprocess-spawning modules in `actions/` (`actions/file_processor.py`, `actions/dev_agent.py`, `actions/code_helper.py`, `actions/git_sentinel.py`, `actions/omni_telepathy.py`, `actions/workspace_recall.py`, etc.), `ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv`, `REV6`, and `IGR-REV6`.

---

## 14. Dependency and Readiness Matrix (4 Independent Dimensions)

| Component / Decision | 1. Governance Selection | 2. Technical Specification (`REV7`) | 3. Implementation (`SOURCE_VERIFIED`) | 4. Authorization |
|---|---|---|---|---|
| **Stage 1A (`core/confirm.py`)** | `SELECTED` (`DEC-01 Opt A`: Freeze) | `COMPLETE` (`ucaf_serialize`/`hmac_sign` + `L91` monotonic) | `VERIFIED` (Frozen) | **FROZEN (No edits)** |
| **`D0.3` (`411` Policy Catalog)** | `PARTIAL` (`REV7-RAT-03/04`) | `PARTIAL` (awaiting ratification) | `NOT_STARTED` | **NOT AUTHORIZED** |
| **`P1.1` (Dashboard Security)** | `SELECTED` (`DEC-04 Opt A`) + `PENDING` (`REV7-RAT-01/02`) | **`SPEC_UPDATED` (`REV7 §9–§10`)** *(pending `GET /auto-login` claim fix)* | `NOT_STARTED` (`0%`) | **NOT AUTHORIZED** |
| **`P1.2` (`TelegramBot` `1:1`)** | `SELECTED` (`DEC-03 Opt A`, `DEC-06 Opt A`) | `INCOMPLETE` (pending `D0.3`) | `NOT_STARTED` (`L277-369` bypass active) | **NOT AUTHORIZED** |
| **`P1.3` (`T1`/`T2`/`T3` Tiers)** | `SELECTED` (`DEC-02 Opt A`) | `COMPLETE` (topology) | `NOT_STARTED` | **NOT AUTHORIZED** |
| **`P3.1`–`P3.4` (PEP, Ledger, `SubactionSlot`)** | `SELECTED` (`DEC-01/05 Opt A`) + `DELEGATED` (`DEC-11A/12 Opt A`) | **`SPEC_INCOMPLETE`** *(pending `REV7-RAT-03`, Worker/Broker runtime verification)* | `NOT_STARTED` | **NOT AUTHORIZED** |
| **`P4.1`–`P4.3` (Sinks, `.ultron_trash`, AppContainer Job)** | `SELECTED` (`DEC-10A/B Opt A`) + `PENDING` (`DEC-07`) | **`SPEC_UPDATED` (`REV7 §§4–8, §11`)** *(untested at Windows runtime)* | `NOT_STARTED` (`39` exec modules unmediated) | **NOT AUTHORIZED** |
| **`P5.1` (Runtime Verification)** | `PENDING` (post `P1`–`P4`) | `INCOMPLETE` | `NOT_STARTED` (`0` Win32/WS runs) | **NOT AUTHORIZED** |
| **`DEC-06` & `DEC-07` & `ENG-05`** | `DEC-06 Opt A` `SELECTED`; `DEC-07` `PENDING` | `DEC-06` `102`-row `COMPLETE`; `DEC-07`/`ENG-05` HKDF spec added | **`confirm.py:91` monotonic ONLY (`0%` HKDF/boot key)** | **NOT AUTHORIZED** |

---

## 15. Residual Risks & Explicit Exclusions (`[UNRESOLVED_QUESTION]`)

1. **Same-SID Main UI vs Broker RCE Boundary:** Until Main UI runs at lower privilege or inside an isolated session/service account from Broker + Desktop approval, arbitrary Python RCE in Main UI shares operator SID & symmetric `K_boot` (`Ed25519` + split account needed for defense against compromised Main UI — `[UNRESOLVED_QUESTION]`).
2. **Host-Process Unmediated Paths (`39` Modules):** `open_app`, `browser_control`, `pyautogui` (`17` modules), `dev_agent`, `installer.py`, and `ui.py:4346` run in Host SID until `P1`–`P4` PEP enforcement locks them down; Worker AppContainer isolates ONLY Worker workloads (`§6.2`).
3. **Zero Empirical Runtime Proof (`[DESIGN_ASSUMPTION]`):** `.venv` `RX` ACEs inside AppContainer, Pipe `S:(ML;;NW;;;LW)` SACL behavior on target Windows build, pinned-IP TLS SNI compatibility (`HTTP` client library support without second DNS lookup), and `CreateMutexW` + PyQt6 `aboutToQuit` shutdown timing remain **`0%` runtime tested**.
4. **`GET /auto-login?pid=...&key=...` LAN URL History & Reverse Proxies:** Both remain unsupported `[UNRESOLVED_QUESTION]`s until a `/auto-login-claim` `POST` landing page or explicit trusted-proxy architecture is specified.
5. **Explicit Worker Exclusions:** Runtime `pip install`, GUI automation (`pyautogui`/VS Code/`cmd`), interactive shells (`powershell`/`bash`), remote `git` sync, and direct Internet/loopback sockets (`127.0.0.1:8000`, `:11434`) remain strictly excluded from the Worker sandbox.

---

## 16. Verification Checklist (Document Gate)

- `REV6-F1` (`SACL`, `HKDF`, `AppContainer` 8-tool partition, portable workspace, loopback/SSRF pinning): Resolved (`§§4–8`, `§12`).
- `REV6-F2` (`1006` vs `4001`, XHR `401`, `wait_for(2.0)`, daemon `aboutToQuit` shutdown, `_local_ip()` loopback defer, error redaction, multi-tab rules): Resolved (`§§9–10`).
- `REV6-F3` (`RESET LOCKOUTS`, `_manual_fail_state`, `_HistoryEntry` schema, `39`-file subprocess inventory): Resolved (`§§9.1, 9.4, 11`).
- Governance invariants (`DEC-06 Opt A`, `DEC-07` proposed, `DEC-12 Opt A` preserved & not reopened, `102`-row `31+2+12+57` intact, `confirm.py:91` accurate, Stage 1A FROZEN, Stage 1B NOT AUTHORIZED): Preserved (`§§2, 12, 14`).

---

## 17. Revision History & Publication Record

- `REV1` (`117bd9a`) -> `REV2` (`5582b0c`) -> `REV3` (`bae1c3c`) -> `REV4` (`2b1d18f`) -> `REV5` (`3277776`) -> `IGR-REV5` (`d3bbc49`) -> `REV6` (`af91b88`) -> `IGR-REV6` (`9427e1e`) -> **`REV7` (This Document)**.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**
