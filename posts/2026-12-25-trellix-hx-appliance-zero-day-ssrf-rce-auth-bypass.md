---
title: "Trellix HX ― ゼロデイ脆弱性の悪用を確認、認証不要でコマンド実行のおそれ"
date: 2026-12-25
region: overseas
tags: [Trellix HX, 悪用確認, ゼロデイ, 認証回避, SSRF, RCE, セキュリティアプライアンス, CVE-2026-13403]
description: "Trellixのエンドポイントセキュリティ管理アプライアンス「Trellix HX」で、認証不要で任意コマンド実行が可能なSSRF脆弱性（CVE-2026-13403、CVSS 4.0: 10.0）を含む計3件の深刻な脆弱性（CVE-2026-107101、CVE-2026-107105、いずれもCVSS 4.0: 9.2）のゼロデイ悪用が確認され、EUの既知悪用脆弱性カタログ（EU KEV）に登録された。インターネットに露出したHX-DMZやエージェント向けWebサービスが標的となり、Trellixは自動ホットフィックスとSecurity Content 999.108／999.110系（Managed Defense向けは999.208／999.210系）を配信するとともに、侵害痕跡がある場合のPKI鍵ローテーションとエージェント再展開を求めている。"
---

# Trellix HX ― ゼロデイ脆弱性の悪用を確認、認証不要でコマンド実行のおそれ

## 要点

### 影響バージョン

- **対象製品**：**Trellix HX Console 10.0.5 およびそれ以前の全バージョン**（HX Primary 5.3.0〜5.3.3・10.0.1〜10.0.5、HX-DMZ 10.0.4〜10.0.5）。他の Trellix 製品はこれら3件の CVE の影響を受けない（[Trellix Security Advisory](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)、[NVD CVE-2026-13403](https://nvd.nist.gov/vuln/detail/CVE-2026-13403)）。
- **悪用状況**：2026年12月5日に Trellix Threat Research が少数の顧客環境でのゼロデイ悪用を確認。オランダ国家サイバーセキュリティセンター（NCSC-NL）も信頼できる情報源から悪用を確認したと公表し、3件すべてが12月16日に **EU KEV**（EUVD-2026-155649／155651／155652）へ登録された（[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)、[NCSC-NL](https://advisories.ncsc.nl/2026/ncsc-2026-0568.html)、[The Hacker News](https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html)）。

### 今すぐやること

- **HX-DMZ アプライアンス**：直ちにネットワークから切り離し、最新の **10.0.x HX-DMZ Hotfix 1（必須）** および Security Content **999.110／999.210 以上**を適用する（[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)）。
- **HX Primary アプライアンス**：Security Content が最新（10.0.1〜10.0.5・5.3.3 は **999.108／999.208 以上**、5.3.0〜5.3.2 は **999.109／999.209 以上**）になっているか確認する。未適用なら手動ホットフィックス（10.0.5 では HF 22・HF 24・HF 25）を適用する（同）。
- **侵害痕跡（IOC）の調査**：Trellix から公式 IOC を入手して過去の悪用痕跡を確認する。**侵害されたアプライアンス上での検査は信用できない**ため、Trellix 提供の検査手段かオフラインのディスクイメージで調査し、再起動後にクリーンであることを確認する（同）。
- **侵害が確認された場合**：**PKI 鍵をローテーションし、管理下エージェントを再展開**する（同）。
- **公開面の縮小**：コントローラーへの直接のインターネットアクセスを制限し、WebUI／SSH は信頼できる IP 範囲のみに限定、**管理ポート 3000** を遮断する。エージェントがインターネット経由で接続する必要がある場合は、プロキシで `/femex/` パスなどエージェント通信以外のパスをブロックする（同）。

## 登場する組織・サービス

- **Trellix（Musarubra US LLC）**：企業向けのエンドポイント保護・XDR・脅威検知製品を提供するセキュリティベンダー。**Trellix HX** はエンドポイントエージェントを統括するセキュリティ管理アプライアンス（HX Primary／HX-DMZ）で、今回は同製品で3件の深刻な脆弱性とゼロデイ悪用を公表した（[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)、[Trellix Endpoint Security](https://www.trellix.com/products/endpoint-security/)）。
- **NCSC-NL（オランダ国家サイバーセキュリティセンター）**：オランダ政府のサイバーセキュリティ機関。12月15日にアドバイザリ NCSC-2026-0568 を公開し、Trellix HX の3件の脆弱性が実際に悪用されているとして注意喚起した（[NCSC-NL](https://advisories.ncsc.nl/2026/ncsc-2026-0568.html)）。

## 概要

- Trellix HX アプライアンス（10.0.5 以下）で、認証不要で任意コマンド実行が可能な SSRF（CVE-2026-13403、CVSS 4.0: 10.0）と、2件の認証・認可回避（CVE-2026-107101、CVE-2026-107105、いずれも CVSS 4.0: 9.2）のゼロデイ悪用が確認された（[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)、[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13403)）。
- 悪用にはインターネットに露出した HX コントローラーのエージェント向け Web サービスへの到達が必要であり、攻撃者は認証なしでアプライアンスの制御権を奪える（[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)）。
- Trellix はオンラインの HX アプライアンスへ自動ホットフィックスを配信し、HX Host Remediation Module を無効化・アンインストールする措置を講じたほか、HX-DMZ 向けの必須ホットフィックスと検知用 Security Content を公開した（同）。

## 何が起きたか（時系列）

| 日付（2026年） | 出来事 | 出典 |
| --- | --- | --- |
| 12-05 | 少数の顧客からの報告を受け、Trellix Threat Research が Trellix HX アプライアンスに対するゼロデイ悪用を確認 | [Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/) |
| 12-07 | 手動適用用の Hotfix 22 を公開。Trellix 自社の内部 HX 基盤にもパッチを適用 | [Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/) |
| 12-08 | 顧客向けに Security Notification Service（SNS）通知を発出し、CSM を通じた個別連絡を開始 | [Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/) |
| 12-12 | オンラインの HX アプライアンスへ Hotfix 25（5.3.x HF2／10.0.x HF3）を自動配信。同更新により HX Host Remediation Module を無効化・アンインストール（再起動不要） | [Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/) |
| 12-13 | 導入・強化ガイドを顧客へ送付し、要望に応じた IOC 提供を開始 | [Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/) |
| 12-14 | CVE-2026-13403・CVE-2026-107105・CVE-2026-107101 の3件を公表。Security Content 999.108／999.208 を配信 | [Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)、[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13403) |
| 12-15 | NCSC-NL がアドバイザリ NCSC-2026-0568 を公開し、信頼できる情報源から悪用を確認と警告 | [NCSC-NL](https://advisories.ncsc.nl/2026/ncsc-2026-0568.html) |
| 12-16 | Trellix が HX-DMZ 向けの重要サービスホットフィックス（HX-DHX 10.0.5）および Security Content 999.110／999.210、更新版 IOC を公開。同日3件の CVE が EU KEV に登録 | [Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)、[The Hacker News](https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html) |

## 技術的な問題点（根本原因）

**事実（NVD の Trellix PSIRT 登録情報および NCSC-NL による）**

| CVE | CVSS 4.0 | CWE | 概要 |
| --- | --- | --- | --- |
| **CVE-2026-13403** | **10.0（Critical）** | CWE-918（SSRF） | HX Console 10.0.5（および以前）が公開している **PDF 生成エンドポイント**に認証なしでアクセスでき、任意のコードを含むクエリパラメータを渡すことで SSRF を引き起こし、サーバー上で任意のコマンドを実行できる（[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-13403)）。 |
| **CVE-2026-107105** | **9.2（Critical）** | CWE-288（代替経路による認証回避） | 細工したデータを HX Console に送ることでアプリケーション全体の認可制御を回避でき、**セキュリティコンテンツ更新ディレクトリへ制限なく任意ファイルをアップロード**できる（[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107105)）。 |
| **CVE-2026-107101** | **9.2（Critical）** | CWE-290（なりすましによる認証回避） | **Host ヘッダーインジェクション**の不適切な処理により認証を回避でき、保護された情報へアクセスできる（[NVD](https://nvd.nist.gov/vuln/detail/CVE-2026-107101)）。 |

## 攻撃・侵入経路

```mermaid
flowchart LR
  A[未認証の攻撃者<br/>インターネット経由] -->|エージェント向けWebサービス／<br/>露出したHX-DMZへ到達| B[Trellix HX Console / HX-DMZ]
  B -->|CVE-2026-13403<br/>PDF生成エンドポイントへのSSRF| C[認証不要で任意コマンド実行]
  B -->|CVE-2026-107105<br/>認可回避| D[セキュリティコンテンツ更新ディレクトリへ<br/>任意ファイルアップロード]
  B -->|CVE-2026-107101<br/>Hostヘッダーインジェクション| E[認証回避で保護情報を取得]
  C --> F[アプライアンス完全掌握・永続化<br/>PKI鍵や管理下エージェントへの波及リスク]
  D --> F
```

**事実**：Trellix によれば、悪用には HX コントローラーのエージェント向け Web サービスへのネットワーク到達が必要であり、通常はアプライアンスがインターネットに公開されている環境でリスクが高い。オフライン環境や厳格に分離された社内ネットワークでは露出リスクは大きく下がるが、すべての構成でのパッチ適用が推奨されている（[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)）。また Trellix が「侵害されたアプライアンス上での検査は信頼できない」「侵害痕跡があれば PKI 鍵のローテーションとエージェント再展開が必要」と明記していることから、攻撃者がアプライアンス上で検知を妨害する改ざんや、基盤の信頼の起点（PKI）に及ぶ権限奪取を行える深刻さがうかがえる（同）。

## なぜ防げなかったか・構造的要因の考察

- **エージェント収容口と管理機能の境界の曖昧さ**：社外端末（テレワーク等）からエンドポイントエージェントを収容するため、HX-DMZ やエージェント向け VIP はインターネットへ露出せざるを得ないケースが多い。そこに `/femex/` などの非エージェント用パスや PDF 生成エンドポイントが同じ到達面に混在していたことで、未認証の外部攻撃者に管理系機能への入り口を与えてしまった。
- **「守る側の管理基盤」が狙われる非対称性**：エンドポイントセキュリティの管理サーバーは、全社端末と信頼関係（PKI）を結び、セキュリティコンテンツを配布する立場にある。CVE-2026-107105 のように更新ディレクトリへ任意ファイルを置けたり、CVE-2026-13403 でコマンド実行を許したりすると、単一サーバーの侵害にとどまらず、組織全体のエンドポイント統制基盤の信頼が揺らぐ。
- **アプライアンス内部の可視性不足**：専用アプライアンスは運用者が自由に EDR や監査ツールを入れにくく、侵害後のオンボックス検査自体が改ざんされる恐れがある（Trellix 自身もオフラインディスクイメージでの確認を案内している）。そのため、事前段階での徹底したネットワーク分離とプロキシによるパス制限が不可欠になる。

## 運用者向けの具体的な対策と検知ポイント

1. **適用バージョンの確認**（[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)）

| アプライアンス種別・バージョン | 必要な Security Content | 手動ホットフィックス代替 |
| --- | --- | --- |
| HX Primary 10.0.5 | 999.108／999.208 以上 | HF 22、HF 24、HF 25 を適用 |
| HX Primary 10.0.1〜10.0.4、5.3.3 | 999.108／999.208 以上 | 左記 Security Content 適用 |
| HX Primary 5.3.0〜5.3.2 | 999.109／999.209 以上 | 左記 Security Content 適用 |
| HX-DMZ 10.0.4〜10.0.5 | 999.110／999.210 以上 | **10.0.x HX-DMZ Hotfix 1（必須）** |

2. **ネットワークアーキテクチャの強化**（[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)、[NCSC-NL](https://advisories.ncsc.nl/2026/ncsc-2026-0568.html)）
   - 管理インターフェースと関連エンドポイントを独立した管理ネットワークに分離し、インターネットからの直接到達を遮断する。
   - 外部エージェント接続が必須の場合は、リバースプロキシ等でリクエストを検査し、`/femex/` パスなどエージェント通信以外のパスを明示的にブロックする。
   - WebUI・SSH は信頼できる IP アドレス範囲のみに制限し、**管理ポート 3000** へのアクセスを閉じる。
3. **侵害調査と復旧手順**（[Trellix](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)）
   - Trellix サポートから最新の公式 IOC を取得し、アプライアンス上ではなく Trellix 提供の検証手段またはオフラインディスクイメージで過去の悪用痕跡を調査する。
   - 侵害の証拠が見つかった場合は、パッチ適用だけで済ませず、**PKI 鍵のローテーション**と**全エージェントの再展開**を実施し、再起動後にクリーン状態を確認する。

## 参考リンク

- [Trellix — Security Update for Trellix HX Appliances（2026年12月14日初出、12月16日更新）](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)
- [NCSC-NL — Security Advisory NCSC-2026-0568: Kwetsbaarheden verholpen in Trellix HX Console（2026年12月15日）](https://advisories.ncsc.nl/2026/ncsc-2026-0568.html)
- [NVD — CVE-2026-13403](https://nvd.nist.gov/vuln/detail/CVE-2026-13403)
- [NVD — CVE-2026-107105](https://nvd.nist.gov/vuln/detail/CVE-2026-107105)
- [NVD — CVE-2026-107101](https://nvd.nist.gov/vuln/detail/CVE-2026-107101)
- [The Hacker News — Attackers Exploit 3 Critical Trellix HX Flaws, Including a CVSS 10.0 Command Execution Flaw（2026年12月24日）](https://thehackernews.com/2026/12/attackers-exploit-3-critical-trellix-hx.html)
