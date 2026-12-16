# Verification record

## v1.2.2 — choose any session for pending messages (2026-12-16)

- 307 automated tests pass on all three hosts: macOS 27.2.1 arm64 (172.48 s,
  Python 3.12, PySide6 6.8.3, offscreen Qt), Windows 11 x64 (950.40 s) and
  Ubuntu 24.04 x64 (229.27 s), up from 296 in the v1.2.1 record. The new
  `tests/test_pending_picker.py` covers picker listing beyond the dashboard
  filter, search, manual Codex UUID normalization and OpenCode ID validation,
  multi-page fetch with deduplication and the 20-page cap, entry points from
  the toolbar and empty state, load-failure fallback, and saving a message for
  an unlisted target. `tests/test_pending_engine.py` adds delivery to a chosen
  session while another session is watched.
- The full suite passed with `QT_QPA_PLATFORM=offscreen` and loopback excluded
  from the system HTTP proxy (`NO_PROXY=127.0.0.1,localhost`). The proxy note is
  environmental; updater tests still enforce signature and checksum checks.
- The pending picker and pending page layouts were rendered offscreen with Qt
  for a visual check; picker-to-composer modal flow and picker cleanup on window
  close were exercised with `QTimer`. These are automated layout/flow checks,
  not a production quota-reset delivery.
- Release candidates were built from the same working tree on the three build
  hosts: Windows 11 x64 on the development host, Ubuntu 24.04 x64 on
  `192.168.0.112`, and macOS 27.2.1 arm64 on the MacBook. All three bundles
  report `1.2.2`; the packaged CLI `--version` and offscreen GUI `--smoke-test`
  exited 0 on each host. The archives were:
  - Windows x64: `AutoResumeAgent-v1.2.2-windows-x64.zip`, 94,177,793 bytes,
    SHA-256 `0dd1d87356cce4cd9781c4959b95e51bb77b69e32258b3fe65c0563559dffeba`.
  - macOS arm64: `AutoResumeAgent-v1.2.2-macos-arm64.tar.gz`, 131,535,485
    bytes, SHA-256
    `6e9def1bcc42c5ffcf71f9cd7c974eca4e25225d080535fedd705748938a73d4`.
  - Linux x64: `AutoResumeAgent-v1.2.2-linux-x64.tar.gz`, 213,867,104 bytes,
    SHA-256 `67e6d5c2683b70c2f685e5090ff718a885a73e4dd7b680506eff39215e5d6507`.
  Stable aliases, per-archive `.sha256` files and `SHA256SUMS.txt` were
  published alongside them.
- The public
  [`v1.2.2` GitHub release](https://github.com/yuan-xin-9997/auto-resume-agent/releases/tag/v1.2.2)
  was published as Latest with 15 assets: three versioned archives, three
  stable aliases, six `.sha256` files, `SHA256SUMS.txt`, `latest.json` and
  `latest.json.sig`. GitHub's asset digests for the three versioned archives
  match the hashes above.
- The signed stable manifest was generated with `scripts/update_manifest.py`
  and published through `POST /api/v1/admin/updates` (HTTP 200, channel
  `stable`, version `1.2.2`, 1250 bytes, three platforms). The store's
  `GET /updates/stable/latest.json` returned the exact signed bytes (SHA-256
  `4ec8b56659cf517ab4b9d8558950dd96844bc11701d41bc7b4cf902b0f184271`) and the
  `.sig` endpoint returned the same Base64 P-256 signature; the client's
  `updates.UPDATE_PUBLIC_KEY` verified it. This was checked over the store's
  LAN endpoint `http://192.168.0.112:20140`. `https://autoresume.yuan-xin.top`
  reset TLS handshakes from the test network, so `update check` on the old
  installed CLIs returned `network_error` (`SSL: UNEXPECTED_EOF_WHILE_READING`);
  the public HTTPS route and in-app update flow were not validated, and both
  machine updates below used the checksum-verified release archives directly.
- macOS updated from 1.1.1 to 1.2.2: the old GUI was closed, the verified
  archive's `install.sh` was run, and the new app reports
  `CFBundleShortVersionString=1.2.2`; the installed CLI reports `1.2.2`, the
  packaged app's offscreen `--smoke-test` exited 0, and the GUI was relaunched
  as a single 1.2.2 process. `trial.json` was byte-identical before and after;
  `license.json` kept the same activation fields and only refreshed
  `last_seen`; `state.sqlite3` was retained (recoveries 8 and session_names 67
  unchanged; events 167→168 and settings 15→17 as the new build started).
- Windows updated from 1.2.1 to 1.2.2: the running GUI was closed and the
  extracted 1.2.2 package's `cli\auto-resume-agent.exe install` exited 0.
  `installed.json` records version `1.2.2` and state directory
  `%LOCALAPPDATA%\AutoResumeAgent`; the installed CLI reports `1.2.2`, the
  installed GUI's offscreen `--smoke-test` exited 0, and the updated GUI was
  relaunched in the interactive user session. `trial.json` was unchanged and
  `license.json` stayed activated (the app refreshed `last_seen`); SQLite
  counts were identical before and after the update: watched 2, recoveries 42,
  events 257, session_names 176, pending_messages 1, settings 18.
- **Not yet recorded**: a real quota-exhausted → reset → pending delivery after
  this UI change. The automated suite never sends to a real session.

## v1.2.1 — pending acknowledgement and keeper diagnostics (2026-12-09)

- 296 automated tests pass on the development Windows 11 host (up from 293 in
  the 1.2.0 record).
- Text-only Codex pending messages are sent through `codex queue`; the protocol
  tests assert the queue path and that images still use `thread/resume` +
  `turn/start` with `localImage`.
- The engine records a queued result as `sent` with the `open_session` hint;
  the engine tests cover the state/detail change.
- The window starter persists its last reason and emits exactly one
  `keeper_*` event per reason change; a new engine test covers the persisted
  value and the no-duplicate event.
- Incident review: a pending message created while quota was exhausted was
  delivered in the conversation (matching user text, trailing newline only) at
  the next session start, but the app recorded delivery-uncertain because the
  app-server reply was lost while the recovery turn was active. The 1.2.1 queue
  path avoids that acknowledgement race for text; the existing row was
  corrected to `sent`.
- Release candidates were built on the same three hosts as 1.2.0. All three
  bundles report `1.2.1`; the Linux tarball passed the frozen CLI and offscreen
  GUI smoke tests, the macOS `.app` reported
  `CFBundleShortVersionString=1.2.1` and exited `0` from `--smoke-test`, and the
  Windows archive was installed over the per-user installation (`installed.json`
  `1.2.1`). The installed 1.2.1 GUI starts and its `doctor` against the local
  OpenCode 2.3.0 service reports every check `ok`.
- Keeper diagnostics were observed on the installed build: one
  `keeper_waiting` event was written at 20:11:27 and
  `window_keeper_reason="keeper_waiting"` with a fresh `checked_at` was stored;
  the next reported primary boundary was 21:59 while quota was exhausted.
- The public `v1.2.1` release was published with Windows x64, Linux x64 and
  macOS arm64 archives, stable aliases, `SHA256SUMS.txt` and the signed
  manifest. GitHub asset digests match the manifest hashes; the live store
  manifest was downloaded and its ECDSA signature verified; the stable
  `releases/latest/download/*` links redirect to `v1.2.1`.

## v1.2.0 — pending messages (2026-12-06)

- 292 automated tests pass on the development Windows 11 host (previously 210
  in the v1.1.1 record; the new files are `tests/test_pending.py`,
  `tests/test_pending_engine.py`, `tests/test_pending_protocols.py` and
  `tests/test_pending_gui.py`, plus end-to-end pending delivery tests in
  `tests/test_opencode.py` and `tests/test_opencode_v2.py`).
- `test_pending.py` covers text normalization and limits, magic-byte detection
  for PNG/JPEG/GIF/WebP, copy/replace/delete of the image directory, rejection
  of oversized, invalid and traversal-shaped entries, missing-file failure, and
  the SQLite lifecycle including the mid-send edit guard.
- `test_pending_engine.py` covers the quota-reset wait (`waiting_quota`), unknown
  quota for Codex versus a backend without quota, idle/busy sessions, pause,
  archived and unreadable sessions, ambiguous delivery with no second send,
  crash-claim reconciliation, recovery-first ordering, image-only fallback and
  the text-only fallback path for a backend without `send_message`.
- `test_pending_protocols.py` asserts the exact payloads: Codex
  `thread/resume` then `turn/start` with `text` + `localImage`, OpenCode 1.19.x
  `prompt_async` file parts with a data URL, and OpenCode 2.x prompt `files`
  with an inline data URI and `source: {type: inline}`.
- `test_pending_gui.py` opens the fourth page through the new sidebar mapping,
  checks the one-session selection rule, saves and reopens a draft with an
  image, deletes it, verifies the quota hint text, rejects an invalid image and
  switches the interface language.
- The OpenCode end-to-end tests run the real `Engine` and `OpenCode` client
  against a local HTTP fixture: a completed session plus a saved draft results
  in one `prompt_async` POST whose file part carries the image data URL (1.19.x
  shape), and one `/api/session/{id}/prompt` POST whose `files` entry carries an
  inline data URI (2.x shape), with the row moving to `sent`.
- Codex 0.163.0 was inspected locally: `codex app-server
  generate-json-schema` exposes `TurnStartParams.input` with `text` and
  `localImage` variants, and `codex queue --image` exits with
  `` `codex queue` does not support image attachments``, which is why the
  pending path uses the app-server turn instead of the recovery queue command.
- OpenCode 2.2.7 was started on a temporary loopback port with a private
  password. A temporary session was created, `POST
  /api/session/{id}/prompt` accepted an inline 1×1 PNG with
  `delivery: queue` and `resume: false`, and the response echoed the admitted
  user message with `mime: image/png`. The session was deleted and the server
  stopped afterwards.
- The pending page and dialog were rendered offscreen with real Windows fonts
  for layout review; the screenshots are review artifacts, not shipped assets.
- Release candidates were built from the same working tree on the three build
  hosts: Windows 11 x64 locally, Ubuntu 24.04 x64 on `192.168.0.112`, and macOS
  27.2.1 arm64 on the MacBook. All three bundles report `1.2.0`; the Windows
  archive was installed over the per-user installation and the installed GUI
  passed `--smoke-test`. The Linux tarball passed the frozen CLI version check
  and the offscreen GUI smoke test after installing the documented Ubuntu GUI
  libraries. The macOS `.app` reported `CFBundleShortVersionString=1.2.0` and
  exited `0` from `--smoke-test`.
- The installed Windows 1.2.0 GUI connected to the local OpenCode 2.3.0
  background service (`doctor`: `start`, `usage`, `thread_list`, `thread_read`,
  `latest_turn` all `ok`), refreshed the three OpenCode Go windows and showed the
  new **Pending messages** page. The original connection failure on the dev PC
  was an OpenCode service that was not running on `127.0.0.1:28894`; starting the
  2.3.0 background service restored connectivity. The GUI now keeps the
  specific `opencode_connection_failed` message instead of the generic
  "check login/path/network" text.
- The public `v1.2.0` release was published with Windows x64, Linux x64 and
  macOS arm64 archives, stable aliases, `SHA256SUMS.txt` and the signed
  manifest. The live store manifest was downloaded and its ECDSA signature
  verified with the embedded public key before this entry was written.
- **Not yet recorded**: a real quota-exhausted → reset → pending delivery against
  a production Codex account or a production OpenCode Go account. The automated
  suite never sends to a real session and the live probe used `resume: false`,
  so it did not consume quota. OpenCode 1.19.x image delivery was verified only
  through the recorded request shape; no 1.19.x server was available locally.

## v1.1.1 — OpenCode desktop credential refresh (2026-11-12)

- 210 automated tests pass on the development Windows 11 host, including three
  new OpenCode auth tests: a current `service.json` password overrides a stale
  environment password, a stale file falls back to the environment password,
  and a password rotated while the process is running is re-read automatically.
- The packaged Windows 1.1.1 CLI was run with a deliberately stale
  `OPENCODE_SERVER_PASSWORD` and connected to the local OpenCode 2.2.7 desktop
  service. `doctor` reported `start`, `usage`, `thread_list`, `thread_read` and
  `latest_turn` as `ok`.
- The packaged GUI was installed into
  `%LOCALAPPDATA%\Programs\AutoResumeAgent` over the previous per-user
  installation and started with the same stale variable. It cleared
  `last_error` and refreshed usage without any manual password update.
- Covered by unit tests only: no real continuation was submitted to a personal
  conversation.
- **Not yet recorded**: four-platform CI build and packaged startup for
  Linux/macOS. GitHub Actions was blocked by the account's billing/spending
  limit when this entry was written.

## v1.1.0 — signed auto-updates (2026-11-11)

- 206 automated tests pass on the development Windows 11 host, including 11
  update tests: semantic-version precedence, platform selection, signed-manifest
  verification, tamper rejection, rollout bucketing, checksum mismatch, safe
  zip extraction (path traversal and incomplete package) and Windows helper
  construction.
- A manifest generated by `scripts/update_manifest.py` was verified by the
  client through the real P-256 public key; changing one byte of the manifest
  was rejected with `invalid_signature`.
- The store published a signed manifest through `POST /api/v1/admin/updates`,
  served the exact signed bytes at `/updates/beta/latest.json`, and returned
  `404` after removal.
- Manual release build on 2026-11-12 from `85edb22`: Windows x64, Linux x64
  (WSL Ubuntu 24.04) and macOS arm64 (M1 Pro, macOS 27.2). 207 tests passed on
  each platform, the packaged CLI reported `1.1.0`, and the GUI smoke test
  exited `0`. macOS x64 was not built; Intel macOS remains on 1.0.0.
- The published stable manifest was fetched and verified by the packaged 1.1.0
  CLI (`update_available: false`), while a source-level 1.0.0 check offered
  1.1.0 with the three available platforms. Asset URLs were checked with HTTP
  range requests; the Intel macOS download table links to the 1.0.0 archive.
- **Not yet recorded**: an in-place 1.0.0 → 1.1.0 update. v1.0.0 has no update
  client, so the first upgrade is manual; automatic updates start with 1.1.0.

## v1.0.0 — paid edition and offline licensing (2026-11-09)

- 194 automated tests pass on the development Windows 11 host. The suite uses
  synthetic sessions, deterministic quota/error replies, temporary state
  directories, an isolated loopback OpenCode fixture, and a test-only P-256
  signing key. It does not read a real conversation or send a continuation to a
  real session.
- New licensing tests cover payload/Base32 encoding, ECDSA P-256 verification,
  machine binding, expiry, activation/deactivation, trial start and expiry,
  tamper detection, clock-rollback rejection, CLI activation, and the
  `license_required` exit code.
- The activation code is verified locally with an embedded public key. The
  private key is not in the repository or the packaged app. The trial and
  license records are stored in the per-user state directory with mode `0600`
  on Unix-like systems; no account, network check or telemetry is used after a
  code is issued.
- **Packaged startup** is recorded separately after building each archive. This
  entry is not evidence of a real recovery or of a real payment.

## v0.5.2 — compatibility guardrails and release preparation (2026-10-28)

- 123 automated tests pass on the development Windows 11 host. The suite uses
  synthetic sessions, deterministic quota/error replies, temporary state
  directories and an isolated loopback OpenCode fixture. It does not read a real
  conversation or send a continuation to a real session.
- New regressions cover: an unreadable quota window not authorizing another
  window's reset; a latest-turn change between observation and claim; explicit
  missing-method/protocol/response-shape errors; all-send blocking after an
  incompatibility; pause and explicit cancel after a durable claim; OpenCode
  billing denials supplied as objects, unstructured 429 bodies, changed status
  shapes, and missing permission/question routes.
- Synthetic sanitized fixtures for Codex CLI `0.163.0` and OpenCode `1.19.3` are
  in `tests/fixtures/protocol/`. They are shape samples, not captured user data.
  `tests/test_release_metadata.py` keeps the package version, archive names,
  release notes, compatibility matrix and test evidence aligned.
- Local Windows x64 packaging passed on 2026-10-28: `python scripts/build.py`
  produced `AutoResumeAgent-v0.5.2-windows-x64.zip`; the bundled CLI reported
  `0.5.2`; the bundled GUI passed `--smoke-test` with
  `QT_QPA_PLATFORM=offscreen`; the archive contained the license, notices,
  bundled license directory, CLI/GUI executables and installer; and the adjacent
  `.sha256` matched. This is **packaged startup**, not a real recovery. The build
  script now adds Conda's `Library/bin` to the Windows DLL search path so native
  dependencies such as SQLite are included.
- Evidence levels are recorded separately in
  [COMPATIBILITY.md](COMPATIBILITY.md): simulated tests, packaged startup, and
  real-platform recovery are not interchangeable. This change did not perform a
  new real Codex/OpenCode recovery, production quota exhaustion, code signing,
  or notarization. The v0.5.2 prerelease is built and published by CI; the
  historical real-platform checks below remain the only real-recovery evidence.

## v0.3.0 — optional Codex window starter (2026-10-26)

- Default-off GUI checkbox and CLI on/off/status; independent of recovery and scoped by CODEX_HOME.
- 71 tests include unused allowance at expiry, two-second grace, deadline refresh, a server snapshot advancing at the boundary, weekly/unknown quota blocks, unsupported window shapes, sleep/wake catch-up, five-hour spacing, duplicate-instance locking, disable/re-enable, durable crash intent, cancellation before submit and exact fixed-message/owned-thread RPC checks.
- The RPC fixture verifies creation of a new read-only helper thread, exactly one `回复 OK` turn, and verified OK completion. The general monitor client still rejects turn/start; only the separate helper client can start its own thread's fixed turn.
- Live Windows 11 / Codex CLI 0.163.0 checks created dedicated helper sessions and the server accepted the exact prompt. The model stream repeatedly reported responseStreamDisconnected, so a real OK reply was **not** verified; no successful quota-window shift is claimed. Timeout is recorded as uncertain and never automatically replayed. Existing user sessions were not modified.
- A five-hour real-time soak and provider-side changes to usage-window anchoring are not proven by simulated clocks. The request follows reported metadata and cannot force account reset behavior.
- Release CI tests/builds native Windows x64, Linux x64, macOS arm64 and macOS x64, with frozen GUI/CLI startup checks.

## v0.2.0 — OpenCode support (2026-10-26)

- Windows 11: OpenCode 1.19.3 real HTTP health/session API checks passed.
- An isolated real OpenCode server imported a synthetic failed session. Auto Resume Agent detected the retryable failure, posted to the same session, retained the original provider/model/agent, and a local fixture provider completed the continuation. Exactly one additional user message was observed. No production provider credentials or quota were used.
- `scripts/opencode_smoke.py --executable /path/to/opencode` reproduces this test using temporary XDG data/config roots, denied tool permissions and a loopback fixture provider.
- 53 automated tests cover Codex regressions and OpenCode HTTP acceptance, Retry-After, preserved model/agent/variant/tool/system settings, busy/native-retry exclusion, permissions/questions, auth/billing/cancellation exclusion, child/archive/revert exclusion, separate state roots, ambiguous delivery and five-language GUI agent switching.
- Native GUI/CLI build and startup tests run on all four release architectures. OpenCode's provider remaining quota is not exposed by its public API and is correctly shown as unknown. Tests do not prove quota availability with every third-party provider.
- Existing v0.1.0 platform checks below remain historical evidence; new release checks are tied to the v0.2.0 workflow.

## v0.1.0 historical verification


Version: 0.1.0. Date: 2026-10-26 (Asia/Shanghai).

Target compatibility is distinct from tests completed. This prerelease does not claim every target platform has passed a full interactive Codex failure-and-recovery test.

| Environment | Verification |
| --- | --- |
| Windows 11 x64, build 26300 | 28 automated tests; real Codex CLI 0.163.0 usage and thread metadata; native GUI language/navigation checks; packaged CLI doctor; repaired frozen GUI continuously reads real quota and lists sessions |
| Windows 10 1809+ | Target based on Qt 6.8 runtime support; no physical Windows 10 test |
| Ubuntu 24.04.5 x64 | 28 tests on the remote host; Qt X11 window/event loop under Xvfb; frozen CLI and frozen X11 GUI startup passed |
| Ubuntu 26.04.1 x64 | Ubuntu Docker image: the Ubuntu 24-built frozen CLI and Qt offscreen GUI passed; no physical Ubuntu 26 desktop/Wayland test |
| macOS 27.0.1 arm64 | 28 tests on MacBook; native Cocoa window/event loop and five language selections; frozen CLI and frozen Cocoa GUI startup passed |
| macOS Intel | CI build and tests; no physical macOS 27 Intel machine |

## Automated recovery cases

Tests use deterministic quota and history replies. They cover exact UUID submission, observe mode, latest exhausted reset across multiple windows, wake after reset, stale quota, newer user turns, cancellation, terminal/unknown errors, durable crash intent, ambiguous delivery, process exclusion, five-per-hour budget, invalid/non-finite quota data, privacy allowlists, RPC method allowlists and five-language GUI controls.

These simulations do not prove production OpenAI quota exhaustion or delivery to an open desktop conversation. Real usage exhaustion was not deliberately caused, and no ongoing personal conversation was modified for testing.

GitHub Actions builds and tests native Windows x64, Ubuntu x64 and macOS arm64/x64 binaries. [Successful build run](https://github.com/yuan-xin-9997/auto-resume-agent/actions/runs/40247613507) includes 28 tests per platform and frozen GUI/CLI startup checks. A release tag rebuilds the exact tagged source separately.

Ubuntu 24 native startup initially exposed a missing `libxcb-cursor0`; installing the documented dependency fixed it. CI also installs `libegl1` explicitly. See `scripts/ubuntu26-smoke.sh` for the container check. Windows GUI integration additionally exercises external Codex launch; source/CLI tests alone do not cover that boundary.

The Windows frozen GUI initially disconnected while launching external Codex. The adapter now restores the external process's library search environment, including PyInstaller's inherited Windows DLL directory. The rebuilt native GUI was verified connected and refreshing real usage; the regression suite checks child environment sanitization. Optional local `ARA_DEBUG_LOG` captures app-server stderr only when explicitly configured.

## Reproduce

```sh
python -m pip install -e '.[gui,build,test]'
python -m pytest -q
auto-resume-agent doctor
auto-resume-agent usage
python scripts/build.py
```

`doctor` reads official app-server methods and does not send a continuation. `check` is different: it may submit if recovery is enabled and selected sessions qualify.

## Known limits

Codex CLI 0.163.0 is the integration baseline. App-server is experimental. Other versions must pass doctor and may require adapter changes. Queued delivery requires an eligible session consumer; closed conversations can stay queued. After 10 minutes a queued recovery becomes Needs attention; a user-confirmed retry can resume the exact stored thread, but no automatic takeover or blind resend is implemented, and an original queued message may still run. A newer turn is displayed as progression, never as proven delivery of this tool's continuation. Exactly-once execution cannot be promised across the CLI boundary. The monitor cannot coordinate with the reference Windows product; do not enable both on one session.

## v0.4.0 interface and Windows deployment

74 automated tests pass on the development Windows 11 PC. New coverage checks five-language quota labels, checkbox targets independent of row highlighting, select-all/clear, selection preservation by UUID across refresh/reordering, removed rows, aligned headers/cells, and Windows package validation. Screenshots use synthetic sessions only.

Windows release installation uses a fixed per-user directory and preserves the separate SQLite state directory. The local deployment procedure includes SHA-256 verification, an SQLite backup, before/after settings and watched-session comparison, and inspection of the running native GUI version. See [LOCAL_UPDATES.md](LOCAL_UPDATES.md). Other platform compatibility findings above remain unchanged.

## v0.4.2 — rewatch status

75 tests pass on the development Windows 11 PC. The new regression reproduces a waiting recovery cancelled by unwatching, watches the same UUID again, checks the immediate and refreshed Watching status, and verifies that historical cancellation records remain unchanged. This is a status-display fix and does not revive or resend cancelled recovery requests.

## v0.4.3 — window helper connectivity (2026-10-27)

- 82 automated tests pass, including explicit proxy propagation from persisted settings to the separate WindowClient, preservation of the parent's environment, invalid credential/path/scheme/port rejection and existing at-most-once window rules.
- Windows investigation found helper creation at the scheduled boundary followed by an interrupted turn without an OK reply. Passing the local HTTP proxy produced a real new helper thread and an exact OK completion in approximately 12 seconds. The helper wait is now 150 seconds rather than 45.
- System sleep records explain the overnight missed boundary: suspend at 22:24 and resume at 07:01. No local process runs while the PC is asleep. This release does not change OS power settings or claim uninterrupted five-hour periods during sleep.
- Proxy endpoints are installation-specific; no particular proxy port is built into the product. Credentials are rejected rather than persisted in proxy URLs. User conversations and historical ambiguous delivery claims are not replayed.

## v0.4.4 — previously interrupted watched sessions (2026-10-27)

85 tests pass. Regressions cover an explicitly watched latest failure two hours older than the watch, at-most-once delivery after restart, preservation of cancellation when rewatching an old failure, and interrupted queue placeholders not being treated as execution progression. No history scan or unrestricted replacement agent is introduced.

Live investigation found a usage-limit failure approximately 139 seconds before the user added monitoring; the prior 60-second eligibility cutoff excluded it. The corrected engine detected that exact latest failure and queued one continuation to the original UUID. Execution and task completion must be checked separately from queue acceptance.

The real five-hour boundary at 2026-10-27 18:17:38 +08:00 was observed without manual triggering. A durable helper claim was created at 18:17:49.945, thread/read verified the fixed user prompt 回复 OK and an assistant OK in a completed turn, and the next reported reset became 23:17:58. The one-time observation automation was deleted after verification.

## v0.5.0 — default quota-session discovery

99 tests cover default-on Codex discovery while recovery remains paused, automatic watch followed by quota-available recovery exactly once, latest-turn status/error filters, archived/subagent/helper exclusions, bounded batches and pagination, prioritizing updated recent sessions, persistent manual opt-outs and legacy cancelled-session migration, CLI control and five-language GUI control. Discovery failure is isolated from existing monitored-session recovery. OpenCode discovery is deliberately not inferred from generic API failures.

Automatic watching does not prove execution: Codex queue acceptance still depends on a loaded original session, and provider/network errors remain possible. The app still respects recovery pause and durable claims, and does not send to cancelled or unrelated historical turns.


## v0.5.3 — active windows, session search and activity names

124 automated tests pass on the development Windows PC. Regression coverage includes skipping helpers for an already-active server window across restart, sending at its next expired boundary, case-insensitive name/UUID/workspace search, hidden selections excluded from bulk actions, and activity names surviving restart. No real model request was sent to test the new skip logic.


## v0.5.4 — monitoring policy and wake recovery (2026-10-31)

131 automated tests pass locally. Coverage includes active-session adoption, three interrupted sessions waiting for primary and weekly quota then each receiving one continuation, idle available quota sending nothing, exhausted idle quota arming a helper, pending recovery suppressing that helper, a simulated wake closing the old transport and reading fresh quota, short wall-clock waits escaping a long simulated sleep, reduced upstream polling while blocked, independent persistent CLI/GUI intervals, and new-state defaults preserving existing saved pauses. No production task is sent a continuation for testing. Actual machine suspend/resume and proxy bytes on the wire are not measured by these tests.


## v0.5.5 — desktop interface redesign (2026-11-02)

131 automated tests pass locally, including the existing GUI behavior, selection, persistence, language and recovery-state regressions. The redesigned interface was rendered offscreen with real Windows fonts in Chinese and English, light and dark themes, at 1200×800 and the 960×660 minimum size; checked states include populated and empty session tables, activity history, settings, filter controls, loading, toast and compact layouts. No screenshot or rendering check substitutes for a real recovery.

The Windows x64 bundle reported `0.5.5` from its CLI and passed its GUI `--smoke-test`. Installing that bundle over v0.5.4 preserved the local state database (settings, watched sessions, recoveries, window claims and watch exclusions) and retargeted the existing shortcuts. This is packaged startup and local upgrade evidence, not a live model request.

## OpenCode 2.x adapter (unreleased, 2026-11-02)

179 automated tests pass locally, including 19 OpenCode 2.x cases, 11 lifecycle/switch/refresh/status/UI-default regressions, and cross-workspace adoption/display coverage. Coverage includes v1/v2 auto-detection behind the 2.x HTML health response, Basic auth challenge, success and loopback service-file fallback, paginated session lists, metadata/archive filtering, Go rolling/weekly/monthly usage, Go reset scheduling, `provider.transport`/`provider.error`/`provider.quota`/`provider.free-limit` classification, active/permission/form blocking, at-most-once submit, ambiguous delivery, CLI `doctor`, automatic adoption of running OpenCode sessions and OpenCode usage-limit failures, re-adoption after auto-unwatch without an `updatedAt` change, active OpenCode sessions surviving a completed latest status, cross-workspace active adoption and watched-row augmentation, Codex rechecks of recent unchanged rows, recently updated interrupted Codex turns being treated as running, the completion grace period, automatic unwatching of finished Codex and OpenCode sessions without an exclusion, preservation while a quota or delivery recovery is active, the non-destructive 30-second list sync, the default Watching filter, agent switching that commits pending connection fields, preserves each agent's enabled/paused state, and rejects invalid connection fields without switching, the initial Connecting/Pending status labels, immediate/slow/timeout Refresh feedback, the 10-minute queued timeout and `Needs attention` detail, cancellation/unwatch of queued and stale records, retry eligibility and one-shot behaviour, the confirmation and retry-result GUI flow, and mocked Codex `thread/resume` + `turn/start` success, uncertainty and invalid-ID paths.

A real persisted Codex thread was created in a temporary workspace, completed one turn, and then retried from a second app-server process through the new `start_turn` path (`thread/resume` + `turn/start`, `approvalPolicy: never`). The second turn was accepted and completed; the temporary thread was deleted afterward. No personal conversation or the queued FreshRSS recovery was executed.

Manual verification against the local OpenCode Desktop 2.2.5 service on 2026-11-02:

- URL `http://127.0.0.1:28894`; Basic auth password read from `~/.config/opencode/service.json` and supplied only through the environment.
- `doctor`: `compatible: true`, all five checks ok, `quota_known: true`.
- `usage`: OpenCode Go rolling, weekly and monthly windows with reset times.
- A temporary session accepted `POST /api/session/{id}/prompt` with `delivery: queue` and `resume: true`; the user message and a 2-character assistant reply were observed. The session returned HTTP 204 on delete and the temporary directory was removed.
- No personal conversation was modified and no quota reset was forced. The synthetic delivery verifies the 2.x prompt route, not a production quota-exhaustion recovery.

Manual verification of the loopback service-file fallback on 2026-11-03:

- With `OPENCODE_SERVER_PASSWORD` unset, the adapter read the local password from `~/.config/opencode/service.json`, connected to `http://127.0.0.1:28894`, listed 4 sessions and returned OpenCode Go usage; the password was used only in the Authorization header and was not printed or saved.
- A non-loopback URL did not read the local file and produced no Authorization header. No conversation was modified.

## v0.5.6 — attention guidance and refresh

Regression coverage checks Codex stale-queue reconciliation, OpenCode reconciliation over the loopback HTTP fixture, tooltip guidance, attention filtering, and refresh completion ordering.

## v0.5.7 — completed Codex turn behind a placeholder

The Codex refresh regression verifies that an interrupted placeholder and an older completion preserve the warning, and that a newer completion clears it without resending.
