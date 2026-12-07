# ULTRON — STAGE 1B GOVERNANCE CLARIFICATION PROPOSAL (REV2)

**Proposal Identifier:** `STAGE1B-GOV-GCR-REV2`  
**Proposal Date:** `2026-12-07`  
**Status:** **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** *(`0` REV2 clarifications ratified today)*  
**Repository:** `D:\Ultron-KrnkReddy-Agent`  
**GitHub Fork & Branch:** `Krnkreddy/Ultron-KrnkReddy-Agent` | `ultron-safety-hardening`  
**Baseline Commit:** `9711bc125fcb669600430a9bac0ea2d94a39aca0` *(Independent Review `IGR-REV1`)*  
**Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py), [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py))  
**Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**

---

## 1. Executive Summary

This `REV2` governance clarification proposal addresses the three targeted open findings—**`IGR-001` (`DEC-07`)**, **`IGR-002` (`DEC-04`)**, and **`IGR-003` (`DEC-12`)**—identified during the independent review ([ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV1.md), commit `9711bc125fcb669600430a9bac0ea2d94a39aca0`) of [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md).

Specifically, `REV2` proposes—subject to explicit operator ratification:
1. **`DEC-07` (`IGR-001`) — `EXCLUDED` Posture for Ultron Core Source:** Excludes Ultron's own source repository outside `D:\Ultron-KrnkReddy-Agent\workspace` (`core/`, `actions/`, `main.py`, `ui.py`, `dashboard/`, `config/`, `plugins/`, `memory/`, `tests/`, `safety_patch_backups/`) from all code-agent reads, writes, and executions—closing `code_helper:explain` (`NET_UPLOAD`) cloud source exfiltration—while defining strict `ENG-03`/reparse/volume/`PROHIB-04` controls for configurable external user project repositories.
2. **`DEC-04` (`IGR-02`) — Finite Dashboard Token Lifetimes & Progressive Lockout Policy:** Preserves `DEC-04` Option A (`127.0.0.1` loopback default; LAN `0.0.0.0` disabled unless explicitly opted in with mandatory TLS) and proposes candidate defaults (`bearer_ttl = 1 hour`, `device_ttl = 7 days`, progressive `POST /login` lockout, fail-closed TLS check, zero unexpiring tokens) for operator ratification before `P1.1`.
3. **`DEC-12` (`IGR-003`) — Precise Audit Ledger Integrity Wording:** Keeps `DEC-12` Option A (`logs/audit_stage1b.jsonl` local SHA-256 hash chain; zero remote logging) unchanged and adopts technically defensible language distinguishing accidental corruption/naive edit detection from same-user full-chain recomputation limits.

**This document implements nothing, modifies no source/test/config/CSV/REV1/Phase 0 document, and grants zero implementation authority.** Every proposed clarification below carries status **`PROPOSED — OPERATOR RATIFICATION REQUIRED`**.

---

## 2. Independent Finding Traceability Matrix (`IGR-001` through `IGR-003`)

| Finding ID | Decision Affected | Observed Baseline / Review Evidence (`SOURCE_VERIFIED`) | Proposed `REV2` Resolution *(Unratified)* | Blocked Downstream Gates |
|---|---|---|---|---|
| **`IGR-001`** (`HIGH`) | **`DEC-07`** *(Opt A ratified at high level; `RO vs excluded` & external schema open)* | `CORRECTED_OPEN_DECISIONS.md:55` states Ultron's own source is ***"read-only or excluded"***. [actions/code_helper.py:49-85, 349-374](file:///D:/Ultron-KrnkReddy-Agent/actions/code_helper.py#L349-L374) proves `_explain_action` reads `file_path` unchecked and uploads up to `4,000` chars to Gemini (`L371`, `NET_UPLOAD`); `file_processor.py:485-516` uploads up to `30,000` chars. Configurable external project repos lack schema & volume/exclusion rules. | **Recommend `EXCLUDED`** on Ultron source (`core/`, `actions/`, `main.py`, `ui.py`, complete repo outside `workspace/`), plus explicit external-repo schema, `ENG-03` + Win32 reparse handle validation, volume/`DEC-10A` rules, `PROHIB-04` lock, & formal exception gate (`PROPOSED — OPERATOR RATIFICATION REQUIRED`). | `D0.3`, `P3.2`, `P4.1`, `P4.2` *(crosses `DEC-10A`, `PROHIB-04`)* |
| **`IGR-002`** (`HIGH`) | **`DEC-04`** *(Opt A ratified for loopback default; TTLs/lockout open)* | `1h` and `7d` in `CORRECTED_OPEN_DECISIONS.md:52` were non-approved examples inside Option B. Baseline [dashboard/server.py:490, 499, 682-725](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L720-L725) stores unexpiring `_tokens`/`_device_sessions`, lacks `/login` lockout (`L682-701`), leaks `?token=` (`L944`), leaves WS open on `/api/revoke-devices` (`L804-810`), and allows HTTP fallback (`L394`). | Keep `DEC-04 Opt A` (`127.0.0.1` default) distinct and propose candidate parameters: `bearer_ttl = 1 hour`, `device_ttl = 7 days`, progressive login lockout (`5` failures / `15m` window / `15m` -> `24h` backoff + PIN invalidation), mandatory opt-in LAN TLS fail-closed check, zero infinite tokens (`PROPOSED — OPERATOR RATIFICATION REQUIRED`). | `P1.1` *(intersects `P1.3`, `P3.3`, `DEC-06`)* |
| **`IGR-003`** (`MEDIUM`) | **`DEC-12`** *(Opt A selected by delegation; wording overclaimed)* | `REV1` `L43` & `RECONCILIATION_REPORT.md:25` described unanchored local `logs/audit_stage1b.jsonl` SHA-256 chaining as `"tamper-evident"`, while single-process user compromise (`INV-02` / `ENG-05`) allows rewriting and recomputing hashes. | Keep **`DEC-12 Option A` unchanged** (zero remote sink) and replace unqualified `"tamper-evident"` with precise wording scoping assurance to accidental corruption, truncation, and naive non-recomputed edits (`PROPOSED — OPERATOR RATIFICATION REQUIRED`). | `P3.1` (`logs/audit_stage1b.jsonl` telemetry & acceptance tests) |

---

## 3. TASK 1 — `DEC-07`: Ultron Source Access & External Repositories (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)

### 3.1 Existing Ratified Choice vs. Proposed `REV2` Clarification

- **Already Selected Direction (`REV1` `EXPLICIT_OPERATOR_SELECTION`):** `DEC-07 Option A` — General FS roots are fixed (`D:\Ultron-KrnkReddy-Agent\workspace`, `%USERPROFILE%\Desktop`, `%USERPROFILE%\Documents`, `%USERPROFILE%\Downloads`) rather than `[Path.home()]`.
- **Proposed `REV2` Clarification (`PROPOSED — OPERATOR RATIFICATION REQUIRED`):**

> **Recommendation: `EXCLUDED` (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)**
> 1. **Complete Exclusion of Ultron Core Repository:** Exclude Ultron's own source repository (`D:\Ultron-KrnkReddy-Agent\` — explicitly `core/`, `actions/`, `main.py`, `ui.py`, `dashboard/`, `config/`, `plugins/`, `memory/`, `tests/`, `safety_patch_backups/`, and all root scripts/governance files, **except** the designated working sandbox subdirectory `D:\Ultron-KrnkReddy-Agent\workspace`) from **all** code-agent and filesystem-tool read (`FS_READ`), write (`FS_WRITE`), delete (`FS_DELETE`), and subprocess execution (`SUBPROCESS_EXEC`) access.
> 2. **Closure of `NET_UPLOAD` Cloud Exfiltration:** Block `code_helper` (`write`, `edit`, `explain`, `run`, `build`, `optimize`, `screen_debug`), `dev_agent`, `git_sentinel`, `file_processor` (`_process_code` / `text` / `unknown`), `file_controller`, and `workspace_recall` from resolving any path inside the excluded Ultron repository tree.
> 3. **Separate External User Project Repository Configuration:** Allow external user project repositories (outside `D:\Ultron-KrnkReddy-Agent\`) only via an explicit, boot-loaded, out-of-band operator configuration allowlist obeying the mandatory boundary rules in §3.3 below.
> 4. **Formal Exception Process:** Any future need to read, inspect, or modify Ultron's own repository via agent tools requires a **separate, explicit, time- or scope-bounded written operator authorization and architecture revision**, never an ad-hoc prompt override or runtime config write.

### 3.2 Why Read-Only Access Alone Does Not Prevent `NET_UPLOAD`

Allowing `READ_ONLY` (`FS_READ`) access to `core/`, `actions/`, `main.py`, and `ui.py` protects against in-place file corruption, **but fails to prevent source code exfiltration**:
- As directly observed in [actions/code_helper.py:349-374](file:///D:/Ultron-KrnkReddy-Agent/actions/code_helper.py#L349-L374), `code_helper:explain` calls `_read_file(file_path)` (`L66-75`) and immediately passes up to `4,000` characters (`L366`) into `_get_gemini().generate_content(prompt)` (`L371`) — an outbound **`NET_UPLOAD`** sink to an external cloud API.
- Similarly, [actions/file_processor.py:485-516](file:///D:/Ultron-KrnkReddy-Agent/actions/file_processor.py#L485-L516) (`explain`, `review`, `summarize`, `test`, `<fallback_custom>`) transmits up to `30,000` characters of code to Gemini, and `file_controller:read` / `workspace_recall` return file contents into model context, enabling subsequent tool calls or prompts to leak Ultron's authorization logic, security gates, local paths, or adjacent config files (`config/`, legacy `safety_patch_backups/`).
- Therefore, **`READ_ONLY` is NOT equivalent to confidentiality protection** unless paired with a hard `NET_UPLOAD` deny-rule across all AI analysis tools—which would cripple `code_helper:explain` anyway. Selecting **`EXCLUDED`** provides a clean, single enforcement boundary in PEP and handle validation.

### 3.3 Proposed Technical Contract for Configurable External Project Repositories (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)

| Boundary Element | Proposed Specification Requirement (`PROPOSED`) |
|---|---|
| **Allowed Roots & Config Immutability** | Stored in an operator-managed configuration section (`authorized_external_repos`) readable at PEP boot (`D0.3`/`P3.2`); **immutable to all LLM tools, remote `T2` ingress, and `T3` background workers** (`actions/` may never mutate allowed roots at runtime). |
| **Canonical Path Normalization (`ENG-03`)** | Strict `[A-Za-z]:\` local drive prefix; reject embedded `:` alternate data streams (ADS), `\\.\`/`\\?\` device namespaces, UNC network paths, Windows `8.3` short names (`~1`), trailing spaces/dots, and DOS device names (`CON`, `PRN`, `AUX`, `NUL`, `COM1-9`, `LPT1-9`). |
| **Symlink / Junction / Reparse Handling** | Verify path containment post-canonicalization **and** via Win32 kernel handle resolution (`CreateFileW(..., FILE_FLAG_OPEN_REPARSE_POINT)` + `GetFinalPathNameByHandleW`), rejecting any symlink, NTFS directory junction, or mount point whose final target resolves outside the authorized root or into `PROHIB-04`. |
| **Volume Boundaries & `DEC-10A` Trash** | Cross-volume `os.replace()` fails (`WinError 17` / `EXDEV`). Every external drive letter (`E:\`, `F:\`, etc.) hosting a configured external repository **MUST** map to a dedicated operator-writable volume-local `.ultron_trash` root on that same drive (`ENG-04`, `DEC-10A Opt A`), or disallow `FS_DELETE` on that volume if no `.ultron_trash` root is initialized. |
| **Non-Overridable `PROHIB-04` Exclusions** | Adding an external repository root **never** exempts `.git/`, `.env` (and `.env.*`), `.ssh/`, `.aws/`, private keys/certs (`*.pem`, `*.key`, `*.pfx`), Windows/OS system directories (`C:\Windows`, `Program Files`, `AppData` outside `.ultron_trash`), or `D:\Ultron-KrnkReddy-Agent\` outside `workspace/`. |
| **Repo-Tool Sink Scoping** | Require explicit per-tool policy classification (`code_helper`/`dev_agent`/`git_sentinel`) inside external repos (`T1_LOCAL` only; mutating/execution steps `CONFIRM_REQUIRED`; process execution confined inside `UltronEphemeralJob` `P4.3`; `DEC-06 Opt A` keeps `T2_REMOTE` excluded from external repo writes). |

### 3.4 Trade-Offs & Unresolved Questions (`DEC-07`)

- **Security vs. Usability Trade-Off:** `EXCLUDED` prevents Ultron from self-inspecting or explaining its own codebase using voice/HUD code tools, requiring an explicit manual developer workflow outside Ultron's tools. This intentionally trades convenience for zero unintended source disclosure or self-edit risk.
- **Unresolved Questions for Operator Ratification:**
  1. Should `D:\Ultron-KrnkReddy-Agent\workspace` remain the sole readable/writable directory inside the repo tree (recommended), or are there additional non-source subdirectories (none recommended)?
  2. When configuring an external project repository, should it grant **`FS_READ + FS_WRITE + SUBPROCESS_EXEC` (all `CONFIRM_REQUIRED` on `T1`)**, or default new external entries to **`FS_READ` only** unless write/exec is explicitly flagged per repo?
  3. Should `code_helper(action="explain", code="<raw_snippet>")` (without `file_path` `actions/code_helper.py:350-355`) remain allowed for pasted non-file snippets under `T1` `CONFIRM_REQUIRED`?

---

## 4. TASK 2 — `DEC-04`: Dashboard Finite-Lifetime Token & Lockout Policy (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)

### 4.1 Distinction Between Selected `DEC-04 Option A` and Proposed Additional Parameters

- **Already Selected Direction (`REV1` `EXPLICIT_OPERATOR_SELECTION`):** **`DEC-04 Option A`** — Keep `DashboardServer` bound strictly to loopback **`127.0.0.1`** by default; `0.0.0.0` LAN exposure is disabled unless explicitly enabled by the operator with verified TLS.
- **Proposed Additional Parameter Values (`PROPOSED — OPERATOR RATIFICATION REQUIRED` — NOT Approved Today):** None of the numeric TTLs (`1h`, `7d`) or lockout thresholds below have been approved; `1h` and `7d` are evaluated here strictly as **candidate defaults**. Baseline [dashboard/server.py:490, 499, 682-725](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L682-L725) currently sets **no expiry** on tokens/sessions and **no PIN rate limiting**.

### 4.2 Evaluated Candidate Policy Parameters (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)

| Parameter / Control | Proposed Candidate Value (`PROPOSED — OPERATOR RATIFICATION REQUIRED`) | Baseline Contrast (`SOURCE_VERIFIED`) | Rationale & Operational Effect |
|---|---|---|---|
| **Bearer Token TTL (`bearer_ttl`)** | **`1 hour` (`3,600` seconds)** using `time.monotonic()` absolute expiry from issuance *(zero sliding auto-renewal across idle sessions)*. | `self._tokens` (`server.py:490`) never expires until process restart or `/api/revoke-devices` gap fix. | Caps blast radius of leaked HTTP/WebSocket bearer tokens to a single `1h` active window across both loopback (`127.0.0.1`) and opt-in LAN sessions. Active WebSockets (`L841, L1134`) must reject frames / disconnect (`code=4001`) once `bearer_ttl` elapses. |
| **Device Session TTL (`device_ttl`)** | **`7 days` (`604,800` seconds)** maximum absolute lifetime *(with immediate revocation via `/api/revoke-devices` and process-boot key rotation clearing ephemeral runtime `_tokens`/`_aes_cache`)*. | `self._device_sessions` (`server.py:499, 725`) never expires & is the only structure cleared on `/api/revoke-devices` (`L809`). | Eliminates indefinite persistent QR device pairings without constant re-pairing; still bounded by an absolute `7`-day re-enrollment ceiling. *(Requires defining persistence behavior if cross-restart or process-ephemeral.)* |
| **Progressive Login Lockout Tuple (`POST /login`)** | **Concrete Proposed Tuple:**<br>- **Failure threshold:** **`5` consecutive invalid PIN attempts**<br>- **Counting window:** **`15 minutes` (`900s`)** rolling window (per client source IP **plus** global ceiling of `15` failures across all IPs on the active 6-char PIN)<br>- **Initial lockout duration:** **`15 minutes` (`900s`)** returning `HTTP 429` (`Retry-After`) + expiring the active 6-char PIN (`_pending_keys.clear()` after `5` global failures to prevent distributed guessing)<br>- **Escalation:** Exponential doubling on repeated post-lockout failures: **`15m -> 30m -> 60m -> ...` capped at `24 hours`**<br>- **Reset behavior:** Per-IP counter resets upon a valid PIN login or cleanly after the active cooldown elapses with zero new invalid tries; manual admin UI `Remote Control` reset can issue a fresh 6-char PIN (`_pending_keys`). | `POST /login` (`server.py:682-701`) has **zero lockout / zero rate limit** against brute-forcing `_KEY_CHARS` 6-char PINs (`600s` window). | Bounds 6-char PIN brute-force from millions of guesses/hour to at most `5` guesses per cooldown per IP (`15` global before PIN invalidation), eliminating online guessing viability even if LAN is later opted into. |
| **LAN Exposure & Mandatory TLS Gate** | **`127.0.0.1` loopback ONLY by default** (`server.py:1206` `host="0.0.0.0"` changed to `127.0.0.1`). Enabling LAN requires an **explicit opt-in flag** (`dashboard.allow_lan=true` / explicit CLI/config) **AND** validated `cryptography` TLS key + cert (`ultron.key`, `ultron.crt`). | `server.py:1206` binds `0.0.0.0` unconditionally and falls back to plain HTTP if `cryptography` fails (`L394`). | Prevents accidental LAN exposure and stops automatic boot firewall UAC elevation (`server.py:99-232`) when operating loopback-only. |
| **TLS Failure Behavior** | **Fail closed:** If LAN `0.0.0.0` is opted into and `cryptography` is unavailable or cert/key generation/loading fails, **refuse to bind non-loopback listener** (raise explicit startup error; `0` HTTP fallback on `0.0.0.0`). | `server.py:394` downgrades silently to HTTP on exception. | Guarantees zero plaintext LAN credential, token, or AES key transmission. |
| **Zero Unexpiring Tokens** | **Prohibit infinite tokens (`ttl <= 0` or `None` rejected at startup):** Both `_tokens` and `_device_sessions` store monotonic/UTC expiration timestamps validated on **every** HTTP request, upload, WS handshake, and per-WS message frame; `/api/revoke-devices` purges ALL stores (`_device_sessions`, `_tokens`, `_token_keys`, `_aes_cache`) & closes all active `_clients` WS sockets (`code=4001`), and removes `?token=` query auth (`L944`). | Zero expiry checks in `_auth()`/`_clients`; `?token=` leaked in URL (`L944`). | Closes stale sessions cleanly alongside `§2.1` mandatory controls (`DEC-06 Opt A` also keeps `/api/command` & `/ws` strictly `SAFE + L=NO` post-`P3.3`, failing closed `503` in `P1.1`). |

### 4.3 Security vs. Usability Trade-Offs & Unresolved Questions (`DEC-04`)

- **Security vs. Usability Trade-Offs:**
  - `1h` `bearer_ttl` stops stolen token reuse quickly, requiring client re-authentication/refresh every `60` minutes during prolonged sessions. Under `DEC-06 Opt A` (strict read-only `T2_REMOTE`), `1h` re-auth is low-friction compared to losing session integrity.
  - `7d` `device_ttl` bounds abandoned phones/tablets without daily QR re-pairing, though multi-day persistence implies device records either survive restarts (requiring secure storage/HMAC binding) or remain process-bound (`7d` uptime cap).
  - Global `15`-failure PIN invalidation alongside per-IP `5`-failure exponential backoff stops distributed guessing across a subnet, at the trade-off that a hostile LAN peer can force the desktop operator to press `Remote Control` again to mint a new 6-char PIN when LAN mode is opted in.
- **Unresolved Questions for Operator Ratification:**
  1. Confirm acceptance of candidate **`bearer_ttl = 1 hour`** (fixed vs re-issue from valid `device_token`) and **`device_ttl = 7 days`** (in-memory process-bound vs persistent across restarts).
  2. Confirm the progressive lockout tuple (**`5` tries / `15m` window / `15m` initial -> `24h` max + `15` global PIN invalidation**).
  3. Confirm whether loopback (`127.0.0.1`) health checks still require full `Bearer` auth (`recommended: YES`) and whether local-process dashboard routes stay fail-closed (`HTTP 503`) until `P3.3` PEP activates.

---

## 5. TASK 3 — `DEC-12`: Audit Ledger Security Wording (`IGR-003` — `PROPOSED — OPERATOR RATIFICATION REQUIRED`)

- **Selected Option Preserved Unchanged:** **`DEC-12 Option A`** (`logs/audit_stage1b.jsonl` local sequentially SHA-256 hash-chained log; **no off-host syslog/webhook service introduced**).
- **Proposed Standardized Wording (`PROPOSED — OPERATOR RATIFICATION REQUIRED`):**

> **"Local SHA-256 JSONL chaining can detect accidental corruption, truncation, and naive edits that do not recompute the chain. Without an independently protected checkpoint or external trust anchor, it does not provide reliable tamper resistance against an attacker with sufficient access to rewrite the ledger and recompute hashes."**

- **Why This Change Is Required (`IGR-003`):** Prior phrasing (`"tamper-evident"`) can mislead reviewers into assuming protection against local same-user compromise. Under Windows Medium-Integrity single-process execution (`INV-02`, `ENG-05`), malware or compromised code running as the same user can truncate or rewrite `logs/audit_stage1b.jsonl` and recompute every SHA-256 chain link deterministically. The revised phrasing states exact assurance without altering `DEC-12` Option A.

---

## 6. TASK 4 — Cross-Dependency Review Matrix *(All Implementation Dependencies Remain Unsatisfied)*

*(None of the dependencies below are satisfied in code today; all mark **`NOT_IMPLEMENTED` / `UNSATISFIED`** until explicit Phase authorizations execute.)*

| Dependency / Decision | Exact Effect of `REV2` Clarifications (`DEC-07 EXCLUDED`, `DEC-04 TTL/Lockout`, `DEC-12 Wording`) | Current Satisfaction Status |
|---|---|---|
| **`D0.3` (Derived `411` Policy Catalog Freeze)** | Resolves `DEC-07 Opt A` ambiguity cleanly: forces all `core/`, `actions/`, `main.py`, `ui.py`, `dashboard/`, `config/`, `safety_patch_backups/` paths outside `workspace/` to **`BLOCKED`** for all code/FS tools (alongside `DEC-05 Opt A` `system_command` -> `BLOCKED`, `DEC-11B Opt A` `self_evolution` all `4` -> `BLOCKED`, and `DEC-06 Opt A` remote restrictions). | **`UNSATISFIED`** (`411`-row catalog table rewrite awaiting `REV2` operator ratification) |
| **`P1.1` (Dashboard Fail-Closed & Auth Hardening)** | Unblocks concrete `P1.1` spec targets once ratified: `127.0.0.1` loopback default, mandatory TLS opt-in fail-closed check, `1h` `bearer_ttl` + `7d` `device_ttl` expiry enforcement, `5`-fail/`15m` progressive lockout, `/api/revoke-devices` full purge + WS `4001` close, `?token=` removal, & disabling boot UAC `.bat` + `/api/clipboard` + `/api/pc-control` (`HTTP 503` pre-PEP). | **`UNSATISFIED`** (`0/5` controls implemented in `dashboard/server.py`) |
| **`P1.2` (Telegram Identity Gate)** | Indirect alignment: reinforces disabling remote `code_helper`/`file_controller` disclosure routes (`TelegramBot` `1:1` private DM allows only `SAFE + L=NO` queries per `DEC-03 Opt A` + `DEC-06 Opt A`; direct slashes fail-closed pre-`P3.3`). | **`UNSATISFIED`** (`telegram_bot.py` unhardened) |
| **`P1.3` (Caller-Provenance Isolation `T1`/`T2`/`T3`)** | Reinforces strict boundary preventing untrusted `T2` dashboard/Telegram traffic or `T3` background workers from triggering `T1` code/FS actions or reading Ultron core repository internals. | **`UNSATISFIED`** (`main.py:2868-3028` still injects into `T1`) |
| **`P3.1` (Central PEP & Audit Ledger)** | Sets accurate acceptance tests for `logs/audit_stage1b.jsonl` under `DEC-12 Opt A` (chain continuity & corruption/truncation detection verification, without false `Opt B` off-host immutability assertions). | **`UNSATISFIED`** (`0` hits for `ConfirmationGate`/`audit_stage1b.jsonl`) |
| **`P3.2` & `P3.3` (Boot Freeze & Atomic PEP Cutover)** | Requires boot-time freeze of immutable `authorized_external_repos` alongside `ActionRegistry`/`PluginRegistry`, atomic removal of `confirm.request()` writers, and enforcement of `code_helper:explain` / `file_processor:code` exclusion inside PEP before executing handlers. | **`UNSATISFIED`** (`P3` not started; Stage 1A frozen & unwired) |
| **`DEC-06` (`T2_REMOTE` Strictly `SAFE + L=NO`)** | Harmonizes completely: remote callers cannot touch `workspace/`, external project repos, `/screen`, `/camera`, `/api/clipboard`, `/api/pc-control`, or Ultron core source (`EXCLUDED`). | **`UNSATISFIED`** (`main.py:793` still exposes 59 tools) |
| **`DEC-10A` (Per-Volume `.ultron_trash`)** | Tightly coupled with `DEC-07` external repos: every external volume (`C:\`, `D:\`, or user-configured external repo drives) must initialize a dedicated same-volume `.ultron_trash` (or disallow deletion on unconfigured drives) to avoid `EXDEV` `os.replace()` failures. | **`UNSATISFIED`** (`0` `.ultron_trash` manager exists; baseline uses `send2trash`) |
| **`PROHIB-04` (Credential Path Non-Exemption)** | Explicitly mandates that even when an operator configures an external repository root under `DEC-07`, `.git/`, `.env*`, `.ssh/`, `.aws/`, private key/cert files, & OS system directories remain unconditionally denied before any read, write, edit, or `NET_UPLOAD`. | **`UNSATISFIED`** (`[Path.home()]` allows `.ssh`/`.env` today) |

---

## 7. Operator Ratification Section *(Pending Human Sign-Off — Do Not Auto-Approve)*

| Clarification Item | Proposal Summary (`PROPOSED — OPERATOR RATIFICATION REQUIRED`) | Ratification Choice *(To Be Marked by Operator)* | Status |
|---|---|---|---|
| **`DEC-07-CLAR-1`** (`IGR-001`) | Ultron core repository access posture: **`EXCLUDED`** outside `D:\Ultron-KrnkReddy-Agent\workspace` (recommended; stops `code_helper:explain` `NET_UPLOAD`) vs. alternative explicit guard. | `[ ] APPROVE EXCLUDED (Rec.)` \| `[ ] REJECT / SPECIFY ALTERNATIVE` | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`DEC-07-CLAR-2`** (`IGR-001`) | External user project repository governance: out-of-band boot-frozen allowlist, `ENG-03` + Win32 handle reparse checks, `PROHIB-04` precedence, per-volume `DEC-10A` `.ultron_trash`, & default read vs read/write/exec scope. | `[ ] APPROVE CONTRACT` \| `[ ] SPECIFY SCOPE RULES` | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`DEC-04-CLAR-1`** (`IGR-002`) | Candidate dashboard lifetimes & fail-closed rules: **`bearer_ttl = 1 hour`**, **`device_ttl = 7 days`**, progressive lockout (**`5` fails / `15m` window / `15m -> 24h` + `15` global PIN reset**), explicit LAN TLS opt-in gate with fail-closed HTTP denial, zero unexpiring tokens. | `[ ] APPROVE CANDIDATE VALUES` \| `[ ] PROVIDE CUSTOM TTLs/THRESHOLDS` | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`DEC-12-CLAR-1`** (`IGR-003`) | Adopt revised non-overclaiming integrity wording for **`DEC-12 Option A`** (`logs/audit_stage1b.jsonl` sequential SHA-256 chain detects corruption/truncation/naive edits only; not tamper-resistant against same-user full recomputation). | `[ ] APPROVE WORDING CLARIFICATION` \| `[ ] REVISE` | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |

- **Operator Name / Ratification Date:** `PENDING`
- **Explicit Implementation Authorization Granted Below?:** **`NO — NOT AUTHORIZED`**

---

## 8. Explicit Implementation Authorization Boundary

1. **Governance Clarification Proposal Only:** This `REV2` proposal defines candidate refinements (`IGR-001`, `IGR-002`, `IGR-003`) for human operator ratification and makes zero decisions on the operator's behalf.
2. **Zero Code / Env Changes:** No application source file, test file, configuration file, Stage 1A file, CSV inventory, or `REV1`/Phase 0 document was modified.
3. **Separate Implementation Gate:** Even after operator ratification of `REV2`, **zero** implementation changes (`Phase 1`–`5`) may begin without explicit, phase-scoped written operator implementation authorization.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**
