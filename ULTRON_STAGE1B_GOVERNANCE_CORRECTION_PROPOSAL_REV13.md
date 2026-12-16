# ULTRON — STAGE 1B TARGETED EDITORIAL GOVERNANCE CORRECTION PROPOSAL (REV13)

## 1. Document Identity, Baselines, and Authorization Scope

- **Proposal Identifier:** `STAGE1B-GOV-GCR-REV13` `[PROPOSED_CONTROL]`
- **Date:** `2026-12-16`
- **Repository:** `D:\Ultron-KrnkReddy-Agent` (`branch: ultron-safety-hardening`)
- **Parent Proposal (`REV12`):** [ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV12.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_GOVERNANCE_CORRECTION_PROPOSAL_REV12.md) — Commit `750bea7dfac5c3a145bbc1f903d317f31e5a83d7` (`25,889 B` \| `SHA-256: 19DAD7DC37F23CBFD2E7860C55D8FD078D36B69AED6F0881DF5D84E1752141D8`). `[VERIFIED_SOURCE_FACT]`
- **Triggering Independent Review (`IGR-REV12`):** [ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV12.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_INDEPENDENT_GOVERNANCE_REVIEW_REV12.md) — Commit `2652355c3e1e58a97820d87fd268c0ad763b3c90` (`11,422 B` \| `SHA-256: 48772A7DEE234AB3226F7A4C76250B1E3C5F782C6D8CC3C4DC98BFC09A80F6AA`). `[VERIFIED_SOURCE_FACT]`
- **Stage 1A Status:** **FROZEN** ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) local working-tree baseline `21,209 B`, [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py) `21,800 B`). Zero edits authorized. `[EXISTING_OPERATOR_SELECTION]`
- **Stage 1B Implementation Status:** **NOT AUTHORIZED (`NOT GRANTED`)**
- **Strict Editorial-Only Scope:** Corrects **solely** the three non-blocking editorial observations **`REV12-E1`**, **`REV12-E2`**, and **`REV12-E3`** from `IGR-REV12` while preserving all `REV12`-reviewed technical designs verbatim and carrying forward **`REV10-SEC-01`** and **`REV10-SEC-02`** unchanged. Zero source, test, configuration, CSV, or prior-governance edits; zero Ultron launches or runtime integration tests; zero inferred operator approvals.

---

## 2. `IGR-REV12` Observation-to-`REV13` Correction Matrix

| Observation ID & Severity | `REV12` Target | `REV13` Correction & Section | Residual Status |
|---|---|---|---|
| **`REV12-E1`** (`INFO` — Inaccurate/out-of-sync `#L` GitHub line anchors) | `REV12 §4 L70`, `§8 L141` (plus working-tree-offset `#L` anchors in `§1, §3, §5, §7, §8`) | **Corrected in `§3`:** Inspects committed `HEAD` (`2652355c`) vs local working-tree line counts across all `8` cited targets; fixes `#L68-L160` / `#L76-L160` to valid `#L76-L813` (`core/llm_client.py`, `853` lines) and omits committed `#L` anchors on files where uncommitted working-tree changes shift or omit `HEAD` lines (`core/confirm.py`, `main.py`, `ui.py`, `memory/config_manager.py`, untracked `PHASE0`). | **Editorial Resolved** (`[VERIFIED_SOURCE_FACT]`) |
| **`REV12-E2`** (`INFO` — `max(0.1, ...)` join-time floor in `§3.1`) | `REV12 §3.1 L38, L48` | **Corrected in `§4`:** Replaces `max(0.1, T_deadline - time.monotonic())` with strict `max(0.0, T_deadline - time.monotonic())`; clarifies non-blocking `join(0.0)` check (`alive_mid=True`, `0.0s` overrun) vs OS thread non-termination (`SHUTDOWN_DEGRADED_RUNNER_THREAD_ALIVE`); preserves single-owner `PRE_LOOP -> ... -> CLOSED` state machine intact. | **Editorial Resolved** (`REQUIRES P1.1/P4.3/P5.1 RUNTIME VALIDATION`) |
| **`REV12-E3`** (`INFO` — `requests.Session` `"http://"`-only mount in `§4.1`) | `REV12 §4.1 L77` | **Corrected in `§5`:** Mounts identical zero-retry `HTTPAdapter` (`Retry(total=False, connect=0, read=0, redirect=False, status=0)`) on **both** `"http://"` and `"https://"` when HTTPS cert pinning is enabled, preserving `trust_env = False`, `allow_redirects=False`, pinned IP, TLS hostname/cert-pin checks, pool-key separation, and POST-safe failover limits; explicitly disclaims production migration proof. | **Editorial Resolved** (`REQUIRES P4.1/P5.1 RUNTIME VALIDATION`) |
| **`REV10-SEC-01`** (`HIGH` — Same-SID Main UI RCE & DPAPI unseal) | `REV12 §6 #1` (`L118`) | **Preserved & Carried Forward Unchanged (`§6`):** `REV8-ARCH-01` unresolved (`0` U1/U3 selection). | **UNMITIGATED BLOCKER (`[UNRESOLVED_QUESTION]`)** |
| **`REV10-SEC-02`** (`HIGH` — Backup/VSS manifest + `trash_seq.json.dpapi` co-rollback) | `REV12 §6 #2` (`L119`) | **Preserved & Carried Forward Unchanged (`§6`):** No independent monotonic trust anchor selected (`REV10 §4`). | **UNMITIGATED BLOCKER (`[UNRESOLVED_QUESTION]`)** |

---

## 3. `REV12-E1` Correction — Committed `HEAD` (`2652355c`) vs Working-Tree Line-Anchor Reconciliation

Independent `git show HEAD:<path>` inspection against commit `2652355c3e1e58a97820d87fd268c0ad763b3c90` establishes exact committed line counts and distinguishes files identical on `HEAD` from pre-existing uncommitted working-tree baselines (`5` tracked modified files preserved untouched + untracked governance docs):

| Referenced Target | Committed `HEAD` (`2652355c`) State | Local Working-Tree State | `REV12` Anchor Issue | Authoritative Corrected Reference (`REV13` Policy) |
|---|---|---|---|---|
| [core/llm_client.py](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L76-L813) | **`853` lines (`HEAD == WT`)**; `16` HTTP calls span `L76..L813` | `853` lines (`L76, 94, 159, 178, 198, 255, 295, 307, 353, 359, 397*, 524*, 693, 726, 749, 813`) | `REV12 L70` linked `#L68-L160`; `L141` linked `#L76-L160` while labeling `:76-813` | Replace `#L68-L160` and `#L76-L160` with valid committed range **`#L76-L813`** |
| [dashboard/server.py](file:///D:/Ultron-KrnkReddy-Agent/dashboard/server.py#L1166-L1216) | **`1,216` lines (`HEAD == WT`)** (`_serve_alias` `L1166`, `serve` `L1184–L1216`) | `1,216` lines | Valid (`HEAD == WT`) | Retain committed anchor **`#L1166-L1216`** |
| [ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40) | **`81` lines (`HEAD == WT`)** (`DEC-10B` `L40`, `DEC-12` `L43`) | `81` lines | Valid (`HEAD == WT`) | Retain committed anchors **`#L40`** (`DEC-10B`) and **`#L43`** (`DEC-12`) |
| [core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py) | **`161` lines on `HEAD`** (`hmac_sign` / `MAX_PAYLOAD_BYTES` not yet committed!) | **`607` lines** (`[LOCAL_WORKING_TREE]` frozen Stage 1A: constants `L270–L283`, `hmac_sign`/`hmac_verify` `L571–L607`) | `REV12 L99, L141` linked `#L270-L283` (`OOB` on `HEAD` `161`-line blob) | Omit `#L` anchor on file link; cite symbols (`MAX_CONTAINER_ITEMS`, `ALLOWED_PURPOSES`, `MAX_PAYLOAD_BYTES`, `hmac_sign`, `hmac_verify` — local `607`-line Stage 1A file `21,209 B`) |
| [main.py](file:///D:/Ultron-KrnkReddy-Agent/main.py) | **`3,301` lines on `HEAD`** (`DashboardServer` `L3020`, `main()` `L3286`) | **`3,339` lines** (`DashboardServer` `L3058–L3071`, `main()` `L3324–L3339`) | `REV12 L30, L141` linked `#L3324-L3339` (`OOB` past `3,301` on `HEAD`) | Omit `#L` anchor on file link; cite symbols (`JarvisLive` dashboard init & `def main()` / `runner()` daemon thread) across `HEAD` (`L3020, L3286`) & local baseline (`L3058–L3071, L3324–L3339`) |
| [ui.py](file:///D:/Ultron-KrnkReddy-Agent/ui.py) | **`6,684` lines on `HEAD`** (`_RootShim` `L6395`, `wait_for_api_key` `L6595`) | **`6,719` lines** (`_RootShim` `L6429`, `wait_for_api_key` `L6630`) | `REV12 L30, L141` linked `#L6429-L6445` (shifted vs `HEAD` `L6395`) | Omit `#L` anchor on file link; cite symbols (`class _RootShim`, `JarvisUI.wait_for_api_key`) |
| [memory/config_manager.py](file:///D:/Ultron-KrnkReddy-Agent/memory/config_manager.py) | **`650` lines on `HEAD`** (`"llm_url"` `L90–L91`) | **`664` lines** (`defaults` dict `L156–L166`) | `REV12 L70, L141` linked `#L156-L166` (shifted vs `HEAD` `L90–L91`) | Omit `#L` anchor on file link; cite symbol `get_llm_settings()` (`"ollama"` / `"llm_url"` / `"http://localhost:11434"`) |
| [ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md) | **Untracked (`0` lines on `HEAD`)** | **`64` lines** (`§2.1` mandatory controls `L35–L41`) | `REV12 L133` linked `#L35-L41` on an untracked document | Omit `#L` anchor on file link; cite section **`§2.1 Mandatory Non-Configurable Dashboard & Transport Controls`** (`local untracked baseline`) |

*(All `REV11`, `IGR-REV11`, `REV12`, and `IGR-REV12` committed markdown docs match `HEAD` line counts verbatim: `153`, `79`, `145`, and `68` lines respectively.)*

---

## 4. `REV12-E2` Correction — Exact Join-Time Floor Removal & `6.0s` Deadline Strictness (`REV12 §3.1`)

- **Targets Clarified:** `REV12 §3.1 L38, L48` (preserving the `IGR-REV12`-verified single-owner forward-only state machine `PRE_LOOP -> RUNNING -> ASYNC_SHUTDOWN -> STAGE_C_CLEANUP -> CLOSED`, single `_signal_loop_stop()` / `_stop_if_pre_stage_c()` loop-stop ownership, Stage C `try/finally`, and `.exception()` draining completely unchanged).
- **Exact Revised Rule (`[PROPOSED_CONTROL]`):**
  - Replace `timeout=max(0.1, T_deadline - time.monotonic())` in `REV12 §3.1 L38, L48` with:
    ```python
    remaining_main = max(0.0, T_deadline - time.monotonic())
    runner_thread.join(timeout=remaining_main)
    if runner_thread.is_alive():
        log_critical("SHUTDOWN_DEGRADED_RUNNER_THREAD_ALIVE", remaining_main=remaining_main)
    ```
- **What `remaining_main` Applies To & Non-Overrun Guarantee:**
  1. `remaining_main` bounds **solely** `runner_thread.join(...)` on the Main Qt thread after `shutdown_fut.result(timeout=rem_fut)` finishes or times out against `T_async_deadline = min(T_deadline - 1.5, T_start + 4.5)`.
  2. Unlike `max(0.1, ...)` (which could add up to `+0.1s` past `T_deadline` if thread scheduling delayed past `T_start + 6.0`), `max(0.0, T_deadline - time.monotonic())` **never authorizes waiting past the shared `6.0s` wall-clock deadline** (`T_deadline = T_start + 6.0`).
  3. **Reproduced `.venv` `CPython 3.12.10` Behavior (`[VERIFIED_SOURCE_FACT]`):** Calling `t.join(timeout=max(0.0, -0.05))` (`timeout=0.0`) returned in **`0.0s` (`dt=0.0, alive_mid=True`)** as a non-blocking status check rather than blocking an extra `0.1s`.
  4. **Bounded Wait vs Thread Termination:** Returning from `join(timeout=remaining_main)` with `runner_thread.is_alive() == True` does **not** forcibly kill a blocked Python/OS thread (Python cannot pre-empt blocked kernel/C calls); it emits `SHUTDOWN_DEGRADED_RUNNER_THREAD_ALIVE` and relies on `BrokerSupervisor.terminate_all()` (`UltronEphemeralJob` `KILL_ON_JOB_CLOSE`) and OS process exit for handle cleanup (`REQUIRES P1.1/P4.3/P5.1 RUNTIME VALIDATION`).

---

## 5. `REV12-E3` Correction — Conditional Dual-Scheme (`http://` + `https://`) Pinned Adapter Example (`REV12 §4.1`)

- **Target Clarified:** `REV12 §4.1 L77` (`requests.Session` illustrative wrapper contract), preserving direct `urllib3.HTTPConnectionPool` (`retries=urllib3.Retry(total=False, connect=0, read=0, redirect=False, status=0)`) and the strict `REV12 §4.2` POST-safe failure-class matrix unchanged.
- **Exact Corrected Illustrative Contract (`[PROPOSED_CONTROL]` — when an adapter mounts HTTPS cert-pinning alongside HTTP):**

  ```python
  zero_retry = urllib3.Retry(total=False, connect=0, read=0, redirect=False, status=0)
  session = requests.Session()
  session.trust_env = False  # Ignore HTTP(S)_PROXY / ALL_PROXY / NO_PROXY env vars
  pinned_adapter = PinnedLoopbackAdapter(max_retries=zero_retry, pinned_ip=str(ip), assert_pin_fn=verify_pin)
  session.mount("http://", pinned_adapter)
  session.mount("https://", pinned_adapter)  # Identical zero-retry/no-redirect/pin policy if HTTPS pinning active
  ```

- **Preserved Non-Negotiable Transport Invariants:**
  1. **Zero Automatic Retries:** Both `"http://"` and `"https://"` adapters carry `Retry(total=False, connect=0, read=0, redirect=False, status=0)` (`0` connect, `0` read, `0` status, `0` redirect retries) AND every call sets `allow_redirects=False` — zero retry amplification across `requests`, `HTTPAdapter`, `urllib3`, or dual-stack failover.
  2. **Pinned Destination & TLS Verification:** The transport resolves `"localhost"` at most once (`socket.getaddrinfo(..., AF_UNSPEC, SOCK_STREAM)`), validates every returned IP via semantic `ipaddress` (`127.0.0.1` or `::1`, `ipv4_mapped is None`, `"%"` rejected), connects strictly to `str(ip)` on port `11434` (`0` second DNS lookup), sets `Host: {authority}` (`[...]:11434` for IPv6 literals, `localhost:11434` for `"localhost"`), and under optional HTTPS enforces full TLS certificate/hostname (`assert_hostname`) + pin verification.
  3. **Pool Isolation & POST Safety:** Separate pools keyed by `(scheme, ip.version, str(ip), 11434, authority)`; failover across `[::1, 127.0.0.1]` shares `T_conn_deadline` and is permitted **strictly** for pre-request `ConnectTimeoutError` / `NewConnectionError` (`ConnectionRefusedError`) — **prohibited** for `ReadTimeoutError`, `ProtocolError`, partial writes, HTTP `3xx/4xx/5xx`, and `SSLError`.
- **Explicit Non-Proof Disclaimer:** This illustrative adapter contract does **not** claim or prove that all `16` existing production `requests` calls in [core/llm_client.py](file:///D:/Ultron-KrnkReddy-Agent/core/llm_client.py#L76-L813) currently enforce these controls (`0%` Stage 1B implementation today; `REQUIRES P4.1/P5.1 RUNTIME VALIDATION`).

---

## 6. Carried-Forward Unresolved High-Severity Security Blockers (`UNCHANGED`)

Neither `REV12` nor these editorial clarifications (`REV13`) mitigate either **`HIGH` `[UNRESOLVED_QUESTION]`** security blocker below:

1. **`REV10-SEC-01` (`HIGH` — Same-SID Main UI RCE & DPAPI Unseal, `REV8-ARCH-01`):** Compromised Main UI or same-user code shares `Broker Owner SID` Named Pipe access and can invoke `CryptUnprotectData` on User-SID DPAPI blobs (`K_trash_mac`). Neither `Option U1` nor `Option U3` is selected.
2. **`REV10-SEC-02` (`HIGH` — Manifest Backup / VSS Snapshot Co-Rollback & Missing Monotonic Anchor):** Co-restoring `.ultron_trash`, `trash_seq.json.dpapi`, and `trash_manifest.key.dpapi` passes `manifest_id`, `1 <= seg_seq[0] < ... <= index_seq`, and `hmac_verify` without an independent monotonic trust anchor (`REV10 §4`).

---

## 7. Governance Preservation Matrix (`UNCHANGED`)

| Baseline / Decision | Authoritative Status | `REV13` Verification |
|---|---|---|
| **Stage 1A ([core/confirm.py](file:///D:/Ultron-KrnkReddy-Agent/core/confirm.py), [tests/test_crypto_foundation.py](file:///D:/Ultron-KrnkReddy-Agent/tests/test_crypto_foundation.py))** | `FROZEN` (`DEC-01 Opt A`) | Preserved byte-for-byte (`0` edits; local working-tree `21,209 B` & `21,800 B` intact). |
| **Stage 1B Implementation** | `NOT AUTHORIZED` | Preserved (`IGR-REV12 PASS` is **not** implementation authorization; `0` code/test/config/CSV changes; `0` Ultron launches). |
| **`DEC-06 Option A`** (`T2_REMOTE` `SAFE+L=NO`, no remote `/screen`/`/camera`) | `EXPLICIT_OPERATOR_SELECTION` | Preserved intact. |
| **`DEC-10A Option A`** (Per-volume `.ultron_trash` + `manifest.json`) | `EXPLICIT_OPERATOR_SELECTION` | Preserved intact. |
| **`DEC-10B Option A`** (Manual `purge_quarantine` w/ HUD confirm) | **`RESOLVED_BY_DELEGATION`** ([ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L40)) | Preserved unchanged (`0` re-vote). |
| **`DEC-12 Option A`** (`logs/audit_stage1b.jsonl`, zero off-host sinks) | `RESOLVED_BY_DELEGATION` ([ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L43](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_CONSOLIDATED_DECISION_REGISTER_REV1.md#L43)) | Preserved intact. |
| **Phase 0 `§2.1` Mandatory Controls** | Mandatory ([ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md](file:///D:/Ultron-KrnkReddy-Agent/ULTRON_STAGE1B_PHASE0_CORRECTED_OPEN_DECISIONS.md) `§2.1`) | Preserved intact (`0` waivers). |
| **`102`-Row CSV Partition (`327` data rows)** | `31` Cat A + `2` `DEC-11B` + `12` Cat B + `57` Clean `READ_ONLY` = `102` | Preserved verbatim (`0` drift). |
| **Pending Operator Decisions (`[OPERATOR_DECISION_PENDING]`)** | `REV7-RAT-01..04`, `REV8-ARCH-01`, `REV8-QUOTA-01` | All preserved pending (`0` inferred approvals, `0` new decisions added). |

---

## 8. Protected Baselines & Stop Condition

- **Baseline Verification:** All **`28`** protected source, test, config, CSV, and prior governance files (`27` prior + `IGR-REV12`) verified unchanged byte-for-byte (`ALL_28_PROTECTED_OK: True`); `5` pre-existing tracked modifications and pre-existing untracked files untouched.
- **Stop Condition:** Present `REV13` together with `IGR-REV12` (`PASS`) and pending decisions **`REV8-ARCH-01`**, **`REV10-SEC-02`**, **`REV7-RAT-01`–`REV7-RAT-04`**, and **`REV8-QUOTA-01`** for operator disposition. **STOP** here — do NOT automatically create an independent review, modify code/tests/config/CSV, launch Ultron, or infer operator approvals.

**Stage 1A remains FROZEN. Stage 1B implementation remains NOT AUTHORIZED.**
