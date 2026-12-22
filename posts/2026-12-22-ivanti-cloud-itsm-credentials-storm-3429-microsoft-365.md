---
title: "Ivanti クラウドITSM ― 連携用認証情報が侵害されMicrosoft 365へ不正アクセス"
date: 2026-12-22
region: overseas
tags: [Ivanti, Storm-3429, 不正アクセス, サービス停止, 認証情報, SaaS, Entra ID, Microsoft 365]
description: "Ivantiがクラウド版ITSMサービスを全面停止した。顧客が連携用に共有していた認証情報データベースへ不正アクセスがあり、盗まれたEntra IDアプリのクライアントシークレット等が一部顧客のMicrosoft 365環境へのサインインとMicrosoft Graph経由の情報探索に悪用された。MicrosoftはAI支援型キャンペーン「Storm-3429」による活動と関連付け、シークレットの即時ローテーションを呼びかけている。"
---

# Ivanti クラウドITSM ― 連携用認証情報が侵害されMicrosoft 365へ不正アクセス

## 要点

### 影響範囲

- **Ivanti のクラウドホスト型 IT サービス管理（ITSM）環境**が全面的に停止された（[Nomios UK（2026年12月21日）](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)、[The Hacker News（2026年12月21日）](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html)）。
- 攻撃者が **顧客からプラットフォームに共有されていた連携用認証情報のデータベースにアクセス** したことを Ivanti が確認している。盗まれた認証情報は、少数の顧客環境（Microsoft 365 / Microsoft Entra ID 連携アプリ等）に対する不正サインインと Microsoft Graph 経由の偵察・メールボックス検索等に悪用された（[Nomios UK](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)、[Obsidian Security（2026年12月21日）](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants)、[The Hacker News（2026年12月22日）](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)）。
- Ivanti は本件について、ゼロデイ脆弱性の悪用を示す証拠は現時点でなく、正当な製品機能を悪用する AI 支援型の自動化ツール（ARTEX を含む）による攻撃と評価している（[Nomios UK](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)、[The Hacker News（2026年12月22日）](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)）。

### 今すぐやること

- **Ivanti クラウド ITSM に登録・共有しているすべての連携用認証情報（Entra ID アプリのクライアントシークレット、OAuth シークレット、API キー、サービスアカウントパスワード、証明書秘密鍵等）を直ちにローテーションまたは無効化する**。侵害の痕跡が見つからない環境でも実施が推奨されている（[Obsidian Security](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants)、[The Hacker News（2026年12月22日）](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)）。
- 優先順位を付ける場合は、Ivanti の推奨どおり **メール・コラボレーション基盤（Exchange Online / Microsoft Graph / Gmail / Teams 等）** と **ID・アクセス管理基盤（Entra ID / ADFS / SAML / OIDC / LDAP 等）** から着手する（[The Hacker News（2026年12月22日）](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)）。
- **Microsoft Entra ID のサービスプリンシパルサインインログ（`AADServicePrincipalSignInLogs`）** を点検し、通常 Ivanti が使用しない IP 範囲（後述の公開 IoC や ASN `132203` 等）からのアクセスや、アプリへの不正なシークレット追加がないか確認する（[Nomios UK](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)、[Obsidian Security](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants)）。

## 登場する組織・サービス

- **Ivanti / Ivanti Neurons for ITSM**：エンタープライズ向けに IT サービス管理（ITSM）や自律型エンドポイント管理などを統合したクラウドプラットフォーム「Ivanti Neurons」を提供する米国企業。ITSM 製品はメールからのチケット自動起票やワークフロー自動化のため、顧客の Microsoft 365 やディレクトリ等と連携する（[Ivanti Neurons for ITSM](https://www.ivanti.com/products/ivanti-neurons-itsm)、[Obsidian Security](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants)）。
- **Microsoft Threat Intelligence / Storm-3429**：Microsoft の脅威インテリジェンスチーム。2026年12月19日以降に Entra ID テナント上の Ivanti サービスプリンシパルおよびアプリ連携を標的にした AI 支援型キャンペーンを **Storm-3429** として追跡している（[The Hacker News（2026年12月22日）](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)）。
- **Nomios UK**：欧州を中心にサイバーセキュリティおよびネットワーク基盤の設計・運用・マネージドサービスを提供する企業。同社の Cyber Defence Operations Centre（CDOC）が2026年12月20日 01:38 UTC 頃から Ivanti 連携資格情報の悪用を検知し、SOC アドバイザリを公表した（[About us | Nomios UK](https://www.nomios.co.uk/about-us/)、[Nomios UK](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)）。
- **Obsidian Security**：サードパーティ SaaS 連携や AI エージェントのアクセス保護・防御を提供するセキュリティ企業。同社の脅威リサーチチームが2026年12月20日に複数顧客テナントでの不正サインインを観測し、詳細な IoC とタイムラインを公開した（[Obsidian Security](https://www.obsidiansecurity.com/)、[Obsidian Security Incident Watch](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants)）。

## 根本原因と攻撃の流れ

### 事実

- **インシデントの経緯**：Ivanti の顧客向けアドバイザリおよびステータス更新によれば、最初の不審な活動は2026年12月17日（木）に WAZ リージョン環境で確認された。12月18日（金）に VPN 等を停止して WAZ へのアクセスを遮断し、12月19日（土）にグローバルで環境をロックしたが、12月20日（日）には他の環境にも不審な活動（香港・中国・シンガポール等からのログイン）が波及したため、12月20日 03:22 UTC にクラウド ITSM サービス全体を予防的に停止した（[Nomios UK](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)、[The Hacker News（2026年12月21日）](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html)）。
- **認証情報データベースへのアクセス**：Ivanti は、顧客が ITSM プラットフォームに共有していた連携用認証情報データベースへ攻撃者がアクセスしたことを確認し、盗まれた認証情報が少数の顧客環境で使われたとの報告を受けている。ただし実際に顧客データが持ち出されたかについては調査中としている（[Nomios UK](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)、[The Hacker News（2026年12月21日）](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html)）。
- **顧客テナントでの悪用観測（Obsidian Security / Nomios UK）**：
  - Obsidian Security は2026年12月20日 01:36:28〜01:37:27 UTC の約1分間に、顧客3組織の Ivanti 関連 Entra ID アプリに対するクライアントシークレットを用いた非対話サインイン（トークン発行成功）を観測した。4組織目でも同一分内にエラー `7000215`（無効なクライアントシークレット）で失敗した試行が確認された（[Obsidian Security](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants)）。
  - 送信元は ASN `132203`（Aceville / Tencent Cloud）配下の9つの IP アドレスで、User-Agent はすべて `python-requests/2.31.0` であった。約17時間後にも Ivanti 公開 IoC に含まれる `101.32.207.229` から同一3アプリへ再アクセスがあったが、通知を受けてアプリを無効化済みだったためエラー `7000112`（アプリ無効）で拒否された（同）。
  - Nomios UK も12月20日 01:38 UTC 頃から、Ivanti ITSM 連携に紐づく Entra アプリの認証情報を使ったサインインの成功・失敗と、それに続く Microsoft Graph へのディレクトリ情報等の照会を確認している（[Nomios UK](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)）。
- **Microsoft の分析（Storm-3429）**：Microsoft は2026年12月21日、12月19日以降の Ivanti サービスプリンシパル・アプリ連携を狙った活動を AI 支援型キャンペーン **Storm-3429** と関連付けた。エージェント型の攻撃フレームワーク（agentic offensive framework: AOF）を用いて、盗んだアプリ認証情報から Microsoft Graph へのアクセス、偵察、メールボックス検索、永続化を行っていたとしている（[The Hacker News（2026年12月22日）](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)）。

### 考察

- Obsidian Security が観測した「約1分間で複数組織のアプリへ9 IP から同時並行的にクライアントシークレット認証を試行し、成功した先へ17時間後に再訪する」という挙動は、人間による手動操作ではなく、窃取したシークレット一覧を自動検証・選別するスクリプトまたは AI エージェント型ツール（Ivanti が言及した ARTEX や Microsoft が指摘した AOF）の特性とよく一致する。
- Ivanti クラウド側の初期侵入経路や「正当な製品機能の悪用」の具体的な手口は公表されていないが、顧客ごとに登録された外部連携シークレットがクラウド側データベースから読み出され得た時点で、攻撃の被害半径は単一 SaaS の停止にとどまらず、顧客自身の Microsoft 365 やディレクトリ基盤へ一気に広がっている。

## 侵入経路

Ivanti、Nomios UK、Obsidian Security、Microsoft の公表情報に基づき、クラウド ITSM から顧客 Microsoft 365 テナントへ至る侵入経路を整理すると以下の通りである。

```mermaid
flowchart LR
  A[攻撃者 / Storm-3429<br/>AI支援型自動化ツール] -->|正当機能の悪用<br/>ゼロデイ未確認| B[Ivanti クラウドITSM<br/>連携用認証情報DB]
  B -->|クライアントシークレット等を窃取| C[ASN 132203等から自動検証<br/>python-requests/2.31.0]
  C -->|非対話サインイン<br/>ユーザーMFA不要| D[顧客のMicrosoft Entra ID<br/>サービスプリンシパル]
  D -->|付与済みアプリ権限<br/>例: Mail.ReadWrite| E[Microsoft Graph経由で<br/>メール検索・ディレクトリ偵察・永続化]
```

## 構造的要因の考察

- **非人間ID（NHI / サービスプリンシパル）による MFA バイパス構造**：SaaS 間のバックエンド連携は人間の対話ログインを伴わないため、Entra ID のクライアントシークレットが1つ漏えいするだけで、パスワード変更やユーザー向け MFA を一切通過せずに正規アプリとしてトークンを取得できてしまう。
- **過剰権限（`Mail.ReadWrite` のテナント全体適用など）による被害拡大**：Obsidian Security が指摘する通り、メールからチケットを自動生成する ITSM 連携では Microsoft Graph の `Mail.ReadWrite` アプリケーション権限が付与されることが多い。Exchange Online 側で対象メールボックスを限定（Application Access Policy / RBAC for Applications）していない場合、ヘルプデスク専用アドレスだけでなく **テナント内の全従業員のメールボックス** が読み書き可能になってしまう。
- **単一 SaaS への「鍵の集中保管」リスク**：ITSM ツールは業務のハブとなる性質上、メール・ID 基盤・GitHub・Jira・SAP・Salesforce・CMDB・WinRM など多岐にわたる外部システムの認証情報を一括保持する。Ivanti がローテーション対象として約30カテゴリもの連携先を挙げた事実は、ITSM が組織横断の「認証情報の金庫」になりやすい構造を浮き彫りにしている。

## 対策と検知

1. **認証情報の即時ローテーションと一時無効化**
   - Ivanti クラウド ITSM に登録したすべてのアプリシークレット、API キー、サービスアカウントパスワード、証明書秘密鍵をローテーションする。当面利用できない連携アプリは Entra ID 側で無効化またはシークレット削除を行う（[Obsidian Security](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants)）。
   - 優先順位は、①メール・コラボレーション（Exchange Online、Microsoft Graph、Gmail、Teams 等）、②ID・認証基盤（Entra ID、ADFS/SAML、OIDC、LDAP 等）、③開発・業務 SaaS（GitHub、Azure DevOps、Jira、Salesforce、SAP 等）の順とする（[The Hacker News（2026年12月22日）](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)）。
2. **Entra ID ログによる侵害確認（スレットハンティング）**
   - `AADServicePrincipalSignInLogs` を過去30日分のベースラインと比較し、以下を確認する（[Nomios UK](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)、[Obsidian Security](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants)）：
     - 見慣れない IP アドレス・国（ASN `132203` 等）からのサービスプリンシパルサインイン
     - User-Agent `python-requests/2.31.0` を伴うサインイン
     - エラーコード `7000215`（無効なクライアントシークレット）の連続発生、およびその直後の認証成功
     - Entra ID 監査ログにおける、アプリ登録／サービスプリンシパルへの見覚えのないシークレットや証明書の追加（永続化）
3. **公開されている侵害兆候（IoC）**
   - Ivanti が公表した不審な送信元 IP アドレス（[Nomios UK](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)）：
     - `43.135.41.35`、`43.135.19.148`、`43.129.162.44`、`43.135.87.132`、`43.135.15.21`
     - `43.132.198.185`、`43.132.192.10`、`101.32.202.214`、`124.156.107.54`、`43.159.193.195`
     - `129.226.67.248`、`150.109.104.46`、`101.32.207.229`
   - なお Nomios UK は上記以外の追加インフラも観測しており、IP 一致のみに依存せずアプリの挙動・Microsoft Graph 呼び出しログと突き合わせる必要がある（同）。
4. **再連携時の恒久対策（権限最小化）**
   - メール連携に `Mail.ReadWrite` 等を使う場合は、Exchange Online の RBAC for Applications 等でアクセス可能なメールボックスをヘルプデスク専用アカウントのみに厳格に限定する。
   - 可能な連携では静的クライアントシークレットではなく、ワークロード ID の条件付きアクセスや IP 制限を併用する。

## 参考リンク

- [Nomios UK: Ivanti ITSM incident: Nomios SOC findings and guidance（2026年12月21日）](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)
- [Obsidian Security: Ivanti Integration: Suspicious Client Secret Sign-Ins In Multiple Customer Tenants（2026年12月21日）](https://www.obsidiansecurity.com/incident-watch/ivanti-integration-suspicious-client-secret-sign-ins-in-multiple-customer-tenants)
- [The Hacker News: Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access Microsoft 365（2026年12月21日）](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html)
- [The Hacker News: Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429 Campaign（2026年12月22日）](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)
- [Ivanti: Modern IT Service Management Software（Ivanti Neurons for ITSM）](https://www.ivanti.com/products/ivanti-neurons-itsm)
- [Nomios UK: About us](https://www.nomios.co.uk/about-us/)
- [Obsidian Security](https://www.obsidiansecurity.com/)
