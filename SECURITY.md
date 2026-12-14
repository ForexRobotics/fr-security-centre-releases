# Security Policy / セキュリティポリシー

FR Security Centre — Forex Robotics Co., Ltd.

[日本語](#日本語) | [English](#english)

---

## 日本語

### 脆弱性の報告先

FR Security Centre の脆弱性を見つけたら、次のアドレスにメールで知らせてください。

**security@forexrobotics.jp**

**件名の先頭に `[VULN]` を付けてください**（日本語なら `【脆弱性報告】` でもかまいません）。迷惑メールが多いため、この印が無いメールには受領の返信をせず、まとめて後から確認します。

GitHub の公開の issue には書かないでください。修正が出る前に、悪用される恐れがあります。

報告には、わかる範囲で次のことを書いてください。

- 対象の版（アプリの下の欄に出る「FR Security Centre x.y.z (build n)」）と OS
- 何が起きるか、どうすれば起きるか（再現の手順）
- 考えられる影響
- 公開の予定や、名前を載せてよいか

攻撃コードの例（PoC）などのファイルは、パスワード付きの圧縮ファイルにして、パスワードは別のメールで送ってください。メールサーバが添付を検査するため、暗号化していないファイルは取り除かれることがあります。

### 受けたあとの流れ

1. **3 営業日以内**に、受け取ったことをお知らせします。
2. 内容を確かめ、深刻度（CVSS）と対応の見通しを、**10 営業日以内**に連絡します。
3. 修正版を出すまで、報告者と進み具合を共有します。目安は、報告から **90 日以内**の修正です。悪用が確認されたものは、それより早く出します。
4. 修正版を出したら、セキュリティ勧告を公開します。報告者が望めば、名前を載せます。

公開の時期は報告者と相談して決めます（協調的な脆弱性の開示）。善意の調査で、この方針に沿って報告してくださった方に対して、法的な措置はとりません。

### セキュリティ勧告とアップデート

- 勧告は [ForexRobotics/fr-security-centre-releases](https://github.com/ForexRobotics/fr-security-centre-releases) の Security Advisories と、各リリースの説明に載せます。
- 修正はアプリの自動更新（Velopack）で配ります。インストーラで入れた版は、起動中に新しい版を見つけるとフッターに知らせます。
- 配布ファイルの確かめ方：Windows は Authenticode（FOREX ROBOTICS K.K.）、Mac は Developer ID の署名と Apple の公証、全ファイルの `SHA256SUMS` は会社の GPG 鍵で署名しています（指紋 `CAF4 1D03 178E CF2B A147  FB68 B6B8 19E0 FA74 F9C3`）。
- 各リリースには SBOM（CycloneDX）を付けています。

### 対象

- FR Security Centre（Windows・macOS のデスクトップアプリ）と、その配布ファイル
- サーバ側の kevward・truthgate・stille-hunter は、それぞれのリポジトリのセキュリティポリシーに従います（報告先は同じアドレスでもかまいません）。

---

## English

### Reporting a vulnerability

If you find a vulnerability in FR Security Centre, please email:

**security@forexrobotics.jp**

**Please start the subject line with `[VULN]`.** Because of spam, messages without this tag get no automatic acknowledgement and are only reviewed in batches later.

Please do not open a public GitHub issue; the vulnerability could be exploited before a fix is available.

Where possible, include:

- the affected version (shown in the app's footer as "FR Security Centre x.y.z (build n)") and OS
- what happens and how to reproduce it
- the likely impact
- any disclosure plans, and whether you would like to be credited

If you send proof-of-concept code or other files, please put them in a password-protected archive and send the password in a separate message. Our mail server scans attachments and may remove unencrypted samples.

### What happens next

1. We acknowledge your report within **3 business days**.
2. We confirm the issue and send our severity assessment (CVSS) and expected timeline within **10 business days**.
3. We keep you informed until a fix is released. Our target is a fix within **90 days** of the report; actively exploited issues are fixed sooner.
4. When the fix is released, we publish a security advisory and, if you wish, credit you.

We agree the disclosure date with the reporter (coordinated vulnerability disclosure). We will not take legal action against good-faith research reported in line with this policy.

### Advisories and updates

- Advisories are published in the Security Advisories of [ForexRobotics/fr-security-centre-releases](https://github.com/ForexRobotics/fr-security-centre-releases) and in the release notes.
- Fixes are delivered through the app's automatic updates (Velopack). Installed copies show a notice in the footer when a new version is available.
- Verifying downloads: Windows files are Authenticode-signed (FOREX ROBOTICS K.K.), macOS builds are Developer ID-signed and notarized by Apple, and `SHA256SUMS` for all files is signed with our GPG key (fingerprint `CAF4 1D03 178E CF2B A147  FB68 B6B8 19E0 FA74 F9C3`).
- Each release includes an SBOM (CycloneDX).

### Scope

- FR Security Centre (Windows and macOS desktop app) and its release files.
- Server-side kevward, truthgate and stille-hunter follow the security policies in their own repositories (the same address may be used for reports).
