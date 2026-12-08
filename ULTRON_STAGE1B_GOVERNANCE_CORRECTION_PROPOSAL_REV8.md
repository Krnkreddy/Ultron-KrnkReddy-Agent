# ULTRON — STAGE 1B GOVERNANCE CORRECTION PROPOSAL (REV8)

**Proposal Identifier:** `STAGE1B-GOV-GCR-REV8` `[PROPOSED_CONTROL]`  
**Date:** `2026-12-08`  
**Repository:** `D:\Ultron-KrnkReddy-Agent` (`branch: ultron-safety-hardening`)  
**Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py), [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py)) `[EXISTING_OPERATOR_SELECTION]`  
**Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**

---

## 1. Purpose and Scope

- **Objective:** Resolve all confirmed defects, missing specifications, architectural gaps, and inventory inaccuracies identified in [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV7.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV7.md) (`IGR-REV7` commit `f89a80409824fed7317805aa9e8a0d87af3e94f1`, verdict `FAIL`) against [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV7.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV7.md) (`REV7` commit `4703037866ecf93ce8951956cff2ded338f86e9b`, `43,006 B`, `SHA-256: 8ED3D25E2843C94DECBD07E006CE05EF9FF33DCDAE794D36D45A4109909672ED`). `[VERIFIED_SOURCE_FACT]`
- **Documentation-Only Scope:** This revision specifies architecture, cryptographic boundaries, transport/OS constraints, lifecycle ordering, and verified inventory baselines without editing any source, test, configuration, CSV, or prior governance document, and without executing Ultron, `D0.3`, `P1.1`, or runtime integration tests.
- **Strict Claim Provenance Discipline:** Every substantive technical or governance statement uses explicit labels: `[VERIFIED_SOURCE_FACT]`, `[EXISTING_OPERATOR_SELECTION]`, `[PROPOSED_CONTROL]`, `[DESIGN_ASSUMPTION]`, `[UNRESOLVED_QUESTION]`, or `[OPERATOR_DECISION_PENDING]`.

---

## 2. Governance Status and Authorization Boundary

- **Frozen Stage 1A Foundation:** [core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) (`21,209 B` | `SHA-256: 111C805C...`) and [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py) (`21,800 B` | `SHA-256: 60460DFE...`) remain frozen (`0` edits authorized). `[EXISTING_OPERATOR_SELECTION]`
- **Unchanged Operator Selections & Mandates:**
  - `DEC-06 Option A`: Strict `T2_REMOTE` `SAFE + L=NO`, zero remote writes, remote `/screen` & `/camera` disabled. `[EXISTING_OPERATOR_SELECTION]`
  - `DEC-12 Option A`: Local tamper-evident `logs/audit_stage1b.jsonl` only (`DELEGATED_SAFEST_OPTION_SELECTION`), preserved intact and **NOT** reopened. `[EXISTING_OPERATOR_SELECTION]`
  - `DEC-10A Option A`: Per-volume user-writable `.ultron_trash` + atomic `os.replace()` + `manifest.json` (`§7`). `[EXISTING_OPERATOR_SELECTION]`
  - `DEC-01`..`DEC-03`, `DEC-05`, `DEC-08`, `DEC-09`, `DEC-10B`, `DEC-11A`, `DEC-11B`: Preserved verbatim from [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md). `[EXISTING_OPERATOR_SELECTION]`
  - **Phase 0 `§2.1` Mandatory Dashboard & Transport Controls** ([ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md:35-41](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md#L35-L41)): Mandatory non-configurable baseline requirements (`POST /login` lockout, no `?token=`, `/api/clipboard` & `/api/pc-control` & UAC `.bat` mediation/removal, full `/api/revoke-devices` teardown, mandatory TLS outside `127.0.0.1`).
- **Pending Unratified Decisions (`[OPERATOR_DECISION_PENDING]`):**
  - `DEC-07 EXCLUDED` (`REV7-RAT-03`) remains **proposed and unratified**.
  - `DEC-04` numeric rate limits and `1h` / `7d` TTL values (`REV7-RAT-01`, `REV7-RAT-02`) remain **unapproved proposals**.
  - `DEC-06` optional Category C restrictions (`REV7-RAT-04`) and newly parameterized `REV8` workspace quota thresholds (`§9`) remain **pending operator selection**.
- **No Inferred Readiness or Authorization:** Additional specification precision in `REV8` **does NOT** mark `P1.1`, `P3.x`, or `P4.x` technically ready where runtime OS proof or `[UNRESOLVED_QUESTION]` architectural decisions remain open (`§16`).

---

## 3. `REV7` Independent Review Finding Map

Every `IGR-REV7` finding was independently verified against current repository source and `.venv` (`CPython 3.12.10`, `urllib3 2.8.0`, `httpcore 1.0.9`, `pywin32`, `starlette 1.10.0`) before drafting `REV8`:

| `IGR-REV7` Finding & Severity | Independent Source / API Validation | `REV8` Resolution & Section(s) |
|---|---|---|
| **`REV7-F1`** (`HIGH` — Named Pipe UI lockout, `FILE_FLAG_FIRST_PIPE_INSTANCE` across `4` handles, & same-SID UI RCE) | **Confirmed (`3/3`).** `REV7 §4.1 L48-49` rejected any non-Job, non-AppContainer client, locking out Main UI (`Medium IL`); Win32 `CreateNamedPipeW` fails subsequent instances with `ERROR_ACCESS_DENIED (5)` if `FILE_FLAG_FIRST_PIPE_INSTANCE` is passed beyond instance `0`; same-SID Ed25519 in Main UI cannot prove intent under Main UI RCE. | **Resolved / Bounded in `§§4, 5, 6`:** Splits UI/PEP Control Pipe (`§4`) vs Worker Task Pipe (`§5`), limits `FILE_FLAG_FIRST_PIPE_INSTANCE` strictly to instance `0`, separates process auth vs user auth, and retains Same-SID Main UI RCE explicitly as `[UNRESOLVED_QUESTION]` blocking final `DEC-07` sign-off (`§6`). |
| **`REV7-F2`** (`MEDIUM` — `.ultron_trash` key cross-restart mismatch, TLS SNI pinning adapter, `llm_url` SSRF, & `C:\` quota) | **Confirmed (`4/4` with `.venv` library refinement).** `K_boot` breaks persisted `DEC-10A Opt A` `.ultron_trash/manifest.json` after restart; `urllib3 2.8.0` (`HTTPSConnectionPool(host=ip, assert_hostname=orig_host, server_hostname=orig_host)`) and `httpcore 1.0.9` (`sni_hostname`) natively support SNI+SAN with IP connect, **but** `urllib.request` (`6` actions + `server.py`) and `playwright` (`browser_control.py`) bypass `urllib3`/`httpcore`; `memory/config_manager.py:157` + `core/llm_client.py:42-94` permit arbitrary `llm_url`; `C:\UltronWorkspace` lacked hard quota. | **Resolved in `§§7, 8, 9`:** Adds persistent DPAPI-backed `K_trash_mac` (`§7`), exact `urllib3`/`httpcore` pinned-IP + SNI verification model with `P4.1` validation dependency & `urllib.request`/`playwright` scope (`§8.1`), strict `11434`-only / non-`:8000` `llm_url` checks (`§8.2`), and bounded quota parameters for both multi-volume & `C:\` fallback (`§9`). |
| **`REV7-F3`** (`MEDIUM` — Python/Git AppContainer env vars & `main.py:3327-3336` `daemon=True` startup/quit race) | **Confirmed (`2/2` + additional repo-local `.git` risks).** Beyond the `5` proposed env vars, repo-local `.git/config` (`core.fsmonitor`, `core.hooksPath`), `GIT_CONFIG_PARAMETERS`, `PYTHONSAFEPATH=1`, and `NODE_OPTIONS` remain dangerous without allowlist stripping & CLI `-c` overrides; `main.py:3327-3336` spawns `daemon=True`, allocates `JarvisLive` *after* `ui.wait_for_api_key()` (`ui.py:6630-6632`), and `dashboard/server.py:1166-1216` drops handles to `uvicorn.Server`. | **Resolved in `§§10, 11`:** Defines full Python/Git/Node allowlist env sanitization + CLI `-c` pins with runtime validation dependency (`§10`) and replaces `daemon=True` with `LifecycleCoordinator`, `stop_event`, non-daemon loop ownership, and tracked dual `uvicorn.Server` shutdown (`§11`). |
| **`REV7-F4`** (`LOW` — `REV7 §11` duplicates `workspace_matrix.py`, wrong file counts `11`/`13`, omits `exec()`/`exec_module`) | **Confirmed + Expanded (`43` unique files across `87` active `.py` files).** Independent AST scan across all `87` active non-venv, non-backup `.py` files (`86` runtime/tool + `1` test `tests/test_crypto_foundation.py`) confirms `REV7 §11` missed `actions/self_evolution.py:166,170`, `core/action_loader.py:191,197`, `core/plugin_loader.py:251,257`, `setup.py:29`, and omitted `actions/desktop.py:97` (`exec`/`compile`), alongside duplicating `actions/workspace_matrix.py`. | **Resolved in `§12`:** Replaces merged counts with a `6`-category AST inventory across all **`43`** unique files (`37` OS process, `7` shell exec, `1` dynamic Python exec, `3` dynamic module load, `8` browser/GUI, `13` indirect script helpers) and assigns explicit boundary classifications. |

---

## 4. UI/PEP Control Pipe Architecture (`REV7-F1` §3.1 & §3.2)

*Status: `[PROPOSED_CONTROL]` (`0%` implemented in codebase).*  
**Architectural Rule:** The **UI/PEP Control Pipe** (`Main UI / PEP <-> Broker`) and the **Worker Task Pipe** (`Broker <-> AppContainer Worker`) are completely separate Win32 Named Pipe contracts. They **NEVER** share a pipe name, security descriptor, ACL, or authentication rule.

### 4.1 Distinct Pipe Contract (`Main UI / PEP -> Broker`)

- **Pipe Name:** `\\.\pipe\ultron_ui_control_{boot_nonce}` where `boot_nonce` is `16` bytes (`32` CSPRNG hex chars generated via `secrets.token_hex(16)` at Broker startup). `[PROPOSED_CONTROL]`
- **Flags & Multi-Instance Creation (`FILE_FLAG_FIRST_PIPE_INSTANCE` Corrected):**
  - **Instance `0` (Initial Handle):** Broker creates instance `0` with `FILE_FLAG_FIRST_PIPE_INSTANCE | PIPE_ACCESS_DUPLEX | FILE_FLAG_OVERLAPPED` and `PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT | PIPE_REJECT_REMOTE_CLIENTS`, `nMaxInstances = 4` (`MAX_UI_PIPE_INSTANCES`), and explicit `SECURITY_ATTRIBUTES`. `[PROPOSED_CONTROL]`
  - **Failure on Pre-Existing Name (Squatting Defense):** Under Windows `CreateNamedPipeW`, `FILE_FLAG_FIRST_PIPE_INSTANCE` (`0x00080000`) atomically guarantees **fail-closed rejection (`ERROR_ACCESS_DENIED = 5`)** if any process pre-created or squats `\\.\pipe\ultron_ui_control_{boot_nonce}`. If instance `0` fails for ANY reason, Broker **MUST abort startup**, audit-log `PIPE_SQUAT_OR_COLLISION`, regenerate/exit, and **NEVER** connect to or reuse a pre-existing pipe. `[PROPOSED_CONTROL]`
  - **Subsequent Instances (`1..3`):** Instances `1`, `2`, and `3` omit `FILE_FLAG_FIRST_PIPE_INSTANCE` (which is **invalid** on handles `2..4` and causes `ERROR_ACCESS_DENIED`), retain `PIPE_ACCESS_DUPLEX | FILE_FLAG_OVERLAPPED`, `nMaxInstances = 4`, and the identical `SECURITY_ATTRIBUTES`. Under Win32 semantics, instance `0`'s security descriptor governs the pipe object family, blocking unauthorized processes (`~FILE_CREATE_PIPE_INSTANCE`) from attaching rogue server instances. `[DESIGN_ASSUMPTION]`
  - **Restart / Stale Instance Cleanup:** Unpredictable per-boot `{boot_nonce}` ensures a restarted Broker never collides with a crashing predecessor's pipe while OS kernel closes orphaned handles automatically on Broker death. `[PROPOSED_CONTROL]`
- **DACL, SACL, Integrity & Non-Impersonation:**
  - **Client Identity:** Host Main UI / PEP (`ConfirmationGate`) running at **Medium IL** outside `UltronEphemeralJob` (`0` requirement for Job membership or AppContainer). `[PROPOSED_CONTROL]`
  - **DACL:** `(Broker Owner SID: FILE_ALL_ACCESS)` + `(Authorized UI Caller SID: FILE_GENERIC_READ | FILE_GENERIC_WRITE)` — **NO** `AppContainer Package SID`, **NO** `ALL APPLICATION PACKAGES` (`S-1-15-2-1`), **NO** `Everyone` / `Authenticated Users` / `Low IL` ACE (`0` Worker access!). `[PROPOSED_CONTROL]`
  - **SACL / Integrity:** Explicit **Medium Mandatory Label (`S:(ML;;NW;;;ME)`)** (`NO_WRITE_UP`) so any `Low IL` or `Untrusted IL` / `AppContainer` process is blocked at MIC *before* even reaching DACL evaluation. `[PROPOSED_CONTROL]`
  - **Impersonation:** Broker sets `SECURITY_IDENTIFICATION` QoS and **NEVER calls `ImpersonateNamedPipeClient`**.

### 4.2 Process Authentication vs User Authorization (`§3.1` Requirement)

The Broker **MUST** enforce two independent checks on every UI/PEP Control Pipe message (`[PROPOSED_CONTROL]`):

1. **Process Authentication (Transport Peer Check — Necessary, NOT Sufficient):**
   - Immediately after `ConnectNamedPipe`, Broker calls `GetNamedPipeClientProcessId` -> `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION)` -> verifies:
     - `PID == registered_ui_pid` (recorded when supervisor spawned Main UI / Broker pair),
     - Process token `TokenIsAppContainer == 0` and PID is **NOT** a member of `UltronEphemeralJob`,
     - `QueryFullProcessImageNameW` matches expected executable path, and process creation timestamp (`GetProcessTimes`) matches the supervised launch record (preventing PID reuse).
   - **Critical Security Limit:** Because arbitrary processes running under the **same Windows user SID** as Main UI are NOT blocked from `OpenProcess` or sharing memory/pipes if they run as that user unless OS-account separation is used, **same-SID Windows pipe authentication alone CANNOT stop an already-compromised same-SID process** (`§6`).
2. **User Authorization (Operation-Level Check):**
   - Broker **NEVER** trusts a raw tool request merely because it arrived over the UI Control Pipe from `registered_ui_pid`.
   - Every state-changing dispatch requires a valid `OperationGrant` (`TICKET`) + `ApprovalReceipt` (`HUD` / `ConfirmationGate`) signed under domain-separated boot keys (`§7`) matching canonical arguments, active `boot_nonce`, non-expired `exp_mono`, and unconsumed `(grant_id, nonce)` in Broker's `ReplayCache`.
   - **Remaining Trust Gap:** While this prevents Worker processes, replay attacks, expired grants, and UI/LLM routing bugs (`Bypass` / `Argument Substitution`), it **still cannot defeat arbitrary Python code execution inside the same process/SID holding the approval signing capability (`§6`)**.

---

## 5. Worker Task Pipe Architecture (`REV7-F1` §3.1 & §3.2)

*Status: `[PROPOSED_CONTROL]` (`0%` implemented in codebase).*

### 5.1 Distinct Pipe Contract (`Broker <-> AppContainer Worker`)

- **Pipe Name:** `\\.\pipe\ultron_worker_task_{boot_nonce}_{worker_nonce}` (`128`-bit CSPRNG `boot_nonce` + `128`-bit CSPRNG `worker_nonce` per Worker instance). `[PROPOSED_CONTROL]`
- **Instance Creation Rule (`FILE_FLAG_FIRST_PIPE_INSTANCE`):** Instance `0` uses `FILE_FLAG_FIRST_PIPE_INSTANCE | PIPE_ACCESS_DUPLEX | FILE_FLAG_OVERLAPPED` (`nMaxInstances = 1` per single-worker handle, or `MAX_WORKER_INSTANCES = 4` with `FILE_FLAG_FIRST_PIPE_INSTANCE` strictly on instance `0` ONLY and omitted on instances `1..3`). Failure on instance `0` (`ERROR_ACCESS_DENIED = 5`) aborts Worker spawn (`TerminateJobObject`) and logs `PIPE_SQUAT_OR_COLLISION`. `[PROPOSED_CONTROL]`
- **Client Identity, DACL & SACL (`MIC`):**
  - **Worker Identity:** Ephemeral `AppContainer` (`AppContainer` / `Low` IL) child process created `CREATE_SUSPENDED`, bound to Win32 `UltronEphemeralJob` (`KILL_ON_JOB_CLOSE | ACTIVE_PROCESS | DIE_ON_UNHANDLED_EXCEPTION`) with `PROC_THREAD_ATTRIBUTE_SECURITY_CAPABILITIES` (`0` network capabilities) **before** `ResumeThread`.
  - **DACL:** `(Broker Owner SID: FILE_ALL_ACCESS)` + `(Exact Per-Worker AppContainer Package SID: FILE_GENERIC_READ | FILE_GENERIC_WRITE)`. Strictly **EXCLUDES** `ALL APPLICATION PACKAGES` (`S-1-15-2-1`), `Authenticated Users`, `Everyone`, and the UI Caller SID if different. `[PROPOSED_CONTROL]`
  - **SACL:** Explicit **Low Mandatory Label (`S:(ML;;NW;;;LW)`)** (`NO_WRITE_UP`) permitting that AppContainer client's `CreateFileW` open request to pass MIC so the narrow DACL can authenticate its exact Package SID (`IGR-REV7 §4` verified). `[PROPOSED_CONTROL]`
- **Server-Side Verification & Non-Impersonation:**
  - On `ConnectNamedPipe`, Broker calls `GetNamedPipeClientProcessId` -> queries `GetTokenInformation(TokenIsAppContainer, TokenAppContainerSid, TokenIntegrityLevel)` AND queries `UltronEphemeralJob` (`QueryInformationJobObject(JobObjectBasicProcessIdList)`) verifying:
    1. `PID == spawned_worker_pid` and PID belongs to the live `UltronEphemeralJob`,
    2. `TokenIsAppContainer == 1` and `TokenAppContainerSid == expected_worker_package_sid`,
    3. `TokenIntegrityLevel == SECURITY_MANDATORY_LOW_RID`.
  - Connection closes immediately on mismatch; Broker uses `SECURITY_IDENTIFICATION` QoS and **NEVER** calls `ImpersonateNamedPipeClient`. `[PROPOSED_CONTROL]`
- **Strict Channel Direction & Impersonation Prevention:**
  - Worker is strictly a **task-execution responder**: Broker sends bounded `TaskAssignment` envelopes (`<= 1,048,576 B` 4-byte LE frame, `core/confirm.py:270-283` UCAF depth/node bounds, `5.0s` `CancelIoEx` timeout) and receives `TaskResult` payloads.
  - Worker **CANNOT** submit `OperationGrant`s, request privilege escalation, initiate host tool calls, or connect to `\\.\pipe\ultron_ui_control_{boot_nonce}` (blocked by both Medium-IL SACL and DACL). Any unsolicited request-type frame from Worker immediately drops the pipe and calls `TerminateJobObject`. `[PROPOSED_CONTROL]`

---

## 6. Main UI RCE and Broker Trust Boundary (`REV7-F1` §3.3)

*Status: **`[UNRESOLVED_QUESTION]` — Blocks Final Architectural Sign-Off under a Compromised-UI / Same-SID Threat Model.***

### 6.1 Threat Analysis Under Same-SID Deployment

If the **Main UI process** (hosting PyQt6 HUD, plugin registry loaders, WebSocket bridge, and Gemini Live loop) OR **malicious code executing under the same Windows user SID** is compromised (`Python RCE`):

1. **Same-SID Process Forgery / Control-Pipe Replay:** Any code running under the same Windows user SID can read Operator RAM/DPAPI user secrets (unless OS-account isolated), open `CreateFileW` against a pipe granting that same User SID access, or hijack the Main UI process via `OpenProcess(..., PROCESS_VM_WRITE)` / `WriteProcessMemory`.
2. **Reuse of Active Authenticated Session & `K_boot`:** Because `REV7` keeps `K_boot` / `K_grant` / `K_approval` in the same Windows user security context, arbitrary code execution inside Main UI (or same-SID malware) can inspect process memory, forge valid `OperationGrant`s/`ApprovalReceipt`s, submit arbitrary requests to the Broker, or reuse already-authorized sessions within TTL.
3. **Compromised UI Signing Keys & Ed25519 Limitation:** Putting an Ed25519 private key inside Main UI (even if Broker holds only the public key) **does NOT protect against Main UI RCE** — a compromised Main UI simply signs malicious `OperationGrant`s directly (`"user clicked Approve"` becomes unforgeable only against *Worker*, NOT against *UI*). Even moving the Ed25519 private key into an external same-SID helper process fails if Main UI controls the IPC prompt/approval trigger sent to that helper, because the helper cannot tell whether the request came from a human click or compromised UI code.

### 6.2 Comparative Evaluation: Ed25519 vs Separate Windows Accounts vs User-Presence Boundary

| Security Boundary Option | What It Protects Against | What It CANNOT Protect Against | Architectural Viability & Status |
|---|---|---|---|
| **Option U1: Same-SID Main UI + In-Process/Same-SID Keys** (`Hmac`/`Ed25519`) | Protects **against compromised AppContainer Worker**, Gemini prompt injection, argument tampering, and `T2_REMOTE` unauthorized mutations (`§1`–`§5`). | **Fails against Main UI RCE or arbitrary same-SID local malware**, because attacker shares the OS SID/process boundary and can invoke `sign()` or inject UI events. | **Insufficient** if threat model includes Main UI RCE. `[UNRESOLVED_QUESTION]` |
| **Option U2: Separate Windows Service Account (`Broker`) + Same-SID Main UI Calling User Signer** | Stops Main UI from directly stealing `K_boot` / Broker `OperationGrant` keys from RAM (Broker holds `K_boot` under separate Service SID ACLs). | If Broker still relies on Main UI (`Same-SID`) to *render/report* confirmation clicks (no isolated prompt boundary), compromised Main UI can ask the signer / fake clicks for arbitrary requests! | **Partial Only** — key theft prevented, **user intent still unverified**. `[UNRESOLVED_QUESTION]` |
| **Option U3: Separate Windows Service Account (`Broker`) + Trusted Confirmation UI / Hardware Presence (`Secure Desktop` or Windows Hello `UserConsentVerifier` / Broker-Owned Topmost Desktop Session)** | Broker owns confirmation UI on a separate integrity/UIPI or OS-verified boundary (e.g., Windows Hello / UAC Secure Desktop / isolated UIPI window + Broker-held Ed25519/credential verifier) BEFORE issuing/executing sensitive `CONFIRM_REQUIRED` ops. Compromised Main UI cannot click or auto-sign approval. | Still cannot stop compromised Main UI from corrupting non-confirmed UI display text before submission unless confirmation dialog independently renders exact canonical arguments from Broker (`diff`/`path`/`command`). | **Theoretically Defensible for Broker Isolation**, **unverified on Windows & high UX/architecture impact (`P2.1`/`P3.3`)**. `[UNRESOLVED_QUESTION]` |

**Explicit Sign-Off Boundary:** Because neither an out-of-process UI signer nor same-SID Ed25519 signing prevents forged approvals when a compromised Main UI controls what is presented and signed, **same-SID Main UI RCE vs Broker trust remains an explicit `[UNRESOLVED_QUESTION]`**. Architectural sign-off of `DEC-07` (`REV7-RAT-03`) as a defense against Main UI compromise is **BLOCKED** unless the operator explicitly either:
- **(A)** Defines Stage 1B's threat boundary as **Agent/Tool/Worker/Remote isolation assuming non-compromised local host UI** (`Host T1` trusted), OR
- **(B)** Authorizes a separate architectural specification for a multi-account Broker + isolated Windows confirmation boundary (`Option U3`).

---

## 7. Cryptographic Key Hierarchy and Persistent Manifest Integrity (`REV7-F2` §4.1)

*Status: Stage 1A FROZEN (`core/confirm.py:530-607`); proposed Stage 1B key hierarchy `[PROPOSED_CONTROL]` (`0%` implemented).*

### 7.1 Strict Domain Separation (Zero Key Reuse Across Ephemeral vs Persistent Contexts)

1. **Stage 1A Cryptographic Foundation (`FROZEN`):** [core/confirm.py:530-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L530-L607) defines `ucaf_serialize()`, `hmac_sign(key, canonical_bytes)`, and `hmac_verify(...)` (`MIN_KEY_BYTES = 32`); [core/confirm.py:91, 167, 195, 233](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L91) uses `time.monotonic()` strictly for UI expiry. Stage 1A is **NOT modified** (`0` edits). `[VERIFIED_SOURCE_FACT]`
2. **Ephemeral Boot-Scoped Root (`K_boot` — RAM Only, Never Persisted):**
   - Generated at host Broker startup via `secrets.token_bytes(32)`. Wiped on shutdown/crash (`0` disk storage, `0` Worker access).
   - **HKDF-SHA256 (`RFC 5869`) Subkeys (`salt = boot_nonce_bytes`):**
     - `K_grant = HKDF(..., info=b"ultron.stage1b.eng05.operation_grant.v1")` -> authenticates Broker `OperationGrant` (`TICKET`, `time.monotonic()` TTL `<=120s`, single-use `ReplayCache`).
     - `K_manifest_ephemeral = HKDF(..., info=b"ultron.stage1b.eng05.composite_manifest.v1")` -> authenticates **`P3.4` in-session composite `SubactionSlot` `MANIFEST`** (renamed distinctly from disk trash!).
     - `K_approval = HKDF(..., info=b"ultron.stage1b.eng05.hud_approval.v1")` -> authenticates `CONFIRM_REQUIRED` HUD receipts (`EXPIRY` bound to `boot_nonce`).
3. **Dedicated Dashboard Ephemeral Key (`K_dash` — Process RAM Only):**
   - `K_dash = HKDF-SHA256(ikm=secrets.token_bytes(32), salt=boot_nonce_bytes, info=b"ultron.stage1b.dashboard.ws_ticket.v1")` (or derived from separate dashboard secret, wiped in `DashboardServer.shutdown()`, `0` overlap with `OperationGrant` or disk manifests). `[PROPOSED_CONTROL]`
4. **Dedicated Persistent Trash Manifest Key (`K_trash_mac` — Separate Long-Lived Root for `DEC-10A Option A`):**
   - **Invariant:** `K_trash_mac` is **NEVER** derived from boot-scoped `K_boot`, so normal restarts cleanly verify previously quarantined `.ultron_trash/manifest.json` files without weakening single-boot `OperationGrant` isolation! `[PROPOSED_CONTROL]`

### 7.2 `DEC-10A Option A` Persistent `.ultron_trash/manifest.json` Security Lifecycle

- **Key Generation & Protected Storage:**
  - Generated once on first quarantine initialization using `secrets.token_bytes(32)` (`256`-bit CSPRNG, `kid = "v1_<8hex>"`).
  - Sealed on Windows using **DPAPI (`CryptProtectData`)** with optional application entropy `"ultron.stage1b.trash_manifest.v1"` (`CRYPTPROTECT_LOCAL_MACHINE` **FORBIDDEN** — bound strictly to current **Operator User SID** or dedicated **Broker Service SID** when multi-account Broker is used).
  - Stored at **`%LOCALAPPDATA%\Ultron\keys\trash_manifest.key.dpapi`** with explicit `icacls /inheritance:r`: **Owner = Operator/Broker SID**, ACEs granting `(Owner/Broker SID: Read/Write)` ONLY, and explicit **`DENY Read/Write/Execute` for Worker AppContainer SID** (`0` key exposure in `<Workspace>`, `0` Worker readability). `[PROPOSED_CONTROL]`
- **Manifest Structure, Hashing & Key Rotation:**
  - Each `.ultron_trash/manifest.json` (both `%LOCALAPPDATA%\Ultron\.ultron_trash` on `C:\` and `<SecondaryVolume>\UltronWorkspace\.ultron_trash`) uses schema `{ "schema": 1, "kid": "...", "seq": <int>, "entries": [...], "payload_hashes": {...}, "hmac_sha256": "<hex>" }` where `hmac_sha256` is computed via `core/confirm.py:hmac_sign(K_trash_mac, ucaf_serialize(manifest_body))` (Stage 1A unchanged!). `[PROPOSED_CONTROL]`
  - **Rotation:** Manual/scheduled rotation writes `"kid_new"`, re-signs active manifests across mounted `.ultron_trash` volumes atomically (`temp + os.fsync + os.replace`), verifies `"kid_new"`, and keeps previous DPAPI blob encrypted solely long enough for rollover (`<=1` generation) before secure unlink; `seq` monotonically increments per commit.
- **Startup Recovery & Interrupted Atomic Update:**
  - Write path: write `manifest.json.tmp.<uuid>` -> `flush()` + `os.fsync()` -> `os.replace(tmp, manifest.json)` (`memory/config_manager.py:33-57` pattern).
  - **Normal Restart:** Broker unseals `K_trash_mac` via `CryptUnprotectData`, verifies `manifest.json` signature (`hmac_verify`) and checks quarantined item paths + SHA-256 digests before `undo` / `restore` / `purge` (`DEC-10B`).
  - **Interrupted Update Crash Recovery:** On startup, if stale `manifest.json.tmp.*` exists alongside valid `manifest.json`, verify `manifest.json` (`seq N`) and any complete temp file (`seq N+1`); discard incomplete/unauthenticated `.tmp` artifacts and reconcile unindexed files in `.ultron_trash/blobs/` into an explicit `UNTRACKED_ORPHAN` quarantine state (never auto-restored!).
- **Fail-Closed Error Policy (`[PROPOSED_CONTROL]`):**
  - If `trash_manifest.key.dpapi` is **missing, corrupted, or fails DPAPI unseal**: **FAIL CLOSED** — block automated `undo`/`restore`/`purge_quarantine`, preserve all quarantined blobs untouched on disk, emit `CRITICAL` audit event `TRASH_KEY_UNAVAILABLE`, and require explicit local `T1` operator recovery.
  - If `manifest.json` **fails `hmac_verify`**: **FAIL CLOSED** (`QUARANTINE_TAMPER_OR_CORRUPT`) — refuse automatic restoration (preventing symlink/path-substitution attack via modified manifest JSON!), alert user on HUD, and require manual `T1` inspection. **NEVER** parse or honor unauthenticated `manifest.json` targets.

---

## 8. DNS-Pinned TLS and Endpoint Validation (`REV7-F2` §§4.2–4.3)

*Status: `[PROPOSED_CONTROL]` with `.venv` transport verification facts (`[VERIFIED_SOURCE_FACT]`) and explicit `[UNRESOLVED_QUESTION]` validation boundary.*

### 8.1 DNS-Pinned TLS Architecture & Actual `.venv` HTTP Stack Audit

- **Actual Codebase HTTP Clients (`[VERIFIED_SOURCE_FACT]`):**
  - `.venv` (`CPython 3.12.10`) ships `urllib3 2.8.0`, `requests 2.34.2`, `httpx 0.28.1`, `httpcore 1.0.9`, `aiohttp 3.14.5`, and `playwright`.
  - Current active repository modules use:
    - **`requests` (`13` active modules):** `actions/bounty_hunter.py`, `actions/cloud_watchtower.py`, `actions/drone_swarm.py`, `actions/iot_overlord.py`, `actions/meeting_scribe.py`, `actions/network_auditor.py`, `actions/network_scanner.py`, `actions/sentry_protocol.py`, `actions/web_autopilot.py`, `actions/youtube_video.py`, `core/llm_client.py`, `core/telegram_bot.py`, `core/tts.py`.
    - **`urllib.request` (`7` active modules):** `actions/desktop.py`, `actions/file_controller.py`, `actions/game_updater.py`, `actions/video_player.py`, `actions/weather_report.py`, `actions/youtube_video.py`, `dashboard/server.py`.
    - **`playwright` (`1` module):** `actions/browser_control.py:481` (`async_playwright`).
    - **`httpcore` / `httpx` directly:** `0` active modules today.
- **How Host Proxy Must Enforce SSRF + DNS Pinning (`[PROPOSED_CONTROL]`):**
  1. **URL Pre-Parse:** Permit `http` / `https` schemes ONLY; strip/reject embedded `userinfo` (`user:pass@`), fragments, malformed ports, non-ASCII control chars. Normalize IP literals (`ipaddress.ip_address`) after rejecting obfuscated decimal/octal/hex integer representations (`0x7f000001`, `0177.0.0.1`, `2130706433`) and unwrapping IPv4-mapped IPv6 (`::ffff:127.0.0.1` -> `127.0.0.1`).
  2. **Single-Shot DNS Resolution (`0` Second Lookup):** Resolve `socket.getaddrinfo(host, port, family=socket.AF_UNSPEC, type=socket.SOCK_STREAM)` **once** in Host Proxy. Fail closed on empty/error DNS result. Reject the entire request if **ANY** returned IPv4 or IPv6 address matches blocked ranges: loopback (`127.0.0.0/8`, `::1/128`), unspecified (`0.0.0.0/8`, `::/128`), RFC1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), CGNAT (`100.64.0.0/10`), link-local / Cloud IMDS (`169.254.0.0/16`, `fe80::/10`), IPv6 ULA (`fc00::/7`), or multicast (`224.0.0.0/4`, `ff00::/8`).
  3. **Select & Connect Directly to Pinned IP (IPv4 & IPv6 Consistent):** Format IPv6 address in brackets `[addr]` for HTTP `Authority` / pool connection while passing `Host: {orig_host}` (or `{orig_host}:{port}` if non-default) header explicitly. Disable environment proxies (`proxies={}` / `trust_env=False`) so `HTTP_PROXY`/`HTTPS_PROXY` cannot route around IP validation.
  4. **Strict Redirect Re-Validation:** Pass `allow_redirects=False` (`requests`) / `follow_redirects=False` (`httpx`) on every call. Manually follow up to `<= 5` `301/302/303/307/308` hops, resolving relative `Location` headers and executing Steps `1–3` from scratch on every hop target (`302 -> http://127.0.0.1:8000` rejected immediately).
- **Verified `.venv` Transport Feasibility (`urllib3` & `httpcore`) vs Technical Validation Boundary:**
  - **What `.venv` Source Inspection Confirms (`[VERIFIED_SOURCE_FACT]`):**
    - In `.venv` **`urllib3 2.8.0`** (`urllib3.connection.HTTPSConnection.connect()` -> `_ssl_wrap_socket_and_match_hostname()`), passing `host=pinned_ip` for TCP `_new_conn()` alongside explicit `server_hostname=orig_host` (sent in TLS ClientHello SNI) AND `assert_hostname=orig_host` (`_match_hostname(..., hostname_checks_common_name=False)` strictly checks certificate SANs against `orig_host`!) **avoids a second DNS lookup inside `urllib3` while preserving both TLS SNI and SAN verification**. (Using standard `requests.get(https_url)` *without* replacing DNS connection resolution resolves DNS a second time inside `socket.create_connection`, enabling TOCTOU DNS rebinding.)
    - In `.venv` **`httpcore 1.0.9`** (`httpcore._sync.connection.HTTPConnection._connect()` -> `SyncStream.start_tls()`), TCP opens to `self._origin.host`, and `request.extensions.get("sni_hostname")` overrides `server_hostname` in `ssl_context.wrap_socket(sock, server_hostname=...)` (performing SNI + hostname check when `ssl_context.check_hostname=True`), OR a custom `httpcore.NetworkBackend` subclass intercepts `connect_tcp(host, port, ...)` to pin the pre-validated IP while keeping original `Origin` intact.
  - **Mandatory Constraints & Separate Validation Dependency (`[UNRESOLVED_QUESTION]`):**
    - Connecting by bare IP with standard HTTP libraries *without* explicit `server_hostname` + `assert_hostname` breaks SNI routing and fails SAN checks! Conversely, DNS pinning alone does not prevent bad certificates if `CERT_NONE` or `assert_hostname=False` were ever passed (`forbidden`).
    - All `urllib.request` callers (`7` active modules above) **cannot** safely reuse `requests`/`urllib3` pooling without custom `HTTPSHandler` subclassing and **MUST migrate to one centralized `HostProxyHttpClient`** in `P4.1`.
    - `actions/browser_control.py` (`playwright` Chromium) resolves DNS natively inside Chromium's network stack and ignores Python `urllib3`/`httpcore` adapters; Chromium SSRF prevention requires an explicit local validating proxy or CDP request interception (`Request.all_headers()` / route validation) verified separately.
    - Exact implementation & test verification of the centralized `urllib3`/`httpcore` pinned-IP + SNI adapter across IPv4, IPv6 `[::]`, HTTP/2 ALPN, and SAN wildcards is flagged as a **dedicated `P4.1` implementation & validation task** (`0` runtime tests executed here).

### 8.2 Strict `llm_url` and Local Endpoint Restrictions (`memory/config_manager.py:157`)

- **Verified Baseline Fact (`[VERIFIED_SOURCE_FACT]`):** [memory/config_manager.py:156-166](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py#L156-L166) stores `"ollama": ("llm_url", "http://localhost:11434")`, editable via `save_ai_provider(..., base_url=...)` (`L184-189`) without URL validation; [core/llm_client.py:42-96, 159](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L42-L96) interpolates `f"{url}/api/tags"` (Ollama) or `f"{url}/v1/models"` (`openai`/LM Studio default `localhost:1234`) into plain `requests.get`/`requests.post` (which follow redirects and honor system env proxies by default!).
- **Strict Target Validation Rules (`[PROPOSED_CONTROL]`):**
  1. **User/LLM-Supplied Web Tools (`web_search`, `web_autopilot`, `download`, `cloud_watchtower`, etc.):** Unconditionally block ALL loopback, private, link-local, and local service ports — **including `:8000`, `:8001` (`DashboardServer`), `:11434` (`Ollama`), and `:1234`**.
  2. **`ollama` `llm_url` Allowlist (`memory/config_manager.py:157` & `core/llm_client.py`):**
     - **Scheme:** `http` ONLY (`file://`, `https://`, `ftp://` rejected unless operator explicitly configures TLS cert pinning; remote `http://` disallowed).
     - **Host:** Canonical parsed `hostname` MUST be strictly in `{"localhost", "127.0.0.1", "::1"}` (bracketed `[::1]` in URL) — reject empty host, `@` userinfo, hex/octal/decimal IP tricks (`0177.0.0.1`, `2130706433`), `0.0.0.0`, `::ffff:127.0.0.1`, path/query/fragment, AND verify `getaddrinfo("localhost")` returns ONLY `127.0.0.1` / `::1`.
     - **Port:** Explicitly **`11434` ONLY** (`default` if omitted is `11434`). Explicitly **BLOCK `:8000` and `:8001`** (`DashboardServer` primary & alias ports) and all other ports so config tampering (`llm_url = "http://localhost:8000/api/pc-control"`) cannot SSRF the Dashboard!
     - **Redirects & Proxies:** Enforce `allow_redirects=False` and `proxies={}` (`Session.trust_env = False`) on every `core/llm_client.py` request so neither local HTTP redirects nor `HTTP_PROXY` env vars divert Ollama traffic.
     - *(If operator selects `llm_provider = "openai"` local server e.g. LM Studio `L15`, require explicit loopback host + fixed non-Dashboard port allowlist excluding `8000`/`8001`.)*

---

## 9. Workspace Quota and Filesystem Protection (`REV7-F2` §4.4)

*Status: All numeric thresholds below are **`[PROPOSED_CONTROL]` / `[OPERATOR_DECISION_PENDING]`** (zero approved quota figures exist yet).*

| Quota / Control Dimension | Multi-Volume Workspace (`<SecondaryFixedNTFS>\UltronWorkspace`) | Single-Volume Fallback (`%SystemDrive%\UltronWorkspace`) | Enforcement & Exhaustion Rule (`[PROPOSED_CONTROL]`) |
|---|---|---|---|
| **Maximum Total Bytes** | Proposed **`10 GiB`** (`10,737,418,240 B`) | Tighter proposed **`4 GiB`** (`4,294,967,808 B`) **AND** fail-closed minimum OS free-space floor (`max(15 GiB, 15% of volume)` remaining after write) | Prevents single-volume `C:\` exhaustion (`INVAR-06`). Exceeded -> abort write (`QUOTA_EXCEEDED`). |
| **Per-File Size Limit** | Proposed **`256 MiB`** (raw file write) / **`128 MiB`** (archive member) | Proposed **`256 MiB`** / **`128 MiB`** | Checked before staging/download `Content-Length` or stream byte counter. |
| **Temporary-File Accounting** | `<Workspace>\.worker_tmp` bytes **counted inside workspace quota** | `<Workspace>\.worker_tmp` bytes **counted inside workspace quota** | Clean orphaned `.tmp` >1h on startup; no silent fallback to host `%TEMP%` or `%USERPROFILE%`. |
| **Archive Extraction Limits** | Total uncompressed `<= 512 MiB`, members `<= 5,000`, depth `<= 16`, compression ratio `<= 20:1`, `tarfile(filter="data")` | Same limits, plus checked against remaining workspace quota & OS headroom | Reject symlinks, hardlinks (`nNumberOfLinks > 1`), `..` traversal, and ADS (`:`). Pre-abort cleans staged target dir. |
| **Concurrent Write Accounting** | In-process/Broker `QuotaLedger` (`threading.Lock`) reserving `reserved_bytes += expected_max` before dispatch and committing actual delta post-close | Same atomic pre-reservation lock | Eliminates TOCTOU race where 4 concurrent Worker/download jobs overrun quota simultaneously. |
| **Host SQLite & `-wal`/`-shm` Accounting** | Stored in Host `%LOCALAPPDATA%\Ultron\data\` (`0` Worker access); separate proposed DB/WAL ceiling **`512 MiB`** + `WAL` checkpoint at `64 MiB` | Same Host `%LOCALAPPDATA%\Ultron\data\` isolation & **`512 MiB`** ceiling | Host DBs never count as Worker-writable space; WAL bloat triggers `PRAGMA wal_checkpoint(TRUNCATE)`. |
| **`.ultron_trash` (`DEC-10A Opt A`) Interaction** | Per-volume `.ultron_trash` moves count against shared volume cap (`workspace + .ultron_trash <= 15 GiB` proposed) | Counts against tighter single-volume cap (`workspace + .ultron_trash <= 6 GiB` proposed) + OS headroom floor | **Under `DEC-10B Opt A` (`[OPERATOR_DECISION_PENDING]`):** if `.ultron_trash` hits cap, **block further destructive quarantine/writes** (`TRASH_QUOTA_FULL`) and prompt user for manual `purge_quarantine` — **NEVER** silently auto-delete unless operator selects `DEC-10B Opt B`! |
| **Exhaustion & Failure Cleanup** | Delete partial `.tmp` file inside transaction `finally:` block, release reservation, return `QUOTA_EXCEEDED` | Same fail-closed rollback; **zero silent fallback** to unguarded paths (`Desktop`, `TEMP`, `D:\Ultron-KrnkReddy-Agent\`) | Preserves atomic state (`INVAR-05`, `ENG-04`). |

---

## 10. Worker Runtime Hardening (`REV7-F3` §5.1)

*Status: `[PROPOSED_CONTROL]` — explicitly acknowledging that **environment variables alone DO NOT constitute a security sandbox** (in-process Worker Python/Node code can overwrite `os.environ` or `sys.path` unless contained by AppContainer + NTFS ACLs + Win32 Job).*

1. **Exact Evaluation of the `5` `IGR-REV7` Proposed Environment Variables on Windows:**
   - `PYTHONDONTWRITEBYTECODE=1`: Stops Python importing workspace/stdlib modules from attempting to write `__pycache__/*.pyc` files (prevents noisy `PermissionError` or unwanted cache creation when `.venv` / stdlib is `RX`-only). `[DESIGN_ASSUMPTION]`
   - `PYTHONNOUSERSITE=1`: Prevents CPython from adding `%APPDATA%\Python\Python3xx\site-packages` to `sys.path` (`0` user-site hijacking).
   - `GIT_CONFIG_NOSYSTEM=1`: Suppresses `Program Files\Git\etc\gitconfig` reads.
   - `GIT_CONFIG_GLOBAL=NUL`: Redirects global user gitconfig to Windows `NUL` instead of `%USERPROFILE%\.gitconfig` / `%XDG_CONFIG_HOME%\git\config`. *(Runtime Dependency `[UNRESOLVED_QUESTION]`: verify on target Windows 10/11 build whether `git.exe` inside a zero-capability `AppContainer` can open `\\.\NUL` cleanly; if blocked by AppContainer device ACLs, substitute an empty read-only `RX` dummy `empty.gitconfig` file path.)*
   - `GIT_TERMINAL_PROMPT=0`: Forces `git` to fail immediately rather than hang waiting for interactive terminal credentials.
2. **Additional Mandatory Worker Environment & CLI Hardening Beyond the `5` Env Vars (`[PROPOSED_CONTROL]`):**
   - **Environment Allowlist (Zero Inheritance):** Build Worker `env` from scratch using an explicit allowlist ONLY (`SYSTEMROOT`, `WINDIR`, strict sanitized `PATH` = `C:\Windows\System32` + explicit Python/Git/Node `bin` dirs, `TEMP`/`TMP`/`HOME`/`USERPROFILE` = `<Workspace>\.worker_tmp`, `COMSPEC` omitted unless needed). **Strip** all API keys, `PYTHONPATH`, `PYTHONHOME`, `PYTHONSTARTUP`, `PYTHONWARNINGS`, `PIP_*`, `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY`, `NO_PROXY`, `NODE_OPTIONS`, `NODE_PATH`, `NPM_CONFIG_*`, `GIT_CONFIG_PARAMETERS`, `GIT_CONFIG_COUNT`, `GIT_SSH_COMMAND`, `GIT_EXEC_PATH`.
   - **Python Path Pinning:** Add **`PYTHONSAFEPATH=1`** (supported in Python `3.11+` and repo `.venv` `3.12.10` / host `3.15.2`) so Python never prepends cwd/script directory (`""`) to `sys.path[0]`, blocking shadowed `json.py` / `ssl.py` import hijacking inside external repos!
   - **Repo-Local `.git/config` & Credential Helper Threat (`CRITICAL`):** Even with `GIT_CONFIG_NOSYSTEM=1` and `GIT_CONFIG_GLOBAL=NUL`, **`git` still reads `<repo>/.git/config` and `<repo>/.git/hooks/`**, which in an external repository can define malicious `core.fsmonitor`, `core.sshCommand`, `credential.helper`, or hook scripts that spawn local binaries! Therefore:
     - Set `GCM_INTERACTIVE=never`, `GIT_ASKPASS=""`, `SSH_ASKPASS=""`.
     - Invoke `git` solely with explicit high-precedence CLI flags: `git -c credential.helper= -c core.hooksPath= -c core.fsmonitor=false -c core.autocrlf=false -c protocol.file.allow=never ...`.
     - Untrusted/non-approved `.git` directories remain blocked (`PROHIB-04`); `git_sentinel` accesses ONLY explicit `authorized_external_repos` under `Broker`/`Worker` mediation (`0` remote transport).
   - **Node Isolation & Working Directory:** Strip `NODE_OPTIONS` (`--require`, `--import`) and disable npm lifecycle scripts (`npm_config_ignore_scripts=true` + package managers excluded); always pass explicit `lpCurrentDirectory = <specific_workspace_subdir>` and `CREATE_NO_WINDOW | DETACHED_PROCESS` as appropriate under `UltronEphemeralJob`.

---

## 11. Process Startup and Shutdown Lifecycle (`REV7-F3` §5.2)

### 11.1 Verified Baseline Lifecycle Defects (`[VERIFIED_SOURCE_FACT]`)

Inspection of [main.py:3058-3071, 3324-3339](file:///D:/Ultron-KrnkReddy-Agent/main.py#L3324-L3339), [ui.py:6429-6445, 6630-6632](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L6429-L6445), and [dashboard/server.py:1166-1216](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L1166-L1216) confirms why `REV7 §10 L172`'s `QApplication.aboutToQuit -> ultron.request_shutdown()` assumption breaks cleanly:
1. `main.py:3325` constructs `ui = JarvisUI(...)`; `L3335` starts `threading.Thread(target=runner, daemon=True)`; `L3336` blocks Qt on `ui.root.mainloop()` (`self._app.exec()`).
2. Inside `runner()` (`main.py:3327-3331`), `ui.wait_for_api_key()` loops `while not self._win._ready: time.sleep(0.1)` (`ui.py:6630-6632`), **and `ultron = JarvisLive(ui)` (`L3329`) is NOT constructed until AFTER `wait_for_api_key()` returns!** Closing Qt while on the onboarding/API-key screen triggers `aboutToQuit` when `ultron` does not exist yet!
3. `daemon=True` (`L3335`) causes Python to tear down the interpreter immediately once `self._app.exec()` returns, truncating any asynchronous cleanup unless joined.
4. In `dashboard/server.py:1180, 1203, 1214`, `uvicorn.Server(cfg)` instances (both primary `:8000` and alias `_serve_alias()` `:8001`) are local variables inside `serve()`/`_serve_alias()` rather than stored attributes, so `DashboardServer` currently holds no server handle to set `should_exit = True` on!

### 11.2 Required Target Ownership & Ordered Shutdown Design (`[PROPOSED_CONTROL]`)

| Phase | Owner / Thread | Concrete Behavior & Guarantee |
|---|---|---|
| **1. Pre-Init Single-Instance** | Main Thread (`main.py`) | Acquire Win32 mutex `Local\UltronDashboardSingleInstance` (`CreateMutexW`, exit cleanly on `ERROR_ALREADY_EXISTS = 183`; POSIX `fcntl.flock`) **before** Qt/Dashboard objects exist. |
| **2. Shutdown Owner Creation First** | Main Thread (`main.py`) | Construct **`LifecycleCoordinator`** (`stop_event = threading.Event()`, `loop_ready = threading.Event()`, tracked `dashboard_server = None`, tracked `broker_supervisor = None`) **BEFORE** starting worker thread or `self._app.exec()`. Connect `QApplication.aboutToQuit.connect(coordinator.request_shutdown)` immediately. |
| **3. Non-Daemon Runner Thread** | Worker Thread (`daemon=False`) | `runner(coordinator)` polls `ui.wait_for_api_key(stop_event)` (breaks out immediately without constructing `JarvisLive` if `stop_event.is_set()`!). Once ready, creates `asyncio` loop, publishes `coordinator.set_loop(loop)`, constructs `JarvisLive` / `DashboardServer` / `BrokerSupervisor` under coordinator lock, checking `stop_event` again before server bind. |
| **4. Server & Task Tracking** | `DashboardServer` (Asyncio Loop) | Store `self._loop = asyncio.get_running_loop()`, `self._primary_server = uvicorn.Server(cfg)`, `self._alias_server = uvicorn.Server(alias_cfg)` (when TLS enabled), `self._alias_task`, `self._reaper_task`, `self._cmd_task`. Assert `WEB_CONCURRENCY == 1` & `workers=1`. |
| **5. Idempotent Shutdown Sequence** | Main Thread -> Asyncio Thread | On `aboutToQuit` (or `SIGINT`/`SIGTERM`), `coordinator.request_shutdown()` sets `stop_event`, and if `loop` is active, schedules `asyncio.run_coroutine_threadsafe(coordinator.async_shutdown(), loop)` (`max_budget = 5.0s`), then executes **`runner_thread.join(timeout=6.0)`** cleanly! |
| **6. Bounded Drain & Cleanup (`async_shutdown`)** | Asyncio Loop | **(a)** `BrokerSupervisor.terminate_all()` calls `TerminateJobObject` + `CloseHandle` on `UltronEphemeralJob` & cancels pending pipe I/O (`CancelIoEx`); **(b)** Mark all `_ws_registry` sockets closing, cancel `_reaper_task` gracefully, run bounded `asyncio.gather(*(asyncio.wait_for(ws.close(4001), 2.0) for ...))`; **(c)** Set `should_exit = True` on **BOTH** `_primary_server` and `_alias_server`, await tasks (`<= 2.0s`), cancel `_process_dashboard_commands`; **(d)** Zero/clear RAM keys (`K_boot`, `K_*`, `_tokens`, `_device_sessions`); **(e)** `loop.shutdown_asyncgens()` + `loop.close()`. |
| **7. Crash Fallback** | OS Kernel | If main process crashes (`SIGKILL` / unhandled SEH), Windows automatically destroys `KILL_ON_JOB_CLOSE` `UltronEphemeralJob` children, closes Named Pipe handles (destroying `{boot_nonce}` pipes), and releases `Local\UltronDashboardSingleInstance`. |

---

## 12. Complete Process and Dynamic-Execution Inventory (`REV7-F4` Reconciliation)

*Status: `[VERIFIED_SOURCE_FACT]` across all **`87`** active repository `.py` files (`86` non-test files across `<root>` [`3`], `actions/` [`54`], `config/` [`1`], `core/` [`20`], `dashboard/` [`2`], `memory/` [`4`], `plugins/` [`2`], plus `1` test `tests/test_crypto_foundation.py`; excluding `.venv/` and `safety_patch_backups/`).*

### 12.1 Reconciliation of `REV7 §11` Counting & Duplication Defects

- **Actual Verified Total:** **`43` unique active `.py` files** contain AST-verified process, shell, dynamic-code, dynamic-import, browser/GUI, or indirect-OS-script execution calls — **NOT** `39`! Specifically:
  - `REV7 §11` missed **`4` files**: [actions/self_evolution.py](file:///D:/Ultron-KrnkReddy-Agent/actions/self_evolution.py) (`importlib.util.spec_from_file_location`/`exec_module`), [core/action_loader.py](file:///D:/Ultron-KrnkReddy-Agent/core/action_loader.py) (`spec_from_file_location`/`exec_module`), [core/plugin_loader.py](file:///D:/Ultron-KrnkReddy-Agent/core/plugin_loader.py) (`spec_from_file_location`/`exec_module`), and [setup.py](file:///D:/Ultron-KrnkReddy-Agent/setup.py) (`subprocess.run` installer bootstrapper).
  - `REV7 §11` duplicated `actions/workspace_matrix.py` across Row 4 (`L184`) and Row 5 (`L185`), labeled Row 5 as `(11 files)` while listing `10` distinct files (including `ui.py`), labeled Row 6 as `(13 action files)` while listing `15`, and omitted `actions/desktop.py:97` (`exec(compile(...))`).
  - `REV7 §11`'s `271` pattern-hit sum merged distinct mechanisms (raw regex substrings + subprocess calls) into a single number. Below, `REV8` strictly separates the **6 execution categories**.

### 12.2 AST-Verified Category Counts (Non-Merged Raw Category Sums vs Deduplicated Union)

1. **OS Process Creation (`37` unique files | `235` AST calls — `subprocess.Popen/run/call/check_output`):**  
   `actions/` (`30`), `core/` (`4`: `installer.py`, `llm_client.py`, `tts.py`, `wake_word.py`), `dashboard/server.py` (`1`), `ui.py` (`1`), `setup.py` (`1`).
2. **Shell Command Execution (`7` unique files | `12` AST calls — `shell=True` or `os.system`):**  
   `actions/computer_settings.py` (`L199, 228`), `actions/dev_agent.py` (`L285`), `actions/macro_protocol.py` (`L97, 261`), `actions/open_app.py` (`L84, 97`), `actions/war_room.py` (`L151`), `actions/workspace_matrix.py` (`L349, 352`), `dashboard/server.py` (`L185 shell=True`, `L1103 os.system`).
3. **Dynamic Python Code Execution (`1` unique file | `2` AST calls — `exec` + `compile`):**  
   `actions/desktop.py:97` (`exec(compile(code, "<jarvis_desktop>", "exec"), sandbox)`).
4. **Dynamic Module Loading (`3` unique files | `6` AST calls — `spec_from_file_location` + `exec_module`):**  
   `actions/self_evolution.py:166, 170`, `core/action_loader.py:191, 197`, `core/plugin_loader.py:251, 257`.
5. **Browser or GUI Launch (`8` unique files | `12` AST calls — `webbrowser`, `os.startfile`, `async_playwright`, `ShellExecuteW`):**  
   `actions/browser_control.py` (`L426 os.startfile`, `L437 webbrowser.open`, `L481 async_playwright`), `actions/send_message.py` (`L120`), `actions/system_utility.py` (`L162 os.startfile`), `actions/video_player.py` (`L257`), `actions/weather_report.py` (`L25`), `actions/web_autopilot.py` (`L308`), `actions/workspace_matrix.py` (`L388, 464`), `dashboard/server.py` (`L204 ShellExecuteW("runas")`).
6. **Indirect Child-Process / OS Scripting Helpers (`13` unique files | `39` AST calls — `wscript.exe`/`.vbs`, `.bat`, `powershell`, `schtasks`, `osascript`, `xdotool`):**  
   `ui.py:4346` (`wscript.exe` executing `.vbs`), `dashboard/server.py:131, 252` (PowerShell / `osascript` + `.bat` `L172`), `actions/chronos_predictive.py:66, 75`, `actions/computer_control.py:264, 279, 300`, `actions/computer_settings.py` (`16` calls), `actions/desktop.py:182, 271`, `actions/game_updater.py:637, 815, 882, 909`, `actions/media_controller.py:72`, `actions/process_manager.py:136`, `actions/reminder.py:183`, `actions/system_utility.py:67`, `actions/workspace_matrix.py:249, 270, 352`, `actions/workspace_recall.py:192, 201`.

### 12.3 Complete `43`-File Classification Table (Zero Overlap Duplicates, Explicit Boundary Rationale)

| Module (`43` Unique Files) | Verified Execution Category(s) & Key Line Refs `[VERIFIED_SOURCE_FACT]` | Target Boundary (`[PROPOSED_CONTROL]`) | Explicit Rationale |
|---|---|---|---|
| **`actions/code_helper.py`** | Cat `1` (`L226`) | **Worker** *(AI calls split to **Host Proxy**)* | Offline script runs in AppContainer (`RX` Python/Node only; shells `bash`/`powershell` blocked); Gemini calls proxy via Host. |
| **`actions/dev_agent.py`** | Cat `1` (`L249, 263, 305, 343`), Cat `2` (`L285` `shell=True`) | **Worker** *(excl. `L263 pip` & `L285 code`)* | Only local test/script steps inside authorized workspace belong in Worker; `pip install` & VSCode IDE launch stay **Excluded**. |
| **`actions/file_processor.py`** | Cat `1` (`L468, 595-708`) | **Worker** *(AI calls split to **Host Proxy**)* | Python/ffmpeg/pdftoppm/tesseract run networkless inside Worker ACLs with quota; AI explain uses Host Proxy. |
| **`actions/git_sentinel.py`** | Cat `1` (`L28`) | **Worker** *(external repos only)* | Local read/commit git CLI runs in Worker (`§10` `-c` overrides); `_BASE_DIR` `L49` fallback & remote sync **Excluded**. |
| **`actions/browser_control.py`** | Cat `1` (`L326-430`), Cat `5` (`L426, 437, 481`) | **Host Proxy** (`T1` / `DEC-06` read-only) | Requires Chromium/network & OS desktop; must enforce Host URL/redirect/loopback validation (`§8.1`). |
| **`actions/send_message.py`** | Cat `1` (`L81, 86, 100`), Cat `5` (`L120`) | **Host Proxy / Host `T1`** | Messaging/web handoff requires OS browser/IPC & confirmation; **Blocked** on `T2_REMOTE` (`DEC-06 Opt A`). |
| **`actions/video_player.py`** | Cat `5` (`L257`) | **Host Proxy / Host `T1`** | Uses `urllib` + `webbrowser.open`; URL check via `HostProxyHttpClient`, local browser launch `T1` only (`Cat A`). |
| **`actions/weather_report.py`** | Cat `5` (`L25`) | **Host Proxy** (`SAFE + L=NO`) | Read-only forecast query (`HostProxyHttpClient`), optional local browser launch gated to `T1`. |
| **`actions/web_autopilot.py`** | Cat `5` (`L308`) | **Host Proxy** | Outbound web fetch/scrape must route through SSRF DNS-pinned client (`§8.1`); local open gated to `T1`. |
| **`actions/iot_overlord.py`** | Cat `1` (`L154, 157, 160`) | **Host Proxy / Host `T1`** (`Cat A` remote block) | Local network/ARP/subnet device calls cannot run inside zero-network AppContainer; `T1`-only under `DEC-06 Opt A`. |
| **`actions/network_auditor.py`** | Cat `1` (`L125, 147, 166, 602-624`) | **Host Proxy / Host `T1`** | Network interface/connection inspection (`netstat`) cannot run in isolated AppContainer (`Cat A` / `C4` gated). |
| **`actions/network_scanner.py`** | Cat `1` (`L76-384`) | **Host Proxy / Host `T1`** | `ping`/`netsh` require host network stack (`§8` vs Worker zero-net isolation). |
| **`actions/airspace_sentinel.py`** | Cat `1` (`L111-251`) | **Host `T1`** (`Cat A` remote block) | `netsh`/Bluetooth/Wi-Fi host radio controls require host OS context (`T1` explicit confirmation). |
| **`actions/android_bridge.py`** | Cat `1` (`L82, 274, 292`) | **Host `T1`** *(`L370 flash` **Excluded**)* | `adb`/`scrcpy` require USB host bridge (`T1`); `android_bridge:flash` permanently `BLOCKED` (`INVAR-04`). |
| **`actions/chronos_predictive.py`** | Cat `1` (`L66-172`), Cat `6` (`L66, 75`) | **Host `T1`** *(`L172` repo `git` removed)* | Telemetry (`powercfg`/window title) reads host OS (`C4` under `REV7-RAT-04`); `L172` `_BASE_DIR` `git` check stripped. |
| **`actions/computer_control.py`** | Cat `1` (`L264-300`), Cat `6` (`L264-300`) | **Host `T1`** (`Cat A` remote block) | Focus/input PowerShell & window helpers require desktop session (`0` AppContainer capability). |
| **`actions/computer_settings.py`** | Cat `1` (`63` calls), Cat `2` (`L199, 228`), Cat `6` (`16` calls) | **Host `T1`** (`shell=True` -> typed argv) | Hardware WMI/volume/brightness calls run only in `Host T1` (`DEC-06 Opt A` remote `Cat A` block); remove `shell=True`. |
| **`actions/flight_finder.py`** | Cat `1` (`L285, 287, 289`) | **Host `T1` / Host Proxy** | Network lookup via `Host Proxy`; opening `notepad.exe` (`L285`) gated to local `Host T1` (`Cat A`). |
| **`actions/game_updater.py`** | Cat `1` (`31` calls), Cat `6` (`L637, 815, 882, 909`) | **Host `T1`** (`Cat A` remote block) | Launcher/process/`schtasks` actions mutate host OS state; excluded from Worker & remote `T2`. |
| **`actions/gesture_control.py`** | Cat `1` (`L95`) | **Host `T1`** (`Cat A` remote block) | Camera/desktop input gesture listener requires host HID/UIPI desktop access. |
| **`actions/media_controller.py`** | Cat `1` (`L72`), Cat `6` (`L72`) | **Host `T1`** | Host audio device control (`osascript`/multimedia keys) runs in `Host T1`. |
| **`actions/open_app.py`** | Cat `1` (`9` calls), Cat `2` (`L84, 97`) | **Host `T1`** (`shell=True` -> strict allowlist) | Desktop application launch cannot run in headless AppContainer (`PROHIB-03`/`INVAR-05` blocks arbitrary `L97` shells). |
| **`actions/process_manager.py`** | Cat `1` (`L136`), Cat `6` (`L136`) | **Host `T1`** (`Cat A` remote block) | Host process kill/focus uses PowerShell (`T1` `CONFIRM_REQUIRED`; `focus` gated under `INVAR-05`). |
| **`actions/reminder.py`** | Cat `1` (`L183, 238, 257, 275`), Cat `6` (`L183`) | **Host `T1`** (`schtasks` strictly gated) | Windows Task Scheduler (`schtasks /Create`) mutates host persistence -> strict `Host T1` PEP confirmation. |
| **`actions/system_utility.py`** | Cat `1` (`6` calls), Cat `5` (`L162`), Cat `6` (`L67`) | **Host `T1`** (`Cat A` remote block) | `os.startfile` & sleep/shutdown commands alter host OS session (`T1`-only). |
| **`actions/war_room.py`** | Cat `1` (`L151`), Cat `2` (`L151` `shell=True`) | **Host `T1`** (`shell=True` removed) | Workspace GUI arrangement (`wt.exe`/VSCode) belongs strictly to local `Host T1`. |
| **`actions/workspace_matrix.py`** | Cat `1` (`9` calls), Cat `2` (`L349, 352`), Cat `5` (`L388, 464`), Cat `6` (`L249, 270, 352`) | **Host `T1`** (`shell=True` removed) | Launches local shells/tabs/browser presets on user desktop -> `Host T1` only (`Cat A`). *(Deduplicated from `REV7`!)* |
| **`actions/workspace_recall.py`** | Cat `1` (`L192, 201`), Cat `6` (`L192, 201`) | **Host `T1`** (`READ_ONLY` window metadata) | Inspects active desktop window title on macOS/Linux fallback -> Host `T1`/`READ_ONLY` desktop. |
| **`actions/youtube_video.py`** | Cat `1` (`6` calls: `L68-72, 214-218`) | **Host Proxy / Host `T1`** (`cmd /c start` removed) | Search/API via `Host Proxy`; opening desktop browser/player via typed `Host T1` URL handoff (`no cmd /c`). |
| **`core/action_loader.py`** | Cat `4` (`L191, 197`) | **Host `T1` Boot-Only** | Startup boot-time static action discovery (`D:\Ultron-KrnkReddy-Agent\actions\`); frozen post-boot (`INVAR-04`). |
| **`core/plugin_loader.py`** | Cat `4` (`L251, 257`) | **Host `T1` Boot-Only** | Startup boot-time plugin discovery (`plugins\`); never callable dynamically by Worker or LLM. |
| **`core/llm_client.py`** | Cat `1` (`L106`) | **Host Proxy / Host Daemon** | Spawns host `ollama serve` on `:11434` (`L106`) & enforces strict `llm_url` validation (`§8.2`). |
| **`ui.py`** | Cat `1` (`L4346, 4415`), Cat `6` (`L4346`) | **Host `T1` UI** | `wscript.exe` `.vbs` desktop-shortcut creator (`L4346`) invoked only by explicit local UI click (`INVAR-01` mediated). |
| **`dashboard/server.py`** | Cat `1` (`10` calls), Cat `2` (`L185, 1103`), Cat `5` (`L204`), Cat `6` (`L131, 252`) | **Host `T1` Server** *(UAC `.bat` & `os.system` **Excluded/Removed**)* | Phase 0 `§2.1 #3` removes direct `/api/pc-control` `os.system` (`L1103`) & firewall UAC `.bat`/`ShellExecuteW("runas")` (`L185, 204`). |
| **`actions/desktop.py`** | Cat `1` (`8` calls), **Cat `3` (`L97` `exec(compile)`)**, Cat `6` (`L182, 271`) | **Excluded (`L97`)** / **Host `T1` (`L182, 271` Mac helpers)** | `desktop_control:task` (`L97` LLM-generated `exec()`) is **permanently `BLOCKED`** (`INVAR-04` / `PROHIB-03`). |
| **`actions/macro_protocol.py`** | Cat `1` (`L62, 97, 261`), Cat `2` (`L97, 261` `shell=True`) | **Excluded (`L261`)** / **Host `T1` (`L62` typed)** | Custom `shell=True` commands (`L261`) permanently `BLOCKED` (`INVAR-04` / `PROHIB-03`). |
| **`actions/system_command.py`** | Cat `1` (`L40`) | **Excluded (`DEC-05 Opt A`)** | Arbitrary PowerShell/`cmd` execution permanently `BLOCKED` under recommended `DEC-05 Option A`. |
| **`actions/purge_protocol.py`** | Cat `1` (`L136` `pip cache purge`) | **Excluded** *(or strictly Host `T1` manual confirm)* | Deletes files & mutates `.venv`/pip cache; never Worker-accessible (`Cat A` blocked remotely). |
| **`actions/self_evolution.py`** | **Cat `4` (`L166, 170` `spec_from_file_location`/`exec_module`)** | **Excluded (`DEC-11B Opt A`)** / Offline Staging (`Opt B` only) | Live hot-injection (`L170-180`) permanently `BLOCKED` (`INVAR-04`); classified `EXCLUDED` across `DEC-11B Opt A` (`R278`, `R279`). |
| **`core/installer.py`** | Cat `1` (`L71, 130` `pip` / `playwright`) | **Excluded (Host Maintenance Only)** | Modifies `.venv` packages/browsers over HTTPS; strictly forbidden inside Worker and unconfirmed tool calls. |
| **`core/tts.py`** | Cat `1` (`L580` `pip install kokoro`) | **Excluded (`L580` runtime `pip`)** | Silent runtime `pip install` forbidden in agent execution (`RX`-only `.venv` guarantees fail-closed). |
| **`core/wake_word.py`** | Cat `1` (`L82` `pip install openwakeword`) | **Excluded (`L82` runtime `pip`)** | Silent runtime `pip install` forbidden in agent execution. |
| **`setup.py`** | Cat `1` (`L29`) | **Excluded (Offline CLI Setup Script)** | Manual pre-run setup entrypoint outside running Ultron agent/dashboard process. |

*(Cross-check: `30` `actions/` + `7` `core/` + `1` `dashboard/` + `1` `ui.py` + `1` `setup.py` + `3` missing vs `REV7` reconciled -> exact **`43`** unique files above: `4 + 1 + 5 + 3 + 17 + 2 + 1 + 1 + 9 = 43` rows, `0` duplicates!)*

---

## 13. `DEC-07` Implications & Preserved `102`-Row Inventory Partition

- **`DEC-07` Technical Readiness (`REV7-RAT-03`):**
  1. `REV8 §§4–5` resolve the Named Pipe deadlock (`UI/PEP Control Pipe` vs `Worker Task Pipe`, `FIRST_PIPE_INSTANCE` instance `0` only), making `DEC-07` **IPC-coherent** at the spec level.
  2. `REV8 §§7, 9, 10` resolve persistent `.ultron_trash` (`K_trash_mac`), `C:\UltronWorkspace` quota limits, and Python/Git/Node runtime isolation variables.
  3. **HOWEVER**, finalizing `DEC-07` **still awaits**: (i) operator resolution of the **Same-SID Main UI RCE threat boundary (`§6` `[UNRESOLVED_QUESTION]`)**, and (ii) empirical Windows runtime validation of AppContainer `.venv`/`C:\Python315\` `RX` ACLs, `S:(ML;;NW;;;LW)` pipes, and `GIT_CONFIG_GLOBAL=NUL` inside AppContainer (`§17`).
- **Preserved `102`-Row CSV Partition (`ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv` `327` data rows — `31 + 2 + 12 + 57 = 102`, `0` drift):**
  - **Category A (`31` rows — `DEC-06 Option A` non-configurable block on `T2_REMOTE`):** `R004, R026, R027, R028, R101–R109, R155, R210, R234–R241, R274, R291, R297–R300, R305, R325` (+ remote `/screen` & `/camera` disabled). `[EXISTING_OPERATOR_SELECTION]`
  - **`DEC-11B Option A` (`2` rows — Permanently `BLOCKED` everywhere):** `R278` (`self_evolution:list`), `R279` (`self_evolution:inspect`). `[EXISTING_OPERATOR_SELECTION]`
  - **Category B (`12` rows — `DEC-07 + PROHIB-04` confinement keeping `R=YES` on valid external targets):** `R063, R070, R072, R173, R183, R184, R185, R187, R217, R218, R222, R229`. `[PROPOSED_CONTROL]`
  - **Clean `READ_ONLY` (`57` rows — `DEC-06 Option A` `SAFE + L=NO`, incl. `R065`, `R096`, `R099`):** `R001, R005, R010, R012, R016, R017, R029, R032, R036, R038, R051, R058, R061, R062, R065, R096, R099, R160, R163, R164, R169, R170, R172, R204–R206, R211, R231, R244–R246, R249, R250, R255, R256, R258, R266, R268, R270, R285, R293, R294, R301, R303, R308, R310–R315, R317, R319, R322, R323, R326, R327`. `[EXISTING_OPERATOR_SELECTION]`

---

## 14. Pending Operator Decisions (`[OPERATOR_DECISION_PENDING]`)

All **`4`** `REV7` decision slots remain open and unratified, supplemented by the two technical-policy questions surfaced by `REV8` (`§6` UI-RCE scope & `§9` numeric quota values). Zero Phase 0 `§2.1` or `DEC-12 Option A` items are reopened.

| Decision ID | Scope (`[OPERATOR_DECISION_PENDING]`) | Choice Options |
|---|---|---|
| **`REV7-RAT-01`** (`DEC-04`) | Pairing rate limits (`5/15m` IP/`/64`, `MAX_TRACKED_IPS=1024`, QR `15`-try cap on `pid` only, Bucket C `5/15m`+`12/24h`), global `POST /logout`, manual PIN policy (`IP-ONLY` vs `BURN_MANUAL_15`), TLS transport (`TLS-ONLY + BEARER` vs per-session `enc_key`). | Unratified (`REV7 §12.2` verbatim) |
| **`REV7-RAT-02`** (`DEC-04`) | Proposed Bearer (`1h` / `3,600s` non-sliding) & Device (`7d` / `604,800s` process-ephemeral) TTLs. | `Opt A` (`1h/7d`) vs `Opt B` (`1h` only) vs `Opt C` (Defer) |
| **`REV7-RAT-03`** (`DEC-07`) | Resolve `DEC-07` to **`EXCLUDED`** with portable off-repo workspace (`Opt A1`, recommended) vs in-repo leaf (`Opt A2`), contingent on dual-pipe IPC (`§§4–5`) & **`REV8-ARCH-01`** below. | `Opt A1` vs `Opt A2` vs `Reject` |
| **`REV7-RAT-04`** (`DEC-06` Cat C) | Optional further narrowing on `C1` (`R319/R322`), `C2` (`R323`), `C3` (external `git_sentinel`), `C4` (`11` `CONFIDENTIAL_USER` rows). Base `DEC-06 Opt A` unaffected. | Keep `R=YES` vs `RESTRICT` |
| **`REV8-ARCH-01`** *(New — `§6`)* | **Main UI RCE vs Broker Trust Boundary:** Does Stage 1B assume trusted Host `T1` UI (`Option U1` scope: isolates Worker/tools/network, NOT local same-SID Python RCE) OR require multi-account Broker + isolated confirmation UI (`Option U3`) before `P3`/`P4`? | `[ ] TRUSTED HOST UI (U1)`<br>`[ ] MULTI-ACCOUNT ISOLATED UI (U3)` |
| **`REV8-QUOTA-01`** *(New — `§9`)* | **Proposed Workspace Storage Quotas:** Confirm `10 GiB` multi-volume / `4 GiB` `C:\` fallback + `15 GiB` OS free-space floor + `256 MiB` per-file + `512 MiB` archive limits (and `DEC-10B Opt A` manual `.ultron_trash` purge cap). | `[ ] APPROVE DEFAULTS`<br>`[ ] MODIFY: ___` |

---

## 15. Evidence and Source References (`[VERIFIED_SOURCE_FACT]`)

- **Governance Baselines:** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV7.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV7.md) (`43,006 B`), [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV7.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV7.md) (`17,404 B`), [ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md), [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md), [ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv) (`327` data rows).
- **Inspected Source Files & Exact Lines:**
  - [core/confirm.py:91, 167, 195, 233, 270-283, 530-607](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py#L530-L607) (Stage 1A frozen primitives)
  - [memory/config_manager.py:33-57, 156-189](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py#L156-L189) (atomic writes & `llm_url`)
  - [core/llm_client.py:42-160](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L42-L160) (`requests.get`/`post` on `llm_url`, `L106` `ollama serve`)
  - [main.py:3058-3071, 3324-3339](file:///D:/Ultron-KrnkReddy-Agent/main.py#L3324-L3339) (`_dashboard`, `runner()`, `daemon=True`, `JarvisLive` post-key instantiation)
  - [ui.py:3512-3542, 4307-4355, 4415, 6429-6445, 6630-6632](file:///D:/Ultron-KrnkReddy-Agent/ui.py#L6429-L6445) (`_RootShim`, `wscript.exe` `.vbs`, `wait_for_api_key()`)
  - [dashboard/server.py:59, 131, 172-212, 323, 394, 489-556, 657-701, 804-810, 944-986, 1051-1103, 1166-1216](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L1166-L1216)
  - [actions/desktop.py:97, 182, 271](file:///D:/Ultron-KrnkReddy-Agent/actions/desktop.py#L97), [actions/self_evolution.py:166-180](file:///D:/Ultron-KrnkReddy-Agent/actions/self_evolution.py#L166-L180), [core/action_loader.py:191-197](file:///D:/Ultron-KrnkReddy-Agent/core/action_loader.py#L191-L197), [core/plugin_loader.py:251-257](file:///D:/Ultron-KrnkReddy-Agent/core/plugin_loader.py#L251-L257), [setup.py:29](file:///D:/Ultron-KrnkReddy-Agent/setup.py#L29)
  - `.venv\Lib\site-packages\urllib3\connection.py` (`HTTPSConnection.connect` / `_ssl_wrap_socket_and_match_hostname`), `.venv\Lib\site-packages\httpcore\_sync\connection.py` (`HTTPConnection._connect` / `sni_hostname`), `.venv\Lib\site-packages\starlette\websockets.py:186-193`.

---

## 16. Dependency and Readiness Matrix (4 Independent Dimensions)

*Explicit rule: Detailed specification in `REV8` **never** grants implementation readiness where runtime OS tests or `[UNRESOLVED_QUESTION]` items remain open.*

| Component / Phase | 1. Governance Selection | 2. Technical Specification (`REV8`) | 3. Implementation (`SOURCE_VERIFIED`) | 4. Authorization |
|---|---|---|---|---|
| **Stage 1A (`core/confirm.py`)** | `SELECTED` (`DEC-01 Opt A`) | `COMPLETE` | `VERIFIED` (Frozen) | **FROZEN (`0` edits)** |
| **`D0.3` (`411` Policy Catalog)** | `PARTIAL` (`REV7-RAT-03/04`) | `PARTIAL` (awaiting operator choices) | `NOT_STARTED` | **NOT AUTHORIZED** |
| **`P1.1` (Dashboard Security)** | `DEC-04 Opt A` + `PENDING` (`REV7-RAT-01/02`) | **`SPEC_UPDATED` (`§7.1, §11`)** *(pending `GET /auto-login` history fix & WS runtime proof)* | `NOT_STARTED` (`0%`) | **NOT AUTHORIZED** |
| **`P1.2` (`TelegramBot` `1:1`)** | `SELECTED` (`DEC-03/06 Opt A`) | `INCOMPLETE` (pending `D0.3`) | `NOT_STARTED` | **NOT AUTHORIZED** |
| **`P1.3` (`T1`/`T2`/`T3` Isolation)** | `SELECTED` (`DEC-02 Opt A`) | `COMPLETE` (topology) | `NOT_STARTED` | **NOT AUTHORIZED** |
| **`P3.1`–`P3.4` (PEP, Ledger, `SubactionSlot`)** | `DEC-01/05 Opt A` + `DEC-11A/12 Opt A` | **`BLOCKED_BY_UNRESOLVED_QUESTION`** (`§6` `REV8-ARCH-01`, `REV7-RAT-03`) | `NOT_STARTED` | **NOT AUTHORIZED** |
| **`P4.1`–`P4.3` (Dual Pipes, AppContainer, TLS, Quota, `.ultron_trash`)** | `DEC-10A Opt A` + `PENDING` (`DEC-07`, `REV8-QUOTA-01`) | **`NEEDS_RUNTIME_VALIDATION`** (`§§4–12` spec coherent, **`0` Win32/HTTP runtime proofs** & pending `REV8-ARCH-01`) | `NOT_STARTED` (`43` exec modules unmediated) | **NOT AUTHORIZED** |
| **`P5.1` (Runtime Verification)** | `PENDING` (post `P1`–`P4`) | `INCOMPLETE` | `NOT_STARTED` (`0` runs) | **NOT AUTHORIZED** |

---

## 17. Residual Risks and Exclusions (`[UNRESOLVED_QUESTION]`)

1. **Same-SID Main UI RCE vs Broker Trust (`§6` — `REV8-ARCH-01`):** Until answered (`Trusted Host UI` scope vs `Multi-Account Broker + Isolated Approval Boundary`), same-SID RCE defeats local signing/pipe controls (`[UNRESOLVED_QUESTION]`).
2. **Untested Windows Runtime Boundaries (`0` Execution Here):** All `6` OS/library behaviors require explicit runtime verification under `P5.1` / validation harness: (a) AppContainer `.venv\`/`C:\Python315\` `RX` ACLs, (b) `S:(ML;;NW;;;LW)` Worker pipe + `FILE_FLAG_FIRST_PIPE_INSTANCE` instance `0` behavior, (c) `GIT_CONFIG_GLOBAL=NUL` inside zero-cap AppContainer, (d) Starlette pre-accept `1006` + `ws-ticket` retry + `LifecycleCoordinator` shutdown drain, (e) centralized `urllib3`/`httpcore` pinned-IP + SNI adapter across IPv4/IPv6/SAN wildcards & `urllib.request` replacement, and (f) Chromium `playwright` proxy/CDP SSRF interception.
3. **`GET /auto-login` LAN History & Reverse Proxies:** Both remain unsupported `[UNRESOLVED_QUESTION]`s (`REV7 §15 #4`).
4. **Explicit Worker Exclusions:** `runtime pip install` (`core/installer.py`, `core/tts.py`, `core/wake_word.py`, `actions/dev_agent.py:263`), `desktop_control:task` (`actions/desktop.py:97`), `self_evolution` live hot-load (`actions/self_evolution.py:166-180`), `system_command` (`DEC-05 Opt A`), `actions/macro_protocol.py:261`, `actions/android_bridge.py:370` (`flash`), desktop GUI launchers, and raw network/loopback sockets remain **strictly excluded** from the Worker sandbox.

---

## 18. Verification Checklist and Revision History

### Document Quality Gate (`REV8` Self-Audit)
- `REV7-F1` resolved: UI/PEP Control Pipe (`§4`) + Worker Task Pipe (`§5`) separated cleanly; `FILE_FLAG_FIRST_PIPE_INSTANCE` applied strictly to instance `0`; process auth vs user auth distinguished; same-SID Main UI RCE retained explicitly as `[UNRESOLVED_QUESTION]` (`§6`).
- `REV7-F2` resolved: `K_boot` vs `K_dash` vs DPAPI-sealed persistent `K_trash_mac` (`§7`); `.venv` `urllib3 2.8.0`/`httpcore 1.0.9` SNI+SAN verified with `urllib.request`/`playwright` gaps & validation task flagged (`§8.1`); `11434`-only / non-`:8000` `llm_url` validation (`§8.2`); explicit multi-volume & `C:\` workspace quota rules (`§9`).
- `REV7-F3` resolved: `5` Python/Git env vars + `PYTHONSAFEPATH=1` + CLI `-c` repo-local `.git/config` overrides + allowlist env (`§10`); `LifecycleCoordinator` replacing `daemon=True` & tracking both `uvicorn.Server` instances before `ui.wait_for_api_key(stop_event)` (`§11`).
- `REV7-F4` resolved: Full AST inventory across `87` active `.py` files locating all **`43`** unique execution modules across `6` separated categories (`0` duplicates, `exec()` & `importlib` modules reconciled, `§12`).
- Governance invariants preserved verbatim (`DEC-06 Opt A`, `DEC-12 Opt A`, `DEC-10A Opt A`, `§2.1`, `102`-row `31+2+12+57` partition, `REV7-RAT-01..04` pending, Stage 1A FROZEN, Stage 1B NOT AUTHORIZED).

### Revision History
- `REV1` (`117bd9a`) -> `REV2` (`5582b0c`) -> `REV3` (`bae1c3c`) -> `REV4` (`2b1d18f`) -> `REV5` (`3277776`) -> `IGR-REV5` (`d3bbc49`) -> `REV6` (`af91b88`) -> `IGR-REV6` (`9427e1e`) -> `REV7` (`4703037`) -> `IGR-REV7` (`f89a804`) -> **`REV8` (This Document)**.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**