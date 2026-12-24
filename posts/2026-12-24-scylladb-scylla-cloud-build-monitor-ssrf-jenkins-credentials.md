---
title: "ScyllaDB ― Scylla Cloudへの侵入で顧客クラスターのデータが読まれた"
date: 2026-12-24
region: overseas
tags: [ScyllaDB, 不正アクセス, 情報漏えい, SSRF, ゼロデイ, 認証情報, CI/CD, クラウド]
description: "マネージドデータベースサービスScylla Cloudで、インターネットから到達できた社内向けビルド状況確認ツールのSSRFゼロデイを起点に、Jenkinsの管理者トークンと保存済み認証情報が盗まれ、本番のコントロールプレーンに侵入された。攻撃者は11顧客のクラスターのデータを読み、封じ込め後もJenkinsから削除済みだが発行元では失効していなかった認証情報で12月19日に再びアクセスした。ScyllaDBのデータベースソフトウェア自体の脆弱性ではない。"
---

# ScyllaDB ― Scylla Cloudへの侵入で顧客クラスターのデータが読まれた

## 要点

### 影響範囲

- 2026年12月16日〜19日（UTC）、マネージドサービス **Scylla Cloud** で攻撃者が本番のコントロールプレーンに侵入し、クラスター運用用の認証情報を読み、一部の顧客クラスターに自分のIPアドレスからのネットワークアクセスを開けた（[ScyllaDB 公式発表（2026年12月19日）](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)）。
- ScyllaDBは、12月16日〜18日に盗まれた認証情報でクラウドアカウント内のシークレットが読まれ、限られた数の顧客クラスターへのネットワークアクセスが開けられ、そのうち一部でデータが読まれたとして、**該当する11顧客にデータ侵害を通知**した（同、12月20日更新）。
- 影響はScylla Cloudのみで、ScyllaDB Enterpriseやオープンソース版を自前で運用している利用者は影響を受けない。侵入はScyllaDBのデータベースソフトウェアの脆弱性によるものではない（同）。
- 初回の封じ込め後、攻撃者は12月19日に別の盗まれた認証情報で再びアクセスした。調査したNebuSecの記録上、最後に確認されたアクセスは同日18:52 UTC（12月20日 03:52 JST）（[NebuSec 調査報告（2026年12月22日）](https://nebusec.ai/research/scylladb-security-incident)）。

### 今すぐやること（Scylla Cloud利用者）

- 自分が所有するすべてのデータベースユーザーのパスワードを変更し、自分で作成していないデータベースユーザー・ロール・権限を削除する（[ScyllaDB 公式発表](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)）。
- 許可IPリストやクラスターのファイアウォールルール・セキュリティグループに、見覚えのないアドレスや自分が作成していない項目がないか確認し、ログを12月14日以降で攻撃者のIPアドレスについて検索する（同、[NebuSec 調査報告](https://nebusec.ai/research/scylladb-security-incident)）。
- 自分のクラウドアカウントでScylla Cloudを運用している（BYOA）場合は、全リージョンのCloudTrailでScylla Cloudのクロスアカウントロールの活動を確認する（同）。
- Scylla Cloudに設定したクラウド認証情報や委任ロールは予防的にローテーションし、12月16日以降の利用状況を自社の監査ログで確認する（[NebuSec 調査報告](https://nebusec.ai/research/scylladb-security-incident)）。

## 登場する組織・サービス

- **ScyllaDB**：KVMハイパーバイザーを設計・開発したチームが2014年に立ち上げた企業で、Cassandra互換のNoSQLデータベース「ScyllaDB」を開発している。データベースをサービスとして提供する「Scylla Cloud」も提供している（[ScyllaDB: We are ScyllaDB](https://www.scylladb.com/company/)）。
- **Scylla Cloud**：ScyllaDBが提供するデータベース・アズ・ア・サービス（DBaaS）（[ScyllaDB: We are ScyllaDB](https://www.scylladb.com/company/)）。
- **NebuSec**：コードとクラウドを対象にしたAIによる防御システムを提供する企業で、本件ではScyllaDBが調査のために契約した独立系のインシデント管理会社として調査報告を公表した（[NebuSec](https://nebusec.ai/)、[ScyllaDB 公式発表](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)）。

## 概要

- インターネットから到達できた社内向けのビルド状況確認サービス（ビルドモニター）のSSRFゼロデイが入口になった。
- ビルドモニターが保持していたJenkinsの管理者トークンを盗まれ、Jenkinsに保存されていた認証情報がまとめて復号・窃取された。
- 開発・テスト環境を経由して本番のコントロールプレーンに到達し、顧客クラスターのデータベースパスワードを読んだうえで、ファイアウォールルールを追加してクラスターに接続した。
- 封じ込め時にJenkinsから削除された認証情報が、発行元では失効していなかったため、再侵入に使われた。

## 何が起きたか（時系列）

時刻は特記のない限りUTC（JSTは+9時間）。

| 日時 | 出来事 |
| --- | --- |
| 12月16日 | 攻撃者がビルドモニターのSSRF脆弱性を悪用し、Jenkinsの管理者トークンを外部サーバーへ送信させた（[NebuSec](https://nebusec.ai/research/scylladb-security-incident)）。その後、非公開のGitHubリポジトリをクローンし、ラボ・サンドボックス・データ用の各アカウントをたどった（同） |
| 12月16日 夕方 | SSOプロバイダーのリフレッシュトークン再利用検知により、盗まれた従業員のトークンが失効した（同） |
| 12月16日〜17日 | 攻撃者が本番アクセスキーを使い、侵入から約17時間後に本番のコントロールプレーンへ到達。顧客クラスターのデータベースパスワードを読み、対象クラスターごとに自分のサーバーだけを許可するファイアウォールルールを追加した（同） |
| 12月18日 約09:00 | 顧客のクラウドアカウントに予期しないセキュリティグループの項目が現れ始めたことを受け、ScyllaDBがインシデントを宣言（[ScyllaDB](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)） |
| 12月18日 | ScyllaDBがNebuSecと契約。封じ込め開始から21分以内に、本番AWSアカウントに追加された攻撃者のセキュリティグループルールをすべて削除。本番キーの無効化、攻撃者のアドレスのブロック、Jenkinsの隔離、Jenkinsからの窃取済み認証情報の削除を実施（[NebuSec](https://nebusec.ai/research/scylladb-security-incident)） |
| 12月19日 | 攻撃者が別の盗まれた認証情報で再アクセス。ScyllaDBは影響を受けたAWSロールの信頼ポリシーを制限し、以後のセッション確立の試みはすべて拒否された。最後に確認されたアクセスは18:52（同） |
| 12月19日 | CEOのDor Laorが顧客・コミュニティ向けの書簡を公開（[ScyllaDB](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)） |
| 12月20日 | ビルドモニターの元のホストを隔離し、公開インターネットから到達できない状態にした（[NebuSec](https://nebusec.ai/research/scylladb-security-incident)）。11顧客へのデータ侵害通知を公表（[ScyllaDB](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)） |
| 12月22日 | NebuSecの調査報告を公開（同、12月22日更新） |

## 技術的な問題点（根本原因）

**事実（NebuSec）**

- 入口は、Jenkinsのビルド状況を見るための小さな社内サービス「ビルドモニター」で、インターネットから到達できる状態だった（[NebuSec](https://nebusec.ai/research/scylladb-security-incident)）。
- ビルドモニターの1つのエンドポイントにサーバーサイドリクエストフォージェリ（SSRF）の脆弱性があり、攻撃者はこれを使って、サービスが保持していたJenkinsの管理者トークンを攻撃者の管理するサーバーへ送信させた（同）。
- このトークンで、攻撃者はJenkinsのスクリプトコンソールを通じて、ビルドサーバーに保存されていた認証情報をまとめて復号した（同）。
- NebuSecは、再侵入について「盗まれた認証情報を置かれていたサーバーから削除しても、消えるのはそのコピーだけ。発行元のサービスが失効させるまで、盗まれたコピーは使い続けられる」という趣旨の指摘をしている（同、[The Hacker News（2026年12月23日）](https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html)）。

**事実（ScyllaDB）**

- 侵入はScyllaDBのデータベースソフトウェアの脆弱性によるものではない。攻撃者は、使われていない古いアクセスキーとビルドシステムに属するものを含む盗まれた認証情報で内部の開発・テスト環境に入り、追加のシークレットを集め、管理者権限を自ら付与して本番環境への経路を見つけた（[ScyllaDB 公式FAQ](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)）。
- 盗まれたデータベースパスワードだけではクラスターは開けず、攻撃者はクラウドプロバイダーに記録が残るファイアウォール変更で経路を作る必要があった（同、12月20日更新）。

**考察**

- ビルド状況を見やすくするための補助ツールが、管理者権限のトークンを保持したままインターネットに公開されていた点が、被害の起点になった。補助的な社内ツールほど、認証・公開範囲・保持する権限の点検から漏れやすい。
- Jenkinsの管理者トークン1つで、ビルドジョブ用に保存されていた各種認証情報がまとめて復号できた。CIサーバーは多くのシステムへの鍵を集める場所であり、そこが破られると被害が連鎖する構造になっている。

## 攻撃・侵入経路

```mermaid
flowchart TD
  A[攻撃者] -->|SSRFゼロデイ| B[社内向けビルドモニター<br/>インターネットから到達可能]
  B -->|保持していたJenkins管理者トークンを<br/>攻撃者のサーバーへ送信| A
  A -->|トークンでスクリプトコンソールを操作| C[Jenkins<br/>保存済み認証情報を一括復号]
  C --> D[非公開GitHubリポジトリのクローン<br/>ラボ・サンドボックス等のアカウント]
  D -->|本番アクセスキー| E[Scylla Cloud<br/>本番コントロールプレーン]
  E -->|顧客クラスターのDBパスワードを読む| F[ファイアウォールルール追加で<br/>攻撃者のサーバーからの経路を作成]
  F --> G[一部の顧客クラスターのデータを読む<br/>顧客所有AWSアカウントでのセッション]
  C -.->|Jenkinsから削除済みだが<br/>発行元で失効していない認証情報| H[12月19日の再アクセス]
```

**事実**：攻撃者は、コードリポジトリのテスト用ブランチを改ざんし、ブランチ保護を回避して悪意あるプルリクエストを作成したが、リリース前に停止または巻き戻された。ScyllaDBは公開済みのリリースファイルをスキャンし、インシデント期間中に変更されたものはなかったとしている（[The Hacker News](https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html)、[ScyllaDB](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)）。NebuSecは、攻撃者が作成したバックドア用IAMユーザーについて、12月21日に唯一のアクセスキーが無効で全拒否ポリシーが付いていることを確認した（[NebuSec](https://nebusec.ai/research/scylladb-security-incident)）。

## なぜ防げなかったか・構造的要因の考察

- **補助ツールと権限の不一致**：ビルド状況を閲覧するためのサービスがJenkinsの管理者トークンを持ち、しかも外部から到達できた。ツールの用途が小さくても、保持する資格情報の権限が大きければ、そのツールは高権限システムと同じ扱いで守る必要がある。
- **CIに集まる秘密情報の集中**：Jenkinsに保存された認証情報がクラウドアカウント、ソースコード、サーバー、署名鍵にまたがっていたとNebuSecは指摘している。CIの連携アカウントを管理者ロールから外し、用途ごとに秘密情報を分ける設計でなければ、1か所の侵害が全体に広がる。
- **「削除」と「失効」の混同**：封じ込めの初期段階でJenkinsから盗まれた認証情報を削除しても、発行元で失効させなければ攻撃者の手元のコピーは有効なままになる。インシデント対応のチェックリストでは、「どこから消したか」ではなく「どの発行元で失効させたか」を基準に管理する必要がある。
- **顧客側の防御がネットワーク制限に依存していた点**：盗まれたパスワードだけではクラスターに入れず、ファイアウォール変更が必要だったことは、ネットワーク制限が追加の防壁として機能したことを示す。一方で、その変更がクラウドプロバイダーの記録に残ったことが検知のきっかけにもなった。

## 運用者向けの具体的な対策と検知ポイント

1. **社内ツールの公開範囲と保持権限の棚卸し**：ビルド監視や運用補助のツールについて、インターネットからの到達可否、全エンドポイントの認証、保持するトークンの権限を確認する。NebuSecは、送信先を許可リストに制限すること、呼び出し側が指定したURLに資格情報を付けないこと、管理ポートをインターネットから外すことを勧めている（[NebuSec](https://nebusec.ai/research/scylladb-security-incident)）。
2. **CIの権限と秘密情報の分離**：連携アカウントを管理者ロールから外し、認証情報を用途別に分けて集中管理のシークレットマネージャーへ移す（同）。
3. **漏えい時は発行元で失効させる**：侵害が疑われる認証情報は、保存場所からの削除ではなく、発行元のサービスで失効・ローテーションする。復旧したシステムを稼働させる前にローカルトークンも失効させる（同）。
4. **クラウドの設定変更を検知する**：本件では顧客のクラウドアカウントに現れた予期しないセキュリティグループの項目が発見のきっかけになった。セキュリティグループやファイアウォールルールの追加、クロスアカウントロールの利用、IAMユーザー・アクセスキーの作成を監視する。
5. **監査ログの長期保持**：NebuSecは、クラウド・ID・Kubernetesの監査ログを長期間保持し、アプリケーションアカウントのデータベース監査、ネットワークフローログ、S3データイベントを加え、対応初日にベンダーのログをエクスポートすることを勧めている（同）。

## 参考リンク

- [ScyllaDB — A Letter from Dor Laor on the Scylla Cloud Security Incident（2026年12月19日、12月22日まで更新）](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)
- [NebuSec — Investigating the ScyllaDB Cloud Security Incident: CI Credential Theft and Control-Plane Access（2026年12月22日）](https://nebusec.ai/research/scylladb-security-incident)
- [The Hacker News — Scylla Attacker Got Back In Using Stolen Credentials ScyllaDB Had Already Deleted From Jenkins（2026年12月23日）](https://thehackernews.com/2026/12/scylla-attacker-got-back-in-using.html)
- [ScyllaDB — We are ScyllaDB](https://www.scylladb.com/company/)
- [NebuSec](https://nebusec.ai/)
