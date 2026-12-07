# ULTRON — STAGE 1B GOVERNANCE TECHNICAL CLARIFICATION PROPOSAL (REV3)

## 1. Document Control & Exact Baseline Commits

- **Proposal Identifier:** `STAGE1B-GOV-GCR-REV3`
- **Date:** `2026-12-07`
- **Status:** **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** *(`0` REV3 proposals ratified; Stage 1B NOT authorized)*
- **Repository:** `D:\Ultron-KrnkReddy-Agent` | **Branch:** `ultron-safety-hardening`
- **Baseline Commits Verified:**
  - **Independent Review Baseline (`IGR-REV2`):** `5bed9cd773a7688d115a9b198c5c70bd22b14640` ([ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV2.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV2.md) — `29,639 B`, `ABCC8B2C...`)
  - **Prior Proposal Baseline (`REV2`):** `5582b0c7bf7d92efe9df1503533e5840765b54f5` ([ULTRON_STAGE1B_GOVERNANCE_CLARIFICATION_PROPOSAL_REV2.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CLARIFICATION_PROPOSAL_REV2.md) — `27,329 B`, `4CC20E37...`)
  - **Consolidated Register (`REV1` & Report):** `117bd9ac0cb0f9239c9c8b986e56f300ed9dddd8` ([REV1](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md) `24,132 B` `3EDABA91...`; [Reconciliation Report](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_DECISION_RECONCILIATION_REPORT.md) `12,338 B` `3CBD3932...`)
  - **Phase 0 HEAD Baseline:** `1f16aa19e15e160fd434132c965aded489029a9d` ([Phase 0 Corrected Open Decisions](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md) `15,010 B` `E90D5927...` — *note: repository filename has no `(1)` suffix; zero `*(1)*` copies exist*)
- **Protected Baseline Artifacts:** `core/confirm.py` (`21,209 B`, `111C805C...`), `tests/test_crypto_foundation.py` (`21,800 B`, `60460DFE...`), `ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv` (`84,637 B`, `471D6A0F...`) — **ALL `100%` UNCHANGED**.
- **Stage 1A Status:** **FROZEN** | **Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**

---

## 2. Executive Summary & Technical Verdict

This `REV3` governance technical clarification proposal resolves all technical defects **`REV2-F1` through `REV2-F6`** identified by the independent review (`IGR-REV2`, commit `5bed9cd773a7688d115a9b198c5c70bd22b14640`) against [REV2](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CLARIFICATION_PROPOSAL_REV2.md) without modifying any existing source, test, config, CSV, `REV1`, `REV2`, or Phase 0 artifact, and without ratifying or implementing any control:

1. **`DEC-04` Auth & Session Design (`REV2-F1`, `REV2-F2`, `REV2-F3`):** Maps all `21` FastAPI HTTP/WebSocket route registrations (`L601-1161` — verifying **zero `/logout` endpoint exists** today), eliminates the unauthenticated global `_pending_keys.clear()` DoS flaw via `asyncio.Lock`-guarded per-PIN attempt budgets + per-source-IP exponential cooldowns (rejecting untrusted `X-Forwarded-For` headers), closes sibling PIN/token brute-force routes (`GET /auto-login?key=`, `POST /api/device-login`), resolves the `time.monotonic()` vs. restart contradiction by recommending a **fail-closed, process-ephemeral lifetime model** (`1h` non-sliding `bearer_ttl`, up to `7d` process-bound `device_ttl` w/ documented restart-wipe behavior), adds `POST /logout`, and removes `?token=` from `/api/tts`, `/uploads/{filename}`, and long-lived WS URLs (`PROPOSED — OPERATOR RATIFICATION REQUIRED`).
2. **`DEC-07` Universal Source Exclusion & Containment Reality (`REV2-F4`):** Replaces `REV2`'s `6`-module example list with a **universal PEP/primitive boundary** spanning all filesystem, subprocess, browser, Git, UI (`ui.py:5665`), dashboard (`BASE_DIR/"uploads"` `L49`), and model-upload (`NET_UPLOAD`) paths across all `87` active `.py` files; removes `_BASE_DIR` repo defaults (`actions/git_sentinel.py:49`, `actions/workspace_recall.py:24`, `actions/dev_agent.py:15`); and honestly specifies Win32 handle limitations (distinguishing `ENG-03` lexical checks from `FILE_FLAG_OPEN_REPARSE_POINT` attribute rejection, parent-directory handles, handle-to-subprocess TOCTOU windows, and NTFS hard links `nNumberOfLinks > 1`), recommending descriptor-pinned native I/O and hard-link rejection / fail-closed limits (`PROPOSED — OPERATOR RATIFICATION REQUIRED`).
3. **`DEC-06` Remote-Read Scope Reconciliation (`REV2-F5`):** Preserves `DEC-06 Option A` (`SAFE + L=NO`, `0` remote writes, `/screen` & `/camera` disabled) without contradiction by auditing `file_controller:list/find/largest/disk_usage/info`, `git_sentinel:status/diff/log`, and `workspace_recall:search/recent/stats` (`SAFE | L=NO | R=YES` in CSV), distinguishing `R=YES` remote eligibility from `DEC-07 EXCLUDED` Ultron-repo access, and proposing concrete `D0.3` root constraints & `L=YES` reclassifications (`PROPOSED — OPERATOR RATIFICATION REQUIRED`).
4. **`DEC-12` Audit Ledger Integrity Wording (`REV2-F6`):** Keeps `DEC-12 Option A` (`logs/audit_stage1b.jsonl`, `0` off-host sinks) unchanged with non-overclaiming SHA-256 chain wording and clarifies plain SHA-256 cross-boot chain continuity alongside `ENG-05` boot-rotated HMAC keys.

---

## 3. `REV2` Independent-Review Finding Traceability (`REV2-F1` through `REV2-F6`)

| `IGR-REV2` Finding | Affected Area | Finding Summary (`5bed9cd7...`) | `REV3` Resolution Section | Status |
|---|---|---|---|---|
| **`REV2-F1`** (`HIGH`) | `DEC-04` Pairing DoS & Threshold Conflict | `REV2 L91` conflicted on `15` vs `5` global failures and enabled LAN DoS via `_pending_keys.clear()`; ignored proxy spoofing & NAT collateral lockouts. | **§5 (`DEC-04` Pairing / Rate-Limit Design)** | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`REV2-F2`** (`HIGH`) | `DEC-04` Sibling Routes, Missing `/logout`, `/api/tts?token=` | `GET /auto-login?key=` (`L703`) & `POST /api/device-login` (`L781`) lacked rate limits & bypassed `1h` `bearer_ttl`; no `/logout`; `/api/tts?token=` (`L614`) omitted. | **§4, §5, §6, §7** | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`REV2-F3`** (`HIGH`) | `DEC-04` `time.monotonic()` vs `7d` Restart Semantics | `time.monotonic()` cannot span restarts; `REV2 L89-94` mixed monotonic & UTC for in-memory `_device_sessions` (`server.py:499`). | **§6 (`DEC-04` Token Lifecycle & Restart)** | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`REV2-F4`** (`HIGH`) | `DEC-07` Exclusion Completeness & Handle/Hardlink Gaps | `6`-tool list omitted `_BASE_DIR` defaults (`git_sentinel`, `workspace_recall`, `dev_agent`) & `10+` FS/process paths; handle checks closed before Python/subprocess I/O leave TOCTOU + miss NTFS hard links (`nNumberOfLinks > 1`) & `FILE_FLAG_OPEN_REPARSE_POINT` nuance. | **§8 & §9 (`DEC-07` Enforcement & Containment)** | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`REV2-F5`** (`MEDIUM`) | `DEC-06` Remote-Read Scope Overclaim | `REV2 L132` claimed remote callers cannot touch `workspace/` or external repos, yet CSV gives `SAFE \| L=NO \| R=YES` to `file_controller:list/find/...`, `git_sentinel:status/diff/log`, & `workspace_recall:search/recent/stats`. | **§10 (`DEC-06` Remote-Read Scope Matrix)** | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |
| **`REV2-F6`** (`LOW`) | `DEC-12` Cross-Boot Continuity & `REV1` Precedence | `DEC-12 Opt A` wording verified accurate; required clarifying unkeyed cross-boot SHA-256 continuity vs `ENG-05` boot-rotated HMAC keys and supersession of `REV1 L43`. | **§11 (`DEC-12` Integrity Wording)** | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** |

---

## 4. `DEC-04` Complete Dashboard Route Matrix (`dashboard/server.py:601–1161` — Verified Source Facts vs. Proposed Controls)

Direct inspection of `dashboard/server.py:601-1161` confirms **`21` FastAPI HTTP/WebSocket route registrations** (`22` `@app.*` decorators, with two conditional `/api/upload` definitions at `L875`/`L920`) and **confirms `0` `/logout` endpoints exist anywhere in baseline code**.

| Route & Source Lines (`SOURCE_VERIFIED`) | Auth Today | Credential Source | Token Action Today | Rate-Limited Today? | Query URL Exposure? | WS Invalidation? | Required Proposed Control (`PROPOSED — OPERATOR RATIFICATION REQUIRED`) |
|---|---|---|---|---|---|---|---|
| `POST /login` (`L682-701`) | None (PIN) | `_pending_keys` (6-char upper PIN, `600s` TTL `L508`) | Consumes `entered`; creates `tok` (`_tokens`, `_token_keys`, `_aes_cache`) | **NO** | No (JSON body) | N/A | Protect via shared `asyncio.Lock` per-IP + per-PIN rate limiter (§5); enforce monotonic `1h` `bearer_ttl` on `tok`; `127.0.0.1`/TLS opt-in. |
| `GET /auto-login` (`L703-779`) | None (`key` QR) | **Same `_pending_keys` (`L707`)** | Consumes `key`; creates **BOTH** `tok` & `dev_tok` (`_device_sessions` `L725`) | **NO** *(bypass!)* | **YES (`?key=` QR URL)** | N/A | Apply **exact same shared lockout & per-PIN budget** as `POST /login` (§5); `dev_tok` gets finite `device_ttl` (§6); one-time use + TLS required for LAN (`DEC-04 Opt A`). |
| `POST /api/device-login` (`L781-801`) | None (`device_token`) | `self._device_sessions` (`L789`) | Consumes `dev_tok` lookup; **mints brand-new `tok` indefinitely!** | **NO** *(bypass!)* | No (JSON body) | N/A | **TTL & Refresh Bypass Closure (§6):** enforce `device_ttl` expiry + per-IP & per-token lockout (`§5`), cap `bearer_ttl` issuance/refresh rate, and require `dev_tok` presence in active process store (`Code 401` on restart). |
| `POST /api/revoke-devices` (`L803-810`) | `_auth(req)` (`Bearer`) | `self._tokens` (`L596`) | Clears **ONLY `_device_sessions`** (`L809`); leaves `_tokens`, `_token_keys`, `_aes_cache` alive! | **NO** | No | **NO** (`_clients` left open!) | Expand to **full admin purge**: clear `_device_sessions`, `_tokens`, `_token_keys`, `_aes_cache`, `_pending_keys` optional/separate, **and** immediately close all `_clients` & `/ws/phone-audio` sockets (`code=4001`). |
| *(Missing)* `POST /logout` | **ABSENT (`0` hits)** | N/A | **No single-session logout exists** | N/A | N/A | N/A | Add **`POST /logout`** (`Bearer` required, idempotent): revokes only caller's `tok` (`_tokens`, `_token_keys`, and optional `revoke_device` clears matching `dev_tok`) + closes matching WS connections (`code=4001`) (§7). |
| `GET /api/tts` (`L613-657`) | `?token=` (`L614`) | `self._tokens` (`L616`) | Validates `tok` only (no TTL check) | **NO** | **YES (`?token=` URL)** | No | **Remove `?token=` query auth (`P1.1`)**; replace with `POST /api/tts` using `Authorization: Bearer` header + Blob fetch; verify `bearer_ttl` expiry. |
| `GET /uploads/{filename}` (`L943-953`) | `?token=` (`L944`) | `self._tokens` (`L947`) | Validates `tok` only (no TTL check) | **NO** | **YES (`?token=` URL)** | No | **Remove `?token=` query auth (`P1.1`)**; serve via `Authorization: Bearer` (`fetch` + Blob download) or ephemeral single-use `POST`-minted 30s download ticket; enforce `DEC-07`/`UPLOADS_DIR` confinement. |
| `WS /ws` (`L1134-1161`) & `WS /ws/phone-audio` (`L841-865`) | `?token=` handshake ONLY (`L844, L1137`) | `self._tokens` (`L844, L1137`) | Handshake validate only; injects `/ws` & PCM straight into `T1` (`main.py:2979, 3007`) | **NO** | **YES (`?token=` WS URL)** | No (ignores `/api/revoke-devices`) | Replace long-lived `?token=` WS URL with single-use `30s` `POST /api/ws-ticket` (header `Bearer`) or fail-closed post-accept auth frame; check `tok` + `bearer_ttl` per incoming frame; **interim `P1.1` fail-closed (`503`/close `4003`)** until `P3.3` `T2` PEP (`DEC-06 Opt A`). |
| `POST /api/command` (`L812-830`) & `POST /api/wake` (`L831-837`) | `_auth(req)` (`Bearer`) | `self._tokens` (`L596`) | Validates `tok` only; wakes Ultron (`L827, L836`) & pushes text to `T1` (`main.py:3007`) | **NO** | No | No | **`P1.1` fail closed (`HTTP 503 ERR_PEP_NOT_ACTIVE`)**; post-`P3.3` check `bearer_ttl` + `T2_REMOTE` PEP (`DEC-06 Opt A` = `SAFE + L=NO` only). |
| `GET /api/clipboard`, `POST /api/clipboard` (`L1051-1081`) & `POST /api/pc-control` (`L1083-1132`) | `_auth(req)` (`Bearer`) | `self._tokens` (`L596`) | Direct OS `pyperclip`, `LockWorkStation()`, `SetSuspendState`, `pyautogui` | **NO** | No | No | **`P1.1` fail closed (`HTTP 503`)**, then **remove direct OS handlers permanently** under `DEC-06 Opt A` (`0` remote writes/clipboard/PC control). |
| `POST /api/upload` (`L875-925`), `GET /api/files` (`L927-941`), `POST /api/phone-vision` (`L957-1049`) | `_auth(req)` (`Bearer`) | `self._tokens` (`L596`) | Validates `tok` only; saves to `UPLOADS_DIR` (`L46-56` fallback `BASE_DIR/"uploads"`) or speaks EdgeTTS thread (`D-04` `L1041`) | **NO** | No | No | Enforce `bearer_ttl` + fail-closed `UPLOADS_DIR` outside `D:\Ultron-KrnkReddy-Agent\` (remove `BASE_DIR/"uploads"` `L49, L56` per `DEC-07`); mediate `phone-vision` TTS via `P1.1`/`DEC-06`. |
| `/`, `/login`, `/avatar.png`, `/static/ultron_avatar.png`, `/static/crypto.js` (`L601-680`) | None (Public UI/static) | None | Serves HTML/PNG/JS (`_CRYPTOJS_CDN` redirect `L666`) | No | No | N/A | Keep static-only with strict CSP/no embedded secrets; remove external CDN redirect when isolated offline UI desired (`DEC-04` TLS). |

**Bypass Paths Against `1h` `bearer_ttl` Identified:**
1. **`POST /api/device-login` (`L781-801`):** Mints fresh `tok` entries from unexpiring `dev_tok` with zero `device_ttl`, rate limit, or refresh cap.
2. **Existing WebSockets (`WS /ws` & `WS /ws/phone-audio`, `L852, L1148`):** Once accepted at handshake, loops never re-check token expiry or revocation (`_clients` runs indefinitely).
3. **`GET /api/tts` & `GET /uploads/{filename}` (`L614, L944`):** Check `tok in self._tokens` with zero expiry checks and leak `tok` into browser history/referrer/proxy logs via URL queries.

---

## 5. `DEC-04` Proposed Pairing & Rate-Limit Design (`REV2-F1` / `REV2-F2` Fix — `PROPOSED — OPERATOR RATIFICATION REQUIRED`)

All thresholds below are **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** (replacing the contradictory global `_pending_keys.clear()` proposal in `REV2 §4.2 L91`):

1. **No Unauthenticated Global Clear:** An unauthenticated caller **MUST NEVER** call `_pending_keys.clear()` across all pending pairing keys. One remote client can never cancel another client's legitimate desktop-initiated pairing flow.
2. **Atomic Concurrency Control:** All reads/writes to `_pending_keys`, rate-limit counters, `_tokens`, and `_device_sessions` execute inside a single `asyncio.Lock` (`_auth_lock`), performing counter checks, PIN matching (`hmac.compare_digest`), single-use deletion (`pop`), and failure increments without intervening `await` yields.
3. **Trustworthy Client Address Discipline:** Rate-limiting source keys use the raw ASGI peer address (`req.client.host`). **Explicitly ignore `X-Forwarded-For`, `X-Real-IP`, and `Forwarded` headers** unless a separate future trusted-localhost-proxy configuration is explicitly authorized (otherwise attackers trivially spoof `X-Forwarded-For` per request to evade rate limits). Note explicitly: because `DEC-04 Opt A` defaults to **`127.0.0.1` loopback**, cross-LAN NAT collisions only arise when the operator explicitly enables LAN opt-in (`dashboard.allow_lan`).
4. **Separated Multi-Bucket Rate Limits Across Every Auth Route:**
   - **Bucket A — Per-Pending-PIN Brute-Force Budget (`POST /login` AND `GET /auto-login` combined):** Track `attempts_remaining = 5` **on each individual active pairing window / slot** (`_pending_keys`, where `new_key()` typically maintains a single active desktop pairing PIN with a `600s` TTL (`L508`)). Because an arbitrary invalid guess `X` does not match an entry in `_pending_keys`, pair **per-source-IP throttling** (`5` invalid tries locks out `req.client.host` via Bucket B, with `max_invalid_pin_attempts_per_ip_epoch = 10` per pairing epoch) with a **per-slot global failure ceiling (`PROPOSED`: `15` invalid tries within `60s`, or `max_global_invalid_pin_budget = 25` across the pairing window)** that burns **only that attacked pairing slot** (`pop` rather than clearing unrelated keys or leaving silent failures) and emits an explicit Qt desktop notification (`Remote pairing cancelled due to brute-force attempts — press Remote Control to retry`), balancing protection against unauthenticated global `_pending_keys.clear()` DoS with defense against distributed multi-IP brute-force.
   - **Bucket B — Per-Source-IP Login Cooldown (`POST /login` + `GET /auto-login` combined):**
     - Threshold: **`5` invalid PIN attempts** within a **`15-minute` (`900s`) rolling window**.
     - Cooldown & Escalation: Initial `HTTP 429` (`Retry-After`) lockout **`15 minutes` (`900s`)**, doubling on subsequent post-cooldown failures (**`15m -> 30m -> 60m -> 120m -> ...` capped at `24 hours`**).
     - **Shared-NAT DoS Trade-Off:** Under explicit LAN opt-in behind a shared NAT router/gateway, `5` bad tries from one rogue device block peers sharing that NAT IP up to `24h`. Accepted as safer than permitting unlimited guessing, mitigated by loopback default (`127.0.0.1`) and operator manual reset in desktop HUD.
   - **Bucket C — Device-Login Refresh Rate Limit (`POST /api/device-login`):**
     - Separate bucket using per-source-IP **`5` invalid `device_token` failures / `15m` -> `15m..24h` exponential `HTTP 429`**, PLUS valid token refresh limit (max **`12` token exchanges per `device_token` per `24h`**, mitigating stolen-token spin).
5. **Safe Recovery & Reset Behavior:**
   - Per-IP counters reset on **either** a valid PIN authentication from that IP (`POST /login` or `GET /auto-login`) **or** automatic full expiration of the active cooldown + rolling window (`15m..24h`) with zero failed attempts during cooldown.
   - Desktop UI `Remote Control` / explicit operator local UI action (`Reset Lockouts & Mint Fresh PIN`) resets lockouts locally without exposing any unauthenticated remote reset API.
   - Because rate-limit state is in-memory process-local, process restart naturally clears transient lockouts (alongside wiping all `_pending_keys` and ephemeral sessions under §6).

---

## 6. `DEC-04` Token Lifecycle, TTL & Restart Semantics (`REV2-F3` Fix — `PROPOSED — OPERATOR RATIFICATION REQUIRED`)

| Property | Recommended Model: **Fail-Closed Process-Ephemeral (`time.monotonic()`)** *(PROPOSED)* | Alternative: **Persisted Signed UTC Expiry** *(Not Recommended Default)* |
|---|---|---|
| **Clock Source & Restart Safety** | **`time.monotonic()` strictly inside single running process.** Never persisted across restarts; immune to Windows NTP/wall-clock rollbacks or clock tampering (`w32tm`/admin time change). **Process restart immediately invalidates ALL `_tokens`, `_token_keys`, `_aes_cache`, `_pending_keys`, and `_device_sessions`.** | Requires writing encrypted/HMAC-bound session records to disk + timezone-aware `UTC` timestamps (`datetime.now(timezone.utc)`). Vulnerable to backward clock rollback unless separate monotonic/epoch drift check forces wipe on `>5m` negative skew; conflicts cleanly unless separate cross-boot signing key exists (`ENG-05` rotates HMAC keys per boot!). |
| **Bearer Token TTL (`1 hour`)** | **`3,600s` absolute `time.monotonic()` deadline from issuance.** **Strictly non-sliding:** activity on HTTP or WS does NOT extend the `1h` deadline (`bearer_expires_mono = issued_mono + 3600`). | Same `1h` non-sliding rule if persisted, with restart survival complexity. |
| **Device Session TTL (`7 days`)** | **`604,800s` (`7d`) hard ceiling via `time.monotonic()` while Ultron runs continuously.** Allows `POST /api/device-login` (if separately ratified as bounded `1h` bearer re-minting) to issue fresh `1h` bearer tokens up to `device_created_mono + 604800` **until Ultron restarts or operator revokes** (`server.py:499` is already in-memory today!). | Persists `7d` QR pairing across Ultron restarts, requiring a disk key hierarchy contradicting ephemeral `ENG-05` zero-persistence posture. |
| **Security vs. UX Consequence** | **Stronger security posture:** zero credential material at rest on disk (`memory`/`config`), automatic blast-radius reset on every Ultron restart/reboot. **User-visible consequence:** restarting Ultron requires the mobile phone to scan a new QR code or enter a new 6-char PIN rather than silent `/api/device-login` reconnection across restarts. | Better convenience across restarts; widens stolen-disk `device_token` window & adds UTC skew edge cases. |

**Recommendation Summary (`PROPOSED — OPERATOR RATIFICATION REQUIRED`):** Adopt the **Fail-Closed Process-Ephemeral (`time.monotonic()`)** model across **both** `1h` `bearer_ttl` and `7d` `device_ttl`, and explicitly ratify whether `POST /api/device-login` is **(a)** permitted as bounded `1h` bearer re-issuance inside the process-local `7d` `device_ttl` window (with §5 rate limits), OR **(b)** disabled completely (`1h` max per login/QR scan).

---

## 7. `DEC-04` Credential Transport, Logout, Revocation & Option A Boundary (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)

1. **Preserved `DEC-04 Option A` Deployment Boundary (`EXPLICIT_OPERATOR_SELECTION` — Already Selected Direction):**
   - Bind strictly to **`127.0.0.1` loopback by default** (fixing `server.py:1206` & `_serve_alias` `L1175` `0.0.0.0`).
   - LAN `0.0.0.0` binding requires **explicit operator opt-in config/flag** + **verified TLS** (`ultron.key`/`ultron.crt` + `cryptography`); **fail closed** (refuse non-loopback startup; zero plain HTTP fallback `L394`).
   - *Confirm:* Selecting `DEC-04 Option A` did **NOT** approve any numeric TTL (`1h`/`7d`) or lockout tuple.
2. **Complete Removal of URL Query Tokens (`?token=`):**
   - **`GET /api/tts` (`L614`) & `GET /uploads/{filename}` (`L944`):** Reject `?token=` URL parameter cleanly (`HTTP 401` if `Authorization: Bearer` header absent; update frontend `app.html` JS to `fetch(..., {headers: {Authorization: "Bearer ..."}})` -> `URL.createObjectURL(blob)` or `POST /api/download-ticket` short-lived `30s` one-time opaque ticket).
   - **`WS /ws` (`L1135`) & `WS /ws/phone-audio` (`L842`):** Eliminate long-lived `bearer_token` from WS query URLs via `POST /api/ws-ticket` (minting a `30s`, single-use, IP-bound WS ticket over `Authorization: Bearer` header) OR accept WS -> require `{"type":"auth","token":"..."}` within `3s` before processing frames. Re-verify token presence and `time.monotonic() < bearer_expires_mono` on **every** received WS frame (`L852, L1148`).
3. **Specified Authenticated Logout & Complete Revocation Design *(Currently ABSENT in Baseline)*:**
   - **New `POST /logout` (`Bearer` header required; idempotent `200 OK` if caller holds valid token, `401` if invalid/missing/already revoked):** Removes caller's `tok` from `_tokens` & `_token_keys`, optionally invalidates caller-associated `_device_sessions` if `{"revoke_device": true}` is passed (pruning `_aes_cache` if key unreferenced), and closes only WS connections in `_clients` / `/ws/phone-audio` authenticated with that `tok` (`code=4001`).
   - **Fixed `POST /api/revoke-devices` (`Bearer` required):** Clears **ALL** `_device_sessions`, `_tokens`, `_token_keys`, `_aes_cache`, and immediately closes **ALL** active `/ws` and `/ws/phone-audio` sockets (`code=4001`), cleanly returning revoked counts (`idempotent` if already empty). Note: process restart independently clears all in-memory stores under §6.

---

## 8. `DEC-07` Universal Enforcement & Protected-Root Design (`REV2-F4` Fix — `PROPOSED — OPERATOR RATIFICATION REQUIRED`)

### 8.1 Universal Inventory of Source-Touching, Subprocess & Egress Primitives (`87` Active `.py` Files)

Source exclusion **cannot** live inside `6` action modules only. Static scan of all `87` active non-backup `.py` files confirms repository-touching or external-upload paths exist across **`18+` action modules + UI + Dashboard + Core**:

| Category | Observed Source Modules & Bypass Vectors (`SOURCE_VERIFIED`) | Why Tool-Name-Only Rules Fail |
|---|---|---|
| **Default-`_BASE_DIR` Repo Tools** | `actions/git_sentinel.py:22, 43-49, 272` (`_resolve_repo` returns `_BASE_DIR` `D:\Ultron-KrnkReddy-Agent` when `repo_path` omitted!); `actions/workspace_recall.py:24-25` (`_DB_PATH` inside `memory/`); `actions/dev_agent.py:12, 15, 26` (`BASE_DIR` + `config/api_keys.json` read + `L148, 227, 425` Gemini `NET_UPLOAD` + `L287` `shell=True`). | Calling `git_sentinel` with `repo_path=""` silently reads Ultron's own repo status, diffs, and logs! |
| **Model-Uploading Code / File Tools** | `actions/code_helper.py:49-85, 349-374` (`_read_file` unconstrained -> `L371` `NET_UPLOAD` `4KB` to Gemini; `L78-84` `_save_file`); `actions/file_processor.py:485-516, 784-842` (`_process_code` `30KB` Gemini upload, `code:run` `L468`, `unknown` `L805-813` `10KB` upload, relative/arbitrary paths); `actions/file_controller.py:93-106, 198-725` (`_SAFE_ROOTS=[Path.home()]`). | Calling `file_processor` or `code_helper` with any `core/*.py` path uploads Ultron source externally (`NET_UPLOAD`). |
| **Other FS Mutators / Launchers / Launch Paths** | `actions/desktop.py` (`list`, `organize`, `clean`, `task` `L97`, `wallpaper_url` `L245`), `actions/purge_protocol.py` (`_clean_folder`, `shutil.rmtree` `L150`), `actions/macro_protocol.py` (`shell=True` `L97,261` + `night`), `actions/workspace_matrix.py`, `actions/bounty_hunter.py` (`FS_WRITE`), `actions/flight_finder.py` (`Popen`), `actions/browser_control.py` (`file://` URLs & `os.startfile`), `actions/open_app.py:84-97` (`shell=True`), `actions/video_player.py` (`file` paths), `actions/system_command.py` (blocked via `DEC-05 Opt A`). | Arbitrary subprocesses, `os.startfile`, or browser `file://` URLs bypass pure Python `file_controller` guards. |
| **UI, Dashboard & Non-Tool Ingress** | `ui.py:5650-5666` (`_on_file_selected` -> `[FILE_UPLOADED] path=...` into `on_text_command`), `ui.py:5712-5785` (`_toggle_autostart`), `dashboard/server.py:49, 56, 875-953` (`UPLOADS_DIR` fallback `BASE_DIR/"uploads"`, `/api/upload`, `/api/files`, `/uploads`), `main.py:1543-1665` (`121` tool aliases). | UI file-picker & dashboard `BASE_DIR/"uploads"` fallback re-enter the repo directory without going through `code_helper`. |

### 8.2 Proposed Universal Enforcement Architecture & Protected Roots (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)

1. **Universal Chokepoint Architecture:** Exclusion MUST be enforced inside **Stage 1B central PEP (`ConfirmationGate.dispatch()` argument/root normalizer) AND shared Stage 1B OS/FS/Process/Upload sink wrappers** (`fs_guard`, `SubprocessWrapper`, `UploadGuard`, `BrowserUrlGuard`), NEVER by updating individual `actions/*.py` dicts piecemeal. All `_BASE_DIR` default fallbacks in `git_sentinel.py:49`, `dev_agent.py`, and `dashboard/server.py:49, 56` (`UPLOADS_DIR` fallback moved cleanly out of `BASE_DIR` to `%LOCALAPPDATA%\Ultron\uploads`) must be removed (`P3.3`/`P4.2`).
2. **Exact Protected Roots (`EXCLUDED`):**
   - **Protected Entirely (`FS_READ`, `FS_WRITE`, `FS_DELETE`, `SUBPROCESS_EXEC`, `NET_UPLOAD` = `DENY / BLOCKED`):** Complete `D:\Ultron-KrnkReddy-Agent\` repository tree (`core/`, `actions/`, `dashboard/`, `config/`, `plugins/`, `memory/`, `tests/`, `safety_patch_backups/`, `main.py`, `ui.py`, `setup.py`, root `.md`/`.csv`/scripts), **EXCEPT** explicitly approved leaf data roots inside §8.3.
3. **Workspace Exception Boundary (`D:\Ultron-KrnkReddy-Agent\workspace`):**
   - **Recommended Option A1 (`Cleaner Security Boundary`):** Move Ultron's operational workspace outside the repository parent tree altogether (e.g., `%USERPROFILE%\UltronWorkspace` or `D:\UltronWorkspace`) so **100%** of `D:\Ultron-KrnkReddy-Agent\` is unconditionally excluded without any carve-out!
   - **Baseline Option A2 (If Kept at `D:\Ultron-KrnkReddy-Agent\workspace` per `DEC-07 Opt A` text):** Allow `D:\Ultron-KrnkReddy-Agent\workspace` **solely** as a strict child leaf check after canonicalization + hardlink rejection (`§9`), **blocking `..` traversal, `D:\Ultron-KrnkReddy-Agent\.git`, junctions targeting repo internals, and any parent lookup**.
4. **Configurable External User Repositories (`authorized_external_repos`):**
   - Stored out-of-band (operator config file outside LLM write scope, loaded & **boot-frozen** at `D0.3`/`P3.2`; runtime mutation forbidden).
   - Validated per entry via `ENG-03` + reparse check + non-overridable **`PROHIB-04` precedence**: `.git/`, `.env` / `.env.*`, `.ssh/`, `.aws/`, `*.pem`/`*.key`/`*.pfx`, OS system roots (`C:\Windows`, `Program Files`, `ProgramData`), and `D:\Ultron-KrnkReddy-Agent\` outside `workspace` remain **unconditionally blocked** even inside any configured external repo.
   - Each configured external drive volume requires same-volume `DEC-10A` `.ultron_trash` initialization before `FS_DELETE` is permitted on that drive.
5. **Formal Exception Workflow:** Any future exception to inspect or edit Ultron's own repository requires a separate, signed written governance exception specifying exact file glob, `FS_READ` vs `FS_WRITE` vs `NET_UPLOAD` permission, expiration, and Phase-level review — zero prompt/runtime override flags.

---

## 9. `DEC-07` Filesystem Containment Limitations & Mitigations (`REV2-F4` Honest Technical Assessment)

Do **not** treat lexical path checking (`Path.resolve()`) or a one-time pre-call Win32 handle check as TOCTOU-safe. The following Win32/NTFS realities govern Stage 1B implementation (`P4.1`–`P4.3`, runtime verification `UNVERIFIED` until `P5.1`):

| Containment Threat / Mechanism | Technical Limitation (`SOURCE_VERIFIED` Kernel Semantics) | Enforceable Design Mitigation (`PROPOSED — OPERATOR RATIFICATION REQUIRED`) |
|---|---|---|
| **Symlinks, Junctions & `FILE_FLAG_OPEN_REPARSE_POINT`** | Passing `FILE_FLAG_OPEN_REPARSE_POINT` to `CreateFileW` opens the reparse link object itself (does NOT dereference target), whereas omitting it follows symlinks/junctions transparently. Checking only `Path.resolve()` fails if a mid-path junction swaps concurrently. | Walk/validate components cleanly: inspect `GetFileAttributes` / opened-handle `FILE_ATTRIBUTE_REPARSE_POINT` (with `FILE_FLAG_OPEN_REPARSE_POINT`) to **fail closed immediately on any symlink/junction along authorized subtrees**, AND verify `GetFinalPathNameByHandleW` on the opened target handle sits inside an allowed root & outside `PROHIB-04`. |
| **Non-Existent Write Targets (`CREATE_NEW`)** | Cannot call `GetFinalPathNameByHandleW` on a file that does not yet exist on disk. | Open and handle-verify the **nearest existing ancestor directory** first, reject reparse points (`FILE_ATTRIBUTE_REPARSE_POINT`) on every created segment, and create files exclusively via `CREATE_NEW` / `FILE_FLAG_OPEN_REPARSE_POINT` inside that verified directory handle. |
| **TOCTOU Between Handle Check & Python String I/O** | Opening a Win32 handle, calling `GetFinalPathNameByHandleW`, **closing the handle**, and calling `Path.read_text()` / `shutil` leaves an exploitable race window (`TOCTOU`). | **Pin I/O to the validated handle:** for native Python reads/writes (`code_helper`, `file_controller`, `file_processor` text/JSON/PDF/image), convert the verified Win32 `HANDLE` via `msvcrt.open_osfhandle` + `os.fdopen` rather than re-opening a path string! |
| **Subprocesses Receiving File Paths (`ffmpeg`, `git`, `python`)** | Child CLI tools accept path strings (`argv`) and re-open files in OS user-space **outside** Python's verified file descriptor — Win32 path validation **cannot prevent TOCTOU if an attacker can modify the parent folder during child startup**! | Explicitly acknowledge this **residual limitation**: either copy immutable bytes from Python's verified OS descriptor into a locked/private ephemeral staging temp dir (`UltronEphemeralJob` `P4.3`) before invoking read-only subprocesses (`ffmpeg`, `file_processor:code:run`), OR **fail closed** if directory ACLs permit untrusted local modification during external CLI invocation (`git_sentinel`). |
| **NTFS Hard Links (`mklink /H`)** | An NTFS hard link placed inside `workspace\alias.py` pointing to `core\confirm.py` shares the exact same MFT record (`inode`), sets **NO** reparse flag, and returns `...\workspace\alias.py` from `GetFinalPathNameByHandleW`! | Call `GetFileInformationByHandle` on every opened file handle and **reject (`BLOCKED`) any file where `BY_HANDLE_FILE_INFORMATION.nNumberOfLinks > 1`** before reading, writing, or uploading, AND prefer isolating workspace off the repo volume (`§8.2 Option A1`). |
| **Alternate Spellings, Case, `8.3`, UNC, ADS & Volume `EXDEV`** | Case insensitivity, `PROGRA~1`, `\\?\`, UNC `\\server\share`, `file.txt:stream` (ADS), and cross-volume `os.replace()` (`EXDEV`) bypass naive prefix filters. | Reject pre-open via `ENG-03` strict filter (`[A-Za-z]:\`, reject `~` `8.3` if uncanonicalizable, reject `:` post-drive, `\\.\`, `\\?\`, UNC, `CON/NUL/COM/LPT`) + handle canonicalization + same-volume `DEC-10A` `.ultron_trash` mapping. |

---

## 10. `DEC-06` Remote-Read Scope Matrix (`REV2-F5` Fix — Preserving **`DEC-06 Option A`** Unchanged)

Under selected **`DEC-06 Option A`** (`T2_REMOTE` = strict `SAFE + L=NO` reads only; `0` remote mutations; `/screen` & `/camera` disabled remotely), historical [ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_AUDIT_CONTINUATION_ACTION_INVENTORY.csv) marks `11` relevant repo/file/memory rows as **`SAFE | L=NO | R=YES`**. Therefore `DEC-06 Option A` does **NOT** inherently prohibit all remote file/repo reads—instead, `REV3` reconciles **`DEC-06 Opt A` (`R=YES` read eligibility)** with **`DEC-07 EXCLUDED` (protected Ultron repo prohibition)** as follows:

| Tool & Sub-Operation (Verified CSV Row & Lines) | Verified CSV State | Observed Source Default Root & Disclosure Risk (`SOURCE_VERIFIED`) | Distinguishing `R=YES` vs `DEC-07 EXCLUDED` & Proposed `D0.3` Rule (`PROPOSED — OPERATOR RATIFICATION REQUIRED`) |
|---|---|---|---|
| `file_controller:list` (`R173`), `find` (`R183`), `largest` (`R184`), `disk_usage` (`R185`), `info` (`R187`) | `SAFE \| L=NO \| R=YES` | `_SAFE_ROOTS = [Path.home()]` (`file_controller.py:93`) defaults to `%USERPROFILE%` (including `.ssh`/`.env`), or caller-supplied `path` targeting `D:\Ultron-KrnkReddy-Agent\`. | **Remains remotely available (`R=YES`) ONLY with strict root confinement:** `D0.3`/`P3.2` locks `_SAFE_ROOTS` to `DEC-07` (`workspace/` & configured external repos only, NEVER `Path.home()`, NEVER excluded Ultron core repo, `PROHIB-04` enforced). |
| `git_sentinel:status` (`R217`), `diff` (`R218`), `log` (`R222`) | `SAFE \| L=NO \| R=YES` | `actions/git_sentinel.py:22, 43-49, 272` **defaults omitted `repo_path` directly to `_BASE_DIR` (`D:\Ultron-KrnkReddy-Agent\`)** and `git_diff_summary` (`L138`) returns repo change telemetry/paths! | **CRITICAL FIX FOR `D0.3`:** Remove `_BASE_DIR` fallback (`L49` fails closed if `repo_path` omitted/excluded); block `D:\Ultron-KrnkReddy-Agent\` under `DEC-07 EXCLUDED`. Recommend **reclassifying `git_sentinel:status/diff/log` to `L=YES (R=NO)` — OR allowing `R=YES` ONLY on explicitly authorized external repos** (`PROHIB-04` clean). *(Opting for `L=YES, R=NO` is safest if remote repo telemetry is undesired.)* |
| `workspace_recall:search` (`R319`), `recent` (`R322`), `stats` (`R323`) | `SAFE \| L=NO \| R=YES` | `actions/workspace_recall.py:24-25` opens `_BASE_DIR/memory/workspace_recall.db` storing **`snapshot_workspace()` clipboard (`L170`) & active window titles (`L181`)** — local host secrets/window leakage risk! | **RECOMMEND DISABLED REMOTELY (`L=YES, R=NO` in `D0.3`):** Reclassify `workspace_recall:search/recent/stats` from `R=YES` -> `L=YES (R=NO)` because its FTS5 DB indexes local OS clipboard snippets and foreground titles captured locally (`DEC-06 Opt A` / `/api/clipboard` parity!). |

---

## 11. `DEC-12` Audit Ledger Integrity Wording (`DEC-12 Option A` Unchanged)

- **Selected Option Preserved Unchanged:** **`DEC-12 Option A`** — Local `logs/audit_stage1b.jsonl` using sequential `SHA-256` chaining with **zero off-host log sink or syslog/webhook service**.
- **Authoritative Integrity Wording (`PROPOSED — OPERATOR RATIFICATION REQUIRED`):**
  > **"Local SHA-256 JSONL chaining can detect accidental corruption, truncation, and naive edits that do not recompute the chain. Without an independently protected checkpoint or external trust anchor, it does not provide reliable tamper resistance against an attacker with sufficient access to rewrite the ledger and recompute hashes."**
- **Cross-Boot Continuity & Relationship with `ENG-05`:**
  - `ENG-05` specifies **boot-rotated ephemeral HMAC keys** (never persisted across restarts) for runtime `OperationGrant`/confirmation tickets (`time.monotonic()`). Because boot-rotated HMAC keys cannot verify prior-boot records after restart, **`logs/audit_stage1b.jsonl` uses unkeyed sequential `SHA-256` chaining** across appends (`H_0 = genesis`, `H_n = SHA256(H_{n-1} || record_n)`), logging explicit `boot_session_id` / `chain_seq` markers on startup. No cryptographic guarantee against same-user pre-restart or post-restart rewrite exists without an external anchor. *(Supersedes earlier `"tamper-evident"` wording in `REV1` `L43` & `RECONCILIATION_REPORT.md:25` upon `REV3` ratification.)*

---

## 12. Cross-Dependency Matrix (`REV3` Impact Verification)

| Dependency / Target | Classification Status | Technical Impact & Remaining Conditions |
|---|---|---|
| **`D0.3` (Derived `411` Policy Catalog)** | **Proposed — awaiting operator ratification** + **Unresolved technical prerequisite** | Must encode `DEC-05 Opt A` (`system_command` -> `BLOCKED`), `DEC-11B Opt A` (`self_evolution` x4 -> `BLOCKED`), `DEC-07 EXCLUDED` on Ultron core, and `DEC-06` `R=YES` constraints (`workspace_recall` `L=YES`, `git_sentinel` `_BASE_DIR` removed/`L=YES`, `file_controller` root-confined). |
| **`P1.1` (Dashboard Hardening)** | **Unresolved technical prerequisite** + **Implementation prerequisite not authorized** | Awaits ratification of `DEC-04` revised TTLs, shared `/login`+`/auto-login`+`/device-login` lockout, `POST /logout`, `?token=` removal (`/api/tts`, `/uploads`, WS tickets), fail-closed `HTTP 503` pre-PEP stubs, & `UPLOADS_DIR` off-`BASE_DIR` fix. |
| **`P1.2` (Telegram `1:1` Private DM)** | **Satisfied by `DEC-03 Opt A`** (policy direction) + **Implementation prerequisite not authorized** | Aligned with `DEC-06 Opt A`; direct slashes & NL mutating/`L=YES`/Ultron-source schemas must fail closed until `P3.3`. |
| **`P1.3` (`T1`/`T2`/`T3` Isolation)** | **Satisfied by `DEC-02 Opt A`** (direction) + **Implementation prerequisite not authorized** | Keeps `main.py:2868-3028` DDG/proactive/WS/audio out of `T1` Live; prevents indirect source exfiltration via `T2`/`T3`. |
| **`P3.1` (Central PEP & Audit Ledger)** | **Proposed — awaiting operator ratification** (`DEC-12` wording) + **Implementation prerequisite not authorized** | Implements `logs/audit_stage1b.jsonl` unkeyed sequential `SHA-256` chaining cleanly with explicit `boot_session_id` markers (`DEC-12 Opt A` preserved). |
| **`P3.2` / `P3.3` (Boot Freeze & Atomic PEP Cutover)** | **Implementation prerequisite not authorized** + **Unresolved technical prerequisite** | Freezes `ActionRegistry`, `PluginRegistry`, and `authorized_external_repos` at boot; wires universal FS/subprocess/upload exclusion gates; atomically deletes legacy `confirm.request()` (`DEC-01 Opt A`). |
| **`DEC-06` (`T2_REMOTE` `SAFE + L=NO`)** | **Satisfied by `DEC-06 Opt A`** + **Proposed `D0.3` scoping awaiting ratification** | Reconciled in §10 without broadening remote writes (`0` mutations, `/screen` & `/camera` off, `workspace_recall`/`git_sentinel` clipped). |
| **`DEC-07` (`EXCLUDED` Repo & External Repos)** | **Proposed — awaiting operator ratification** (`REV2-F4`) | Universal primitive boundary + hardlink/TOCTOU/reparse limits documented in §8–9. |
| **`DEC-10A` (Per-Volume `.ultron_trash`)** | **Satisfied by `DEC-10A Opt A`** (direction) + **Unresolved technical prerequisite** + **Implementation not authorized** | Every drive hosting `workspace` or `authorized_external_repos` needs dedicated same-volume `.ultron_trash` (prevent `EXDEV`). |
| **`PROHIB-04` (Credential Non-Exemption)** | **Target baseline invariant** + **Implementation prerequisite not authorized** | Always supersedes external repo roots (`git`/`.env*`/`.ssh`/`.aws`/certs/`D:\Ultron-KrnkReddy-Agent\`). |
| **`ENG-03` (Win32 Handle Path Safety)** | **Target engineering constraint** + **Unresolved technical prerequisite** (`REV2-F4` TOCTOU/hardlink) | Extended in §9 with descriptor-pinned I/O & `nNumberOfLinks == 1` check; external-CLI TOCTOU limit recorded honestly. |
| **`ENG-05` (Boot-Rotated HMAC Key)** | **Current Source Partial (`confirm.py:91` monotonic only)** + **Implementation not authorized** | Separated cleanly from cross-boot `SHA-256` audit log chaining (`§11`) and process-ephemeral `DEC-04` tokens (`§6`). |
| **Security Invariants (`INVAR-01..06`, `PROHIB-01..04`, `INV-01..24`)** | **Implementation prerequisites not authorized** (`0/24` active in Stage 1B runtime) | Zero Stage 1B invariants are enforced in source today; runtime Win32 tests (`INV-14,15,23,24` & `ENG-03` handles) await `P5.1`. |

---

## 13. Explicit Operator Ratification Register (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)

| ID | Exact Proposed Values / Clarifications Subject to Operator Ratification | Current Decision Status | Operator Choice Slot |
|---|---|---|---|
| **`REV3-RAT-01`** (`DEC-04`) | **`DEC-04` Auth/Rate-Limit & `?token=` Removal:** Shared `asyncio.Lock` rate limiter across `POST /login` + `GET /auto-login` + `POST /api/device-login` (NO global `_pending_keys.clear()`; ignore untrusted `X-Forwarded-For`; per-IP `5` invalid tries/`15m` -> `15m..24h` `HTTP 429`; per-slot `15`-invalid-in-`60s` / `25`-epoch burn w/ UI alert; device-login `5`-fail lockout + `12` refreshes/`24h` cap); remove `?token=` from `/api/tts`, `/uploads`, & WS URLs; add `POST /logout` & fix `/api/revoke-devices`. | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** | `[ ] APPROVE` \| `[ ] MODIFY: ____` |
| **`REV3-RAT-02`** (`DEC-04`) | **`DEC-04` Token Lifetimes & Restart Model:** **`1h` (`3,600s`) non-sliding `bearer_ttl`** + **`7d` (`604,800s`) process-ephemeral `device_ttl`** using `time.monotonic()` (restarts wipe active sessions & require QR/PIN re-pairing); confirm whether `POST /api/device-login` is enabled as bounded `1h` re-minting inside `7d` OR disabled (`1h` max per pairing). | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** | `[ ] APPROVE EPHEMERAL + BOUNDED DEVICE-LOGIN` \| `[ ] DISABLE DEVICE-LOGIN` \| `[ ] REQUIRE PERSISTED UTC SPEC` |
| **`REV3-RAT-03`** (`DEC-07`) | **`DEC-07` Universal Source Exclusion & Handle Mitigations:** **`EXCLUDED`** across all repo FS/subprocess/browser/Git/UI/upload primitives (closing `code_helper:explain`, `file_processor`, `dev_agent`, `git_sentinel`, `workspace_recall`, `UPLOADS_DIR` fallback); remove `_BASE_DIR` defaults; enforce descriptor-pinned Python I/O + `nNumberOfLinks == 1` hardlink rejection + `FILE_ATTRIBUTE_REPARSE_POINT` fail-closed + optional relocation of `workspace/` outside `D:\Ultron-KrnkReddy-Agent\`; formalize out-of-band boot-frozen `authorized_external_repos` & written exception process. | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** | `[ ] APPROVE UNIVERSAL EXCLUDED + OFF-REPO WORKSPACE` \| `[ ] APPROVE EXCLUDED + IN-REPO WORKSPACE LEAF` \| `[ ] REJECT` |
| **`REV3-RAT-04`** (`DEC-06`) | **`DEC-06` Remote-Read `D0.3` Reconciliation (`DEC-06 Opt A` unchanged):** Confine `file_controller:list/find/largest/disk_usage/info` strictly to `workspace/`/external repos (`EXCLUDED` + `PROHIB-04` enforced); set `workspace_recall:search/recent/stats` to **`L=YES (R=NO)`**; set `git_sentinel:status/diff/log` to **`L=YES (R=NO)`** (or restrict `R=YES` solely to authorized external repos with zero `_BASE_DIR` fallback). | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** | `[ ] APPROVE `L=YES` FOR GIT_SENTINEL + WORKSPACE_RECALL` \| `[ ] ALLOW GIT READ ON EXTERNAL REPOS ONLY` |
| **`REV3-RAT-05`** (`DEC-12`) | **`DEC-12` Option A Integrity Wording & Boot-Boundary Continuity:** Ratify exact corruption/truncation/naive-edit wording (§11) and unkeyed sequential `SHA-256` cross-boot chaining with `boot_session_id` markers (`DEC-12 Option A` unchanged). | **`PROPOSED — OPERATOR RATIFICATION REQUIRED`** | `[ ] APPROVE` \| `[ ] REJECT` |

---

## 14. Remaining Uncertainties, Limitations & Stop Conditions

- **Four-Way Evidence Separation:**
  - *Existing Operator Selections (`Unchanged`):* `DEC-01..10A` (`10` explicit incl. `DEC-04 Opt A`, `DEC-06 Opt A`, `DEC-07 Opt A` general direction); `DEC-10B..12` (`4` delegated safest incl. `DEC-12 Opt A`).
  - *Verified Source Facts:* All `dashboard/server.py`, `actions/*`, `ui.py`, `main.py`, & CSV citations checked directly read-only (`0` `/logout`, `GET /api/tts?token=`, `GET /auto-login?key=`, `POST /api/device-login`, `git_sentinel.py:49` `_BASE_DIR`, `workspace_recall.py:25` DB).
  - *Proposed Policy:* All §5–§13 values and designs (`1h`, `7d`, lockout tuples, `POST /logout`, universal `EXCLUDED`, `L=YES` clipping, `SHA-256` wording) carry **`PROPOSED — OPERATOR RATIFICATION REQUIRED`**.
  - *Unverified Assumptions & Unresolved Technical Questions:* Win32 kernel runtime behavior (`GetFinalPathNameByHandleW`, `FILE_FLAG_OPEN_REPARSE_POINT`, `nNumberOfLinks`, `UltronEphemeralJob`, `EXDEV`), concurrent `FastAPI` lock behavior under load, external-CLI subprocess TOCTOU mitigation choice (ephemeral staging copy vs fail-closed), and choice of `Option A1` (relocating `workspace/` out of repo) vs `A2` (`workspace/` leaf), plus whether `POST /api/device-login` remains enabled for `7d` ephemeral sessions.
- **Stop Conditions (`MANDATORY`):** Stop after publishing and verifying `REV3`. Do **not** alter `REV1`, `REV2`, `D0.3` catalog, Stage 1A files, or application code, and do **not** proceed to `P1.1` without explicit operator ratification and separate implementation authorization.

---

## 15. Governance Statement

All `REV3` technical proposals in this document resolve the technical review findings of `IGR-REV2` (`5bed9cd773a7688d115a9b198c5c70bd22b14640`) as **proposed governance specifications only (`PROPOSED — OPERATOR RATIFICATION REQUIRED`)**. Nothing in this document modifies baseline files, ratifies open parameters on the operator's behalf, proves runtime enforcement, or authorizes Stage 1B implementation.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**
