---
title: "Click（旧ClickDimensions） ― 顧客アプリシークレット悪用を受け基盤を停止"
date: 2026-12-22
region: overseas
tags: [ClickDimensions, 不正アクセス, サービス停止, 認証情報, SaaS, Entra ID, Microsoft 365]
description: "Microsoft Dynamics 365向けマーケティング自動化基盤のClick（旧ClickDimensions）が、不審な活動の調査のためプラットフォームを一時停止し、顧客にEntra ID上のクライアントシークレット削除を求めた。Huntressは2026年12月18日以降、監視下の18テナントで顧客アプリシークレットが不正利用され、Dataverse・Azure Resource Manager・Microsoft Graphのトークン取得や追加シークレット発行が行われたと報告している。"
---

# Click（旧ClickDimensions） ― 顧客アプリシークレット悪用を受け基盤を停止

## 要点

### 影響範囲

- **Click（旧 ClickDimensions）** のマーケティング自動化プラットフォームが、US・EU 等のデータセンターを含め予防的措置として一時オフラインとされた（[ClickDimensions Status（2026年12月21日）](https://status.clickdimensions.com/incidents/ssjkfrq1f1h4)）。
- セキュリティ企業の Huntress は、2026年12月18日以降、同社が監視する **18の Microsoft 365 または Google Workspace テナント** において、ClickDimensions に関連する顧客のアプリケーションシークレットが不正に悪用されているパターンを検知したと報告した（[The Hacker News（2026年12月22日）](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)）。
- 悪用が確認されたテナントでは、Dataverse、Azure Resource Manager、Microsoft Graph 向けのトークン取得が行われたほか、1テナントではアプリ所有者のパスワード認証のみのアカウントが乗っ取られ、3つのアプリに対して計6個の新しいシークレットが追加されていた（同）。

### 今すぐやること

- **オンライン版（Dynamics 365 Online 等）の顧客**：Microsoft Entra ID 上にある Click のアプリ登録（App Registration）に紐づく **クライアントシークレット（パスワード）を直ちに削除する**。Click 側から安全確認の案内があるまで、新しいシークレットの作成・再登録は行わない（[ClickDimensions Status](https://status.clickdimensions.com/incidents/ssjkfrq1f1h4)）。
- **オンプレミス版の顧客**：Click アプリケーションに紐づく **サービスアカウントのパスワードを直ちに変更する**（同）。
- **侵害確認と所有者アカウント保護**：対象アプリのサインイン履歴を調査し、見覚えのないアクセス・権限・追加シークレットがないか確認するとともに、**アプリ所有者（App Owner）アカウントのアクセス見直しと MFA（多要素認証）強制** を徹底する（[The Hacker News](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)）。

## 登場する組織・サービス

- **Click（旧 ClickDimensions）**：Microsoft Dynamics 365 とネイティブに連携するマーケティング自動化・顧客コミュニケーションツールを提供する企業。メール配信、フォーム、ランディングページ、キャンペーン自動化などの機能を提供しており、公式ページでは3,000以上の組織に利用されているとしている（[Click](https://clickdimensions.com/)）。
- **Huntress**：24時間365日体制の SOC を備えたマネージドセキュリティプラットフォームを提供する米国企業。エンドポイントやクラウド ID の脅威検知・対応を手掛けており、今回18テナントでのアプリシークレット悪用を検知・無効化するとともに Click 側へ通報した（[Huntress](https://www.huntress.com/)、[The Hacker News](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)）。

## 根本原因と被害状況

### 事実

- **プラットフォーム停止と顧客への注意喚起**：Click は2026年12月21日 15:53 UTC のステータス更新で、不審な活動の調査・評価のため予防的措置としてプラットフォームを一時的にオフラインにしたと公表した。あわせて、オンライン版顧客には Entra ID 上のクライアントシークレット削除（安全確認まで再登録しないこと）、オンプレミス版顧客にはサービスアカウントパスワードの変更を求めている（[ClickDimensions Status](https://status.clickdimensions.com/incidents/ssjkfrq1f1h4)）。
- **Huntress による観測内容**：Huntress は2026年12月18日以降、複数組織にわたり ClickDimensions 顧客のアプリシークレットが不正利用されていることを確認した。監視対象の18テナント（Microsoft 365 または Google Workspace）で活動が観測され、Huntress は検知した保護対象顧客についてシークレットの無効化を実施した（[The Hacker News](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)）。
- **取得されたトークンと永続化**：攻撃者は盗んだクライアントシークレットで Entra ID にサービスプリンシパルとして認証し、**Dataverse**、**Azure Resource Manager（ARM）**、**Microsoft Graph** 向けのトークンを取得していた。さらに1つのテナントでは、アプリ所有者（パスワードのみで保護されていたアカウント）を乗っ取り、3つのアプリに計6個の新規シークレットを追加していた（同）。
- **観測されたインジケータ（IoC）**：Huntress は以下の送信元ネットワークと User-Agent を公表している（同）。
  - 送信元 IP 帯域：`38.179.74.0/24`、`149.126.93.0/24`、`154.64.155.0/24`
  - User-Agent：`Python-urllib/3.12`、`python-requests/2.34.2`
- **シークレット流出経路について**：本記事執筆時点では、顧客のクライアントシークレットが Click 側の基盤侵害によって流出したのか、あるいは別の経路によるものかは Click から正式に公表されておらず、調査中である（[ClickDimensions Status](https://status.clickdimensions.com/incidents/ssjkfrq1f1h4)）。

### 考察

- 同じタイミングで Ivanti クラウド ITSM でも顧客の Entra ID アプリシークレット悪用が報じられているが、Click の件では送信元 IP 帯域や Python の User-Agent バージョンが異なっており、同一の攻撃者かどうかは現時点で確認されていない。ただし「サードパーティ SaaS 連携に使われる Entra ID アプリのクライアントシークレットを横展開の起点にする」という手口自体は共通している。
- 1テナントで確認された「アプリ所有者のパスワードのみアカウントを乗っ取り、3アプリに6個の新規シークレットを追加する」という動きは、元の Click 連携シークレットが顧客側で削除・ローテーションされた後もアクセスを維持するための明確な永続化手段である。シークレット削除だけで対応を終えると、別アプリや新規シークレット経由で再侵入を許すリスクがある。

## 侵入経路

Huntress の報告内容に基づき、確認された不正アクセスと永続化の経路を整理すると以下の通りである。

```mermaid
flowchart LR
  A[攻撃者<br/>Python-urllib/3.12 等] -->|顧客アプリのクライアントシークレット| B[Microsoft Entra ID<br/>サービスプリンシパル認証]
  B -->|付与済み権限でトークン取得| C[Dataverse / Azure Resource Manager<br/>Microsoft Graph へアクセス]
  B -.->|一部テナントで併発| D[パスワードのみの<br/>アプリ所有者アカウント乗っ取り]
  D --> E[3つのアプリに計6個の<br/>新規シークレットを追加（永続化）]
```

## 構造的要因の考察

- **CRM／業務 SaaS 連携におけるアプリ権限の広さ**：Dynamics 365（Dataverse）とネイティブ連携するマーケティング自動化ツールは、リード・顧客データやメール配信基盤への広範な読み書き権限を要求しやすい。さらに同じアプリや関連サービスプリンシパルに Azure Resource Manager や Microsoft Graph の権限が紐づいている場合、単一のシークレット漏えいがクラウド基盤全体への足掛かりになる。
- **アプリ所有者アカウントの保護不足**：サービスプリンシパル自体の認証には MFA が掛からないため、アプリ登録を管理する「アプリ所有者（App Owner）」の防御が最後の防波堤になる。所有者がパスワードのみで運用されていると、攻撃者に新しいシークレットを量産され、インシデント対応時の無効化をすり抜けられてしまう。

## 対策と検知

1. **即時封じ込め（Click 公式案内）**
   - オンライン版：Entra ID の Click アプリ登録からクライアントシークレットを削除し、Click から安全宣言が出るまで新しいシークレットを登録しない（[ClickDimensions Status](https://status.clickdimensions.com/incidents/ssjkfrq1f1h4)）。
   - オンプレミス版：Click 連携用サービスアカウントのパスワードを変更する（同）。
2. **Entra ID 監査ログ・サインインログの点検**
   - 2026年12月18日以降のサービスプリンシパルサインインログで、以下の IoC に合致するアクセスがないか確認する（[The Hacker News](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)）：
     - IP 帯域：`38.179.74.0/24`、`149.126.93.0/24`、`154.64.155.0/24`
     - User-Agent：`Python-urllib/3.12`、`python-requests/2.34.2`
   - Entra ID の監査ログで、Click 以外のアプリも含めて **新規クライアントシークレットや証明書の追加（Update application – Certificates and secrets management）** が発生していないか確認する。
   - Dataverse、Azure Resource Manager、Microsoft Graph に対する異常な読み出し・変更履歴がないか点検する。
3. **アプリ所有者と非人間IDの統制強化**
   - すべてのエンタープライズアプリおよびアプリ登録の所有者（Owner）を棚卸しし、フィッシング耐性のある MFA を強制する。不要な所有者は削除し、特権ロール管理（PIM 等）の下で運用する。

## 参考リンク

- [ClickDimensions Status: S1 - Service Incident - Service Temporarily Unavailable – Investigating（2026年12月21日）](https://status.clickdimensions.com/incidents/ssjkfrq1f1h4)
- [The Hacker News: ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across 18 Tenants（2026年12月22日）](https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html)
- [Click（旧 ClickDimensions）公式サイト](https://clickdimensions.com/)
- [Huntress 公式サイト](https://www.huntress.com/)
