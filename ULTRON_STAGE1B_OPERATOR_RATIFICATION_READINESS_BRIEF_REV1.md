# ULTRON — CONSOLIDATED STAGE 1B OPERATOR RATIFICATION READINESS ASSESSMENT (REV1)

**Document Identifier:** `STAGE1B-GOV-ORB-REV1`  
**Assessment Date:** `2026-12-16`  
**Repository:** `D:\Ultron-KrnkReddy-Agent` (`branch: ultron-safety-hardening`)  
**Verified Baseline Commit (`HEAD`):** `b4f3fcfb689e49be85e58c83dfbdcfd90b0ea06e` ([ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV13.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV13.md) — `REV13` review **`PASS`**)  
**Latest Reviewed Proposal (`REV13`):** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV13.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV13.md) (`89b040f21e9d9d6b08cd9599031abd56555002ae`, editorial refinements over `REV12` `750bea7dfac5c3a145bbc1f903d317f31e5a83d7` **`PASS`** in `IGR-REV12` `2652355c3e1e58a97820d87fd268c0ad763b3c90`)  
**Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) `21,209 B`, [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py) `21,800 B` — local working-tree frozen baseline)  
**Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**

---

## 1. Purpose, Precedence Rules & Authoritative Baseline Reconciliation

This documentation-only brief consolidates Ultron's complete Stage 1B governance posture following **`IGR-REV12` (`PASS`)** and **`IGR-REV13` (`PASS`)**, separating settled decisions, pending operator choices, unresolved **`HIGH`** architectural security blockers, and implementation authorization gates without making operator selections or closing unresolved security gaps.

### Authoritative Precedence & Repository Visibility (`[VERIFIED_SOURCE_FACT]`)

- **Precedence Rule:** Operator selections (`DEC-01`..`DEC-12`) derive their authoritative status and provenance from [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md) (`committed HEAD = WT`, `81` lines) and [ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md) (`local untracked WT`, `64` lines). Subsequent governance proposals (`REV5`–`REV13`) refine technical designs and surface secondary pending ratification slots (`REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01`) **without** overriding prior settled decisions or inferring operator approvals. Notice how `REV9 §6 L91` resolved an earlier `REV8` labeling conflict by confirming **`DEC-10B Option A`** remains `RESOLVED_BY_DELEGATION` (`CDR-REV1:40`), narrowing `REV8-QUOTA-01` strictly to unapproved numeric byte caps.
- **Committed `HEAD` vs Working-Tree/Untracked Scope:**
  - **Committed on `HEAD` (`b4f3fcfb`, matching working tree):** `ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md` (`81` lines), `dashboard/server.py` (`1,216` lines), `core/llm_client.py` (`853` lines), and governance chain `REV5`/`IGR-REV5` through `REV13`/`IGR-REV13`.
  - **Modified Working-Tree Pre-Existing Files (`HEAD` differs):** `core/confirm.py` (`161` `HEAD` vs `607` WT lines — holds frozen Stage 1A UCAF/HMAC implementation locally), `core/telegram_bot.py` (`365` vs `441`), `main.py` (`3,301` vs `3,339`), `memory/config_manager.py` (`650` vs `664`), `ui.py` (`6,684` vs `6,719`).
  - **Untracked Pre-Existing Local Baselines (`0` lines on `HEAD`):** `ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md` (`64` lines), `ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv` (`328` lines / **`327`** data rows), and `tests/test_crypto_foundation.py` (`515` lines).
- **Protected Baseline & Policy Consistency (`ALL_30_PROTECTED_OK: True`):** All `30` protected files verified unchanged byte-for-byte; Phase 0 `§2.1` mandatory non-configurable controls (`PHASE0:35-41`: `POST /login` lockout, `?token=` removal, `/api/clipboard` & `/api/pc-control` & UAC `.bat` removal, full `/api/revoke-devices` session+WS purge, mandatory TLS outside `127.0.0.1`) remain unconditional; the `102`-row CSV partition (**`31` Cat A + `2` `DEC-11B` + `12` Cat B + `57` Clean `READ_ONLY` = `102`** within `327` data rows) holds with zero drift.

---

## 2. Category A — Settled Governance Decisions (`DEC-01` through `DEC-12`, `14 / 14`)

All `14` Phase 0 decisions are recorded in [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L30-L43). **Closing decision selection grants ZERO Stage 1B implementation authorization** (`CDR-REV1:54, 79-81`).

| Decision ID | Selected Option (Authoritative Summary) | Exact Source | Provenance | Open Technical Conditions & Impl Auth Impact |
|---|---|---|---|---|
| **`DEC-01`** | **Opt A:** Keep Stage 1A (`core/confirm.py`, `tests/test_crypto_foundation.py`) strictly **FROZEN**; PEP uses FIFO lock + closure + `<=90.5s` poll. | `CDR-REV1:30` | `EXPLICIT_OPERATOR_SELECTION` | Requires atomic removal of direct `confirm.request()` writers in `P3.3`; grants **no** impl auth. |
| **`DEC-02`** | **Opt A:** Hybrid `T1`-only Live session + stateless `T2` dispatcher + `tools=[]` `T3` pipeline. | `CDR-REV1:31` | `EXPLICIT_OPERATOR_SELECTION` | Requires `P1.3` ingress separation; grants **no** impl auth. |
| **`DEC-03`** | **Opt A:** Strict `1:1` private DM (`chat.type=="private" & from.id==chat_id & not is_bot`) + `T2` PEP. | `CDR-REV1:32` | `EXPLICIT_OPERATOR_SELECTION` | Constrained by `DEC-06 Opt A` (`SAFE+L=NO` only); grants **no** impl auth (`P1.2`). |
| **`DEC-04`** | **Opt A:** Loopback `127.0.0.1` default; LAN requires operator opt-in + verified TLS + Phase 0 `§2.1` mandatory controls. | `CDR-REV1:33`, `PHASE0:35-41` | `EXPLICIT_OPERATOR_SELECTION` | **Open parameters:** pairing limits & exact numeric TTLs deferred to pending **`REV7-RAT-01`/`REV7-RAT-02`** (`P1.1`); grants **no** impl auth. |
| **`DEC-05`** | **Opt A:** `system_command` permanently **`BLOCKED`** across CSV Rows `287–288`. | `CDR-REV1:34` | `EXPLICIT_OPERATOR_SELECTION` | Requires `D0.3`/`P3.2` policy catalog enforcement; grants **no** impl auth. |
| **`DEC-06`** | **Opt A:** `T2_REMOTE` strict read-only (`SAFE + L=NO` queries only; `0` remote writes; remote `/screen` & `/camera` disabled). | `CDR-REV1:35` | `EXPLICIT_OPERATOR_SELECTION` | Blocks remote `DEC-08` `.patch`; optional Cat C narrowing in **`REV7-RAT-04`** (`D0.3`/`P3.2`/`P3.3`); grants **no** impl auth. |
| **`DEC-07`** | **Opt A:** Fixed general FS roots + Ultron source RO/excluded + configurable external user project repos (`PROHIB-04`). | `CDR-REV1:36` | `EXPLICIT_OPERATOR_SELECTION` | **Open ambiguity:** resolving RO vs **`EXCLUDED`** + portable workspace proposed in pending **`REV7-RAT-03`** (`REV8-ARCH-01`-coupled); grants **no** impl auth. |
| **`DEC-08`** | **Opt B:** Off-thread `250`-line / `<=500 KB` scrollable HUD diff viewer + full buffer SHA-256 (`+ .patch` inactive under `DEC-06 Opt A`). | `CDR-REV1:37` | `EXPLICIT_OPERATOR_SELECTION` | Blocks `P2.1` implementation scope only; grants **no** impl auth. |
| **`DEC-09`** | **Opt C:** Context-aware HUD prompt audio (`<30s` voice turn -> TTS, else earcon chime). | `CDR-REV1:38` | `EXPLICIT_OPERATOR_SELECTION` | Blocks `P2.1` UX scope only; grants **no** impl auth. |
| **`DEC-10A`** | **Opt A:** Per-volume `.ultron_trash` (`%LOCALAPPDATA%\Ultron\.ultron_trash` + `<Workspace>\.ultron_trash`) + atomic `os.replace` manifests. | `CDR-REV1:39` | `EXPLICIT_OPERATOR_SELECTION` | Requires external drive coverage, handle safety, DPAPI key & `P4.2` runtime validation; grants **no** impl auth. |
| **`DEC-10B`** | **Opt A:** Explicit manual `purge_quarantine` with local HUD confirmation only (no silent auto-prune). | `CDR-REV1:40`, `REV9:91` | **`RESOLVED_BY_DELEGATION`** *(safest option)* | Unchanged & **NOT** reopened; numeric `.ultron_trash` caps sit under pending **`REV8-QUOTA-01`** (`P4.2`); grants **no** impl auth. |
| **`DEC-11A`** | **Opt A:** Aggregate single UCAF `MANIFEST` prompt binding ordered `SubactionSlot`s + fail-stop `PARTIAL_FAILURE`. | `CDR-REV1:41` | **`RESOLVED_BY_DELEGATION`** *(safest option)* | Blocks `P3.4` composite refactor scope; grants **no** impl auth. |
| **`DEC-11B`** | **Opt A:** `self_evolution` permanently **`BLOCKED`** across all `4` actions (`list`, `inspect`, `synthesize`, `test`, shifting CSV Rows `278–279`). | `CDR-REV1:42` | **`RESOLVED_BY_DELEGATION`** *(safest option)* | Requires `D0.3`/`P3.2` catalog block; grants **no** impl auth. |
| **`DEC-12`** | **Opt A:** Local SHA-256 hash-chained `logs/audit_stage1b.jsonl` only (`0` off-host syslog/webhook sinks). | `CDR-REV1:43` | **`RESOLVED_BY_DELEGATION`** *(safest option)* | Audit notes tamper-evidence vs local rewrite limit (`INV-22`) & conflicts with `REV10` Class C remote notary; grants **no** impl auth. |

---

## 3. Category B — Pending Operator Decisions (`6` Slots, Zero Inferred Approvals)

| Decision ID | Unresolved Question | Exact Documented Options *(Unedited)* | Security & Operational Consequences | Dependencies | Evidence Required for Informed Choice |
|---|---|---|---|---|---|
| **`REV7-RAT-01`** | Ratify `DEC-04` Dashboard pairing rate limits, manual PIN lockout mode, TLS token transport, and global logout (`REV7 §12.2 L207`, `REV8 §14 L374`). | - **Limits:** Bucket A (`5/15m` IP/`/64`, `MAX_TRACKED_IPS=1024`), QR `15`-try `pid` cap, Bucket C (`5/15m`+`12/24h`), global `POST /logout`: `[ ] APPROVE` \| `[ ] MODIFY: ___`<br>- **Manual PIN w/o `pid`:** `[ ] IP-ONLY (Rec)` vs `[ ] BURN_MANUAL_15`<br>- **Transport:** `[ ] TLS-ONLY + BEARER (Rec)` vs `[ ] RANDOM PER-SESSION enc_key` | `IP-ONLY` limits cross-IP lockout amplification vs weaker per-LAN-client PIN brute-force margin; `TLS-ONLY + BEARER` mandates `cryptography` TLS before LAN bearer issuance; `GET /auto-login` query exposure remains an audit item for `P1.1`. | Depends on settled `DEC-04 Opt A` & mandatory `PHASE0 §2.1`; gates `P1.1`. | Proposed parameter rationale (`REV7 §9`), confirmation whether LAN opt-in requires standard TLS + Bearer or legacy enc_key compatibility. |
| **`REV7-RAT-02`** | Ratify proposed unapproved `DEC-04` numeric Bearer & Device token lifetimes (`REV7 §12.2 L208`, `REV8 §14 L375`). | `[ ] OPT A: 1h (3,600s non-sliding bearer_ttl) / 7d (604,800s process-ephemeral device_ttl) + BOUNDED DEVICE-LOGIN` \| `[ ] OPT B: 1h ONLY (NO DEVICE-LOGIN)` \| `[ ] OPT C: DEFER` | Longer `7d` device login increases stolen-browser credential window until restart or `POST /revoke-devices`; `1h`-only increases mobile re-pairing friction. | Depends on `DEC-04 Opt A` & `REV7-RAT-01`; gates `P1.1`. | Operator tolerance for mobile re-pairing vs device-token retention; `0` runtime test of `/revoke-devices` drain today. |
| **`REV7-RAT-03`** | Resolve `DEC-07` ambiguity (`RO` vs `EXCLUDED`), select workspace path, and ratify `AppContainer`/dual-pipe boundary (`REV7 §12.2 L209`, `REV8 §13–14 L359, L376`). | `[ ] OPT A1: EXCLUDED + PORTABLE OFF-REPO WORKSPACE (<SecondaryFixedNTFS>\UltronWorkspace, fallback %SystemDrive%\UltronWorkspace) (Rec)` \| `[ ] OPT A2: EXCLUDED + IN-REPO LEAF` \| `[ ] REJECT` | `EXCLUDED` prevents Gemini upload (`code_helper:explain`) and Worker reads of Ultron source/configs; **however, pipe & ACL isolation against Main UI RCE depends on `REV8-ARCH-01` (`U1` vs `U3`)**. | Tightly coupled to `DEC-07 Opt A`, **`REV8-ARCH-01`**, `REV8-QUOTA-01`, and `D0.3` / `P4.1`–`P4.3`. | Disposition of **`REV8-ARCH-01`** + empirical Windows `AppContainer` Python/Git/Node ACL tests (`P4.3`/`P5.1` — `0%` tested today). |
| **`REV7-RAT-04`** | Optional further narrowing on `DEC-06` Category C (`REV7 §12.1–12.2 L201, L210`, `REV8 §14 L377`) without altering `DEC-06 Opt A`. | - **`C1` (`R319/R322`):** `[ ] L=YES` \| `[ ] R=YES+FILTER`<br>- **`C2` (`R323`), `C3` (`R217/218/222` ext `git_sentinel`), `C4` (`11` `CONFIDENTIAL_USER` reads incl. `R065`):** `[ ] KEEP R=YES` \| `[ ] RESTRICT: ___` | Reducing `C1..C4` lowers remote exfiltration of `CONFIDENTIAL_USER` read outputs (`screen_process`/memory/git logs) over Telegram/`T2_REMOTE` at cost of remote read functionality. | Preserves `DEC-06 Opt A` base & `102`-row partition; gates `D0.3` & `P3.2`. | Specific `C1`–`C4` row risk review against `ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv`. |
| **`REV8-ARCH-01`** | Define Main UI RCE vs Broker trust boundary (`REV8 §6 L123–131, §14 L378`, `REV9 §7 L135`, `REV12 §6 #1`, `REV13 §6 #1`). | `[ ] TRUSTED HOST UI (Option U1 scope: isolates Worker/tools/network; assumes uncompromised same-SID Main UI)` vs `[ ] MULTI-ACCOUNT ISOLATED UI (Option U3: separate Windows Broker account + isolated confirmation boundary)` *(REV8 note: `Option U2` service Broker + same-SID UI fails user-intent check).* | Under `U1`, a Main UI Python RCE shares DPAPI User-SID & Pipe Owner rights and bypasses Broker approval controls; `U3` blocks same-SID key/UI forgery at high Windows service/UIPI complexity and `0` Windows runtime validation. | Directly gates **`REV10-SEC-01`**, `REV7-RAT-03`, `P2.1`, `P3.1`–`P3.4`, `P4.3`. | Explicit operator threat-model scope decision + (`U3` only) dedicated Windows multi-account / Secure Desktop feasibility specification. |
| **`REV8-QUOTA-01`** | Confirm proposed numeric per-volume workspace & `.ultron_trash` storage limits (`REV8 §14 L379`, refined `REV9 §6 L91–100`). | `[ ] APPROVE DEFAULTS` (`10 GiB` workspace + `5 GiB` trash = `<=15 GiB` multi-vol; `4 GiB` workspace + `2 GiB` trash = `<=6 GiB` `C:\` fallback + `max(15 GiB, 15%)` OS floor; `512 MiB` Host SQLite/WAL; `256 MiB`/file; `128 MiB`/member & `512 MiB` archive extract) \| `[ ] MODIFY: ___` | Independent `W_max` and `T_max` prevent trash from starving active workspace writes; exhausting `T_max` fails closed (`TRASH_QUOTA_FULL`) per `DEC-10B Opt A`. Numeric ceilings remain unapproved proposals today. | Preserves `DEC-10A Opt A` and `DEC-10B Opt A` (`RESOLVED_BY_DELEGATION`, no re-vote); gates `P4.2`. | Operator verification of disk capacity constraints and Host SQLite (`64 MiB` WAL truncate / `512 MiB` cap) sizing. |

---

## 4. Category C — Unresolved `HIGH` Security Blockers (`UNCHANGED`)

### 4.1 `REV10-SEC-01` (`HIGH`) — Same-SID Main UI RCE & User-SID DPAPI Unseal (`REV8 §6`, `REV9 §7`, `REV12 §6`, `REV13 §6`)
- **Threat & Trust-Boundary Problem:** In baseline and `REV8` `Option U1`, the Main UI (`PyQt6` HUD, plugin loaders, WebSocket bridge, Gemini loop) executes under the same Windows User SID as the Broker (`Broker Owner SID == UI User SID`) and DPAPI user key protector. Any Python RCE in Main UI (or malware running as the same Windows user) holds identical OS owner permissions.
- **Why Existing Controls Do Not Resolve It:** Named Pipe DACLs (`~FILE_CREATE_PIPE_INSTANCE`), `GetNamedPipeClientProcessId` PID/image/creation-time checks, same-SID Ed25519 signing helpers (`REV8 §6.1 L119`), `OperationGrant`/`ReplayCache`, and DPAPI (`CryptUnprotectData`) isolate the low-privilege **`AppContainer` Worker** and `T2_REMOTE`, but **cannot** isolate secrets or pipe endpoints from code sharing the same User SID or control UI prompt triggers.
- **Remaining Architectural Question:** **`REV8-ARCH-01`** — Does Stage 1B explicitly scope its trust boundary to an uncompromised local Host `T1` UI (`Option U1`), or require multi-account Broker isolation plus a separate OS-verified confirmation UI (`Option U3`)?
- **Evidence & Validation Required Before Closure:** Operator disposition of `REV8-ARCH-01`; if `U3` is chosen, a complete multi-account privilege/installer/Windows-Hello-or-Secure-Desktop UI specification plus `P4.3`/`P5.1` Windows runtime tests (`0` executed today).
- **Blocking Status:** **Blocks architectural sign-off (`REV7-RAT-03`, `P3`–`P4`) under a compromised-UI threat model and blocks Stage 1B implementation.**

### 4.2 `REV10-SEC-02` (`HIGH`) — Manifest Backup / VSS Snapshot Co-Rollback Without Monotonic Trust Anchor (`REV10 §4`, `REV11 §4–§6`, `REV12 §5–§6`)
- **Threat & Trust-Boundary Problem:** Per-volume `.ultron_trash` recovery authenticates `manifest_index.json` and segments using persistent `K_trash_mac` (sealed via User-SID DPAPI) and monotonic `manifest_id` / `1 <= seg_seq[0] < ... <= index_seq` checks (`purpose="MANIFEST"` on frozen Stage 1A `core/confirm.py`).
- **Why Existing Controls Do Not Resolve It:** As documented in `REV10 §4 L34–37`, `REV12 §5 L110`, and `REV12 §6 #2`, HMAC-SHA256 proves per-epoch integrity, **not** freshness. Co-restoring older consistent snapshots (backup or VSS shadow copy) of `.ultron_trash`, `trash_seq.json.dpapi`, and `trash_manifest.key.dpapi` passes every signature, `manifest_id`, and sequence comparison cleanly. User-SID DPAPI also permits same-SID `CryptUnprotectData` calls.
- **Remaining Architectural Question:** Whether host-level backup/VSS co-rollback defense is required; if so, which monotonic trust-anchor class (`REV10 §4 L39–41`: `Class A` Hardware TPM 2.0 NV counter, `Class B` Dedicated Privileged Service Account `U3` ACL, or `Class C` Remote Notary conflicting with `DEC-12 Opt A` local-only logging) is selected alongside provisioning, hardware-swap recovery, NV wear-out, and fail-closed lifecycle specs (`REV10 §4 L42`).
- **Evidence & Validation Required Before Closure:** Explicit operator threat-scope ruling and, if required, full monotonic-anchor specification + host TPM/service validation (`P4.2`/`P5.1`).
- **Blocking Status:** **Blocks host co-rollback anti-rollback assurance claims and architectural sign-off where backup/snapshot rollback is in scope.**

---

## 5. Category D — Stage 1B Implementation Authorization Gate

- **Stage 1A (`core/confirm.py`, `tests/test_crypto_foundation.py`):** Remains strictly **FROZEN** (`0` edits authorized).
- **Stage 1B Implementation (`D0.3` and `P1`–`P5`):** Remains strictly **NOT AUTHORIZED (`NOT GRANTED`)** (`0%` Windows runtime tested; `0` approved implementation grants).
- **Review vs Authorization Distinction:** **`IGR-REV12` (`PASS`)** and **`IGR-REV13` (`PASS`)** verify only internal specification coherence for asyncio shutdown bounds (`REV11-F1`/`REV12-E2`), zero-retry dual-stack HTTP/HTTPS pinning (`REV11-F2`/`REV12-E3`), manifest epoch ordering (`REV11-N1`), and repo line anchors (`REV12-E1`). Neither review `PASS` grants authority to edit source, tests, configuration, or CSVs, or to run `Ultron` / `D0.3` / `P1`–`P5`.
- **Mandatory Prerequisites Before Any Implementation Authorization Can Be Considered:**
  1. Explicit operator selections recorded for **`REV8-ARCH-01`**, **`REV10-SEC-02`** threat scope, **`REV7-RAT-01`–`REV7-RAT-04`**, and **`REV8-QUOTA-01`**.
  2. Resolution (`U3` or explicit scoped `U1` acceptance) of **`REV10-SEC-01`** and trust-anchor disposition for **`REV10-SEC-02`**.
  3. Separate explicit per-phase written authorization starting only at governance/catalog preparation (`D0.3`) and scoped validation (`P1`–`P5`), leaving frozen Stage 1A untouched.

---

## 6. Recommended Non-Binding Governance Sequence *(Zero Policy Choices Inferred)*

1. **Ready for Immediate Operator Decision Review (Governance Only — No Code Execution):**
   - Present settled `14`-decision baseline (`DEC-01`–`DEC-12`, preserving `DEC-10B` & `DEC-12` as `RESOLVED_BY_DELEGATION`) alongside **`REV12`/`REV13`** (`PASS` in `IGR-REV12`/`IGR-REV13`).
   - Seek explicit operator choices first on **`REV8-ARCH-01`** (`U1` vs `U3` threat scope) and **`REV10-SEC-02`** (whether host backup/VSS co-rollback requires an external/TPM monotonic anchor or is scoped out for host backups).
2. **Dependent Policy & Parameter Choices (Follow `REV8-ARCH-01`):**
   - Seek explicit operator choices on **`REV7-RAT-03`** (`DEC-07` `EXCLUDED` + workspace location), **`REV7-RAT-01`**, **`REV7-RAT-02`**, **`REV7-RAT-04`** (Cat C), and **`REV8-QUOTA-01`** (numeric caps).
3. **Items Requiring Future Scoped Technical Evidence *(Only After Separate Explicit Operator Authorization)*:**
   - All Windows runtime-dependent mechanisms remain **`0%` empirically tested** at full application scale: Win32 Named Pipes (`U1` or `U3`), `AppContainer` `.venv`/Python/Git/Node ACL execution, PyQt6 `aboutToQuit` + dual Uvicorn `ShutdownCoordinator`, live Ollama dual-stack failover, DNS-pinned TLS SNI, Playwright SSRF, `.ultron_trash` compaction recovery, and `GET /auto-login` exposure mitigation (`REV8 §11` / `P1.1`).
4. **Prohibited Action Today:** **Do NOT authorize or begin Stage 1B implementation (`D0.3`, `P1`–`P5`)** until Blocks 1–2 above resolve **`REV10-SEC-01`**, **`REV10-SEC-02`**, and all pending decisions, and explicit per-phase authorization is granted.

---

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**
