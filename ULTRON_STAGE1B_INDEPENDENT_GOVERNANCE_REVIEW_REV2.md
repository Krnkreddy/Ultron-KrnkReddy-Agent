# ULTRON — INDEPENDENT GOVERNANCE REVIEW OF STAGE 1B CLARIFICATION PROPOSAL (REV2)

**Review Identifier:** `STAGE1B-GOV-IGR-REV2`  
**Review Date:** `2026-12-07`  
**Repository:** `D:\Ultron-KrnkReddy-Agent`  
**Branch:** `ultron-safety-hardening`  
**Published Baseline Commit Reviewed:** `5582b0c7bf7d92efe9df1503533e5840765b54f5` (`REV2` Proposal)  
**Target Reviewed:** [ULTRON_STAGE1B_GOVERNANCE_CLARIFICATION_PROPOSAL_REV2.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CLARIFICATION_PROPOSAL_REV2.md) (`27,329 B` \| `SHA-256: 4CC20E379BC7F63CC598FAF44AFB94F4F25ED5A91B963298755D62B5F4DE65B9`)  
**Operating Mode:** STRICT READ-ONLY TECHNICAL & GOVERNANCE REVIEW  
**Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py), [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py))  
**Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**

---

## 1. Executive Review Verdict

### **`CONDITIONAL PASS — DEC-12 VERIFIED; DEC-07 SUFFICIENT AFTER TECHNICAL CLARIFICATION; DEC-04 LOCKOUT/SESSION DESIGN REQUIRES REVISION BEFORE RATIFICATION`**

Independent adversarial review of [ULTRON_STAGE1B_GOVERNANCE_CLARIFICATION_PROPOSAL_REV2.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CLARIFICATION_PROPOSAL_REV2.md) against [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md), [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV1.md), [ULTRON_STAGE1B_PHASE0_SIGN_OFF_AND_STAGE1B_HANDOFF.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_SIGN_OFF_AND_STAGE1B_HANDOFF.md), `ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv`, and live repository source code (`dashboard/server.py`, `actions/code_helper.py`, `actions/file_controller.py`, `actions/git_sentinel.py`, `actions/dev_agent.py`, `actions/workspace_recall.py`) determines:

- **`IGR-003` / `DEC-12` (Audit Ledger Wording): `PASS` / Technically Sound.** Keeps `DEC-12 Option A` unchanged (`0` off-host logging added) and states exact limits against same-user full-chain recomputation.
- **`IGR-001` / `DEC-07` (Source Repository Exclusion): Verdict = `SUFFICIENT ONLY AFTER SPECIFIED CLARIFICATION`.** Selecting `EXCLUDED` over `READ_ONLY` is governance-sound and correctly eliminates `code_helper:explain` `NET_UPLOAD` disclosure, **but** requires tightening Win32 handle TOCTOU / `FILE_FLAG_OPEN_REPARSE_POINT` semantics, NTFS hard-link (`nNumberOfLinks > 1`) protection, non-tool/alternate module exclusions (`git_sentinel` defaulting `_BASE_DIR`, `workspace_recall`, `desktop`, `purge_protocol`, `macro_protocol`, `browser_control`, `open_app`, `ui.py:5665`), and shared primitive-level enforcement.
- **`IGR-002` / `DEC-04` (Token Lifetimes & Lockout): Critical Design Flaws / Internal Contradictions Identified (`REVISE BEFORE RATIFICATION`).** While `DEC-04 Option A` (`127.0.0.1` default) remains valid, the newly proposed `REV2 §4.2` mechanics contain: (1) a self-contradictory global `_pending_keys.clear()` threshold (`15` vs `5` failures) enabling trivial LAN DoS against desktop QR/PIN pairing; (2) zero lockout coverage on sibling auth routes **`GET /auto-login?key=`** (`server.py:703`) and **`POST /api/device-login`** (`server.py:781`), allowing brute-force & unbounded `1h` token minting; (3) no `/logout` route anywhere in `dashboard/server.py` and omission of **`GET /api/tts?token=` (`L614`)** from query-token cleanup; and (4) unresolved contradiction between `time.monotonic()` vs UTC wall-clock expiry across restarts for a `7d` `device_ttl`.
- **`CROSS-DEP` (`DEC-06`): Overclaimed Remote Restriction Scope (`REV2 §6 L132`).** CSV marks `file_controller:list/find/info`, `git_sentinel:status/diff/log` (`L49` defaults to `_BASE_DIR`!), and `workspace_recall:search/recent/stats` as `SAFE | L=NO | R=YES` — contradicting `REV2`'s broad claim that `DEC-06 Opt A` prevents remote callers from touching `workspace/` or external repos without explicit `D0.3` sub-operation restrictions.

> [!CAUTION]
> **NO CONTROL IS IMPLEMENTED & STAGE 1B IS NOT AUTHORIZED:** Every proposed mechanism in `REV2` and this review remains **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** with `0` source implementation hits today. Stage 1A remains **FROZEN**; Stage 1B implementation remains **NOT AUTHORIZED**.

---

## 2. Review Baseline and Verification Evidence (Task 1)

| Verification Item | Verified State (`2026-12-07`) | Evidence Details |
|---|---|---|
| **Branch & Starting `HEAD`** | `ultron-safety-hardening` \| `5582b0c7bf7d92efe9df1503533e5840765b54f5` | Matches `REV2` publication commit (`0` divergence). |
| **`REV2` Local vs. Remote Match** | `local == remote` (`True`) \| `27,329` bytes | `SHA-256: 4CC20E379BC7F63CC598FAF44AFB94F4F25ED5A91B963298755D62B5F4DE65B9`. |
| **`REV1`, `IGR-REV1`, & Handoff Unchanged** | `100%` byte-for-byte intact | `REV1` (`24,132 B`, `3EDABA91...`), `RECONCILIATION_REPORT` (`12,338 B`, `3CBD3932...`), `IGR-REV1` (`23,678 B`, `9BD3EFF6...`), `PHASE0_SIGN_OFF_AND_STAGE1B_HANDOFF` (`61,973 B`, `5FD34ED9...`). |
| **Stage 1A & Historical CSV Protected** | `100%` byte-for-byte intact | [core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) (`21,209 B`, `111C805C...`), [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py) (`21,800 B`, `60460DFE...`), [ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv) (`84,637 B`, `471D6A0F...`). |
| **Working-Tree Dirty State (`--porcelain=v2 -z`)** | Clean working tree NOT assumed; **unmodified by review** | `0` staged \| `5` pre-existing modified tracked files (`core/confirm.py`, `core/telegram_bot.py` `18,550 B` [`D270ED48...`], `main.py` `167,986 B` [`6D73DEBA...`], `memory/config_manager.py` `24,116 B` [`0C91797C...`], `ui.py` `282,479 B` [`8FD29A20...`]) \| `147` pre-existing untracked files untouched. |

---

## 3. Independent Findings by Target (`IGR-001`, `IGR-002`, `IGR-003` & Cross-Dependencies)

| ID | Severity | Finding Focus | Directly Observed Evidence | Impact & Required Resolution |
|---|---|---|---|---|
| **`REV2-F1`** *(`IGR-002`)* | **`HIGH`** | **Global `_pending_keys.clear()` DoS & Self-Contradictory Failure Ceiling (`5` vs `15`)** | `REV2 §4.2 L91` writes BOTH *"global ceiling of `15` failures across all IPs"* AND *"expiring the active 6-char PIN (`_pending_keys.clear()` after `5` global failures)"*. | Internal contradiction (`5` vs `15`), AND wiping all `_pending_keys` from unauthenticated requests allows a single attacker on LAN (or local untrusted client) to repeatedly cancel every legitimate pairing PIN/QR code (`new_key()` `server.py:508`). Replace with per-source-IP throttling + bounded backoff; do NOT globally clear all users' pending keys on unauthenticated failures (`§5`). |
| **`REV2-F2`** *(`IGR-002`)* | **`HIGH`** | **Unprotected Auth Sibling Routes (`GET /auto-login`, `POST /api/device-login`), Missing `/logout`, & `GET /api/tts?token=`** | [dashboard/server.py:703-719](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L703-L719) (`GET /auto-login?key=` accepts the exact same `_pending_keys` 6-char PIN!), [L781-801](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L781-L801) (`POST /api/device-login` exchanges `dev_tok` for a brand-new `tok` with zero lockout or refresh bound), `L601-1161` (**`0` `/logout` endpoints exist**), and [L613-617](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L613-L617) (`GET /api/tts?token=` leaks token in URL query string alongside `/uploads` `L944`). | Pin-guessing `POST /login` is trivially bypassed via `GET /auto-login?key=`; `1h` non-sliding `bearer_ttl` (`REV2 L89`) is bypassed via unlimited `POST /api/device-login` re-minting; users cannot log out a single compromised session; `/api/tts?token=` remains an exposed query-token vector. Must unify lockout across `/login`, `/auto-login`, & `/api/device-login`, bound device-login refresh policy, add `/logout`, & remove `?token=` from `/api/tts` + `/uploads`. |
| **`REV2-F3`** *(`IGR-002`)* | **`HIGH`** | **`time.monotonic()` vs. Restart Semantics Contradiction for `7d` `device_ttl` & In-Memory State** | `REV2 L89-90` specifies `time.monotonic()` for `1h` `bearer_ttl` and `7d` for `device_ttl` (`REV2 L94` writes `"monotonic/UTC expiration timestamps"`). In baseline `server.py:490, 499`, `_tokens` and `_device_sessions` are in-memory ONLY (`0` persistence), cleared on every process restart. | `time.monotonic()` is invalid across process restarts (`epoch` resets on restart). If `device_ttl = 7d` is meant to survive restarts, it must specify persisted UTC timestamps + clock-rollback handling; if process-ephemeral, restarts already purge `_device_sessions` and `7d` only applies to >=7d uptime processes (`§6`). |
| **`REV2-F4`** *(`IGR-001`)* | **`HIGH`** | **DEC-07 Containment Gaps: NTFS Hard Links, Handle-TOCTOU, Reparse Flag Misuse, & Default `_BASE_DIR` / Omitted Tools** | `REV2 §3.1 L46` lists `6` tool modules while [actions/git_sentinel.py:22, 43-49](file:///D:/Ultron-KrnkReddy-Agent/actions/git_sentinel.py#L22-L49) & [actions/workspace_recall.py:24](file:///D:/Ultron-KrnkReddy-Agent/actions/workspace_recall.py#L24) anchor defaults directly on `_BASE_DIR` (`D:\Ultron-KrnkReddy-Agent`), `actions/dev_agent.py:148,227,425` uploads to Gemini (`NET_UPLOAD`), & `desktop`/`purge_protocol`/`macro_protocol`/`workspace_matrix`/`browser_control`/`open_app`/`ui.py:5665`/`screen_processor` remain unmentioned in `L46`. In `§3.3 L63`, `CreateFileW(..., FILE_FLAG_OPEN_REPARSE_POINT)` opens a link itself rather than following it, and handle checks closing before Python path-string I/O suffer TOCTOU + miss NTFS hard links (`nNumberOfLinks > 1`) (`§7`). | Sufficient governance direction **ONLY after** specifying: (a) universal Sink/FS-primitive mediation (not a partial module list) + removing `_BASE_DIR` repo defaults, (b) Win32 handle-pinned / parent-handle + `FILE_ATTRIBUTE_REPARSE_POINT` rejection + NTFS `nNumberOfLinks == 1` guard against hard links inside `workspace/`, & (c) explicit separation of `workspace/` vs `EXCLUDED` repo tree. |
| **`REV2-F5`** *(`CROSS-DEP`)* | **`MEDIUM`** | **`REV2 §6 L132` Overclaims `DEC-06 Opt A` Blocking on `workspace/` & External Repos** | `REV2 L132` states *"remote callers cannot touch `workspace/`, external project repos..."*, whereas historical CSV assigns **`SAFE \| L=NO \| R=YES`** to `file_controller:list/find/largest/disk_usage/info` (`Rows 173, 183-185, 187`), `git_sentinel:status/diff/log` (`Rows 217, 218, 222` — leaking code diffs!), and `workspace_recall:search/recent/stats` (`Rows 319, 322, 323`). | Under `DEC-06 Opt A` (`SAFE + L=NO` allowed remotely), `T2_REMOTE` WOULD be permitted to read directory trees, workspace memory, and `git diff` on `workspace/` / external repos unless `D0.3` explicitly reclassifies those `SAFE` operations to **`L=YES` (`R=NO`)** or excludes filesystem/repo tools from `T2_REMOTE` completely! |
| **`REV2-F6`** *(`IGR-003`)* | **`LOW`** | **`DEC-12` Integrity Wording Verified (`PASS`) — Minor Boot-Boundary & `REV1` Cross-Ref Note** | `REV2 §5 L114` preserves `DEC-12 Option A` unchanged, introduces no off-host sink, and uses the exact non-overclaiming integrity wording covering accidental corruption, truncation, non-recomputed edits, same-user full recomputation, and missing external anchor. | Once `REV2` is ratified, mark earlier `"tamper-evident"` strings in `REV1 L43` & `RECONCILIATION_REPORT.md:25` as superseded, and specify plain sequential `SHA-256` chaining across restarts (since `ENG-05` HMAC keys rotate every boot). |

---

## 4. Deep-Dive Analysis: `IGR-001` (`DEC-07` Containment & Egress) — Verdict: `SUFFICIENT ONLY AFTER SPECIFIED CLARIFICATION` (Task 2)

1. **Governance Direction Verified:** Choosing **`EXCLUDED`** over `READ_ONLY` directly resolves the verified source-disclosure vector in [actions/code_helper.py:349-374](file:///D:/Ultron-KrnkReddy-Agent/actions/code_helper.py#L349-L374) (`4,000` chars `NET_UPLOAD` via Gemini) and [actions/file_processor.py:485-516](file:///D:/Ultron-KrnkReddy-Agent/actions/file_processor.py#L485-L516) (`30,000` chars `NET_UPLOAD`), plus [actions/dev_agent.py:148, 227, 425](file:///D:/Ultron-KrnkReddy-Agent/actions/dev_agent.py#L148) (`NET_UPLOAD` + `L287 shell=True`).
2. **Coverage Gaps Across All File, Subprocess & Alternate Paths:**
   - **Module-List vs. Primitive Enforcement:** `REV2 L46` names only `6` modules, whereas `git_sentinel.py:49` & `workspace_recall.py:24` default implicitly to `_BASE_DIR` (`D:\Ultron-KrnkReddy-Agent\`), and `actions/desktop.py` (`organize`, `clean`, `list`), `purge_protocol.py` (`shutil.rmtree`, `unlink`), `macro_protocol.py`, `workspace_matrix.py`, `bounty_hunter.py`, `flight_finder.py`, `browser_control.py` (`file://` / `os.startfile`), `open_app.py`, `video_player.py`, and `ui.py:5665` (`[FILE_UPLOADED]` -> `self.ui.current_file`) touch local paths outside those 6 tools. Exclusion **must** be enforced centrally in shared Stage 1B `FS_*`, `SUBPROCESS_EXEC`, `OS_LAUNCHER`, and `BROWSER_AUTOMATION` PEP/handle gates—never only per-tool inside `code_helper`—and `git_sentinel`/`dev_agent`/`workspace_recall` `_BASE_DIR` defaults must fail closed without an explicit external repo path. *(Note: `screen_processor` / `code_helper:screen_debug` can also capture IDE/editor windows on screen containing Ultron code — governable only under `T1` `CONFIRM_REQUIRED` UI boundaries, not FS checks.)*
3. **Technical Sufficiency of `REV2 §3.3` Win32 Handle Containment (`SUFFICIENT ONLY AFTER CLARIFICATION`):**
   - **Distinction Between Lexical `ENG-03` Normalization & Final Handle Verification:** Lexical validation (`[A-Za-z]:\`, rejecting `:`, `\\.\`, `\\?\`, `8.3` names, `CON`/`NUL`) filters syntactic escapes prior to I/O, while final-handle verification inspects the kernel object opened on disk. Both are needed, **neither stops TOCTOU unless operations consume the opened handle itself**:
   - **Clarification 1 — `FILE_FLAG_OPEN_REPARSE_POINT` Semantics & Directory Walk:** Opening the leaf with `FILE_FLAG_OPEN_REPARSE_POINT` returns metadata/handle for the link *without dereferencing it*; if `dwFileAttributes & FILE_ATTRIBUTE_REPARSE_POINT` is set, fail closed immediately; if not, `GetFinalPathNameByHandleW` on an opened handle verifies intermediate parent directories were not symlinks/junctions! For non-existent write targets (`CREATE_NEW`), open and verify the nearest existing **parent directory handle** first and create child components safely without following reparse points (`O_NOFOLLOW` / `OPEN_REPARSE_POINT` semantics).
   - **Clarification 2 — Handle Lifetime & TOCTOU Against External Subprocesses:** Opening a Win32 handle, calling `GetFinalPathNameByHandleW`, **closing the handle**, and calling `subprocess.run(["python", str(path)])`, `ffmpeg`, or `git` leaves a race window (`TOCTOU`) if an unprivileged/concurrent process swaps a directory component before the child opens `path`. Native Python reads/writes should read/write directly through the validated OS descriptor (`os.open`/`msvcrt.open_osfhandle`), and child processes operating on files must pass confined handles/non-swappable directories or temporary isolated copies.
   - **Clarification 3 — NTFS Hard Links (`mklink /H`):** An NTFS hard link placed inside `D:\Ultron-KrnkReddy-Agent\workspace\evil.py` pointing to the same MFT inode as `D:\Ultron-KrnkReddy-Agent\core\confirm.py` returns `D:\...\workspace\evil.py` from `GetFinalPathNameByHandleW` and carries **zero `FILE_ATTRIBUTE_REPARSE_POINT` flag**! Exclusion rules must explicitly reject files with `nNumberOfLinks > 1` (`GetFileInformationByHandle` `BY_HANDLE_FILE_INFORMATION.nNumberOfLinks > 1`) OR move the sandbox workspace onto an isolated directory/volume with strict ACLs prohibiting cross-tree links.
   - **Consistency of `boot-frozen allowlist`, `exception process`, `ENG-03`, & `PROHIB-04`:** Mutually consistent in design, provided `D:\Ultron-KrnkReddy-Agent\workspace` (located directly inside the excluded repo tree) is strictly exempted only as a canonical leaf exception with `..`/hardlink rejection, or relocated outside `D:\Ultron-KrnkReddy-Agent\`.

---

## 5. Deep-Dive Analysis: `IGR-002` Global Lockout & `_pending_keys` DoS Risk (Task 3B)

Inspecting [dashboard/server.py:508-514, 682-725, 781-810, 841-865, 1134-1216](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L682-L725) against `REV2 §4.2 L91` reveals five concrete vulnerabilities in the proposed progressive lockout design:

1. **Direct Internal Contradiction (`15` vs. `5` Failures):** `REV2 L91` states `(per client source IP plus global ceiling of 15 failures across all IPs on the active 6-char PIN)` AND immediately writes `expiring the active 6-char PIN (_pending_keys.clear() after 5 global failures)` — conflicting on whether global threshold is `5` or `15`.
2. **Unauthenticated Global Pairing DoS (`_pending_keys.clear()`):** Calling `self._pending_keys.clear()` on `5` (or `15`) invalid guesses from any unauthenticated source invalidates **every** currently waiting QR/PIN code across all legitimate clients (`new_key()` `L508`), allowing continuous denial of remote pairing by sending `5` bad POSTs whenever LAN binding is opted in.
3. **Critical Sibling Bypass (`GET /auto-login?key=` & `POST /api/device-login`):**
   - `GET /auto-login?key=` (`server.py:703-719`) validates `key in self._pending_keys` — the **exact same 6-char uppercase PIN table (`_pending_keys`)** — yet `REV2 L91` applies lockout ONLY to `POST /login` (`L682`)!
   - `POST /api/device-login` (`L781-801`) validates `device_token` with zero rate-limit or failure tracking.
4. **Client Identity, NAT Collateral DoS & Proxy Header Spoofing:** Keying solely on raw `client.host` without explicitly forbidding `X-Forwarded-For` / `Forwarded` trust invites trivial IP spoofing if behind a proxy, whereas on shared LAN/guest Wi-Fi NAT one misbehaving client triggers up to **`24h` exponential lockout** for all peers sharing that IP.
5. **Async Concurrency & Process-Restart Erasure:** Updating failure dict + checking `_pending_keys` requires an `asyncio.Lock` around `new_key`, `/login`, `/auto-login`, & `/api/device-login` to prevent concurrent task interleaving; furthermore, in-memory lockout state resets to zero if Ultron restarts (whether restarts clear `_pending_keys` anyway vs persisted device lockout).

### Recommended Safer Lockout Policy (`PROPOSED — OPERATOR RATIFICATION REQUIRED` — Not Approved Today)
- Apply one shared `asyncio.Lock`-protected rate limiter across **`POST /login`**, **`GET /auto-login`**, AND **`POST /api/device-login`** using direct TCP peer `request.client.host` (never trusting `X-Forwarded-For`/`Forwarded` unless an explicit localhost reverse-proxy contract is later ratified).
- Replace global `_pending_keys.clear()` DoS with: (i) **per-IP exponential cooldown** (`5` fails in `15m` -> `15m -> 30m -> 60m -> 24h` cap returning `HTTP 429 Retry-After`), AND (ii) **per-PIN max-attempt binding** (`_pending_keys` entries track their own attempt budget and are invalidated individually on high global error budget e.g. `20` invalid guesses, OR UI notifies operator cleanly rather than silently breaking unrelated sessions). Note that if `DashboardServer` restarts, process-local `_pending_keys` naturally regenerate cleanly while any persistent lockouts would require separate persisted storage if cross-restart lockout retention is desired.

---

## 6. Deep-Dive Analysis: `IGR-002` `time.monotonic()`, Token Refresh & Restart Semantics (Task 3A)

Inspecting [dashboard/server.py:490, 499, 689-725, 781-810, 841-865, 944, 1134-1161](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L490-L500) establishes:

1. **Why `time.monotonic()` Cannot Span Restarts (`REV2 L89-94` Contradiction):**
   - `time.monotonic()` measures arbitrary process/OS boot-relative seconds — ideal inside one running process (`1h` `bearer_ttl`, immune to NTP/clock skew), **completely invalid after process restart**.
   - Yet `REV2 L90` specifies `7d` `device_ttl` (`"avoiding daily QR re-pairing"`) while `L94` writes `"monotonic/UTC expiration timestamps"` ambiguously. Current `_device_sessions` (`L499`) is strictly **in-memory** (`dict`), so restarting Ultron already wipes all `dev_tok` pairings immediately (`7d` never survives a restart today!).
   - **Clarification Required:** Explicitly split the clock contract into two mutually exclusive choices (`PROPOSED — OPERATOR RATIFICATION REQUIRED`):
     - **`bearer_ttl` (`1 hour`):** Strictly **in-memory process-ephemeral**, enforced via **`time.monotonic()`**, invalidated cleanly by any restart, WebSocket expiry (`code=4001`), `/api/revoke-devices`, or new **`POST /logout`** endpoint.
     - **`device_ttl` (`7 days`):** Either **(Option 1 — Process-Ephemeral):** in-memory via `time.monotonic()` (all paired devices must re-pair after Ultron restart, capping max session uptime at `7d`), OR **(Option 2 — Restart-Persistent):** persisted signed record using timezone-aware **`UTC` (`datetime.now(timezone.utc)`)** `issued_at_utc` + `expires_at_utc`, rejecting tampered/negative-skew clock anomalies (`>5m` backward UTC jump invalidates persisted devices cleanly).
2. **Token Refresh / Renewal Contradiction (`POST /api/device-login` `L781-801`):**
   - `REV2 L89` prohibits sliding auto-renewal on `1h` `bearer_ttl`, yet `POST /api/device-login` (`L781-801`) currently trades a long-lived `dev_tok` for a fresh `tok` on demand! `DEC-04` must explicitly define whether `POST /api/device-login` IS the permitted `1h` renewal path up to the `7d` `device_ttl` hard ceiling (and lock it out against brute-force).
3. **Missing `/logout` & Omitted `GET /api/tts?token=` (`L614`) + WebSocket Per-Frame Expiry:**
   - Add an explicit **`POST /logout`** endpoint revoking the caller's single `Bearer` token (`_tokens`, `_token_keys`) & closing matching `_clients` WS sockets, distinct from admin **`POST /api/revoke-devices`** (which clears ALL stores `_device_sessions`, `_tokens`, `_token_keys`, `_aes_cache`, & closes ALL WS sockets `4001`).
   - Remove URL query `?token=` from **BOTH** `GET /uploads/{filename}` (`L944`) **AND** `GET /api/tts` (`L614`), switching to header/short-lived signed body/fetch blob auth; re-check `bearer_ttl` expiry and `_tokens` membership on **every incoming frame** in `/ws` (`L1148`) and `/ws/phone-audio` (`L852`).

---

## 7. Cross-Dependency Consistency Matrix (Task 5 — All Dependencies Remain Unsatisfied)

| Target | `REV2` Impact Verified | Unresolved Contradictions / Prerequisites (`UNSATISFIED`) |
|---|---|---|
| **`D0.3`** | `DEC-07 EXCLUDED` + `DEC-05 Opt A` + `DEC-11B Opt A` + `DEC-06 Opt A` | **`UNSATISFIED`** (`411`-row catalog rewrite not started; must also reclassify `git_sentinel`, `file_controller:list/find`, `workspace_recall` `SAFE/R=YES` rows per `DEC-06`!). |
| **`P1.1`** | Dashboard loopback default, TLS fail-closed, TTLs, lockout, revokes | **`UNSATISFIED`** (`0/5` controls implemented; blocked by `REV2-F1`, `REV2-F2`, `REV2-F3` & `HTTP 503` pre-PEP stubs). |
| **`P1.2`** | Telegram `1:1` private DM (`DEC-03 Opt A`) aligned w/ strict `DEC-06 Opt A` | **`UNSATISFIED`** (`telegram_bot.py:246, 275-374` unhardened; slashes still direct). |
| **`P1.3`** | `T1`/`T2`/`T3` isolation preventing remote/bg triggers to Ultron source | **`UNSATISFIED`** (`main.py:2868-3028` still pushes DDG/proactive/WS/audio into `T1`). |
| **`P3.1`** | `logs/audit_stage1b.jsonl` sequential SHA-256 chain verification | **`UNSATISFIED`** (`0` hits; specify cross-boot SHA-256 chaining vs `ENG-05` boot keys). |
| **`P3.2` / `P3.3`** | Immutable external repo config boot-freeze + atomic `confirm.request()` cutover | **`UNSATISFIED`** (`0` hits; universal FS/subprocess exclusion needed vs 6-module list `REV2-F4`). |
| **`DEC-06`** | `T2_REMOTE` strict `SAFE + L=NO` read-only (`/screen` & `/camera` disabled) | **`UNSATISFIED`** (**`REV2-F5`:** correct `REV2 L132` overclaim vs CSV `git_sentinel:diff`/`file_controller:list` `R=YES` flags!). |
| **`DEC-10A`** | Per-volume `.ultron_trash` across `C:\`, `D:\`, & any external repo drives | **`UNSATISFIED`** (`0` `.ultron_trash` manager; still using `send2trash` `file_controller.py:194`). |
| **`PROHIB-04`** | Credential exclusions (`.git`, `.env*`, `.ssh`, `.aws`, OS roots) non-overridable | **`UNSATISFIED`** (`[Path.home()]` permits `.ssh`/`.env` today). |

---

## 8. Operator Ratifications Still Required & Explicit Governance Status

**Formal Baseline Confirmations (`SOURCE_VERIFIED`):**
- **`DEC-04 Option A`** remains the already-selected dashboard exposure posture (`127.0.0.1` loopback default; `UNIMPLEMENTED` today).
- **`DEC-04` numeric TTL (`1h`, `7d`) and lockout parameters remain UNAPPROVED** (and require `REV2-F1`/`F2`/`F3` revisions before operator ratification).
- **`DEC-07 EXCLUDED`** remains a **recommendation (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)**, not a ratified decision (requires `REV2-F4`/`F5` clarifications).
- **`DEC-12 Option A`** remains selected (unchanged local SHA-256 log, `0` remote sinks; `REV2` wording fix verified ready for ratification).
- **Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED (`NOT GRANTED`).**

| Clarification Item Pending Operator Action | Required Before | Status |
|---|---|---|
| **`DEC-07-CLAR-1 & CLAR-2`** (`REV2-F4`, `REV2-F5`): Ratify `EXCLUDED` outside sandbox workspace (or move sandbox out of repo root), require universal primitive enforcement (not 6-module list, eliminating `_BASE_DIR` defaults in `git_sentinel`/`workspace_recall`), include NTFS hard-link (`nNumberOfLinks==1`) + parent-handle/TOCTOU specs, & reconcile `DEC-06 Opt A` visibility of `file_controller:list`/`git_sentinel:diff` | `D0.3`, `P3.2`, `P4.1` | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`DEC-04-CLAR-1`** (`REV2-F1`, `REV2-F2`, `REV2-F3`): Ratify candidate `1h` `bearer_ttl` (monotonic in-memory), specify `7d` `device_ttl` persistence model (monotonic ephemeral vs signed UTC + clock-skew guard) & `/api/device-login` refresh rule, remove global `_pending_keys.clear()` DoS (`5` vs `15` contradiction), extend rate limit to `/auto-login` + `/api/device-login`, add `POST /logout`, & remove `?token=` from `/api/tts` + `/uploads` | `P1.1` | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`DEC-12-CLAR-1`** (`IGR-003`): Ratify non-overclaiming sequential SHA-256 wording cleanly for `DEC-12 Option A` & document unkeyed cross-boot chain continuity | `P3.1` | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |

---

## 9. Explicit Implementation Authorization Status

This independent technical and governance review grants **ZERO authorization** to modify source code, tests, configurations, or `D0.3` catalog files, or to execute runtime harnesses. Each implementation phase (`P1`–`P5`) requires explicit written operator authorization after resolving the clarifications above.

**Stage 1A: FROZEN.**  
**Stage 1B implementation: NOT AUTHORIZED.**

---

## 10. Files Inspected & Verification Limitations

- **Documents & Source Inspected Read-Only:** [ULTRON_STAGE1B_GOVERNANCE_CLARIFICATION_PROPOSAL_REV2.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CLARIFICATION_PROPOSAL_REV2.md) (`158` lines), [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md), [ULTRON_STAGE1B_GOVERNANCE_DECISION_RECONCILIATION_REPORT.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_DECISION_RECONCILIATION_REPORT.md), [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV1.md), [ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md), [ULTRON_STAGE1B_PHASE0_SIGN_OFF_AND_STAGE1B_HANDOFF.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_SIGN_OFF_AND_STAGE1B_HANDOFF.md), [ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv), [dashboard/server.py](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py) (`L375-960`, `L1134-1216`), [actions/code_helper.py](file:///D:/Ultron-KrnkReddy-Agent/actions/code_helper.py) (`L45-85`, `L348-380`), [actions/file_controller.py](file:///D:/Ultron-KrnkReddy-Agent/actions/file_controller.py) (`L90-160`), plus static scans across `actions/dev_agent.py`, `actions/git_sentinel.py`, `actions/workspace_recall.py`, `actions/desktop.py`, `actions/file_processor.py`, `actions/purge_protocol.py`, `actions/screen_processor.py`, and `actions/workspace_matrix.py`.
- **Verification Limitations:** Strict static audit only — no Python runtime execution, no unit/integration/adversarial test execution, no Win32 kernel (`CreateFileW`/`GetFinalPathNameByHandleW`/`BY_HANDLE_FILE_INFORMATION`) runtime testing, and no live `FastAPI`/`uvicorn` concurrency testing were conducted. Not all `96` `TRACKED_UNCHANGED` repository files were individually SHA-256 hashed (`git status --porcelain=v2 -z` verified `0` dirty edits across them; `11` key governance/Stage 1A/baseline/CSV files were SHA-256 verified explicitly).
