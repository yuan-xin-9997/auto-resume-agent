# Verification record

## v1.3.0 — Google Antigravity (feature evidence 2026-12-23; final packaging, release and host-upgrade verification 2026-12-24 CST)

Feature and live service evidence below was gathered on 2026-12-23. The final
archive rebuild and startup smoke happened on 2026-12-24 CST, after the
docs-only README correction. Later that day the release, signed manifest, store
frontend and real host upgrades were verified. Those final packaging and
deployment values are recorded below and are the latest verification.

- A local Windows 11 x64 run (Python 3.11.5) passed **422 tests in 720.21 s
  (0:12:00)**, exit 0, with no failures, errors, or skips reported. The run
  includes 33 GUI cases (8 new Antigravity GUI) and all 97
  Antigravity-specific cases across four files: `tests/test_antigravity.py`
  (72), `tests/test_antigravity_engine.py` (12),
  `tests/test_antigravity_cli.py` (5), and `tests/test_antigravity_gui.py` (8),
  with a shared fake local hub in `tests/antigravity_harness.py`. The v1.2.2
  record had 307 tests; no pytest suite ran on Linux x64 or macOS arm64 (see
  below). No additional local full-suite run was made for the later docs-only
  or test-only commits; the CI run on code/test HEAD below did run the suite.
- **CI status for these commits:** GitHub Actions run `51373904705` completed
  successfully for feature commit `ada9eb2` (test job passed; native/finalize
  jobs skipped; the archives here are local native builds). Docs-only run
  `51378141684` on `03750fc` failed with 421 passed and 1 failed:
  `tests/test_release_metadata.py` still required the nonexistent
  `AutoResumeAgent-v1.3.0-macos-x64.tar.gz`. Test-only commit `78c7eee`
  corrected that expectation to require the three shipped 1.3.0 archives and
  reject the bogus Intel name; the targeted test passes locally (3 passed).
  CI run `51380244579` on code/test HEAD `78c7eee` completed **success**: the test
  job reported **422 passed in 274.84 s (0:04:34)**, created 2026-12-24
  00:20:40 CST and completed 00:26:10 CST; native and finalize jobs were skipped
  by design. The prior failed run is superseded. The final archives remain the
  local native builds recorded below, built from `03750fc`; test-only `78c7eee`
  changed no packaged input.
- `tests/test_antigravity.py` covers hub discovery and rotation (newest live
  hub, dead PIDs, bad JSON, empty tokens, port-file fallback, stale tokens,
  proxy bypass), stable error codes, response limits and malformed bodies,
  read-only identity and pagination, and privacy (no raw server text, safe
  fields only). It exercises the Antigravity turn classifier: running states,
  cancellation, trailing system steps, a structured `ERROR_MESSAGE` with
  `429` / `QUOTA_EXHAUSTED`, absolute and relative reset fallbacks, plain `429`
  rate limits, 5xx and unknown errors, and the missing-index tail fallback.
  Quota cases cover both groups and four windows, group-aware availability,
  all-exhausted earliest reset, unknown groups/resets, non-exposed quota,
  clamping, and not-signed-in errors. Submission cases verify one plain-text
  `SendUserCascadeMessage` body, at-most-once behavior, uncertainty on
  timeout/transport/HTTP errors, and no resend after an auth failure.
- `tests/test_antigravity_engine.py` runs the real Engine against the fake hub.
  It covers running-conversation adoption, auto-watch off, scheduling at the
  failed turn's `retryAt` without a quota gate, all-exhausted snapshot floors,
  pending text delivery through `submit` with no resend, unknown and exposed
  quota behavior, waiting for a known exhaustion, `images_unsupported` before
  RPC, uncertain delivery without retry or echo, source isolation, a new turn
  superseding a waiting recovery, and `retry_unavailable` without `start_turn`.
- `tests/test_antigravity_cli.py` covers selected-store `auto-watch` and interval
  persistence, OpenCode's continued rejection of `auto-watch`, read-only
  `doctor` calls (no `SendUserCascadeMessage` or `GetCascadeTrajectory`) and
  not-signed-in classification without leaking server text.
- `tests/test_antigravity_gui.py` (8 cases) covers the third agent selector
  without connection fields, Antigravity's own auto-watch and interval state,
  translations in all five languages and version substitution, group-aware
  quota summary/cards while the legacy Codex summary stays hidden, the
  text-only pending dialog (Add/Remove image disabled and quota hints), and
  Antigravity-specific error messages. Automated results cover the adapter,
  CLI, Engine, and GUI behavior described here; they are not live recovery
  tests.
- **Final local builds and packaged startup (2026-12-24 CST):** after docs-only
  commit `03750fc6714ec9f0fe149a13dde1ad604be6b13c` removed the nonexistent
  Intel archive from the frozen READMEs, all three 1.3.0 archives were rebuilt
  natively with `python scripts/build.py` on their target platforms from that
  corrected snapshot and re-smoked. These are local native builds, not GitHub
  Actions artifacts. Later test-only commit
  `78c7eee621786d10948278ada45d81975d191a6a` changes only
  `tests/test_release_metadata.py`, which is not packaged; the README, source
  and final archive bytes recorded here are unchanged. `docs/` is not packaged.
  Each CLI/GUI startup check below is packaging smoke only, not a recovery
  end-to-end test or installer verification.
  - **Windows 11 x64:** rebuilt from the corrected READMEs. The rebuild ran
    00:11:08.798–00:14:45 CST and exited 0 with Python 3.11.5, PySide6 6.8.3
    and PyInstaller 6.22.3. `dist/release/AutoResumeAgent-v1.3.0-windows-x64.zip`
    was written 2026-12-24 00:14:44 CST, is **94,246,748 bytes**, and has
    SHA-256 `e453be7ac19e5eb47d23aac36205d2ef99a0ac63c3061446dd654da71bfe096b`.
    The zip has 537 entries under a single top-level directory and no unsafe
    paths. Extracted packaged CLI `--version` printed `1.3.0` and exited 0
    (2,163 ms). Isolated offscreen packaged GUI `--smoke-test` exited 0 in
    6,675 ms with 0-byte stdout and stderr. No smoke process remained.
  - **Linux x64 (WSL2 Ubuntu 24.04.1 LTS x86_64):** built from the corrected
    READMEs in a temporary environment; the build ran 00:11:28–00:13:01 CST
    and exited 0, and the final tar was written 00:12:58.
    `dist/release/AutoResumeAgent-v1.3.0-linux-x64.tar.gz` is **220,905,227
    bytes** and has SHA-256
    `61a7fe2f6a200a9e25879238de6d50f03125ec868a10901df9194594157dc608`.
    It has 702 entries (51 directories, 651 files) under top-level
    `AutoResumeAgent-v1.3.0-linux-x64`, with no bad paths. Extraction totals
    569,332,474 bytes and the embedded README hashes match. It contains
    `cli/auto-resume-agent` and `gui/AutoResumeAgent` (both ELF 64-bit x86-64,
    stripped), `licenses/` (four files), `install.sh`, `README`, `LICENSE` and
    `THIRD_PARTY_NOTICES.md`. Smoke ran from an extracted temporary copy:
    packaged CLI `--version` exited 0 with stdout `1.3.0` and 0-byte stderr
    (98 ms); offscreen packaged GUI `--smoke-test` with isolated `HOME` exited
    0 in 2,989 ms with 0-byte stdout and stderr. No installer was run.
  - **macOS 27.3 arm64 (native over SSH):** built in a fresh remote temporary
    directory from a clean `git archive` snapshot of `03750fc` (139 entries,
    121 files, 1,116,579 bytes; snapshot SHA-256
    `7a7fafe466d11e0435652b7adff3aeced379ded1b7dea4089888eafe38833445`), using
    `uv` with Python 3.11.16, PySide6 6.8.3 and PyInstaller 6.22.3. The build
    ran 00:13:22–00:14:08 CST (about 46 s), exited 0 with zero warning/error log
    lines, and the final tar was written at 00:14:08.
    `dist/release/AutoResumeAgent-v1.3.0-macos-arm64.tar.gz` is **131,302,810
    bytes** and has SHA-256
    `0eccd2492a0bd56c1e9875b3edc4ae08d71b35535d231837c9304d1eab7b5e11`.
    gzip/tar validation passed. It has 775 entries: 472 regular files, 215
    directories and 88 symlinks under `AutoResumeAgent-v1.3.0-macos-arm64`,
    with no unsafe, duplicate or forbidden entries; all 88 extracted symlinks
    resolve and regular files total 341,482,124 bytes. It contains
    `AutoResumeAgent.app`, `cli/auto-resume-agent`, `install.sh`, `assets`,
    `licenses/` (four files), `README`, `LICENSE` and
    `THIRD_PARTY_NOTICES.md`. Neither embedded README mentions a 1.3.0
    `macos-x64` archive. The app's `Info.plist` reports
    `CFBundleShortVersionString=1.3.0` and `CFBundleVersion=1.3.0`. Packaged
    CLI `--version` exited 0 with stdout `1.3.0\n` and empty stderr (about
    5.09 s). The packaged GUI `--smoke-test` with offscreen Qt and isolated
    `HOME`/`XDG`/`TMP` exited 0 (about 2.96 s) with 0-byte stdout and 148 bytes
    on stderr, only a harmless Qt font-alias notice. `codesign` shows only
    PyInstaller's ad-hoc signature on the app/CLI (`Signature=adhoc`, no
    TeamIdentifier); `codesign --verify --deep --strict` returned 0, but there
    is no Developer ID signature and no notarization. The packed `install.sh`
    is mode 0644 (not executable directly); README uses `sh install.sh`. No
    installer ran during this packaging smoke; later host verification and the
    installer limitation are recorded below. The old installed 1.2.2 Mac app
    was untouched by the build; temporary files were cleaned up.
- **Final embedded READMEs, archive aliases and local checksum manifest:** all
  three final archives embed `README.md` (41,218 bytes, SHA-256
  `d5766bc4e973068178dd0d030d650a197b78de3a419aee2106fd26c92b9daf89`) and
  `README.zh-CN.md` (37,631 bytes, SHA-256
  `046ec0978928ab5e707d31864e16f980583857cf7f9ccbadc8b173cd148d4b5a`), verified
  in all three packages; `LICENSE` (4,103 bytes) and
  `THIRD_PARTY_NOTICES.md` (1,876 bytes) are unchanged. The stable aliases
  `AutoResumeAgent-windows-x64.zip`, `AutoResumeAgent-linux-x64.tar.gz` and
  `AutoResumeAgent-macos-arm64.tar.gz` are the same bytes and hashes as their
  1.3.0 versioned counterparts, and both adjacent `.sha256` files verify.
  `dist/release/SHA256SUMS.txt` was rebuilt as a locally generated, checked
  three-line (301-byte) combined manifest for those stable aliases; it is not
  the signed update manifest or a CI-produced artifact. The previous 1.2.2
  manifest is preserved as `SHA256SUMS-1.2.2.txt`; versioned 1.2.2 archives
  remain, while the local stable aliases now point to 1.3.0.
  After the host upgrades exposed the macOS installer limitation, the
  repository's `README.md`, `README.zh-CN.md`, docs and live GitHub Release
  notes were updated with the workaround (2026-12-24 CST). The published
  archives were not replaced and remain immutable; they still embed the
  packaged README snapshots identified by the sizes and hashes above.
- **Published GitHub Release and public downloads (2026-12-24 CST):**
  <https://github.com/yuan-xin-9997/auto-resume-agent/releases/tag/v1.3.0> is
  public, is the latest release and has id `494903315`; `publishedAt` is
  `2026-12-23T16:50:20Z` (2026-12-24 00:50:20 CST), with `draft=false` and
  `prerelease=false`. Tag `v1.3.0` points to public commit
  `e0a6e6d26d7f0f38457910be0a1f34b24408101b`, and the release has 15 assets.
  Assets were digest- and size-checked before publication and are live.
  Unauthenticated direct HTTPS GETs of release download URLs followed
  redirects to `release-assets.githubusercontent.com` and succeeded, including
  versioned and stable aliases, their sidecars, and `SHA256SUMS.txt`. The
  public Windows versioned ZIP (94,246,748 bytes, SHA-256
  `e453be7ac19e5eb47d23aac36205d2ef99a0ac63c3061446dd654da71bfe096b`,
  downloaded 00:53:31 CST), Linux versioned tar.gz (220,905,227 bytes,
  SHA-256
  `61a7fe2f6a200a9e25879238de6d50f03125ec868a10901df9194594157dc608`,
  downloaded 00:57:28 CST) and macOS arm64 versioned tar.gz (131,302,810
  bytes, SHA-256
  `0eccd2492a0bd56c1e9875b3edc4ae08d71b35535d231837c9304d1eab7b5e11`)
  matched the sizes and digests recorded above. The macOS asset was downloaded
  on the controller (16.4 s), transferred with `scp` (2.6 s), and re-hashed on
  the Mac to the exact digest. A direct GitHub download from the Mac itself
  timed out after about 87 s with 0 bytes, so the macOS asset was not fetched
  directly by that host. The public 301-byte `SHA256SUMS.txt` has SHA-256
  `b2f134610c88f1c61cbd263f874ea1f1fb2edbc431208034e5228f9fb830c065`.
  The public 1,250-byte `latest.json` has SHA-256
  `815c80fd463fd7993542bf97e2549d4afa2e4236be1d66a4c225797701591577` and
  the 90-byte CRLF `latest.json.sig` has SHA-256
  `fdd700ec3576d62d4f898133398109bad3188b886266775be36060cc31a76375`.
- **Live signed manifest (2026-12-24 CST):** the stable 1.3.0 manifest was
  generated locally at 00:16:36 CST (`released_at`
  2026-12-23T16:16:36Z) with version 1.3.0, schema 1, rollout 100%, seed 1.3.0,
  the exact platform sizes and SHA-256 values above and asset URLs under tag
  `v1.3.0`. It was published through the production admin API with HTTP 200
  (credential not recorded). Both LAN
  `http://192.168.0.112:20140/updates/stable/latest.json` and HTTPS
  `https://autoresume.yuan-xin.top/updates/stable/latest.json` returned HTTP
  200, 1,250 bytes raw-byte-identical to the local file, SHA-256
  `815c80fd463fd7993542bf97e2549d4afa2e4236be1d66a4c225797701591577`.
  Both `.sig` endpoints returned HTTP 200 with 89 bytes (LF) and SHA-256
  `6f461f2289bead84fd23d75977747605f6b3ce7e5ecab4d629e16e5bc4862ab5`;
  the release/download `.sig` is 90 bytes (CRLF) with SHA-256
  `fdd700ec3576d62d4f898133398109bad3188b886266775be36060cc31a76375`, whose
  normalized LF/base64 content is identical to the endpoint signature. ECDSA
  P-256/SHA-256 P1363 verification with the app's embedded/default public key
  passed. Store `PRODUCT_VERSION=1.3.0`, with no update public-key override.
- **Store deployment and frontend (2026-12-24 CST):** store commit
  `8199b5f884eeff901411347c7a6d867e4d5c5a60` was pushed to `origin/main`.
  Storefront tests reported 74 passed, 1 skipped in 13.65 s. Jenkins job
  `Auto Resume Agent-Store` latest build #36 was SUCCESS, started by user
  `yuanxin`, and deployed 00:02:40–00:03:06 CST (about 26 s) with health
  passed. Live LAN and HTTPS `/healthz` returned HTTP 200
  `{"ok":true,"mode":"prod"}`. The homepage JSON-LD reports
  `softwareVersion` 1.3.0 and includes Antigravity content; the guide, terms
  and `llms.txt` were updated (`llms.txt` 5,618 bytes, six occurrences of
  `1.3.0`, including the Intel caveat). LAN and HTTPS manifest checks passed
  as recorded above. No real purchase or refund was exercised; those
  limitations are unchanged.
- **Windows 11 x64 host upgrade, actual 1.2.2 → 1.3.0 (2026-12-24 CST):**
  the installed version before upgrade was 1.2.2. Its sole GUI process (PID
  32392) was closed gracefully with `CloseMainWindow`, without forced
  termination; no process remained. A sealed stopped-state backup,
  `AutoResumeAgent.backup-pre-1.3.0-20261224-005411`, was retained: 8 files,
  262,843 bytes, byte-identical to the stopped state with mtimes preserved,
  including 157-byte `trial.json` and 383-byte `license.json`. SQLite
  `integrity_check` and `quick_check` were ok: 8 user tables and 560 rows
  (events 296, pending_messages 2, recoveries 45, session_names 184, settings
  20, watch_exclusions 4, watched 1, window_starts 8); sensitive contents
  were not printed. The upgrade installed from the verified public ZIP
  extract with packaged `cli/auto-resume-agent.exe install`, exited 0 at
  00:54:55–00:55:13 CST, and wrote `installed.json` version 1.3.0. The
  installed tree had 496 files byte-identical to the verified extract, plus
  only `installed.json`; the old app directory was retained as
  `AutoResumeAgent.previous-ea2534e5` (1.2.2), with older backups untouched.
  The new GUI launched at 00:55:36 CST as PID 25480, the sole GUI, with its
  executable under the newly installed directory, and was still running at
  01:06. After running, trial bytes and all trial fields were identical to the
  backup; license activation, identity, code, customer, key, serial and
  machine fields were retained and only `last_seen` changed naturally.
  Read-only SQLite checks were ok with the same 8 tables, 560 rows and
  per-table counts; existing events, session_names and watch rows were
  unchanged. Only scheduler due timestamps in pending_messages/recoveries and
  one settings value were refreshed by running the app; `foreign_key_check`
  returned 0. Full device smoke was not run on real state. The stopped backup
  retains the baseline bytes for trial and license; while running, trial
  remained byte-identical, license fields were retained, and raw license bytes
  were not promised to remain stable.
- **macOS 27.3 arm64 host upgrade, actual 1.2.2 → 1.3.0, and installer
  limitation (2026-12-24 CST):** the existing 1.2.2 GUI was PID 76045. Its
  stopped-state snapshot, `AutoResumeAgent.backup-pre-1.3.0-20261224-005822`,
  was mode 0700 at 00:58:22 CST, with byte-exact 157-byte trial and 383-byte
  license files; the 98,304-byte online SQLite backup passed integrity/quick
  checks and had counts events 192, pending 0, recoveries 8, session_names 73,
  settings 18, watch_exclusions 1, watched 0 and window_starts 2 (294 total).
  `osascript` quit returned rc 1 with error -128 at 00:58:41 CST; the reason
  was not established. Read-only checks at 00:59:03 CST found old PID 76045
  absent and no `AutoResumeAgent` process, with no force-kill. Trial was
  byte-identical after exit, SQLite checks and counts were ok, and the license
  had already been naturally rewritten by the old app after the snapshot and
  before exit.

  The public macOS archive was checked in a fresh isolated directory:
  131,302,810 bytes, exact SHA-256, matching embedded README hashes,
  `Info.plist` 1.3.0 arm64, packaged CLI 1.3.0, and
  `codesign --verify --deep --strict` rc 0 for the extracted app, with ad-hoc
  signatures only. The first `sh install.sh` exited 0 at 01:00:00 CST, and
  installed CLI/GUI hashes matched the extract, but strict `codesign` on the
  merged installed bundle returned rc 1. That bundle had 453 entries versus
  the extract's 375: 78 extra stale old files plus directory mode differences.
  It was a merged, polluted bundle and was **never launched**. At 01:04:02 CST
  it was atomically moved to
  `~/Library/Application Support/AutoResumeAgent.rollback-app-pre-1.3.0-20261224-010402`
  (mode 0755, 454 entries including the root). It is retained as a mixed,
  polluted rollback bundle, not a clean 1.2.2 fallback: the original clean
  installed 1.2.2 app was overwritten by the installer merge. The four state
  backups are separate.

  From the exact verified extract, `sh install.sh` was run again into the now
  absent destination at 01:04:02–01:04:03 CST (rc 0, about 1 s). The installed
  tree equalled the extract: 375 entries with identical hashes, types,
  symlink targets and modes, including GUI main SHA-256
  `974ba744d5452ac31cc384308d71ba82261b19593c12baba4129c1c4c8f8b739`,
  `Info.plist` SHA-256
  `ab207628282f4b6905d8cf645d0bc85aa98e03c47f7e5ec1dbbd11c41b293cbc`
  and CLI SHA-256
  `e5c1ce61f5b197e46f90b560e61912e50b74ed24b509994fea93520186a07388`.
  `codesign --verify --deep --strict` returned 0 for the installed app and
  CLI, with ad-hoc signatures only (no Developer ID, notarization or
  Authority). Normal `open ~/Applications/AutoResumeAgent.app` returned 0 at
  01:05:42 CST; the new GUI was PID 24871 (ppid 1), old PID 76045 was absent,
  and it was the single instance. LaunchServices reported Foreground, version
  1.3.0 and an executable under the installed app.

  A read-only check at 01:07:57 CST found SQLite integrity/quick ok with the
  same 8 tables and counts as both snapshot and prelaunch, total 294 and delta
  0. The 157-byte trial was valid and byte-identical to both snapshot and
  prelaunch. The 383-byte license was valid with the same structure as the
  snapshot, but its bytes differed from both snapshot and prelaunch because
  the old app had rewritten it after the snapshot and launch changed it
  again. Snapshot hashes and integrity remained intact (4 files retained),
  state mode was 0700, and all three older backups plus the mixed rollback
  were retained. At the final recheck 01:09:20 CST, PID 24871 was still the
  sole instance and `codesign` was still rc 0. The verifier's temporary WORK
  directory was cleaned; no real-state smoke, restore or long soak was run.

  **Installer limitation and workaround:** packaged v1.3.0 macOS `install.sh`
  calls `ditto` directly over an existing
  `~/Applications/AutoResumeAgent.app`. Installing into an absent target is
  correct and clean, as the second run confirmed, but an in-place overlay
  merges old and new files and can leave stale 1.2.2 files and an
  unsafe-signature bundle. The public pristine archive is valid and its
  ad-hoc signature verifies; this is an installer overlay limitation, not an
  archive or signing failure. Before an in-place macOS upgrade, quit the app,
  back up stopped state, move the existing app bundle aside so the destination
  is absent, install from the verified extract, and verify
  `codesign --verify --deep --strict` before opening. Do not treat
  `sh install.sh` alone as a safe in-place upgrade. No installer source
  changed in this release.
- **Windows 11 x64, Antigravity 2.43.0, live checks:** local hub/CSRF discovery,
  conversation list/status, both quota groups and all four windows, and a real
  failed turn classified as `ERROR_MESSAGE` / `errorCode: 429` /
  `QUOTA_EXHAUSTED` with reset metadata were observed. The live
  `--agent antigravity doctor` exited 0 with its checks ok. The pre-existing
  real conversation was not modified.
- **One-off adapter send probe:** `Antigravity.submit()` (directly, not through
  the Engine or automatic recovery) sent one text message to a disposable Gemini
  probe conversation and returned `accepted` at 2026-12-23 13:59:57 UTC. The
  normalized turn ID advanced from `...:0` to inProgress and then completed at
  `...:2` 3.63 seconds later. No quota exhaustion occurred during this probe.
  The probe was permanently deleted with `DeleteConversation`; `GetConversation`
  then returned 404, and `ListConversations` returned to the one pre-existing
  session. This is send-path evidence only.
- **macOS 27.3 arm64, Antigravity 2.38.0, read-only probes:** the Mac host's
  default Python is 3.9.6 (below the project minimum) and it has no pytest, so
  no automated suite or E2E test was run on Mac. A follow-up imported the 1.3.0
  source snapshot under its existing uv Python 3.11.16. With no daemon, both
  3.11.16 and 3.12.14 returned `_live_hubs() == []`; start, threads, running,
  and usage all raised `BackendError: antigravity_not_running`, with zero HTTP
  attempts. In a short authorized read-only launch of 2.38.0, `start()` returned
  True, `threads()` returned `{"data": [], "nextCursor": None}`, `running()`
  returned an empty set, and `usage()` raised
  `BackendError: antigravity_not_signed_in`. Only three `ListConversations`
  calls and one `RetrieveUserQuotaSummary` call were made; there were no writes,
  conversation reads, or step reads, and the token was not output. The app was
  quit at 22:07, no Antigravity/language-server process or listener remained,
  the old AutoResumeAgent process was untouched, and the temporary snapshot was
  deleted. An earlier raw probe had also found `GetUserStatus` not signed in,
  quota 500, and `GetUserQuotaSummary` 404 (2.43.0: 501). Sign-in, quota
  success, the 429 step shape, `GetCascadeTrajectorySteps`,
  `SendUserCascadeMessage`, and Engine recovery remain **unverified** on Mac;
  Windows 2.43.0 is the only real behavioral baseline.
- **Not verified:** a complete real quota-exhausted → reset → automatic Engine
  recovery; adapter delivery to a real quota-exhausted conversation (the submit
  probe did not involve exhaustion); images for Antigravity (not implemented);
  `start_turn` (not implemented); other Antigravity versions or platforms;
  live behavior with multiple concurrent hubs or stale hub files; signed-in
  macOS quota behavior. Automatic recovery is covered by the offline fake-hub
  Engine cases, not by a live quota reset. The full automated suite ran on
  Windows 11 x64 only; no pytest suite ran on Linux x64 or macOS arm64. Their
  1.3.0 evidence is limited to packaging/startup smoke plus the macOS host
  upgrade above; Linux had no installer or host-upgrade acceptance, and macOS
  had no full device smoke on real state. The archives are unsigned and not
  notarized (the macOS bundle has only PyInstaller's ad-hoc signature); no
  Developer ID, notarization or Gatekeeper/SmartScreen acceptance was
  verified. The public release, signed manifest and store frontend were
  verified as recorded above, but in-app banner/staged automatic update and
  rollout behavior were not exercised end to end; the host upgrades used the
  released artifacts directly. Real purchase/refund acceptance was not
  exercised. See
  [COMPATIBILITY.md](COMPATIBILITY.md) for the verification matrix.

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

`doctor` reads the selected agent's read-only interfaces — Codex app-server
methods, OpenCode session/usage routes, or the Antigravity hub and conversation
RPCs — and does not send a continuation. Antigravity `doctor` never calls
`SendUserCascadeMessage`. `check` is different: it may submit if recovery is
enabled and selected sessions qualify.

## Known limits

Codex CLI 0.163.0 is the integration baseline. App-server is experimental. Other versions must pass doctor and may require adapter changes. Queued delivery requires an eligible session consumer; closed conversations can stay queued. After 10 minutes a queued recovery becomes Needs attention; a user-confirmed retry can resume the exact stored thread, but no automatic takeover or blind resend is implemented, and an original queued message may still run. A newer turn is displayed as progression, never as proven delivery of this tool's continuation. Exactly-once execution cannot be promised across the CLI boundary. The monitor cannot coordinate with the reference Windows product; do not enable both on one session.

Google Antigravity 2.43.0 on Windows 11 is the baseline; macOS arm64 2.38.0 was
checked read-only only. The adapter supports text recovery and pending messages
only: there are no images, no `start_turn` retry, no five-hour window starter,
and no Console login. It does not infer a conversation's model group; the quota
snapshot is group-aware, and an all-exhausted snapshot uses the earliest group
reset. A complete live quota-exhausted → reset → automatic Engine send was not
verified; the Engine cases use a fake hub, and the one-off `Antigravity.submit()`
probe covered only the send path. See [COMPATIBILITY.md](COMPATIBILITY.md).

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
