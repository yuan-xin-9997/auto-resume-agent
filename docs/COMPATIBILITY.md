# Compatibility and verification matrix

## v1.3.0 — Google Antigravity (feature evidence 2026-12-23; final packaging, release and host-upgrade verification 2026-12-24 CST)

v1.3.0 adds the **Google Antigravity desktop app** as a third backend. The
adapter uses the app's own local language server (Connect HTTP+JSON on
loopback), discovered from `~/.gemini/antigravity/daemon/hub_*.json`. It does not
use a cloud API and does not support the separate "Antigravity Prism" plugin.
There is no URL, token, or CSRF setting: the CSRF header value is read from the
active hub file at request time and is never persisted, logged, or displayed.
The existing Codex and OpenCode adapters remain; conversation-source checks are
now scoped per agent, and the quota-due correction below also applies to them.

| Capability | Codex CLI 0.163.0 | OpenCode 1.19.3 / 2.2.5 | Google Antigravity (2.43.0 baseline) |
| --- | --- | --- | --- |
| Connection | Local app-server over stdio; `CODEX_HOME`, optional executable/proxy | Configured server URL + workspace directory; loopback service credential for 2.x | Auto-discovered local language server; no URL or token setting |
| Usage | Primary/secondary windows | 1.19.x unknown; 2.x OpenCode Go / Go Plus (5 h, weekly, monthly) | `RetrieveUserQuotaSummary`: **Gemini Models** and **Claude and GPT models**, each 5 h + weekly (4 windows) |
| Conversation reads | app-server thread list/state | session list/status/messages; 2.x usage limits | `ListConversations`, `GetConversation`, `GetAllCascadeTrajectories` summary fields, and a tail of at most 10 `GetCascadeTrajectorySteps` |
| Quota failure | Structured usage-limit/rate-limit records | 1.19.x retryable `APIError`; 2.x `provider.quota` and related records | Last non-system step `CORTEX_STEP_TYPE_ERROR_MESSAGE`, `errorCode: 429`, `QUOTA_EXHAUSTED`; reset from `quotaResetTimeStamp` (RetryInfo fallback) |
| Recovery delivery | `codex queue`; app-server for queued retry and image pending messages | 1.19.x `prompt_async`; 2.x `prompt` route | `SendUserCascadeMessage` with one text item to the exact conversation ID |
| Pending text | Yes | Yes | Yes |
| Pending images | Yes | Yes | **No** — fails `images_unsupported` |
| Queued-recovery retry (`start_turn`) | Yes | No — `retry_unavailable` | **No** — `retry_unavailable` |
| Codex five-hour window starter | Yes | No | **No** |
| OpenCode Console login | No | Yes | **No** |
| `auto-watch` setting for running and quota-failed sessions | Yes (default on) | No CLI/GUI switch; running sessions and 2.x quota failures are still adopted | **Yes** (default on) |
| Recovery enable on a new state | Yes | No (opt-in) | **No** (opt-in) |

### Quota grouping and scheduling

- The quota overview shows both model groups and their four windows. A group is
  usable only when all of its windows have remaining quota. If **any** exposed
  group is usable, the snapshot is available; if **all** exposed groups are
  definitely exhausted, it is unavailable and the reset is the earliest required
  group reset. Missing quota data is reported as unknown. Exhaustion of the
  Claude/GPT group is therefore not shown as exhaustion of Gemini, or the whole
  account.
- Per-conversation scheduling uses only the failed turn's real error: an error
  step with `errorCode: 429` and a `QUOTA_EXHAUSTED` detail, with
  `quotaResetTimeStamp` (or RetryInfo fallback) for the reset. The adapter does
  not infer a model group from a title, summary, or message text. When
  `lastUserInputStepIndex` is missing, the latest `USER_INPUT` step in the
  inspected tail supplies the index, falling back to `0`; no user content is
  read for this. An error without structured quota/reset metadata is not treated
  as a quota failure to schedule.
- Because the adapter cannot know a conversation's model group, the
  account-level snapshot does not globally gate Antigravity recovery
  (`quota_required` is false). The recovery is attempted after the failed
  turn's required reset, when its turn is still the latest. When every exposed
  group is definitely exhausted and the earliest reset is known, a new
  recovery's initial attempt is also held to that reset
  (`snapshot.reset_at + 2`); the turn's own later `retryAt` is preserved rather
  than overwritten by the snapshot reset. An unknown or partially available
  snapshot does not block recovery. A 429 without `QUOTA_EXHAUSTED` metadata is
  treated as an ordinary rate limit with bounded backoff, not as a quota reset.
- Antigravity pending messages wait only when the snapshot is definitely
  unavailable (`available is False`): until the earliest group reset + 2
  seconds, or on a 30-second retry when no future reset is known. A usable group
  or an unknown snapshot does not block pending delivery. The usual idle-session,
  no-pending-recovery, enabled-recovery and license checks still apply.
- `SendUserCascadeMessage` is sent once. Only an HTTP 2xx response with a JSON
  object is recorded as **accepted**; that means the local language server
  received the request, not that a new turn ran or completed. Any exception,
  timeout, or non-2xx result is **Delivery uncertain** and is never resent
  automatically. There is no `queued` result for Antigravity.
- Auto-watch (default on) adopts running conversations
  (`RUN_STATE_RUNNING` / `RUN_STATE_CANCELLING`) and conversations whose latest
  turn failed with a quota error. Recovery sending for a new Antigravity state
  is off until enabled, like OpenCode.

### Evidence and limits

- **Windows 11 x64, Antigravity 2.43.0:** real local hub/CSRF discovery,
  conversation listing and status, `RetrieveUserQuotaSummary` with both model
  groups and four windows, and a real quota-exhausted turn
  (`ERROR_MESSAGE`, `errorCode: 429`, `QUOTA_EXHAUSTED`, reset metadata) were
  observed. The live `--agent antigravity doctor` exited 0 with all checks ok.
  A one-off `Antigravity.submit()` call on a disposable Gemini probe
  returned `accepted`; its turn ID advanced from `...:0` to inProgress and then
  completed at `...:2` 3.63 seconds later. That probe did not start from quota
  exhaustion and did not use the Engine's automatic recovery. It was deleted
  with `DeleteConversation` (`GetConversation` then returned 404, and the list
  returned to the one pre-existing session, untouched); no personal conversation
  was used.
- **Automated suite and CI:** the all-green local Windows 11 x64 run (Python
  3.11.5) passed 422 tests in 720.21 s, including 33 GUI cases and all 97
  Antigravity-specific cases. No pytest suite ran on Linux x64 or macOS arm64,
  and no additional local full-suite run was made for later commits.
  CI run `51373904705` passed on feature commit `ada9eb2` (test job passed;
  native/finalize skipped). Run `51378141684` on docs-only `03750fc` failed with
  421 passed and 1 failed because `tests/test_release_metadata.py` still
  expected the nonexistent 1.3.0 `macos-x64` archive; test-only commit
  `78c7eee` corrected it and the targeted test passes locally (3 passed). CI
  run `51380244579` on code/test HEAD `78c7eee` completed success with **422 passed
  in 274.84 s (0:04:34)** (00:20:40–00:26:10 CST); native/finalize were skipped
  by design and the final archives remain the local native builds below. The
  earlier failure is superseded.
- **macOS 27.3 arm64, Antigravity 2.38.0, read-only follow-up:** the 1.3.0
  source snapshot was imported and run with an existing uv Python 3.11.16 (the
  Mac's default 3.9.6 is below the project minimum). That host has no pytest, so
  only stdlib smoke checks were run and **no automated suite or E2E test ran on
  the Mac**. With no daemon, both tested Python versions returned
  `_live_hubs() == []`, and start, thread listing, running-state, and quota calls
  raised `antigravity_not_running` with zero HTTP attempts. During a short,
  authorized, read-only launch of 2.38.0, `start()` returned True,
  `ListConversations` returned zero sessions (`nextCursor: None`), running state
  was empty, and `RetrieveUserQuotaSummary` raised `antigravity_not_signed_in`.
  Only three `ListConversations` calls and one quota call were made; there were
  no writes, conversation reads, or step reads. The app was quit at 22:07 and
  the temporary source snapshot was removed. Sign-in, quota success, 429/steps,
  send, Engine recovery, and another Antigravity version remain **unverified**;
  Windows 2.43.0 is the only real behavioral baseline. An earlier raw read-only
  probe on 2.38.0 found the same hub/CSRF and list shape, with `GetUserStatus`
  reporting not signed in (`RetrieveUserQuotaSummary` 500) and
  `GetUserQuotaSummary` returning 404 (2.43.0: 501); it made no writes.
- **Not verified:** a complete real quota-exhausted → reset → automatic Engine
  recovery; adapter-driven delivery on a quota-exhausted session; image
  delivery (not implemented); `start_turn` (not implemented); other Antigravity
  versions or platforms; live behavior with multiple/concurrent hubs or stale
  hub files; signed-in macOS quota behavior. Automatic Antigravity recovery is
  covered by offline Engine integration tests against the fake hub, not a live
  quota reset.
- **Limits:** no Antigravity five-hour window starter, no OpenCode Console
  login, and pending messages are text-only. Antigravity conversations expose
  no workspace directory, so the project column may be empty and picker search
  uses name/ID only. If the hub/language server is not running or the app is not
  signed in, Antigravity checks, listing and delivery fail until it is available.
  The one-off adapter submit probe is send-path evidence only, not an end-to-end
  recovery test.

## v1.2.2 — choose any session for pending messages

The **Pending messages** page can compose for any known session of the active
agent, not only a row ticked on the dashboard. **New pending message** opens a
searchable picker, loads the backend thread list page by page when a worker is
available, keeps cached sessions usable if loading fails, and accepts a manually
entered session ID. Codex UUIDs are normalized; OpenCode IDs are validated for
the configured server. Selecting exactly one dashboard row still opens that
session directly. The pending engine, durable claims and delivery payloads are
unchanged: one message per session, delivered to its exact target after quota
returns and recovery is idle.

## v1.2.1 — pending-message acknowledgement

Text-only pending messages for Codex now use the same `codex queue` delivery as
recovery, so a message sent while the session is open in Codex Desktop gets a
definitive `queued` result instead of a lost app-server acknowledgement. Images
still use the app-server `turn/start` path with `localImage` input items because
`codex queue` rejects image attachments at runtime. The window starter now
persists its last reason and emits one `keeper_*` event per reason change,
making a missed five-hour boundary diagnosable after a restart.

| Agent | Pending-message call | Content |
| --- | --- | --- |
| Codex 0.163.0 (text) | `codex queue --thread … --message …` | Text only, deterministic exit code |
| Codex 0.163.0 (images) | app-server `thread/resume` + `turn/start` | `text` and `localImage` input items, `approvalPolicy: never` |
| OpenCode 1.19.x | `POST /session/{id}/prompt_async` | text part plus `file` parts with inline data URLs |
| OpenCode 2.x | `POST /api/session/{id}/prompt` | `text`, `delivery: queue`, `resume: true`, `files: [{uri, name, source: {type: inline}}]` |

## v1.2.0 — pending messages

Adds user-composed pending messages that are delivered to the exact session when
quota returns. The recovery adapters are otherwise unchanged.

| Agent | Pending-message call | Content |
| --- | --- | --- |
| Codex 0.163.0 | app-server `thread/resume` + `turn/start` | `text` and `localImage` input items, `approvalPolicy: never` |
| OpenCode 1.19.x | `POST /session/{id}/prompt_async` | text part plus `file` parts with inline data URLs |
| OpenCode 2.x | `POST /api/session/{id}/prompt` | `text`, `delivery: queue`, `resume: true`, `files: [{uri, name, source: {type: inline}}]` |

`codex queue` remains the recovery delivery path; it rejects image attachments
at runtime, so pending messages use the app-server turn input instead. The
OpenCode 2.x `files` shape was checked against a live 2.2.7 server. Codex image
input matches the generated `TurnStartParams` schema from the installed 0.163.0
app-server. See [PENDING_MESSAGES.md](PENDING_MESSAGES.md).

## v1.1.1 — OpenCode desktop credential refresh

The recovery adapters are unchanged from v1.1.0. For loopback OpenCode 2.x
services, ARA prefers the password in `~/.config/opencode/service.json`,
re-reads it when OpenCode rotates it, and falls back to
`OPENCODE_SERVER_PASSWORD` only for manually started servers or when the file is
stale. Remote URLs still never use local service credentials.

## v1.1.0 — signed auto-updates

The recovery adapters are unchanged from v1.0.0. v1.1.0 adds a separate update
path:

| Install type | Update behaviour |
| --- | --- |
| Windows per-user (`%LOCALAPPDATA%\Programs\AutoResumeAgent`) | Download, verify, swap and restart in place; previous directory retained for rollback |
| Linux per-user (`~/.local/share/auto-resume-agent`) | Same in-place swap and rollback |
| macOS `~/Applications/AutoResumeAgent.app` plus CLI directory | Replace the app bundle and CLI, then relaunch |
| Portable archive | No self-modification; the banner opens the release asset |
| Source checkout | No self-modification |

Update manifests are ECDSA P-256 signed with a key separate from the license
key; archives are verified by SHA-256 and package layout before execution. The
bundles remain **unsigned and not notarized** unless the maintainer supplied
platform signing credentials, so OS-level warnings are unchanged.

## v1.0.0 — paid edition

The v1.0.0 code is the same Codex/OpenCode adapter as v0.5.7 with an added
offline licensing gate. Trial and paid licenses unlock automatic recovery;
monitoring, usage, session listing and `doctor` remain available without a
license. The license gate is enforced in the engine before a recovery claim and
before a Codex window-start request, as well as in the GUI and CLI.

This page separates **documented targets**, **integration baselines**, and the
level of evidence behind each claim. A target is not a guarantee; run `doctor`
against the actual agent installation before enabling recovery.

## Documented backends

| Backend | Integration baseline | Adapter surface | Other versions |
| --- | --- | --- | --- |
| Codex CLI | `0.163.0` | Experimental app-server over stdio; `codex queue` for recovery delivery, `turn/start` with `localImage` for pending messages | Run `doctor`. Missing experimental methods or changed response fields block automatic sending until the adapter is updated. |
| OpenCode server | `1.19.3` (v1) and `2.2.5` (2.x desktop, experimental) | 1.19.x: session, status, permission, question and `prompt_async`. 2.x: `/api/session`, `/api/session/active`, `/api/session/{id}/message`, `/api/session/{id}/prompt`, `/api/permission/request`, `/api/session/{id}/form` and `/api/experimental/usage/limits` | Run `doctor`. A missing required route or changed response shape blocks automatic sending. |
| Google Antigravity desktop | `2.43.0` (Windows 11 x64); `2.38.0` read-only probe on macOS arm64 | Auto-discovered local language server: conversation list/state/steps, quota-group summary, `SendUserCascadeMessage` for text recovery and pending messages | Run `doctor`. A missing hub/language server fails the read-only check; missing methods or changed response shapes block automatic sending. macOS 2.38.0 is not an end-to-end baseline. |

Codex cloud-only sessions and other agents (Claude Code, Gemini CLI, the separate
Antigravity Prism plugin) are not implemented. OpenCode 1.19.x does not expose a
universal remaining-provider-quota API; its quota is shown as unknown. OpenCode
2.x exposes the OpenCode Go/Go Plus rolling, weekly and monthly allowance and
reset times through an experimental endpoint. Other providers remain unknown.

## OpenCode 2.x support (experimental)

The 2.x adapter auto-detects the `/api` surface after the v1 `/global/health`
probe. It uses Basic authentication from `OPENCODE_SERVER_PASSWORD`, maps 2.x
`provider.*` errors to the existing recovery categories, and reads
`/api/experimental/usage/limits` for the Go/Go Plus allowance. The 2.x prompt
route uses the session's current model, agent and variant and is sent with
`delivery: queue` and `resume: true`. The 2.x API is experimental; a changed
route or shape blocks automatic sending and `doctor` reports it. The 1.19.x
adapter remains available unchanged.

## Evidence levels

| Level | What it proves | Current evidence |
| --- | --- | --- |
| Simulated protocol and state tests | Adapter parsing, classification, durable claims, pause/cancel races, ambiguous delivery and restart behavior against deterministic replies | `python -m pytest -q`; synthetic fixtures in `tests/fixtures/protocol/` |
| Packaged startup | The frozen CLI and GUI start on the built architecture; bundled licenses are present | Earlier releases: GitHub Actions on Windows x64, Linux x64, macOS arm64 and macOS x64. 1.3.0: three local native builds (Windows 11 x64, WSL2 Ubuntu 24.04.1 x64, macOS 27.3 arm64) with packaged CLI/GUI startup smoke; Linux/macOS build-stage smoke used extracted temporary copies and no installer; the automated suite remained Windows-only. Published artifacts were later installed and launched in actual Windows/macOS host upgrades recorded below |
| Real Antigravity local service | A real Antigravity installation exposes quota groups and a real quota-failure reset, and its local language server accepts a text send to a disposable probe | 2026-12-23 Windows 11 x64 / Antigravity 2.43.0: hub/CSRF, conversation list/status, four quota windows, a real `429` / `QUOTA_EXHAUSTED` turn and a passing `doctor`; one-off `Antigravity.submit()` to a disposable Gemini probe returned `accepted`, the turn then advanced and completed, and the probe was deleted. macOS 27.3 arm64 / 2.38.0: stdlib smoke and a read-only zero-session probe only; no pytest, sign-in, send or recovery. Not re-run by the suite. |
| Real platform recovery | A real agent accepted and executed a continuation in an isolated session | Historical v0.2.0 OpenCode 1.19.3 check with an isolated server and local fixture provider; historical v0.4.4 Codex queue/helper checks; 2026-11-02 OpenCode 2.2.5 synthetic `prompt` delivery in a temporary session, deleted afterward. These are not re-run by the automated suite. |

## v0.5.7 — version consistency

| Item | Value |
| --- | --- |
| Python package version | `0.5.7` (`pyproject.toml`, `auto_resume_agent.__version__`) |
| Windows archive | `AutoResumeAgent-v0.5.7-windows-x64.zip` |
| Linux archive | `AutoResumeAgent-v0.5.7-linux-x64.tar.gz` |
| macOS archives | `AutoResumeAgent-v0.5.7-macos-arm64.tar.gz`, `AutoResumeAgent-v0.5.7-macos-x64.tar.gz` |
| Checksums | Adjacent `.sha256` files |
| Signing | Unsigned and not notarized by default; see [SIGNING.md](SIGNING.md) |

## v0.5.4 — version consistency

| Item | Value |
| --- | --- |
| Python package version | `0.5.4` (`pyproject.toml`, `auto_resume_agent.__version__`) |
| Windows archive | `AutoResumeAgent-v0.5.4-windows-x64.zip` |
| Linux archive | `AutoResumeAgent-v0.5.4-linux-x64.tar.gz` |
| macOS archives | `AutoResumeAgent-v0.5.4-macos-arm64.tar.gz`, `AutoResumeAgent-v0.5.4-macos-x64.tar.gz` |
| Checksums | Adjacent `.sha256` files |
| Signing | Unsigned and not notarized by default; see [SIGNING.md](SIGNING.md) |

## Target platforms

| Platform | Target | Verification status |
| --- | --- | --- |
| Windows 10 1809+ / 11, x64 | Installer and portable launch | v1.3.0: local Windows 11 x64 build and packaged startup smoke, Windows-only automated suite, and actual 1.2.2 → 1.3.0 host upgrade via packaged `cli/auto-resume-agent.exe install` from the public extract with retained state and read-only SQLite checks; earlier CI/interactive checks in history |
| Ubuntu 24.04 / 26.04, x64 | Tarball and installer | v1.3.0: local WSL2 Ubuntu 24.04.1 x64 build and extracted packaged CLI/GUI startup smoke only; no pytest, installer, or Linux host upgrade run; public artifact availability was verified; earlier CI build/startup and Ubuntu 24.04 interactive checks in history |
| macOS 27, Apple Silicon / Intel | App bundle and installer | v1.3.0 arm64: local macOS 27.3 arm64 build and startup smoke, actual 1.2.2 → 1.3.0 host upgrade from the pristine public extract into an absent target, strict ad-hoc codesign and launch at 1.3.0 with retained state checks; no pytest and no real-state smoke/long soak. Packaged `install.sh` must not overlay an existing app (see installer limitation below); Intel macOS remains on 1.0.0; earlier CI/interactive checks in history |

macOS arm64 was first verified on macOS 27.2.1 for frozen CLI/GUI startup,
`doctor`, and the bundle version during the v1.1.1 pre-release. The 1.3.0
release targets Windows x64, Linux x64 and macOS arm64; Intel macOS remains on
1.0.0. Antigravity's real quota-failure and one-off submit evidence was gathered
on Windows 11 x64 / 2.43.0; the macOS 27.3 arm64 / 2.38.0 probe was read-only.

### Final local native builds — 2026-12-24 CST

After docs-only commit `03750fc6714ec9f0fe149a13dde1ad604be6b13c` corrected
the frozen READMEs, the three 1.3.0 archives were rebuilt natively on their
target platforms with `python scripts/build.py` from that corrected snapshot.
These are local native builds, not GitHub Actions artifacts. The later
test-only commit `78c7eee621786d10948278ada45d81975d191a6a` changes only
`tests/test_release_metadata.py`, which is not packaged; the README, source
and final archive bytes below are unchanged. All three archives embed the final
`README.md` (41,218 bytes, SHA-256
`d5766bc4e973068178dd0d030d650a197b78de3a419aee2106fd26c92b9daf89`) and
`README.zh-CN.md` (37,631 bytes, SHA-256
`046ec0978928ab5e707d31864e16f980583857cf7f9ccbadc8b173cd148d4b5a`), with
`LICENSE` (4,103 bytes) and `THIRD_PARTY_NOTICES.md` (1,876 bytes) unchanged;
`docs/` is not packaged. The build-stage checks above are packaged startup
checks only, not recovery end-to-end tests or installer verification;
published-artifact installation and host-upgrade acceptance are recorded
separately below. Intel macOS remains on 1.0.0 and no 1.3.0 Intel macOS
archive exists.

- **Windows 11 x64:** `dist/release/AutoResumeAgent-v1.3.0-windows-x64.zip`,
  **94,246,748 bytes**, SHA-256
  `e453be7ac19e5eb47d23aac36205d2ef99a0ac63c3061446dd654da71bfe096b`,
  written 2026-12-24 00:14:44 CST. The rebuild ran 00:11:08.798–00:14:45 CST
  (exit 0) with Python 3.11.5, PySide6 6.8.3 and PyInstaller 6.22.3. The zip
  has 537 entries under a single top-level directory and no unsafe paths.
  Extracted packaged CLI `--version` printed `1.3.0`, exit 0 (2,163 ms);
  isolated offscreen packaged GUI `--smoke-test` exited 0 in 6,675 ms with
  empty stdout/stderr. No smoke process remained.
- **Linux x64 (WSL2 Ubuntu 24.04.1 LTS):**
  `dist/release/AutoResumeAgent-v1.3.0-linux-x64.tar.gz`, **220,905,227
  bytes**, SHA-256
  `61a7fe2f6a200a9e25879238de6d50f03125ec868a10901df9194594157dc608`,
  built 00:11:28–00:13:01 CST from the corrected READMEs (tar written
  00:12:58). It has 702 entries (51 directories, 651 files) under top-level
  `AutoResumeAgent-v1.3.0-linux-x64`, no bad paths, and extracts to 569,332,474
  bytes with matching embedded README hashes. It contains
  `cli/auto-resume-agent` and `gui/AutoResumeAgent` (both stripped ELF 64-bit
  x86-64), `licenses/` (four files), `install.sh` and the corrected READMEs.
  Extracted packaged CLI `--version` printed `1.3.0`, exit 0, empty stderr
  (98 ms); isolated offscreen GUI `--smoke-test` exited 0 in 2,989 ms with
  empty stdout/stderr. No installer ran.
- **macOS 27.3 arm64 (native over SSH):**
  `dist/release/AutoResumeAgent-v1.3.0-macos-arm64.tar.gz`, **131,302,810
  bytes**, SHA-256
  `0eccd2492a0bd56c1e9875b3edc4ae08d71b35535d231837c9304d1eab7b5e11`.
  It was built in a fresh remote temporary directory from a clean `git archive`
  snapshot of `03750fc` (139 entries, 121 files, 1,116,579 bytes, SHA-256
  `7a7fafe466d11e0435652b7adff3aeced379ded1b7dea4089888eafe38833445`) with
  `uv`, Python 3.11.16, PySide6 6.8.3 and PyInstaller 6.22.3. The build ran
  00:13:22–00:14:08 CST (about 46 s), exited 0 with no warning/error log lines,
  and the tar was written at 00:14:08. gzip/tar validation passed: 775 entries
  (472 regular files, 215 directories, 88 symlinks) under top-level
  `AutoResumeAgent-v1.3.0-macos-arm64`, with no unsafe, duplicate or forbidden
  entries; all 88 symlinks resolve and regular files total 341,482,124 bytes.
  The embedded README hashes match and neither mentions a 1.3.0 `macos-x64`
  archive. The app's `Info.plist` reports 1.3.0. Packaged CLI `--version`
  printed `1.3.0`, exit 0, empty stderr (about 5.09 s); isolated offscreen GUI
  `--smoke-test` exited 0 (about 2.96 s) with empty stdout and 148 bytes of
  harmless Qt font-alias notice on stderr. Only PyInstaller's ad-hoc signature
  exists on the app/CLI (`Signature=adhoc`, no TeamIdentifier);
  `codesign --verify --deep --strict` returned 0, but there is no Developer ID
  signature and no notarization. Packed `install.sh` is mode 0644 (README uses
  `sh install.sh`); no installer ran during the build smoke and installation
  was not verified at that stage. Later host verification and the installer
  limitation are recorded below. The remote temporary files were cleaned up
  and the existing installed 1.2.2 Mac app was untouched by that build.

Each versioned archive has a matching adjacent `.sha256`. The stable aliases
`AutoResumeAgent-windows-x64.zip`, `AutoResumeAgent-linux-x64.tar.gz` and
`AutoResumeAgent-macos-arm64.tar.gz` have the same final bytes and hashes as
their 1.3.0 versioned counterparts, and both adjacent `.sha256` files verify.
`dist/release/SHA256SUMS.txt` was rebuilt as a locally generated and verified
three-line (301-byte) list for those stable aliases; it is not the signed update
manifest or a CI-produced artifact. The previous 1.2.2 manifest is retained as
`SHA256SUMS-1.2.2.txt`; versioned 1.2.2 archives remain, while the local stable
aliases point to 1.3.0.

### Release, live manifest and host-upgrade verification — 2026-12-24 CST

- **Public release and downloads:** GitHub Release
  <https://github.com/yuan-xin-9997/auto-resume-agent/releases/tag/v1.3.0> is
  public and latest: id `494903315`, publishedAt
  `2026-12-23T16:50:20Z` (00:50:20 CST), `draft=false`, `prerelease=false`,
  tag `v1.3.0` → public commit
  `e0a6e6d26d7f0f38457910be0a1f34b24408101b`, 15 assets. Assets were digest-
  and size-checked before publication. Unauthenticated direct HTTPS GETs of
  release download URLs redirected to
  `release-assets.githubusercontent.com` and succeeded for versioned assets,
  stable aliases, sidecars and `SHA256SUMS.txt`. The public Windows ZIP
  (94,246,748 bytes, SHA-256
  `e453be7ac19e5eb47d23aac36205d2ef99a0ac63c3061446dd654da71bfe096b`,
  downloaded 00:53:31 CST) and Linux tar.gz (220,905,227 bytes, SHA-256
  `61a7fe2f6a200a9e25879238de6d50f03125ec868a10901df9194594157dc608`,
  downloaded 00:57:28 CST) matched. The macOS tar.gz (131,302,810 bytes,
  SHA-256
  `0eccd2492a0bd56c1e9875b3edc4ae08d71b35535d231837c9304d1eab7b5e11`)
  matched after controller download (16.4 s), `scp` (2.6 s) and re-hashing on
  the Mac; a direct GitHub curl from the Mac timed out at about 87 s with
  0 bytes, so that host did not download it directly. Public
  `SHA256SUMS.txt` (301 bytes) has SHA-256
  `b2f134610c88f1c61cbd263f874ea1f1fb2edbc431208034e5228f9fb830c065`;
  public `latest.json` (1,250 bytes) has SHA-256
  `815c80fd463fd7993542bf97e2549d4afa2e4236be1d66a4c225797701591577`; its
  90-byte CRLF `.sig` has SHA-256
  `fdd700ec3576d62d4f898133398109bad3188b886266775be36060cc31a76375`.
- **Live signed manifest and store:** the locally generated 00:16:36 CST
  manifest (`released_at` `2026-12-23T16:16:36Z`, version 1.3.0, schema 1,
  rollout 100%, seed 1.3.0, exact three sizes/hashes and `v1.3.0` URLs) was
  published through the production admin API with HTTP 200. LAN
  `http://192.168.0.112:20140` and HTTPS
  `https://autoresume.yuan-xin.top/updates/stable/latest.json` both returned
  HTTP 200, 1,250 raw bytes identical to local, SHA-256
  `815c80fd463fd7993542bf97e2549d4afa2e4236be1d66a4c225797701591577`. Both
  `.sig` endpoints returned HTTP 200, 89 bytes LF, SHA-256
  `6f461f2289bead84fd23d75977747605f6b3ce7e5ecab4d629e16e5bc4862ab5`;
  normalized LF/base64 content equals the release/download 90-byte CRLF
  signature. ECDSA P-256/SHA-256 P1363 verification with the app's
  embedded/default public key passed; store `PRODUCT_VERSION=1.3.0`, with no
  update public-key override. Store commit
  `8199b5f884eeff901411347c7a6d867e4d5c5a60` was pushed; storefront tests
  reported 74 passed, 1 skipped in 13.65 s; Jenkins
  `Auto Resume Agent-Store` latest build #36 was SUCCESS (started by user
  `yuanxin`, deployed 00:02:40–00:03:06 CST, about 26 s, health passed). LAN
  and HTTPS `/healthz` returned HTTP 200 `{"ok":true,"mode":"prod"}`; homepage
  JSON-LD reports `softwareVersion` 1.3.0 with Antigravity content; guide,
  terms and `llms.txt` were updated (`llms.txt` 5,618 bytes, six `1.3.0`
  occurrences including the Intel caveat). No real purchase or refund was
  exercised.
- **Windows 11 x64 actual host upgrade, 1.2.2 → 1.3.0:** the old GUI closed
  gracefully, leaving no process. The sealed stopped-state backup
  `AutoResumeAgent.backup-pre-1.3.0-20261224-005411` had 8 files, 262,843
  bytes, byte-identical with mtimes preserved, including 157-byte trial and
  383-byte license files. SQLite integrity/quick checks passed with 8 user
  tables and 560 rows (events 296, pending 2, recoveries 45, session_names
  184, settings 20, watch_exclusions 4, watched 1, window_starts 8); sensitive
  contents were not printed. Installing with packaged
  `cli/auto-resume-agent.exe install` from the verified public ZIP extract
  exited 0 at 00:54:55–00:55:13 CST; `installed.json` reported 1.3.0; 496
  installed files matched the verified extract byte-for-byte; the old app was
  retained as `AutoResumeAgent.previous-ea2534e5`. The new GUI launched at
  00:55:36 CST as PID 25480, sole GUI under the new install. After running,
  trial bytes and fields were identical to backup; license activation,
  identity, code, customer, key, serial and machine fields were retained and
  only `last_seen` naturally changed. Read-only SQLite checks found the same
  8 tables, 560 rows and per-table counts; existing events, session_names and
  watch data were unchanged, with only scheduler due timestamps in
  pending_messages/recoveries and one settings value refreshed;
  `foreign_key_check` was 0. No full device smoke ran on real state. The
  stopped backup retains the baseline bytes for trial and license; while
  running, trial remained byte-identical, but raw license bytes were not
  promised to remain stable.
- **macOS 27.3 arm64 actual host upgrade, 1.2.2 → 1.3.0, and installer
  limitation:** the old 1.2.2 GUI was PID 76045. The stopped snapshot
  `AutoResumeAgent.backup-pre-1.3.0-20261224-005822` at 00:58:22 CST was mode
  0700, with byte-exact 157-byte trial and 383-byte license; its 98,304-byte
  online SQLite backup passed integrity/quick checks with 294 total rows
  across 8 tables (events 192, pending 0, recoveries 8, session_names 73,
  settings 18, watch_exclusions 1, watched 0, window_starts 2).
  `osascript` quit returned rc 1 / error -128 at 00:58:41 CST for an
  unestablished reason; read-only checks at 00:59:03 found PID 76045 and all
  `AutoResumeAgent` processes absent, with no force-kill. Trial stayed
  byte-identical; SQLite stayed ok with the same counts; license had already
  been naturally rewritten by the old app after the snapshot. The public
  archive was verified in a fresh isolated directory (size, SHA exact,
  embedded READMEs, Info.plist 1.3.0 arm64, CLI 1.3.0, ad-hoc-only strict
  codesign rc 0). A first `sh install.sh` over existing 1.2.2 exited 0 but
  produced a merged, polluted bundle with 453 entries versus the extract's
  375: 78 extra stale old files plus directory mode differences. It was never
  launched and failed strict codesign. At 01:04:02 CST it was atomically
  moved to
  `~/Library/Application Support/AutoResumeAgent.rollback-app-pre-1.3.0-20261224-010402`
  (mode 0755, 454 entries including root), retained as a mixed rollback, not
  a clean 1.2.2 fallback; the original clean 1.2.2 app was overwritten by
  that merge. Four state backups are separate. Running `sh install.sh` again
  from the exact verified extract into the now absent destination at
  01:04:02–01:04:03 CST exited 0 in about 1 s. Installed equalled extract:
  375 entries with identical hashes, types, symlink targets and modes,
  including GUI main SHA-256
  `974ba744d5452ac31cc384308d71ba82261b19593c12baba4129c1c4c8f8b739`,
  Info.plist
  `ab207628282f4b6905d8cf645d0bc85aa98e03c47f7e5ec1dbbd11c41b293cbc`
  and CLI
  `e5c1ce61f5b197e46f90b560e61912e50b74ed24b509994fea93520186a07388`;
  strict codesign rc 0 on app and CLI, ad-hoc only. Normal `open` returned 0
  at 01:05:42 CST; new GUI PID 24871 (ppid 1) was the single instance, old
  PID 76045 absent, LaunchServices Foreground, version 1.3.0, executable
  under installed app. Read-only check 01:07:57 CST: SQLite and all counts
  matched snapshot/prelaunch (294, delta 0); 157-byte trial valid and
  byte-identical to both; 383-byte license valid with snapshot structure but
  bytes differed from both snapshot and prelaunch because of the old app's
  post-snapshot rewrite and the launch. Snapshot integrity held (4 files
  retained), state mode 0700, all backups and mixed rollback retained. Final
  recheck 01:09:20 CST still found PID 24871 sole instance and codesign rc 0;
  verifier temp WORK was cleaned. No real-state smoke, restore or long soak
  ran. **Limitation/workaround:** public pristine archive installs correctly
  into an absent target, but `install.sh` overlays via `ditto` onto an
  existing bundle and is unsafe in place. For in-place macOS upgrades, quit,
  back up stopped state, move the existing bundle aside before installing,
  install from the verified extract, and verify strict codesign before
  opening. No installer source changed.

## Not verified by this change

- Real quota exhaustion and recovery against a production Codex account.
- **Suite and installer scope:** the full automated suite ran only on Windows
  11 x64 (422 passed in 720.21 s). No pytest suite ran on Linux x64 or macOS
  arm64; their 1.3.0 evidence is limited to local native packaging/startup
  smoke plus the actual macOS host upgrade recorded above. Linux had no
  installer or host-upgrade acceptance. macOS was upgraded from the pristine
  extract into an absent destination; no real-state smoke, restore or long
  soak ran, and the in-place overlay failure is retained as a documented
  installer limitation.
- A complete real Antigravity quota-exhausted → reset → automatic Engine
  recovery, or adapter-driven delivery to a quota-exhausted Antigravity
  conversation. The one-off adapter submit probe did not begin from quota
  exhaustion and is send-path evidence only.
- Antigravity on macOS beyond the 2.38.0 read-only hub/CSRF/list and
  not-signed-in results above: sign-in, quota windows, 429 handling, sends and
  recovery were not verified on macOS arm64, and no live Antigravity test ran
  on Linux x64. Other Antigravity versions or platforms are also unverified,
  as is live behavior with concurrent hubs or stale hub files (synthetic
  discovery cases exist).
- Real pending-message delivery after a production quota reset (the live
  OpenCode probe used `resume: false` and consumed no quota).
- OpenCode recovery against a production quota-exhausted session or a forced
  Go/Go Plus reset; the 2.2.5 synthetic delivery used a real local service but
  did not force quota exhaustion.
- Versions other than the documented baselines.
- In-app update banner/staged automatic update and rollout behavior, or a
  restore on real state; the verified host upgrades used released artifacts
  manually. Real purchase/refund flows and security-reporting channel
  acceptance were also not exercised.
- Certificate-based code signing, Apple notarization, or SmartScreen/Gatekeeper
  acceptance (the macOS app's ad-hoc signature was verified structurally and
  by normal launch, not as OS acceptance).
- Exactly-once execution across the Codex CLI boundary; the final read-to-queue
  race remains because the CLI has no expected-turn atomic precondition.
- The delivery command itself: `doctor` never submits, so it does not exercise
  the Codex `queue` command, OpenCode 1.19.x `prompt_async`, 2.x `prompt`, or
  Antigravity `SendUserCascadeMessage`. Manual synthetic 2.x delivery and the
  one-off Antigravity adapter submit probe are recorded in TESTING.md. A changed
  delivery command fails closed as `uncertain` and is never retried
  automatically.
- Coordination with other recovery tools or independent state directories.

The automated suite never reads a developer's real conversation and never sends
a continuation to a real session. See [TESTING.md](TESTING.md) for the dated
records and [STATE_DIRECTORY.md](STATE_DIRECTORY.md) for local data handling.
