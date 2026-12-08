# FR Security Centre

**Manage your Linux servers' security from one desktop console — patches, reboots, attacks, and post-quantum readiness.**
**複数の Linux サーバのセキュリティを、手元の PC からまとめて見て操作するデスクトップアプリ。**

[![Latest release](https://img.shields.io/github/v/release/ForexRobotics/fr-security-centre-releases?include_prereleases&label=release)](https://github.com/ForexRobotics/fr-security-centre-releases/releases)
[![Windows](https://img.shields.io/badge/Windows-11-0078D4)](#download--ダウンロード)
[![macOS](https://img.shields.io/badge/macOS-15%2B-000000)](#download--ダウンロード)
[![License](https://img.shields.io/badge/license-commercial-lightgrey)](#license--ライセンス)

[日本語](#日本語) | [English](#english)

> **Status：** 1.0 の前のプレリリース（0.x）です。正式版の前に、画面や設定が変わることがあります。
> Pre-1.0 preview release. Screens and settings may still change before 1.0.

[![FR Security Centre — security dashboard](docs/screenshots/dashboard-en.png)](#screenshots)

This repository holds the **installers, update packages and release notes** of FR Security Centre (binaries only). The application itself is a commercial product of Forex Robotics Co., Ltd.; the server-side agent [kevward](https://github.com/ForexRobotics/kevward) is open source (AGPL-3.0).

---

## 日本語

### FR Security Centre とは

サーバに入れる OSS の防御ツール [kevward](https://github.com/ForexRobotics/kevward) が毎朝作るレポートを、手元の PC に集めて、何台あっても 1 つの画面で見て操作できるようにするアプリです。サーバでの手作業を減らすことを目指しています。100 台を管理するときでも、1 台ずつ ssh でログインしなくて済む作りにしています。

- **今日やることが 1 行で分かる**：サーバごとに「次の一手」（すぐ直したい問題、再起動の要否、kevward の更新など）を 1 行とボタンで案内します。
- **パッチの適用と再起動をまとめて**：全台の更新内容をドライランで確かめてから、選んだホストに 1 台ずつ適用します。失敗したらそこで止めます。再起動は夜中に予約でき、予約はホスト側で動くので、アプリを閉じても続きます。
- **全台のポリシー（署名付き）**：再起動の許可・kevward の自動アップデート・PQC Compass の自動インストールなど、全台のあるべき状態に 1 回だけ署名して、全台に送ります。署名は ML-DSA-65 ＋ Ed25519 の複合署名（RFC 10073）です。サーバの鍵が盗まれても、署名がなければ設定は変えられません。
- **攻撃の様子を地球儀で**：セキュリティダッシュボードに、攻撃元の地球儀（Defense Globe）、CISA KEV（悪用中の脆弱性）のメーター、不正ログインと締め出しの推移を出します。
- **ファイアウォールと fail2ban の状態**：ブロックリストが空になった、BAN が効いていない、といった状態を、レポートを開かなくても一覧のバッジで気づけます。
- **PQC（ポスト量子暗号）への対応状況**：[PQC Compass](https://pypi.org/project/pqc-compass/) の結果を全台分まとめ、量子計算機に弱い暗号と期限のある問題（証明書の期限、Chrome の P-256 CA の扱いなど）を並べます。
- **日本語・英語**（ドイツ語は一部）

### 画面

画面はすべて見本のデータ（example.jp のホスト名・説明用の IP アドレス）です。

| セキュリティダッシュボード（攻撃元の地球儀） | kevward のホスト一覧とレポート |
|---|---|
| [![セキュリティダッシュボード](docs/screenshots/dashboard-ja.png)](docs/screenshots/dashboard-ja.png) | [![kevward のホスト一覧](docs/screenshots/kevward-hosts-ja.png)](docs/screenshots/kevward-hosts-ja.png) |
| **全台のポリシー（署名付き）** | **PQC 対応状況** |
| [![全台のポリシー](docs/screenshots/policy-ja.png)](docs/screenshots/policy-ja.png) | [![PQC 対応状況](docs/screenshots/pqc-ja.png)](docs/screenshots/pqc-ja.png) |

### 安全への考え方

- **鍵は PC の中だけ**：サーバに接続する鍵は、Windows では DPAPI、Mac では所有者だけが読めるファイルで守ります。
- **読む鍵と操作する鍵を分ける**：レポートの収集は読み取り専用の鍵で行います。パッチの適用などは別の操作用の鍵です。どちらの鍵でもシェルは開けません（kevward の ssh-gate）。
- **外への通信は決まった先だけ**：管理するサーバへの SSH、pypi.org（kevward と pqc-compass の版の確認）、download.db-ip.com（IP → 国の表、月 1 回）、github.com（このアプリの更新）だけです。サーバのレポートやライセンスキーをどこかへ送ることはしません。
- **配布ファイルはすべて署名つき**：下の「ダウンロードしたファイルの確かめ方」を見てください。

### 動く環境

| | 必要なもの |
|---|---|
| Windows | Windows 11（23H2 以降）、x64 |
| macOS | macOS 15 Sequoia 以降（Apple Silicon・Intel） |
| サーバ | Ubuntu（22.04 / 24.04）に kevward。0.31 以降を推奨（全台のポリシー・PQC の自動インストールに必要） |

.NET などを別に入れる必要はありません。Linux 版のデスクトップアプリは 1.x で出す予定です。

### 使い始め

1. [Releases](https://github.com/ForexRobotics/fr-security-centre-releases/releases) から、OS に合ったファイルをダウンロードします（下の表）。
2. 起動して、「＋」からサーバを足します。kevward がまだ入っていないサーバには、kevward ▾ →「インストール・アンインストール（管理者ログイン）」で、kevward・ssh-gate・鍵・毎朝のタイマーまで入れられます。管理者でログインするのは最初の 1 回だけです。
3. 「すべて取得」で、全台のレポートが集まります。

ライセンスキーが無いときは Free（3 台まで・閲覧のみ）として動きます。

---

## English

### What it is

FR Security Centre collects the daily reports of [kevward](https://github.com/ForexRobotics/kevward) — an open-source defensive tool for Ubuntu servers — and lets you see and act on all your servers from one desktop window. The design goal is no per-host manual work, even at 100 hosts.

- **One line per host tells you what to do next** (urgent fixes, reboots, kevward updates), with a button.
- **Patches and reboots in bulk**: dry-run every host first, then apply host by host and stop at the first failure. Reboots are scheduled on the host, so they run even if the app is closed.
- **Signed fleet policy**: decide the desired state (allow console reboots, kevward self-update, PQC Compass auto-install) and sign it once for all hosts with a composite ML-DSA-65 + Ed25519 signature (RFC 10073). A stolen SSH key alone cannot change host settings.
- **Defense Globe dashboard**: where attacks come from, CISA KEV matches, failed logins and bans over time.
- **Firewall and fail2ban status** badges, so an empty blocklist or a jail that never bans is visible at a glance.
- **Post-quantum readiness**: [PQC Compass](https://pypi.org/project/pqc-compass/) results for the whole fleet, with deadlines (certificate expiry, Chrome's handling of P-256 CAs).
- **Japanese and English** (German partly).

### Screenshots

All screens show sample data (example.jp host names, documentation IP ranges).

| Security dashboard (Defense Globe) | kevward host list and report |
|---|---|
| [![Security dashboard](docs/screenshots/dashboard-en.png)](docs/screenshots/dashboard-en.png) | [![kevward host list](docs/screenshots/kevward-hosts-en.png)](docs/screenshots/kevward-hosts-en.png) |
| **Signed fleet policy** | **Post-quantum readiness** |
| [![Signed fleet policy](docs/screenshots/policy-en.png)](docs/screenshots/policy-en.png) | [![PQC readiness](docs/screenshots/pqc-en.png)](docs/screenshots/pqc-en.png) |

### Security model

- SSH keys never leave the PC (DPAPI on Windows, owner-only files on macOS).
- Separate read-only and operate keys; neither can open a shell (kevward ssh-gate).
- Outbound connections only to your servers (SSH), pypi.org, download.db-ip.com and github.com. Reports and license keys are never sent anywhere.
- Every download is signed (see below).

### Requirements

Windows 11 (23H2+, x64) or macOS 15+ (Apple Silicon / Intel). Servers: Ubuntu 22.04 / 24.04 with kevward (0.31+ recommended). No separate .NET install is needed.

---

## Download / ダウンロード

最新の版は [Releases](https://github.com/ForexRobotics/fr-security-centre-releases/releases) にあります。プレリリースは、すでに入っているアプリの自動更新では配りません。試すときは、ここから直接ダウンロードしてください。
Get the latest version from [Releases](https://github.com/ForexRobotics/fr-security-centre-releases/releases). Pre-releases are not delivered by the in-app updater; download them here.

| ファイル / File | OS |
|---|---|
| `FRSecurityCentre-win-Setup.exe` | Windows（インストーラ。自動更新つき / installer with auto-update） |
| `FRSecurityCentre-win-Portable.zip` | Windows（展開して使う / portable） |
| `FRSecurityCentre-osx-arm64-Portable.zip` | macOS, Apple Silicon |
| `FRSecurityCentre-osx-x64-Portable.zip` | macOS, Intel |
| `SHA256SUMS`, `SHA256SUMS.asc` | 全ファイルのハッシュと GPG 署名 / hashes and GPG signature |
| `FRSecurityCentre-<version>-sbom.cdx.json` | SBOM（CycloneDX） |
| `*.nupkg`, `releases.*.json` | 自動更新用 / used by the updater |

- **Windows**：`Setup.exe` を実行します。SmartScreen の発行元は「FOREX ROBOTICS K.K.」と出ます。
- **macOS**：zip を展開し、`FR Security Centre.app` を「アプリケーション」に移して開きます。Developer ID で署名し、Apple の公証を通しています。

### ダウンロードしたファイルの確かめ方 / Verifying downloads

| | |
|---|---|
| Windows | Authenticode 署名（Microsoft Artifact Signing、発行元 FOREX ROBOTICS K.K.） |
| macOS | Developer ID Application（FOREX ROBOTICS K.K.、Team ID 849T362X83）、Apple の公証 |
| 全ファイル / all files | `SHA256SUMS` を会社の GPG 鍵で署名 / signed with our release key |

GPG 鍵 / release signing key：`Forex Robotics Co., Ltd. (FR Security Centre release signing) <security@forexrobotics.jp>`、Ed25519、2029-12-04 まで
指紋 / fingerprint：`CAF4 1D03 178E CF2B A147  FB68 B6B8 19E0 FA74 F9C3`
公開鍵 / public key：[`fr-release-signing-key.asc`](fr-release-signing-key.asc)

```bash
gpg --import fr-release-signing-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS        # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
```

Windows の PowerShell では / On Windows PowerShell:

```powershell
(Get-FileHash .\FRSecurityCentre-win-Setup.exe -Algorithm SHA256).Hash.ToLower()   # SHA256SUMS の値と比べる
Get-AuthenticodeSignature .\FRSecurityCentre-win-Setup.exe | Format-List Status, SignerCertificate
```

---

## License / ライセンス

FR Security Centre は Forex Robotics Co., Ltd. の有償製品です。ライセンスキーが無いときは Free（3 台まで・閲覧のみ）として使えます。パッチの適用・再起動の予約・全台のポリシーなどは、年額のライセンス（Pro / MSP / Suite）で使えます。
FR Security Centre is a commercial product. Without a license key it runs as Free (up to 3 hosts, view only). Applying patches, scheduling reboots and fleet policies need an annual license (Pro / MSP / Suite).

- 製品の案内・ご購入 / product & purchase：https://www.forexrobotics.jp/
- 利用規約 / terms：https://www.forexrobotics.jp/fr-security-centre/terms（English: https://www.forexrobotics.jp/en/fr-security-centre/terms）
- プライバシーポリシー / privacy：https://www.forexrobotics.jp/privacy
- OSS とデータのライセンス表記 / third-party notices：https://www.forexrobotics.jp/fr-security-centre/licenses（配布物の中の `THIRD-PARTY-NOTICES.txt` にも入っています）

サーバ側の [kevward](https://github.com/ForexRobotics/kevward)・[PQC Compass](https://pypi.org/project/pqc-compass/) は OSS です。

## Security / 脆弱性の報告

脆弱性を見つけたら、公開の issue ではなく **security@forexrobotics.jp** に知らせてください。方針は [SECURITY.md](SECURITY.md) にあります。
Please report vulnerabilities privately to **security@forexrobotics.jp** — see [SECURITY.md](SECURITY.md).

## Human-directed, AI-built

kevward と同じく、FR Security Centre は人が方向と判断を決め、実装の多くを AI（Anthropic の Claude）と一緒に作っています。設計の判断、リリースの判断、署名の鍵の管理は人が行います。これは Anthropic の製品ではありません。
Like kevward, FR Security Centre is human-directed and largely AI-built (with Anthropic's Claude). Design decisions, releases and signing keys stay with people. This is not an Anthropic project.

---

© 2026 Forex Robotics Co., Ltd. All rights reserved.
