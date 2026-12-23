# Auto Resume Agent v1.3.0

## Google Antigravity desktop support

- Add Google's **Antigravity desktop app** as a third backend alongside Codex
  and OpenCode. This is the desktop app, not the separate "Antigravity Prism"
  plugin. ARA discovers the local language server from
  `~/.gemini/antigravity/daemon/hub_*.json` (or the `ANTIGRAVITY_HOME` profile
  root). There is no URL, token or CSRF setting: the CSRF header value is read
  from the active hub file at request time and is never stored, logged or
  displayed.
- The quota card shows both Antigravity model groups, **Gemini Models** and
  **Claude and GPT models**, each with a 5-hour and a weekly window. A group is
  usable only when all of its windows have remaining quota. Any usable group
  makes the agent available; the snapshot is exhausted only when every exposed
  group is definitely exhausted, using the earliest required group reset.
  Missing, partial or unparseable quota data is unknown, not assumed usable,
  and no model group is inferred from conversation text.
- A quota failure is recognized only from the failed turn's structured error:
  its last non-system step is `CORTEX_STEP_TYPE_ERROR_MESSAGE` with
  `errorCode: 429` and a `QUOTA_EXHAUSTED` detail. The reset comes from
  `quotaResetTimeStamp`, with the relative RetryInfo `retryDelay` fallback.
  Plain `429` errors without that metadata use bounded rate-limit backoff; a
  5xx error is not a quota reset even if it carries quota details. When
  `lastUserInputStepIndex` is missing, the latest `USER_INPUT` in the inspected
  tail supplies turn identity, falling back to `0`.
- Recovery is scheduled from the failed turn's own reset, not the account-wide
  quota snapshot, so exhaustion of one model group is not treated as exhaustion
  of the other. An unknown or partial snapshot does not block recovery or
  pending messages. When every exposed group is confirmed exhausted and the
  earliest reset is known, a new recovery's first attempt and pending delivery
  wait for that reset; a later `retryAt` reported by the failed turn is
  preserved.
- Auto-watch is on by default for Antigravity. Running conversations and those
  whose latest turn failed with a quota error are adopted; completed,
  user-interrupted and archived conversations are excluded, and a completed
  conversation is unwatched when no recovery is active. **Recovery sending for
  a new Antigravity state is off until explicitly enabled**, like OpenCode.
- Text recovery and text pending messages use one `SendUserCascadeMessage` RPC
  to the exact original conversation ID, with one text item and no attachments.
  An HTTP 2xx response with a JSON object is **Accepted** — the local language
  server received the request, not proof that a turn ran or completed. Any
  timeout, exception, non-2xx response or non-object response is **Delivery
  uncertain** and is never retried or resent automatically. Antigravity has no
  `start_turn`, so queued-recovery retry is unavailable (`retry_unavailable`).
- Antigravity pending messages are **text-only**. The composer disables adding
  images, and an image-bearing message fails with `images_unsupported` before
  any RPC. Delivery waits only while the snapshot is definitely unavailable:
  to the earliest group reset + 2 seconds, or on a 30-second retry when no
  future reset is known. It still requires enabled recovery, an idle session,
  no active recovery for the same session, and a readable unarchived session.
- The agent switcher, session list, quota card, pending messages, activity
  history and `doctor` follow the selected agent. Each Antigravity profile root
  has independent state under `antigravity/`, including its own auto-watch
  setting and interval; changing a hub's port does not create a new identity.
  Use `--agent antigravity` for CLI commands (`doctor`, `sessions`, `usage`,
  `add`, `enable`, `watch`, `pause`, `interval` and `auto-watch`); Codex remains
  the default. There is no Antigravity five-hour window starter (that optional
  feature is Codex-only), no OpenCode Console login, and no workspace directory
  in Antigravity's conversation list.
- Backend source checks are now scoped per agent, so Codex state cannot adopt
  or send to OpenCode or Antigravity conversations, and vice versa.

## Verification and limits

On Windows 11 x64 with Antigravity 2.43.0, real local hub/CSRF discovery,
conversation listing and status, both quota groups and all four windows, a real
failed turn carrying `errorCode: 429` / `QUOTA_EXHAUSTED` with reset metadata,
and live `--agent antigravity doctor` (exit 0) were observed. One disposable
direct Gemini submission was Accepted and completed; it did not involve quota
exhaustion and was not an automatic-recovery run. macOS arm64 with Antigravity
2.38.0 received only read-only checks (not signed in; no sends or recovery), and
Linux had no live Antigravity test. Automatic recovery from a real
quota-exhausted conversation, and live delivery to one, remain **unverified end
to end**; other versions, concurrent hubs and stale hub files were not
verified.

Validation: **422 automated tests passed on Windows 11 x64**. Pytest did not run
on Linux x64 or macOS arm64. The final Windows x64, Linux x64 and macOS arm64
archives were built locally from the final READMEs and each passed the packaged
CLI `--version` (printing `1.3.0`) and an isolated offscreen GUI `--smoke-test`.
These are packaged startup checks, not recovery end-to-end tests. See
`docs/TESTING.md` for dated evidence and exact coverage.

Final archives:

- Windows x64: `AutoResumeAgent-v1.3.0-windows-x64.zip`, **94,246,748 bytes**,
  SHA-256 `e453be7ac19e5eb47d23aac36205d2ef99a0ac63c3061446dd654da71bfe096b`
- Linux x64: `AutoResumeAgent-v1.3.0-linux-x64.tar.gz`, **220,905,227 bytes**,
  SHA-256 `61a7fe2f6a200a9e25879238de6d50f03125ec868a10901df9194594157dc608`
- macOS arm64: `AutoResumeAgent-v1.3.0-macos-arm64.tar.gz`, **131,302,810 bytes**,
  SHA-256
  `0eccd2492a0bd56c1e9875b3edc4ae08d71b35535d231837c9304d1eab7b5e11`

This release ships Windows x64, Linux x64 and macOS arm64 archives; Intel macOS
remains on 1.0.0. The bundles are not signed with a commercial certificate or
notarized; the macOS bundle carries only PyInstaller's ad-hoc signature.

### macOS in-place upgrade note

The v1.3.0 macOS archive is intact and passes strict ad-hoc `codesign`
validation when freshly extracted or installed into an absent destination.
However, its bundled `install.sh` copies the app with `ditto` directly onto
`~/Applications/AutoResumeAgent.app`. If that destination already exists, the
contents are merged and stale files from the older version can remain; strict
`codesign` verification of that merged installed bundle then fails. The
installer was not changed in this release.

To upgrade an existing macOS installation safely, quit the old app, move the
existing `~/Applications/AutoResumeAgent.app` aside, preserve the state and
its backups, then run `sh install.sh` from the verified archive. Verify the
newly installed app with `codesign --verify --deep --strict` before launch.
If an installer has already merged into an existing bundle, do not launch or
keep that merged bundle as the installed app: move it aside as a mixed
rollback, then install from the verified archive into the absent destination.
The app bundle and the AutoResumeAgent state directory (which contains the
`AutoResumeAgent.backup-*` state backups) are separate locations. See
`docs/TESTING.md` for the recorded upgrade checks and their limits.

# Auto Resume Agent v1.2.2

## Choose any session for pending messages

- Compose a pending message for any known session of the active agent. **New
  pending message** on the **Pending messages** page opens a searchable session
  picker; the empty state opens it too. Search by session name, session ID or
  workspace directory.
- The picker lists sessions beyond the currently loaded dashboard rows and
  filter. It fetches the backend's full thread list page by page when a worker
  is available, keeps sessions from the watch list, saved messages, recovery
  history and cached names available, and falls back to cached sessions if the
  list cannot be loaded.
- Enter a session ID manually when a session is not listed. Codex IDs must be
  UUIDs and are normalized; OpenCode IDs are validated for the configured
  server. Invalid input stays in the dialog with an explanation.
- Ticking exactly one session on the dashboard remains a shortcut that opens
  the editor directly. With zero or several sessions ticked, the toolbar button
  opens the picker. Ticking a row still does not change monitoring.
- Pending messages remain one per session, scoped to the selected agent, and
  delivered only to the exact target once quota returns and recovery is idle.
  An unlisted ID is accepted by syntax only; delivery still requires a readable,
  unarchived, supported session.

Validation: 307 automated tests pass on macOS arm64; see `docs/TESTING.md` for
the 1.2.2 record and the packaged-build checks.

This release ships Windows x64, Linux x64 and macOS arm64 archives. Intel macOS
remains on 1.0.0.

# Auto Resume Agent v1.2.1

## Pending-message and window-starter reliability

- Codex text-only pending messages now use `codex queue --thread … --message …`,
  the same durable path as recovery. The acknowledgement is deterministic even
  when the session is open in Codex Desktop, so a delivered message is not left
  as **Delivery uncertain** because an app-server reply was lost.
- Codex messages with images keep the app-server `thread/resume` +
  `turn/start` path with `localImage` attachments, because `codex queue` rejects
  images at runtime. An ambiguous response is still reported as uncertain and is
  never resent.
- A queued pending message is shown as **Sent** with the "open the original
  session" hint instead of an uncertain delivery.
- Persist the window starter's last reason and write one `keeper_*` event when
  that reason changes. A missed five-hour boundary can now be explained after
  the fact (`keeper_waiting`, `keeper_recovery_first`, `keeper_waiting_quota`,
  `keeper_no_window`, `keeper_license_required`, …) instead of disappearing
  with the live GUI state.
- Keep the recovery-first rule: a pending message waits while the same session
  has an active recovery, and then waits for the session to be idle.

Validation: 296 automated tests pass; see `docs/TESTING.md` for the 1.2.1
record and the packaged-build checks.

This release ships Windows x64, Linux x64 and macOS arm64 archives. Intel macOS
remains on 1.0.0.

# Auto Resume Agent v1.2.0

## Pending messages

- Compose a message while the quota is exhausted and let the monitor send it
  when capacity returns. Open the **Pending messages** page from the sidebar, or
  tick exactly one session on the dashboard and click **Pending messages**.
- Support text plus up to four images (PNG, JPEG, GIF or WebP; 10 MB each,
  25 MB total). Images are copied into the state directory so the original file
  can be moved afterwards. Image-only messages get a neutral fallback text.
- One message per session: saving replaces it, deleting removes the row and its
  images. States are **Waiting**, **Sending**, **Sent**, **Delivery uncertain**
  and **Failed**, each with an explanation for the wait.
- Delivery waits for recovery to be enabled, a valid Pro/trial license, known
  available quota (Codex), an idle session and no pending recovery for that
  session. Pausing recovery pauses pending sends.
- Codex delivery uses the app-server `thread/resume` + `turn/start` input with
  `localImage` attachments; `codex queue` rejects images at runtime. OpenCode
  1.19.x uses `prompt_async` file parts; OpenCode 2.x uses the prompt route's
  `files` field with an inline data URI, verified against 2.2.7.
- Ambiguous delivery is reported as **Delivery uncertain** and is never retried
  automatically. A message cannot be edited or deleted while it is being sent.
- Add `docs/PENDING_MESSAGES.md`, README sections in both languages and
  five-language interface strings. The store page and guide describe the
  feature.

Validation: 292 automated tests, including the new storage, engine, protocol
and GUI suites plus HTTP-level OpenCode 1.19.x/2.x delivery tests, a live
OpenCode 2.2.7 prompt probe and the generated Codex 0.163.0 turn schema. A
production quota-reset delivery was not exercised; see `docs/TESTING.md`.

This release targets Windows x64, Linux x64, macOS arm64 and macOS x64.

# Auto Resume Agent v1.1.1

## OpenCode desktop credential refresh

- On loopback URLs, prefer the current password in `~/.config/opencode/service.json` over a stale `OPENCODE_SERVER_PASSWORD` environment variable.
- Re-read the service file when OpenCode rewrites it on a background-service restart, and automatically try the other local credential after an HTTP 401. A working credential is cached until the file or environment changes.
- Keep environment variables as a fallback for manually started OpenCode servers. Remote URLs still never use local service credentials.
- Update the README and in-app help so OpenCode 2.x desktop users no longer need to copy a rotating password into the environment.

Validation: 210 automated tests, including stale-environment, environment-fallback and live-rotation cases; packaged Windows startup verified locally.

# Auto Resume Agent v1.1.0

## Signed updates

> v1.0.0 predates the update client. Install v1.1.0 manually once; automatic
> updates begin with v1.1.0 and later.

- Check for updates at most once a day from the store-hosted, ECDSA-signed manifest; disable the check or switch between **Stable** and **Beta** in **Settings → Updates**.
- Show an in-app banner with release notes, **Skip this version**, **Download & install**, and **Restart & install**.
- Download the archive from GitHub Releases, verify its SHA-256 and the signed manifest, reject path traversal and links, then swap the per-user installation with automatic rollback. User state, watched sessions, license and settings stay in their own directory and are not touched.
- Windows, Linux and macOS per-user installs update in place. Portable and system-wide copies get a download link instead.
- Keep the previous version for 14 days for manual recovery, and clean old stages automatically.
- Add `auto-resume-agent update check` and `auto-resume-agent update install [--apply]`.
- Update requests contain only the current version and platform; no machine code, account or telemetry. Rollout percentages are evaluated locally.
- The store serves `/updates/{stable,beta}/latest.json` and verifies each published manifest with a separate update signing key.

## Paid edition

- Add offline, machine-bound Pro licensing. A 14-day trial starts on first use; after it ends, monitoring stays free and automatic recovery is locked until a license is activated.
- Add **License** settings: machine code, activation-code input, buy link, and deactivation. Five interface languages are included.
- Add `license`, `activate` and `deactivate` CLI commands. `enable`, `watch`, `check`, `window-keeper on`, and queued retries require an active trial or license and return exit code `3` with `license_required` otherwise.
- Enforce the entitlement in the engine before claiming a recovery and before sending a Codex window-start request, not only in the UI.
- Activation is verified locally with an embedded ECDSA P-256 public key. No account, network request or telemetry is used after the code is issued.
- Source code moved to the private `auto-resume-agent-core` repository; the public repository hosts downloads and documentation.

## Recovery behaviour

- On refresh, check recent Codex turn metadata if the newest turn is an interrupted placeholder. Clear the old attention state when a subsequent completed turn confirms recovery.

# Auto Resume Agent v1.0.0

## Paid edition

- Add offline, machine-bound Pro licensing. A 14-day trial starts on first use; after it ends, monitoring stays free and automatic recovery is locked until a license is activated.
- Add **License** settings: machine code, activation-code input, buy link, and deactivation. Five interface languages are included.
- Add `license`, `activate` and `deactivate` CLI commands. `enable`, `watch`, `check`, `window-keeper on`, and queued retries require an active trial or license and return exit code `3` with `license_required` otherwise.
- Enforce the entitlement in the engine before claiming a recovery and before sending a Codex window-start request, not only in the UI.
- Activation is verified locally with an embedded ECDSA P-256 public key. No account, network request or telemetry is used after the code is issued.
- Source code moved to the private `auto-resume-agent-core` repository; the public repository hosts downloads and documentation.

## Recovery behaviour

- On refresh, check recent Codex turn metadata if the newest turn is an interrupted placeholder. Clear the old attention state when a subsequent completed turn confirms recovery.

# Auto Resume Agent v0.5.7

- On refresh, check recent Codex turn metadata if the newest turn is an interrupted placeholder. Clear the old attention state when a subsequent completed turn confirms recovery.

# Auto Resume Agent v0.5.6

- Hover over a session that needs attention for instructions based on its recovery state. Guidance covers stale Codex queues, retry limits, and uncertain delivery.
- Refresh checks current Codex and OpenCode session state before reporting completion. Resumed and completed sessions leave the attention filter, including entries left behind after automatic unwatch.
- Preserve unresolved entries when the session still shows the original failure or an interrupted queue placeholder.

## OpenCode 2.x and monitoring updates

- Auto-detect OpenCode 2.x `/api` services behind the existing 1.19.x health probe; Basic auth uses `OPENCODE_SERVER_PASSWORD`, with an automatic loopback-only fallback to `~/.config/opencode/service.json` so shortcut launches work without environment setup.
- Read OpenCode Go/Go Plus rolling, weekly and monthly allowance and reset times from `/api/experimental/usage/limits`; schedule Go quota recovery at the reported reset.
- Map 2.x `provider.*` errors, block active/permission/form/retry states, and submit through `/api/session/{id}/prompt` with `delivery: queue` and `resume: true`.
- Add specific `opencode_connection_failed` and `opencode_auth_required` messages; 2.x prompts use the session's current model, agent and variant.
- Show **Connecting…** during the initial connection check and **Pending** for usage cards without data instead of a bare Unknown state.
- Give the Refresh button immediate **Refreshing…** feedback, a slow-check hint after 5 seconds, and a timeout hint after 20 seconds when the background monitor is busy or unresponsive.
- Re-evaluate watched sessions on every check for both Codex and OpenCode: running/active sessions and sessions with an active recovery stay watched; completed or interrupted sessions with no outstanding work are automatically unwatched after a short grace period without a permanent exclusion; quota-exhausted or queued recoveries remain until resolved.
- Mark a Codex recovery that stays queued for 10 minutes as **Needs attention** with a `Queued too long` detail instead of leaving it queued forever; queued and stale records can be cancelled or unwatched.
- Add a user-confirmed **Retry queued task** action. It resumes the exact stored thread and starts one turn with `approvalPolicy: never`; it warns that the original queued message may still exist and that permission approvals still require the original session. It never resends automatically, and an unconfirmed result becomes **Delivery uncertain**.
- Treat a Codex Desktop turn reported as interrupted with no completion time as running while its thread has been updated within 180 seconds, so actively running desktop tasks are adopted instead of being hidden by the filter.
- Default the dashboard session filter to Watching; switch to All to select unmonitored sessions.
- Automatically adopt new running Codex and OpenCode sessions, plus OpenCode usage-limit failures. OpenCode uses the global active-session set so a new turn is re-adopted even when the cached `updatedAt` is unchanged, including sessions in other workspaces; watched sessions outside the configured page are added to the list. Refresh forces a discovery pass. Manual Unwatch exclusions still block re-adoption; automatic completion unwatch does not.
- Sync the desktop session list every 30 seconds while preserving loaded rows; the Refresh button still forces an immediate full refresh.
- Save pending connection fields when switching between Codex and OpenCode, and preserve each agent's own enabled/paused state and watch list. Explicit Save still pauses the selected agent as a safety measure.
- Validation: 179 automated tests; synthetic real 2.2.5 delivery in a temporary session (deleted afterward); a real persisted Codex thread was resumed and retried across two app-server processes, the retry turn completed, and the temporary thread was deleted; a real Codex app-server turn reported interrupted with no completion time was auto-adopted while its thread stayed active; `doctor` against the local desktop service reports known Go quota. The 2.x API remains experimental.

# Auto Resume Agent v0.5.5

- Rebuilt the desktop interface around a graphite and teal visual system, with a grouped dashboard header, clearer primary actions and consistent spacing, typography, focus and hover states.
- Reworked usage cards with remaining quota, severity labels, reset countdowns and animated progress; added a live sidebar status block and icon navigation.
- Added session search and status filters, compact status pills, project context, empty/loading states, selection actions and a denser activity timeline.
- Reorganized settings into general, Codex, OpenCode and advanced groups with a fixed save bar. Connection fields apply on save; language, theme and polling intervals save immediately.
- Added light, dark and system-following themes, page and control animations, keyboard shortcuts, accessible names and focus indicators.
- Persisted window geometry and the last visited page, and split reusable UI pieces into a dedicated `ui` package with bundled SVG icons.
- Preserved existing settings, watched sessions, recovery claims and all five locales.

Validation: 131 automated tests pass locally. The Windows x64 bundle starts through its CLI and GUI smoke checks, and installation over v0.5.4 preserves the existing state database. Native artifacts remain unsigned.

# Auto Resume Agent v0.5.4

- Default monitoring cadence is 30 seconds with independently persisted Codex/OpenCode settings (5–3600 seconds) and CLI `interval` control.
- Adopt running Codex sessions as well as structured quota interruptions. New Codex state enables recovery; existing saved pauses/exclusions remain respected.
- Continue every eligible interrupted session when all blocking quotas recover. Prioritize session recovery over helper creation.
- The optional Codex helper now requires an observed exhausted five-hour window and no pending quota recovery; unused quota never creates a helper.
- Wall-clock waits and transport renewal after long gaps handle sleep/wake. Known blocked quotas reduce upstream polls to up to five-minute intervals while local checks and reset deadlines continue.
- Settings page scrolls on small displays; five locales updated.

Validation: 131 automated tests on the local Windows environment. Sleep/wake and quota exhaustion are simulated; no physical suspend/resume or new live quota-boundary experiment is claimed. Native builds run in CI; artifacts remain unsigned.
