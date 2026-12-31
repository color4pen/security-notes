---
title: "UniFi OS ― Ubiquitiが認証回避などの脆弱性を修正"
date: 2026-12-31
region: vuln
tags: [UniFi OS, Ubiquiti, CVE-2026-162357, 注意喚起, 認証回避, 認可不備, ネットワーク機器]
description: "Ubiquitiは2026年12月30日、認証なしで悪用され得る認証回避（CVE-2026-162357、CVSS 3.1: 9.0）を含むUniFi OSの脆弱性10件を公表した。CVSSの最大値は9.6で、ルーターやゲートウェイ、録画装置、UniFi OS Serverなどが対象。"
---

# UniFi OS ― Ubiquitiが認証回避などの脆弱性を修正

## 要点

### 影響バージョン

- Dream Machines、Cloud Gatewaysなど多くの機器は6.1.12以前。Express 7、Express、UniFi OS Serverは別のバージョンが対象。

### 今すぐやること

- 機器ごとに指定された修正版のUniFi OSへ更新する。

## 登場する組織・サービス

- **UniFi OS（Ubiquiti）**：Ubiquitiが提供する、UniFiのネットワーク機器などを管理するためのOS。Dream MachineやCloudKeyなどのUniFiコンソールに組み込まれており、利用者は無線アクセスポイント、スイッチ、カメラなどを追加して管理する。Windows、macOS、Linux上で自分で運用できるUniFi OS Serverもある（[Ubiquiti: How to Set Up UniFi](https://help.ui.com/hc/en-us/articles/4416276882327-How-to-Set-Up-UniFi)、[Ubiquiti: Self-Hosting UniFi](https://help.ui.com/hc/en-us/articles/34210126298775-Self-Hosting-UniFi)）。

## 何が起きているか

**事実（Ubiquiti）**

- Ubiquitiは2026年12月30日、Security Advisory Bulletin 075を公開し、UniFi OSの脆弱性10件（CVE-2026-162355〜CVE-2026-162364）を公表した（[Ubiquiti Security Advisory Bulletin 075](https://community.ui.com/releases/Security-Advisory-Bulletin-075/b532d872-07a2-4281-aa7a-c276010e5ee6)）。
- CVE-2026-162357（CVSS 3.1: **9.0**）はセッション分離の脆弱性。ネットワークにアクセスできる攻撃者が、特定の条件下で認証を回避し、対象機器へ不正にアクセスできる可能性がある。CVSSベクトルでは、必要な権限はなし、攻撃条件の複雑さは高とされている（同、[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-162357)）。
- CVE-2026-162355（ファイル名やパスの制御の不備）とCVE-2026-162356（認可の欠如）は、どちらもCVSS 3.1が **9.6**。低い権限でネットワークにアクセスできる攻撃者が機微な情報を取得し、その情報を使って外部ディレクトリーのユーザーアカウントを不正に変更できる可能性がある（[Ubiquiti Security Advisory Bulletin 075](https://community.ui.com/releases/Security-Advisory-Bulletin-075/b532d872-07a2-4281-aa7a-c276010e5ee6)）。
- 残る脆弱性には、ローカルでの権限昇格、ユーザーアカウントやDirectory設定の不正な変更、認証済みユーザーによるSQLインジェクションなどがある。また、CVE-2026-162362では、高い権限でローカルにアクセスできる攻撃者が、工場出荷時へのリセットやファームウェア復旧の後も特権アクセスを維持できる可能性がある（同）。

## 影響を受ける製品・バージョン

**事実（Ubiquiti）**

| 製品 | 勧告に記載された影響バージョン | 修正版 |
| --- | --- | --- |
| Cloud Keys、Network Video Recorders、Enterprise Network Video Recorders、Network Attached Storage、Enterprise Network Attached Storage、Dream Machines、Dream Routers、Dream Wall、Cloud Gateways、Enterprise Firewalls | 6.1.12以前 | 6.1.13以降 |
| Express 7 | 5.2.17以前 | 5.2.18以降 |
| Express | 4.0.26以前（CVE-2026-162357のみ） | 4.0.28以降 |
| UniFi OS Server | 6.0.24以前 | 6.0.27以降 |

- 出典は[Ubiquiti Security Advisory Bulletin 075](https://community.ui.com/releases/Security-Advisory-Bulletin-075/b532d872-07a2-4281-aa7a-c276010e5ee6)。CVE-2026-162362の対象一覧には、UniFi OS Serverは含まれていない（同）。

## 修正版・回避策

**事実（Ubiquiti）**

- Ubiquitiが対策として案内しているのは、上表の修正版以降への更新である（[Ubiquiti Security Advisory Bulletin 075](https://community.ui.com/releases/Security-Advisory-Bulletin-075/b532d872-07a2-4281-aa7a-c276010e5ee6)）。
- 同勧告には、更新以外の回避策は記載されていない（同）。

## 今すぐやること

1. 運用しているUniFiコンソール、ゲートウェイ、ルーター、録画装置、NASと、自社運用のUniFi OS Serverを洗い出し、UniFi OSのバージョンを確認する。
2. 上表に従って、それぞれの製品に対応する修正版へ更新する。
3. 更新後、UniFi OSのバージョンが修正版以降になったことを確認する。
4. 不審な挙動があった場合は、UniFiおよび連携している外部ディレクトリーのユーザーアカウント、権限、Directory設定に、見覚えのない変更がないかを確認する。

## 考察

- UniFi OSは、ネットワーク機器だけでなく、録画装置やNASにも使われている。ネットワーク管理者がルーターを更新しても、別の担当者が管理する録画装置やNASが残ることが考えられるため、対象機器の種類ごとに確認したい。
- 認証回避の脆弱性は、悪用に特定の条件があるとされているが、権限を持たない攻撃者が機器へアクセスできる可能性がある。更新済みであることが確認できるまでは、管理画面へ接続できるネットワークを管理者用の範囲に限っておくのが望ましい。
- 外部ディレクトリーのユーザーアカウントに影響し得る脆弱性も含まれるため、UniFiを社内のディレクトリーと連携している環境は、優先して更新したい。

## 参考リンク

- [Ubiquiti: Security Advisory Bulletin 075](https://community.ui.com/releases/Security-Advisory-Bulletin-075/b532d872-07a2-4281-aa7a-c276010e5ee6)
- [NVD: CVE-2026-162355](https://nvd.nist.gov/vuln/detail/CVE-2026-162355)
- [NVD: CVE-2026-162356](https://nvd.nist.gov/vuln/detail/CVE-2026-162356)
- [NVD: CVE-2026-162357](https://nvd.nist.gov/vuln/detail/CVE-2026-162357)
- [Ubiquiti: How to Set Up UniFi](https://help.ui.com/hc/en-us/articles/4416276882327-How-to-Set-Up-UniFi)
- [Ubiquiti: Self-Hosting UniFi](https://help.ui.com/hc/en-us/articles/34210126298775-Self-Hosting-UniFi)
