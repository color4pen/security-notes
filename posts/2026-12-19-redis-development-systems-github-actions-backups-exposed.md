---
title: "Redis ― 開発システム侵害でCI/CD悪用、顧客バックアップが流出"
date: 2026-12-19
region: overseas
tags: [Redis, 不正アクセス, 情報漏えい, 認証情報, GitHub Actions, CI/CD, バックアップ, サプライチェーン]
description: "攻撃者がRedisのテスト結果管理サービスから認証情報を窃取し、GitHub Actionsの不正ワークフローを内部および公開9リポジトリへ投入した。Redis Softwareやコンテナイメージなど配布物の改ざんは確認されなかった一方、サードパーティ経由のエントリー層26データベースから計8.4MBのバックアップデータが持ち出された。RedisはAPT/RPM署名鍵をAWS KMS管理へ移行・更新した。"
---

# Redis ― 開発システム侵害でCI/CD悪用、顧客バックアップが流出

## 要点

### 何が起きたか

- **2026年12月13日、攻撃者がRedisのソフトウェアテスト結果管理サービスへ侵入し、保存されていた認証情報を読み取った**（[Redis公式ブログ（2026年12月16日公開・17日更新）](https://redis.io/blog/security-incident-redis-development-systems-122026.md)）。
- **12月14日、窃取されたGitHubトークンが悪用され、内部リポジトリおよび公開9リポジトリに不正なGitHub Actionsワークフローが投入された**。内部リポジトリではワークフローが実行され、シークレットがジョブ出力やファイルへ露出した。公開リポジトリ（Redis Search、RedisJSON、Redis Time Seriesなど）に投入されたワークフローはGitHub側の承認待ちで止まり、実行されなかった（同）。
- **サードパーティ経由で購入されたエントリー層の26データベースについて、Redis管理ストレージ上のバックアップデータ計8.4MBが持ち出された**。他のプランや本番データベース実行基盤への侵入・サービス停止は確認されていない（同）。
- **12月17日23:26 UTC時点の最終確認で、Redis Open Source・Redis Software・Redis Cloud・各モジュール・公式コンテナイメージ・クライアントライブラリ・Terraformプロバイダーのいずれにも改ざんはなかったと確定した**。なお、予防措置として `packages.redis.io` のAPT/RPM署名鍵が新鍵へ差し替えられ、AWS KMS管理へ移行された（同）。

### 影響範囲

- **バックアップ流出の対象**：サードパーティ経由で購入されたエントリー層の26データベース（対象オーナーにはRedisから個別連絡済み）（同）。
- **配布物**：Redis Open Source、Redis Software（Redis Enterprise）、Redis Cloud、Redisモジュール、Docker Hub公式イメージ（`redis` / `redislabs`）、公式クライアントライブラリ、Redis Cloud Terraformプロバイダー（v2.21.0を含む）はいずれも改ざんなし。ロールバックや再インストールは不要（同）。
- **パッケージ署名鍵の切り替え対象**：`packages.redis.io` からAPTまたはRPMでRedis Open Sourceをインストール・更新している環境（同）。

### 今すぐやること

- **`packages.redis.io` の利用者は、次回のインストール・更新前に旧署名鍵を削除し、新しいAPT/RPM署名鍵を設定する**。旧鍵では検証が拒否される（同）。
- **Redis Softwareやパッケージの検証状況に懸念がある場合は、利用中のバージョン・配布形態（パッケージ／コンテナイメージ／Helmチャート／Terraformプロバイダー）を添えてRedisサポートへ確認する**。APT署名検証は無効化せず維持する（同）。
- **自社CI/CD運用者向け**：テスト結果管理や補助ツールに本番・配布系へ連鎖し得る長期認証情報を置かない設計になっているか点検し、パッケージ署名鍵はCIランナー内シークレットではなくKMS等の外部鍵管理へ移す。

## 登場する組織・サービス

- **Redis（Redis Inc.）**：オープンソースのインメモリデータベース「Redis」を開発し、商用版「Redis Software（Redis Enterprise）」やマネージドサービス「Redis Cloud」を提供するデータベースベンダー（[Redis公式 About](https://redis.io/about/)）。
- **packages.redis.io**：Redis Open SourceのDebian/Ubuntu向けAPTリポジトリおよびRocky Linux/AlmaLinux/Amazon Linux向けRPMリポジトリを配信する公式パッケージ配布基盤（[Redis公式ブログ](https://redis.io/blog/security-incident-redis-development-systems-122026.md)）。
- **StepSecurity / Aikido**：CI/CDセキュリティやサプライチェーン監視を手がけるセキュリティ企業。本件で攻撃者が公開9リポジトリへ計27コミットを投入し、一時ブランチを作成直後に削除していた挙動を分析・報告した（[SecurityWeek（2026年12月17日）](https://www.securityweek.com/redis-development-systems-hacked-customer-data-exposed/)）。

## 概要

2026年12月16日、Redisは自社の開発・テストシステムに対する不正アクセスを公表し、12月17日23:26 UTCまでに全ソフトウェア配布物の検証完了を報告した。発端はソフトウェアテスト結果を管理する補助サービスへの侵入で、そこからアクセスキーとGitHubトークンが連鎖的に悪用され、内部・公開リポジトリ双方でCI/CDシークレットの窃取が試みられた。

配布バイナリやコンテナイメージの改ざんという最悪のサプライチェーン被害は回避されたものの、バックアップストレージへのアクセスキー悪用によって26データベース分（計8.4MB）のバックアップデータが流出した。

## 何が起きたか（時系列）

| 日時（UTC） | 出来事 |
| --- | --- |
| 2026-12-13 | 攻撃者がRedisのソフトウェアテスト結果管理サービスへ侵入。同日中に侵害されたアクセスキーを用いて保存されていた認証情報を読み取り（[Redis](https://redis.io/blog/security-incident-redis-development-systems-122026.md)） |
| 2026-12-14 | 侵害されたGitHubトークンを使い、内部および公開9リポジトリへシークレット露出用のGitHub Actionsワークフローを投入。内部リポジトリで実行され一部認証情報が露出。サードパーティ経由のエントリー層26データベースのバックアップ計8.4MBを取得。同日中にRedisがGitHubトークンを失効（同） |
| 2026-12-15 | 影響調査対象208リポジトリすべてでGitHub Actionsの無効化を確認。Docker Hub（`redis` / `redislabs`）の04:55 UTCまでの監査ログで攻撃者活動なしを確認（同） |
| 2026-12-16 16:14 | Redisが初報を公開。開発システムの侵害と26データベースのバックアップ流出を公表（同） |
| 2026-12-16 18:00 | Redis Open Sourceの署名鍵をAPT用・RPM用に分離して再発行し、AWS KMSでの署名生成へ移行（同） |
| 2026-12-17 23:26 | 全ソフトウェア配布物の検証完了を公表。Terraformプロバイダーv2.21.0の全13バイナリもソースから再ビルドしてバイト単位の一致を確認。新規リリースは認証情報・鍵を外部管理へ移す再構築が完了するまで一時停止（同） |

## 技術的な問題点（根本原因）

### 事実

- **テスト結果管理サービスを起点とした認証情報の連鎖露出**：攻撃者は12月13日にテスト結果管理サービスへ侵入し、そこで得たアクセスキーから保存されていた認証情報を読み取った。SecurityWeekの報道によれば、攻撃者はエンジニアのGitHubアカウントに紐づくトークンを悪用して公開9リポジトリへ計27コミット（偵察1件、シークレット抽出ワークフロー26件）を投入し、一時ブランチをプッシュ直後に削除して痕跡を隠そうとしていた（[Redis](https://redis.io/blog/security-incident-redis-development-systems-122026.md)、[SecurityWeek](https://www.securityweek.com/redis-development-systems-hacked-customer-data-exposed/)）。
- **CI/CD環境から参照可能なシークレットの広さ**：内部リポジトリのGitHub Actionsジョブ経由で露出した認証情報の点検対象には、クラウドアクセスキー、AIサービス認証情報、`jsonpath_rs` のcrates.io公開トークン、リリース用GitHub App鍵（Redis JSON / Redis Time Series / Redis Bloomの3種）、さらにバックアップストレージ用のアクセスキーが含まれていた（[Redis](https://redis.io/blog/security-incident-redis-development-systems-122026.md)）。
- **パッケージ署名秘密鍵のCI近接配置**：事件前のRedis Open Sourceのパッケージ署名鍵はGitHub Actionsから利用される構成だったため、Redisは事後対策として署名生成をAWS KMSへ移し、秘密鍵自体をGitHub Actionsの外に出す設計へ改めた（同）。

### 考察

- テスト結果管理サービスのような「周辺の開発支援基盤」は、本番データベース基盤に比べて警戒が薄くなりやすい一方、CIパイプラインと連携するためにアクセスキーやトークンが集まりやすい。結果として、開発支援基盤の侵害がCI/CDを経由してバックアップストレージやリリース署名基盤の直前まで到達する横展開経路になったと考えられる。
- 公開リポジトリ側でワークフローが実行されなかったのは、GitHubの承認ゲートが機能したためである。配布物の改ざんが防げた点では防御層が働いたが、内部リポジトリ側ではワークフローが自動実行されてシークレットが露出しており、内部リポジトリに対する権限分離とシークレットの最小化が課題として浮かび上がる。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[テスト結果管理サービスへ侵入<br/>12月13日] --> B[アクセスキーを用いて<br/>保存認証情報を読み取り]
    B --> C[GitHubトークンで内部・公開9リポジトリへ<br/>不正GitHub Actionsワークフローを投入<br/>12月14日]
    C --> D[公開9リポジトリ<br/>GitHub承認待ちで未実行]
    C --> E[内部リポジトリで実行<br/>ジョブ出力・ファイルへシークレット露出]
    E --> F[Redis Software配布ストレージを閲覧<br/>書込・削除なし]
    E --> G[バックアップストレージ用アクセスキー悪用<br/>エントリー層26DB・計8.4MBを持ち出し]
```

## なぜ防げなかったか・構造的要因の考察

- **開発・テスト系と顧客データ保管系の境界がアクセスキー1本で越えられた点**：本番データベース実行環境自体は分離されていたためサービス停止や本番DB改ざんには至らなかったが、バックアップストレージ用のアクセスキーが開発・CI側から到達可能な範囲にあったことが、実被害（26DB・8.4MBの流出）に直結した。
- **CI/CDへの秘密鍵集中という業界共通の課題**：ビルドから署名・公開までをGitHub Actions上で完結させると運用は簡便になるが、リポジトリへのワークフロー投入権限を奪われた瞬間にすべてのシークレットが露出する。今回RedisがAWS KMSでの外部署名とAPT/RPM鍵の分離、さらに認証情報・署名鍵をビルド基盤の外に置いた再構築へ踏み切ったことは、CI/CD侵害を前提としたサプライチェーン防御の現実的な到達点を示している。
- **再現可能ビルドと監査ログによる事後証明の重要性**：RedisはTerraformプロバイダーv2.21.0の全13バイナリをタグ付きソースから再ビルドし、公開バイナリとバイト単位で一致することを確認した。侵害後の信頼回復において「改ざんがなかったこと」を客観的に示せるパイプライン設計の価値が改めて確認された事例といえる。

## 運用者向けの具体的な対策と検知ポイント

### Redis利用者向けの対応

- **`packages.redis.io` の署名鍵を更新する**：Debian/Ubuntu（APT）およびRocky Linux/AlmaLinux/Amazon Linux（RPM）で公式リポジトリを利用している場合、旧署名鍵を削除し新しい署名鍵を登録する（[Redis](https://redis.io/blog/security-incident-redis-development-systems-122026.md)）。
- **APT/RPMの署名検証を維持する**：鍵更新のエラーを回避する目的で署名検証を無効化しない（同）。
- **サードパーティ経由のエントリー層利用者は連絡を確認する**：影響を受けた26データベースのオーナーにはRedisから個別連絡が行われているが、不明な場合はサブスクリプションIDとデータベースIDを添えてサポートへ照会する（同）。

### 自社CI/CD・開発基盤の点検ポイント（考察）

- **補助ツール上の認証情報棚卸し**：テスト管理・ログ基盤・ドキュメントツールなどに長期トークンやクラウドキーが置かれていないか棚卸しし、OIDCによる短命トークンへ置き換える。
- **パッケージ署名鍵の外部化**：APT/RPMやコンテナの署名秘密鍵をCIシークレットとして保持せず、AWS KMSやHSMなど秘密鍵を取り出せない署名サービスへ移行する。
- **一時ブランチ＋ワークフロー変更の検知**：`.github/workflows/` の新規追加・改変と直後のブランチ削除をGitHub監査ログで監視し、異常なワークフロー実行を即時アラート化する。

## 参考リンク

- [Redis公式ブログ ― Security Incident: Update on Redis development systems and software releases（2026年12月16日公開・17日更新）](https://redis.io/blog/security-incident-redis-development-systems-122026.md)
- [Redis公式 ― About Redis](https://redis.io/about/)
- [SecurityWeek ― Redis Development Systems Hacked, Customer Data Exposed（2026年12月17日）](https://www.securityweek.com/redis-development-systems-hacked-customer-data-exposed/)
