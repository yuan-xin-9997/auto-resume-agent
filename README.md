<div align="center">

<img src="assets/icon-256.png" alt="Auto Resume Agent icon" width="96" height="96" />

# Auto Resume Agent

### Your agent hit the limit. Let it continue.

**A cross-platform desktop monitor that watches Codex, OpenCode and Google Antigravity usage and continues the exact interrupted session when capacity returns.**

[![Release](https://img.shields.io/badge/release-latest-blue)](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)](#download--installation)
[![Languages](https://img.shields.io/badge/languages-5-green)](#languages)
[![Buy](https://img.shields.io/badge/buy-license-16a34a)](https://autoresume.yuan-xin.top/)

English | [简体中文](README.zh-CN.md) | [Changelog](CHANGELOG.md)

**[Download](#download--installation) · [Features](#features) · [Pricing](#pricing-and-license) · [Activation](#activation) · [FAQ](#faq)**

</div>

> **About this repository**
>
> This is the official download and documentation repository for Auto Resume Agent. The source code is maintained in a private repository. Download the latest archive from [Releases](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest) or buy a license from the [store](https://autoresume.yuan-xin.top/).

## Overview

When a long agent task hits a usage limit, the turn fails halfway and the work stops. Auto Resume Agent watches the failed turn, reads the usage windows reported by the agent, and submits a continuation to that **exact session** when quota becomes available.

It never uses `--last`, never types into an agent window, and never starts an unrestricted replacement agent in the background.

Supported integrations:

- **Codex CLI / Codex Desktop** — tested with Codex CLI `0.163.0` (experimental app-server interface).
- **OpenCode 1.19.x** — HTTP session API.
- **OpenCode 2.x desktop** — experimental `/api` surface, including OpenCode Go / Go Plus quota windows.
- **Google Antigravity desktop** — local language server; Windows 11 x64 baseline `2.43.0`. macOS arm64 `2.38.0` received only read-only checks. This is Google's desktop app, not the separate Antigravity Prism plugin.

Claude Code, Gemini CLI, the separate Antigravity Prism plugin and cloud-only Codex sessions are not implemented.

### Google Antigravity desktop

Auto Resume Agent supports Google's **Antigravity desktop app** on the same computer. Start Antigravity and sign in first. ARA discovers its local language server from `~/.gemini/antigravity/daemon/hub_*.json` (or the `ANTIGRAVITY_HOME` profile root); there is no URL, token or CSRF field to configure. The CSRF header value is read from the active hub file at request time and is never stored, logged or displayed.

The quota card shows **Gemini Models** and **Claude and GPT models**, each with a 5-hour and a weekly window. A group is usable only when every window in it has remaining quota; missing or partial data is unknown, not assumed usable. Recovery follows the failed turn's own structured `429` / `QUOTA_EXHAUSTED` reset rather than the account-wide snapshot. Auto-watch is on by default for running and quota-failed Antigravity conversations, but **recovery sending is off until you explicitly enable it**. Select Antigravity in the dashboard or use `--agent antigravity`; Codex remains the CLI default.

Recovery and pending messages send one plain-text `SendUserCascadeMessage` request to the exact original conversation ID. HTTP 2xx with a JSON object is **Accepted** — the local language server received the request, not proof that a turn ran or completed. Any timeout, exception, non-2xx or non-object response is **Delivery uncertain** and is never retried or resent automatically. Antigravity pending messages are text-only; images fail with `images_unsupported` before any request. Antigravity has no `start_turn`, so queued-recovery retry is unavailable, and the optional five-hour window starter is Codex-only. Its conversation list has no workspace directory, so the project column may be empty and the picker searches by name or ID.

**Antigravity evidence:** tested baseline is Windows 11 x64 with Antigravity **2.43.0**. macOS arm64 with **2.38.0** received only read-only checks (not signed in; no sends or recovery), and Linux had no live Antigravity test. Automatic recovery from a real quota-exhausted conversation and delivery to one remain unverified end to end; other versions, concurrent hubs and stale hub files were not verified. See [compatibility](docs/COMPATIBILITY.md) and [dated test evidence](docs/TESTING.md).

## Screenshots

<div align="center">
<img src="screenshots/app-en.png" alt="Auto Resume Agent dashboard showing usage windows and watched sessions" width="880" />
</div>

<details>
<summary>Other interface languages</summary>

| 简体中文 | OpenCode |
| :---: | :---: |
| ![Chinese dashboard](screenshots/app-zh.png) | ![OpenCode dashboard](screenshots/app-opencode-zh.png) |

</details>

## Features

| Feature | What you get |
| --- | --- |
| Usage monitoring | Live quota windows reported by each agent — 5-hour, weekly and monthly where exposed — remaining percentage, reset times and last check. Antigravity shows the **Gemini Models** and **Claude and GPT models** groups. |
| Exact-session recovery | Continuation is sent to the exact stored session/conversation ID, never to “the latest session”. |
| Known failures only | Structured quota limits, rate limits and transient connection/server failures. User cancellations and unknown errors are excluded. |
| Honest delivery states | `Queued`, `Accepted`, `Delivery uncertain` and `Session progressed` are reported separately. `Queued` is Codex CLI acceptance only; Antigravity `Accepted` means its local language server received the request. Neither proves a turn ran or completed. |
| Sleep/wake | Deadlines are re-evaluated on the next check after wake; missed windows do not cause a burst. |
| Durable claims | Submission intent is stored before the process boundary, so a crash or timeout never triggers blind resending. |
| Automatic adoption | Running and quota-interrupted sessions are watched automatically; completed sessions are unwatched after a grace period. Antigravity auto-watch is on by default; recovery sending remains opt-in. |
| Codex window keeper | Codex-only optional first request at the next five-hour window when no recovery is pending. Off by default. |
| Five languages | English · 简体中文 · 繁體中文 · 日本語 · 한국어. |
| Signed updates | Daily signed-manifest check, SHA-256 archive verification, in-place update with rollback, and Stable / Beta channels. |
| Local and private | State stays in a local SQLite database. No telemetry. The app checks a signed update manifest at most once a day; disable it in Settings. |
| Pending messages | Compose locally for any known session — search or enter a session ID; delivered to that exact session when quota returns. Text only for Antigravity; Codex and OpenCode also accept images. |
| CLI | JSON output and exit codes for `usage`, `sessions`, `status`, `doctor`, `watch`, `check`, `add`, `enable`, `interval` and licensing, plus Codex/Antigravity `auto-watch`; select OpenCode or Antigravity with `--agent`. |

## Download & installation

Download the archive matching your OS and processor from [Releases](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest). Python is bundled; **the agent you use must be installed separately and logged in**.

Tested baselines: Codex CLI `0.163.0`; OpenCode `1.19.3` (v1 HTTP API) and `2.2.5` (2.x desktop `/api`, experimental); Google Antigravity desktop `2.43.0` on Windows 11 x64. Antigravity `2.38.0` on macOS arm64 received read-only checks only. Run `doctor` to check other versions; the Codex app-server interface is experimental and older versions may lack the required methods. When a method or response field is missing, `doctor` reports `compatible`, the failing check and `automatic_sending: blocked`; it never submits a continuation.

| Platform | Archive | Install |
| --- | --- | --- |
| Windows 10 1809+ / 11, x64 | [`AutoResumeAgent-windows-x64.zip`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest/download/AutoResumeAgent-windows-x64.zip) | Extract the whole archive, run `Install.cmd`, then use the Desktop / Start Menu shortcut. |
| Ubuntu 24.04 / 26.04, x64 | [`AutoResumeAgent-linux-x64.tar.gz`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest/download/AutoResumeAgent-linux-x64.tar.gz) | Extract, run `sh install.sh`, launch from Applications. |
| macOS 27, Apple Silicon | [`AutoResumeAgent-macos-arm64.tar.gz`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest/download/AutoResumeAgent-macos-arm64.tar.gz) | Extract, run `sh install.sh`, open `~/Applications/AutoResumeAgent.app`. |
| macOS 27, Intel | [`AutoResumeAgent-macos-x64.tar.gz`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/download/v1.0.0/AutoResumeAgent-macos-x64.tar.gz) | Same procedure, Intel build. Latest releases have no Intel build; this links to 1.0.0. |

> **Upgrading an existing macOS installation to 1.3.0:** the bundled 1.3.0 `install.sh` overlays with `ditto` onto an existing `~/Applications/AutoResumeAgent.app` and can leave stale 1.2.2 files that fail strict `codesign` verification. Installing into an absent destination is unaffected. Quit the old app, retain a stopped-state backup, **move the existing app bundle aside before installing**, run `sh install.sh` from the verified archive, and verify `codesign --verify --deep --strict ~/Applications/AutoResumeAgent.app` before opening. If you already merged into an existing bundle, do not launch or keep the merged bundle as the installed app: move it aside as a mixed rollback and install a pristine copy from the verified extract. See [dated test evidence](docs/TESTING.md) and the [v1.3.0 release notes](https://github.com/yuan-xin-9997/auto-resume-agent/releases/tag/v1.3.0). This is a known v1.3.0 installer limitation; the published archive is unchanged.

1.3.0 adds Google Antigravity desktop support and ships Windows x64, Linux x64 and macOS arm64 archives. Intel macOS remains on 1.0.0 and is not part of 1.3.0.

Checksums: [`SHA256SUMS.txt`](https://github.com/yuan-xin-9997/auto-resume-agent/releases/latest/download/SHA256SUMS.txt).

The bundles are not signed with a commercial certificate or notarized; the macOS bundle carries only PyInstaller's ad-hoc signature. Use your OS's normal approval flow if it asks; the installers do not change security settings. The macOS CLI is installed in `~/.local/bin`; add it to `PATH` if necessary.

Verify the archive before extracting:

```powershell
Get-FileHash .\AutoResumeAgent-v1.3.0-windows-x64.zip -Algorithm SHA256
```

```sh
sha256sum AutoResumeAgent-v1.3.0-linux-x64.tar.gz
shasum -a 256 AutoResumeAgent-v1.3.0-macos-arm64.tar.gz
```

The adjacent `.sha256` file contains the expected value. See the [compatibility matrix](docs/COMPATIBILITY.md) for tested versions and evidence levels, and [dated test evidence](docs/TESTING.md) for validation details.

## Pricing and license

| | Free | Pro license |
| --- | --- | --- |
| Usage and session monitoring | ✓ | ✓ |
| Activity history and `doctor` | ✓ | ✓ |
| Automatic recovery | 14-day trial | ✓ |
| Codex window keeper | 14-day trial | ✓ |
| Queued-task retry | 14-day trial | ✓ |
| Offline activation | — | ✓ |
| Updates | — | 1 year |
| Computers per license | — | 2 |
| Support | Community | Priority email |

**$9.99 USD one-time.** No subscription. After the 14-day trial, monitoring remains free; automatic recovery is locked until a license is activated.

A license is bound to a machine code and verified offline with a public key embedded in the app. No account, online activation or telemetry is required.

**[Buy a license](https://autoresume.yuan-xin.top/)**

## Activation

1. Open Auto Resume Agent.
2. Go to **Settings → License**.
3. Copy the machine code shown there (for example `ABCD-EFGH-IJKL-MNOP`).
4. After purchase, paste the machine code into the confirmation page or the secure claim link and receive an `ARA-...` activation code.
5. Paste the activation code back into **Settings → License** and click **Activate**.

CLI:

```sh
auto-resume-agent license
auto-resume-agent activate "ARA-..."
auto-resume-agent deactivate
```

The activation code is verified locally. You only need the network to receive the code. An issued offline code cannot be revoked remotely; refunds and revocations only block future claims and reissues.

## FAQ

**Which agents are supported?**
Codex CLI / Codex Desktop (tested with `0.163.0`), OpenCode 1.19.x / 2.x, and the Google Antigravity desktop app (not Prism; recovery sending is opt-in and pending messages are text-only). Claude Code, Gemini CLI and cloud-only Codex sessions are not implemented.

**What does “Queued” mean?**
The Codex CLI accepted the continuation. It does not prove the original conversation resumed. Keep the original session open. A queued recovery that is not consumed within 10 minutes becomes **Needs attention**; you can retry it from the app after a confirmation prompt.

**Does the app send my conversations anywhere?**
No. Session metadata is read locally. ARA's Antigravity integration only calls its local language server on loopback and reads the CSRF value at request time without storing, logging or displaying it. Claiming a license sends only the machine code (an 8-byte hash plus checksum) and order details to the store. The daily update check sends only the current version and platform, and can be disabled. The app sends no telemetry.

**Does activation need a network connection?**
No. The code is verified offline with a public key built into the app. The network is only needed to receive the code.

**Can I use one license on several computers?**
One order covers two computers by default. Claim a separate code for each machine code. A code cannot be moved to another computer; contact support if you replace a computer.

**What happens after the trial?**
Monitoring, usage cards, the session list, activity history and `doctor` remain available. Automatic recovery, Codex window-keeper requests and queued retries require a license.

**Which payment methods are supported?**
Creem is the merchant of record and handles cards, local payment methods, taxes, invoices and refunds. Available methods depend on your country and are shown at checkout.

**What is the refund policy?**
Contact support within 14 days of purchase with your order number and a short description. See the [refund policy](https://autoresume.yuan-xin.top/refund).

**Are the binaries signed?**
The application bundles are not signed with a commercial certificate or notarized; the macOS bundle carries only PyInstaller's ad-hoc signature. Update manifests are separately signed with ECDSA P-256, and every archive is verified by SHA-256 before installation. The release page and checksums remain the integrity reference.

**How do updates work?**
Installed per-user copies check a signed manifest at most once a day. **Download & install** verifies the manifest signature and archive SHA-256, swaps the installation in place and keeps the previous version for rollback. Portable and source copies show a download link instead of modifying themselves. Choose **Stable** or **Beta**, or disable update checks, in **Settings → Updates**.

## Support

- Store and license: <https://autoresume.yuan-xin.top/>
- Email: <support@yuan-xin.top>
- Issues and feature requests: [GitHub Issues](https://github.com/yuan-xin-9997/auto-resume-agent/issues)

When reporting a problem, include the version, OS/architecture, agent and version, the command or screen, and the exact error. Do not attach private conversation content.

## License

Auto Resume Agent is proprietary software. See the [license terms](LICENSE). Bundled third-party components retain their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
