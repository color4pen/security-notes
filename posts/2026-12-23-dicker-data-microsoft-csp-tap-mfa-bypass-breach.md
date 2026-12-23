---
title: "Dicker Data ― Microsoft CSP管理環境への侵入で顧客テナントに不正アクセス"
date: 2026-12-23
region: overseas
tags: [Dicker Data, 不正アクセス, 認証情報, 認証回避, クラウド, Microsoft 365, Entra ID, MSP]
description: "オーストラリア最大手のITディストリビューターDicker Dataが、2026年12月19日〜20日にMicrosoft Cloud Solution Provider（CSP）管理環境へ不正侵入され、53パートナーが管理する62のMicrosoftテナントが標的となったことを公表した。攻撃者は窃取した認証情報とMicrosoft Entra IDのTemporary Access Pass（TAP）を使ってMFAを回避し、委任管理権限（GDAP）経由で複数テナントに不正アクセスした。"
---

# Dicker Data ― Microsoft CSP管理環境への侵入で顧客テナントに不正アクセス

## 要点

### 影響範囲

- **Dicker Data** がオーストラリアおよびニュージーランドで提供する **Microsoft Cloud Solution Provider（CSP）管理環境** が2026年12月19日〜20日に不正アクセスを受けた（[Dicker Data 公式発表（2026年12月21日）](https://www.dickerdata.com.au/blog/cyber-security-incident-update)）。
- **53社のパートナーが管理する62の Microsoft テナント** が標的となり、そのうち複数のテナントで不正アクセスが確認された。現時点でデータの窃取・消失の証拠は確認されていない（同）。
- Dicker Data の社内システム、課金プラットフォーム、Web サイトへのアクセスは確認されていない。影響を受けたすべてのパートナーには同社から直接連絡済みとしている（同）。

### 今すぐやること

- **対象テナントの不正アカウント・権限変更の確認**：Dicker Data の CSP を利用するパートナーおよび顧客は、2026年12月19日〜20日を中心に、見覚えのないユーザーアカウントの作成、管理者ロールの追加・変更、未承認のアプリ登録やエンタープライズアプリケーションの追加がないか監査する（[Dicker Data 公式発表](https://www.dickerdata.com.au/blog/cyber-security-incident-update)）。
- **独立した永続化経路の排除**：攻撃者は Dicker Data を経由せずに再侵入できる追加管理者アカウントやアプリ登録を作成した可能性があるため、Dicker Data 側の遮断完了後も各テナント側で調査・削除を行う必要がある（同）。
- **IoC によるログ検索と MFA・条件付きアクセス強化**：Entra ID／Microsoft 365 のサインイン・監査ログで、不審なパスワードリセット、MFA 設定変更、および後述のユーザー名パターン・送信元 IP 帯域・Azure CLI 利用履歴を確認する。あわせて全アカウントへの MFA 適用と信頼できない場所からのサインイン制限を実施する（同、[BleepingComputer（2026年12月22日）](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)）。

## 登場する組織・サービス

- **Dicker Data**：1978年創業、オーストラリア証券取引所（ASX: DDR）に上場するオーストラリア大手の IT ディストリビューター。ハードウェア、ソフトウェアライセンス、クラウドソリューションをオーストラリア・ニュージーランドの12,000社以上のリセラー・MSP パートナーへ卸売りしており、Microsoft のクラウドサービスを再販・管理する CSP 事業者でもある（[Dicker Data About Us](https://www.dickerdata.com.au/about-us)、[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)）。
- **Microsoft Cloud Solution Provider（CSP）および GDAP**：パートナー企業が顧客の Microsoft 365 や Azure テナントのライセンス供給・運用支援を行うためのプログラムと、その委任管理権限の仕組み（Granular Delegated Admin Privileges）。パートナー側の管理環境が侵害されると、GDAP で委任された下流の顧客テナントへ影響が波及しうる（[Dicker Data 公式発表](https://www.dickerdata.com.au/blog/cyber-security-incident-update)）。

## 根本原因と被害状況

### 事実

- **侵入と MFA 回避の手口**：2026年12月19日〜20日、攻撃者は窃取した認証情報を使って Dicker Data の Microsoft CSP 管理環境へサインインした。その際、テナント全体で強制されていた MFA（多要素認証）を回避するため、Microsoft Entra ID の正規サインイン機能である **Temporary Access Pass（TAP：一時アクセスパス）** を悪用した（[Dicker Data 公式発表](https://www.dickerdata.com.au/blog/cyber-security-incident-update)）。
- **委任管理権限の悪用**：攻撃者は CSP 管理環境から下流テナントへの委任管理アクセスを使い、標的とした62テナント（53パートナー管理）のうち複数テナントにおいて、**新規ユーザーアカウントの作成、管理者権限の付与、既存ユーザーのパスワードリセット** を行った（同）。
- **公表された IoC（侵害指標）**：BleepingComputer によると、Dicker Data がパートナー向けに共有した確認ガイドには、本件の調査で特定された以下の IoC が記載されている（[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)）。
  - 作成されたユーザー名の傾向：`zz`、`zed`、`gdapops` で始まり、通常4〜5桁の数字が続く形式（例：`zzpt7046`、`zz7906probe`、`zedop7619`、`gdapops10758`）
  - 使用されたアプリケーション：Microsoft Azure CLI（アプリケーション ID：`04b07795-8ddb-461a-bbee-02f9e1bf7b46`）
  - 送信元 IP 帯域：`38.179.74.0/24`、`149.126.93.0/24`、`154.64.155.0/24`
  - User-Agent：`python-requests/2.34.2`、`Python-urllib/3.12`、`curl/7.88.1`、`curl/8.21.0`、`Mozilla/5.0 (X11; Linux x86_64; rv:120.0) Gecko/20100101 Firefox/120.0`
- **Dicker Data 側の封じ込め措置**：同社は不正アクセスを遮断し、全アクティブセッションの失効、不正アカウント・アプリ連携の削除、内部キー・パスワード・トークンのローテーションを実施した。さらに **TAP の作成を一時無効化** し、管理アクセスを承認済みネットワークに限定した上で、サービス提供に不要な **デフォルトの GDAP 権限をプロアクティブに削除する作業** を開始した（[Dicker Data 公式発表](https://www.dickerdata.com.au/blog/cyber-security-incident-update)）。

### 考察

- Dicker Data のガイドに記載された送信元 IP 帯域（`38.179.74.0/24`、`149.126.93.0/24`、`154.64.155.0/24`）および Python 系の User-Agent（`Python-urllib/3.12`、`python-requests/2.34.2`）は、同時期（2026年12月18日以降）に Huntress が Click（旧 ClickDimensions）顧客テナントへの不正アクセスで観測・報告した IoC と一致している。同一の攻撃者または共通のインフラが使われた可能性があるが、両社の公式発表で関連性は言及されていないため断定はできない。
- ユーザー名に `gdapops` や `zz7906probe` といった名称を使い、Azure CLI や Python スクリプトから操作している点から、GDAP 経由で多数の顧客テナントを機械的に列挙・探索し、短時間で永続化アカウントを量産する自動化ツールが使われたとみられる。

## 侵入経路

Dicker Data の公式発表および公表された IoC に基づく侵入・横展開の経路は以下の通りである。

```mermaid
flowchart LR
  A[攻撃者<br/>Python / curl / Azure CLI] -->|窃取した認証情報で侵入| B[Dicker Data<br/>Microsoft CSP管理環境]
  B -->|Temporary Access Pass（TAP）を悪用し<br/>MFAを回避| C[CSP管理権限の奪取]
  C -->|委任管理権限（GDAP）経由で<br/>62テナントを標的化| D[パートナー・顧客の<br/>Microsoftテナント]
  D -->|独立した永続化経路を構築| E[不正アカウント作成（zz/zed/gdapops等）・<br/>管理者権限付与・パスワードリセット]
```

## 構造的要因の考察

- **復旧・オンボーディング用機能（TAP）が MFA 回避の抜け道になる問題**：Temporary Access Pass は、パスワードレス認証の初回登録や MFA デバイス紛失時の復旧に便利な正規機能である一方、TAP 発行権限を持つアカウントが侵害されると、強制されている MFA を正規手順のまま素通りできてしまう。利便性の高い管理・復旧機能ほど、特権アクセス管理（PIM）や承認フロー、発行先・発行元の厳格な制限が求められる。
- **CSP／MSP における「デフォルトの広範な GDAP 権限」という構造的リスク**：Dicker Data 自身が事後対応で「デフォルトの Microsoft GDAP アクセスは当社サービスが必要とする権限を超えているため削除を開始した」と認めている通り、クラウド再販・運用パートナーには日常業務で使わない高権限が常時付与されたままになりやすい。パートナー1社の侵害が数十〜数百の顧客テナントへ一気に波及する「クラウドサプライチェーン増幅効果」を抑えるには、最小権限と時限付与（Just-In-Time）が前提になる。
- **「上流の遮断＝下流の安全」ではない**：攻撃者が顧客テナント内に独自の管理者アカウントやアプリ登録を作ってしまえば、CSP パートナー側でセッションを切ってもアクセスは維持される。委託先・パートナーの侵害通知を受けた際、顧客側テナントの独立した監査が欠かせない理由がここにある。

## 対策と検知

- **TAP の運用制限と監視**：Entra ID で Temporary Access Pass を業務上使用しない場合はポリシーで無効化する。利用する場合も対象ユーザーを最小限に絞り、有効期間を最短に設定した上で、`Temporary Access Pass` の発行・使用イベントに対するリアルタイムアラート（Microsoft Defender 等）を有効にする（[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)）。
- **GDAP の最小権限化と棚卸し**：Microsoft 365／Entra ID テナント管理者は、パートナー企業に付与している GDAP リレーションシップのロールと有効期限を定期点検し、ライセンス供給のみであれば不要なグローバル管理者相当の権限やユーザー管理権限を外す。
- **Entra ID 監査ログ・サインインログでの検知**：
  - 2026年12月19日〜20日を中心に、`zz*`・`zed*`・`gdapops*` の命名規則に該当する新規アカウント、予期しない管理者ロール付与、パスワードリセット、アプリ登録の追加を監査する。
  - 送信元 IP 帯域（`38.179.74.0/24`、`149.126.93.0/24`、`154.64.155.0/24`）や、通常業務で使われない Python・curl からの Azure CLI（`04b07795-8ddb-461a-bbee-02f9e1bf7b46`）サインインをハンティング対象とする（[BleepingComputer](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)）。

## 参考リンク

- [Dicker Data — Cyber Security Incident Update（2026年12月21日）](https://www.dickerdata.com.au/blog/cyber-security-incident-update)
- [BleepingComputer — Hackers breach Microsoft Cloud Partner environments at Dicker Data（2026年12月22日）](https://www.bleepingcomputer.com/news/security/hackers-breach-microsoft-cloud-partner-environments-at-dicker-data/)
- [Dicker Data — About Us](https://www.dickerdata.com.au/about-us)
