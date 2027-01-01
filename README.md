# Mount-It Feedback & Issue Tracker

Public issue tracker and community feedback hub for **Mount-It** — a native Windows desktop app that mounts Amazon S3 and S3-compatible object storage (Cloudflare R2, MinIO, Aliyun OSS, Tencent COS, and custom S3 endpoints) as native Windows File Explorer folders using the **Windows Cloud Files API (CfAPI)**.

> Source code is closed-source; this repository is used strictly for bug reports, feature requests, discussions, and release updates.

## Quick Links

- **Microsoft Store**: https://apps.microsoft.com/detail/9PMXDC7KDT7T
- **Homepage**: https://vfssoft.com
- **Token Setup Guide (Cloudflare R2 / AWS S3)**: https://vfssoft.com/en/docs/mountit/setup-guide
- **Privacy Policy**: https://vfssoft.com/en/product/mountit/privacy
- **Report a Bug / Request a Feature**: https://github.com/zzrrxx/mountit-feedback/issues
- **Discussions**: https://github.com/zzrrxx/mountit-feedback/discussions
- **Support Email**: support@vfssoft.com

## Beta 1 Preview Notice & Licensing

- **Beta 1 preview**: Please start with a **test bucket or non-critical files** and keep backups. Provided **"AS IS"** without warranty.
- **Free & Pro**: Free includes **1 mounted account**. Pro (**one-time purchase, no subscription**) will unlock unlimited accounts.
- **Beta Feedback Reward**: Report a valid bug or share detailed real-world feedback during Beta to receive a complimentary **Pro** license (via Microsoft Store promotional code).

## Local-First Security & Zero Telemetry

- **Direct-to-S3 architecture**: File contents and metadata travel strictly between your PC and your configured S3 endpoint — no VFSSOFT cloud relay.
- **Windows DPAPI encryption**: Access credentials are encrypted locally via DPAPI bound to your Windows user account and never leave your machine.
- **Zero telemetry**: No analytics SDKs, no advertising identifiers, and no automatic crash uploads.
- **Best practice**: Do not use root keys — create a **bucket-scoped token** with minimal required permissions.

## How to Report a Bug

1. Open **Mount-It → About** and click **Copy** to copy your app version, Windows build, and CPU architecture.
2. Open **Settings → Logs → Export logs** (or **About → Export Logs**) to generate a diagnostic ZIP archive.
   - The ZIP contains `system_info.txt` (including crash dump filenames/sizes only — no dump binaries) and up to 5 recent log files (last 10 MB each).
   - Credentials (`accounts.json`) are **never** included.
   - *Note*: If log filenames or object paths are sensitive, email the ZIP privately to **support@vfssoft.com** instead of posting it on a public issue.
3. Open a new [Bug Report](https://github.com/zzrrxx/mountit-feedback/issues/new?template=bug_report.md) and paste the details.