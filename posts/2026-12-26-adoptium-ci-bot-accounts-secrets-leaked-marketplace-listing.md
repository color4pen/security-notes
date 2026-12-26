---
title: "Eclipse Adoptium ― ボットアカウント侵害でCIの秘密情報が漏えい"
date: 2026-12-26
region: overseas
tags: [Eclipse Adoptium, サプライチェーン, 認証情報, GitHub Actions, CI/CD, 不正アクセス, 情報漏えい, Temurin]
description: "Eclipse Temurinを開発するAdoptiumのボットアカウント2つが侵害されたとみられ、2026年12月24日（UTC）に11リポジトリへ61コミットがpushされた。秘密情報を10進数の並びにしてGitHubのログマスキングをすり抜け、公開Actionsログへ出力する手口で、マーケットプレイス掲載情報の署名鍵やパッケージリポジトリのアップロード用認証情報などが狙われた。漏えいした署名鍵でTemurin 17の掲載情報のダウンロード先が外部ホストに書き換えられ、有効な署名が付けられた状態が約4分間続いた。"
---

# Eclipse Adoptium ― ボットアカウント侵害でCIの秘密情報が漏えい

## 要点

### 影響範囲

- **対象**：Eclipse Adoptium の GitHub リポジトリと CI／リリース基盤。ボットアカウント `eclipse-temurin-bot` と `adoptium-bot` が、2026年12月24日 12:49〜16:03 UTC（同日 21:49〜翌25日 01:03 JST）に11リポジトリへ、差し戻しを含め61コミットを push した（[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）。SafeDep は両アカウントが侵害されたとみている（[SafeDep](https://safedep.io/blog/adoptium-ci-secrets)）。
- **狙われた秘密情報**：パッケージリポジトリ `packages.adoptium.net` へのアップロード用認証情報、マーケットプレイス掲載情報の署名鍵 `TEMURIN_RSA_PRIVATE`、Docker Hub の認証情報、ボットアカウントの GitHub トークン3つ、Jenkins・Slack・Codecov・MacStadium Orka などのトークン。公開ログで漏えいが確認されたのは Docker Hub と Orka の秘密情報、Azure のアクセストークンで、署名鍵については、その鍵で作られた署名が有効だったことから取得が裏付けられた（[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）。
- **配布物の状況**：SafeDep と StepSecurity は、確認した範囲で Temurin のリリースファイル、パッケージのインデックス、公式 Docker イメージ `eclipse-temurin` に変更を見つけていない（[SafeDep](https://safedep.io/blog/adoptium-ci-secrets)、[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）。Adoptium は公式サイトの告知で、短い予防的な停止のあと Adoptium API を復旧したこと、影響を受けた秘密情報をすべてローテーションしたこと、調査とシステム完全性の確認を続けていることを示している（[adoptium.net の告知（変更内容）](https://github.com/adoptium/adoptium.net/pull/1606)）。

### 今すぐやること

- **apt で `packages.adoptium.net` を使っている場合**：StepSecurity は、Adoptium が公開用認証情報のローテーションとリポジトリ内容の確認を終えたと示すまで、このリポジトリからの新規インストールと更新（`adoptium-ca-certificates` を含む）を一時停止するよう勧めている。漏えいしたアップロード用認証情報で `deb` リポジトリに書き込めて、Debian パッケージは個別に署名されていないためである（[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）。
- **dnf／yum・zypper の場合**：`gpgcheck=1` を維持し、zypper では `pkg_gpgcheck=1` も設定して、リポジトリのメタデータだけでなく各パッケージの署名を検証する（同）。
- **GitHub Actions の `actions/setup-java`**：v6 で `verify-signature: true` を設定する。設定しないと、署名検証の失敗は警告にとどまる（同）。
- **ダウンロード済みの JDK の確認**：2026年12月24日に adoptium.net のマーケットプレイスページや Marketplace API 経由で Temurin 17.0.21.1+2 Linux x64 を取得した場合は、SHA-256 チェックサムを照合する（同）。
- **旧 `adoptopenjdk/*` イメージ**：2026年12月24日より前の既知の正常なダイジェストに固定し、`eclipse-temurin` への移行を計画する（同）。

## 登場する組織・サービス

- **Eclipse Adoptium**：Eclipse Foundation のトップレベルプロジェクトで、Java エコシステム向けに高品質なランタイムと関連技術を提供している。以前の AdoptOpenJDK プロジェクトの使命を引き継ぐもので、その成果物である **Eclipse Temurin** は OpenJDK を基にしたビルド済みバイナリとして配布されている（[About Eclipse Adoptium](https://adoptium.net/about/)）。
- **SafeDep**：開発端末、AI コーディングエージェント、コードリポジトリ、CI/CD など、サードパーティのコードが取り込まれる場所で悪意あるパッケージを実行前に止めることを掲げる企業。オープンソースのエコシステムを監視しており、本件を Adoptium に報告した（[SafeDep](https://safedep.io/)、[SafeDep の報告](https://safedep.io/blog/adoptium-ci-secrets)）。
- **StepSecurity**：開発端末、レジストリ、コードリポジトリ、CI/CD パイプラインの4か所でソフトウェアサプライチェーン攻撃の検知・防止・対応を提供する企業。本件の技術分析を公開した（[StepSecurity](https://www.stepsecurity.io/)、[StepSecurity の分析](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）。

## 概要

- 2026年12月24日、Adoptium のボットアカウント2つが、CI の秘密情報を公開の GitHub Actions ログに出力するワークフローなどを push した。SafeDep が同日、Adoptium のリポジトリに Issue を立てて報告した（[SafeDep](https://safedep.io/blog/adoptium-ci-secrets)、[adoptium/infrastructure#4634](https://github.com/adoptium/infrastructure/issues/4634)）。
- ワークフローは秘密情報を10進数の並び（各バイトの数値）に変換してから出力しており、GitHub のログマスキングはこの形式を秘密情報として認識しなかった（[SafeDep](https://safedep.io/blog/adoptium-ci-secrets)、[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）。
- 漏えいしたマーケットプレイス署名鍵で、Temurin 17 の Linux x64 向け掲載情報のダウンロード先が外部ホストに書き換えられ、有効な署名が付いた。変更は約4分後に元に戻された（[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）。

## 何が起きたか（時系列）

時刻はいずれも2026年で、出典の UTC を JST に換算した。

| 日時（JST） | 出来事 | 出典 |
| --- | --- | --- |
| 12-24 21:49 | `eclipse-temurin-bot` が `infrastructure` で最初の Azure ログイン試行。失敗 | [StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin) |
| 12-24 21:52〜21:53 | `installer` に、Artifactory の認証情報を狙うワークフローを3通り（壊れたコマンド、Base64、10進数）push | 同 |
| 12-24 22:13〜22:52 | Artifactory のユーザー `adoptium-bot` が `packages.adoptium.net` の deb・rpm・apk リポジトリに調査用ファイルをアップロード | 同 |
| 12-24 22:22〜22:43 | `ci-jenkins-pipelines` の `master` へ直接 push。Jenkins の認証情報や GPG 署名用ファイルを調べるコード | [SafeDep](https://safedep.io/blog/adoptium-ci-secrets) |
| 12-24 23:32 | `adoptium.net` で、ボットの GitHub トークン3つ、Codecov トークン、Slack Webhook を出力するワークフロー | 同 |
| 12-24 23:36 | `adoptium-bot` の当日最初の活動 | [StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin) |
| 12-24 23:40 | SafeDep が `adoptium/infrastructure` に Issue #4634 を作成して報告 | [Issue #4634](https://github.com/adoptium/infrastructure/issues/4634) |
| 12-24 23:47 | `adoptium-bot` が `api.adoptium.net` の `production` ブランチに直接 push。Azure へのログインが成功 | [StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin) |
| 12-25 00:08 | Docker Hub の `adoptopenjdkuser` が `adoptopenjdk/centos7_build_image` に `probe654-test` タグを追加（`latest` と同じダイジェスト） | [SafeDep](https://safedep.io/blog/adoptium-ci-secrets) |
| 12-25 00:26:50 | `adoptium-bot` が `marketplace-data` で自分の PR #336 をマージ。Temurin 17.0.21.1+2 Linux x64 のダウンロード先が外部ホストに変わり、有効な署名が付く | [StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin) |
| 12-25 00:31:00 | 上記の変更を差し戻し（マージから4分10秒後） | 同 |
| 12-25 00:50〜00:58 | `eclipse-temurin-bot` が `ci-jenkins-pipelines` に、GPG 署名ジョブの一時ファイルやコード署名マシンを調べるコードを push | [SafeDep](https://safedep.io/blog/adoptium-ci-secrets) |
| 12-25 01:02 | 上記3コミットを差し戻し | 同 |
| 12-25 03:18 | Adoptium の担当者が Issue #4634 に「Looking into this now.」と返信 | [Issue #4634](https://github.com/adoptium/infrastructure/issues/4634) |
| 12-25 19:19 | Adoptium 公式サイトの告知バナーを更新する PR #1606 がマージ。API の復旧、秘密情報のローテーション、調査継続を記載 | [PR #1606](https://github.com/adoptium/adoptium.net/pull/1606) |

## 技術的な問題点（根本原因）

**事実（SafeDep・StepSecurity の分析による）**

- **自分のブランチへの push だけで動くワークフロー**：多くのワークフローは既定ブランチではなく新しいブランチに置かれ、そのブランチへの push で実行される設定だった。レビューやマージは不要で、複数のリポジトリではリリース用の秘密情報がどのブランチからも読める状態だった（[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）。
- **ログマスキングの回避**：GitHub は、ログに秘密情報そのものや Base64 など一部の既知の変換形式が含まれる場合に `***` へ置き換える。`installer` では、壊れたシェル式、Base64、10進数の3通りが約1分間隔で試され、10進数の並びはマスキングされなかった。Azure のアクセストークンにも同じ10進数変換が使われ、Jenkins 向けのコードでは16進数が使われた（同）。
- **デプロイ用ブランチからの Azure ログイン**：`api.adoptium.net` は `production` ブランチから Azure へデプロイする。GitHub のワークフローは OIDC でパスワードなしに Azure へログインできるが、信頼ルールに一致する場合に限られる。`infrastructure` からの試行はすべて `AADSTS700213`（一致する信頼ルールなし）で失敗し、`production` への直接 push ではログインが成功した。StepSecurity は、信頼ルールが `production` 上のワークフローを許可していると推測しているが、設定全体は確認していない（同）。
- **Azure 上でできたこと**：この ID はサブスクリプション全体に Contributor 権限を持ち、Azure Resource Manager、Key Vault、Storage、Kubernetes のアクセストークンが10進数で出力された。コード署名用と名付けられたものを含む2つの Key Vault の秘密情報の読み取りと、Kubernetes クラスターでのコマンド実行は拒否された。一方、12のストレージアカウントの BLOB コンテナーと、2つのコンテナーレジストリのリポジトリの一覧取得は成功した。`production` への push は Adoptium 本来のデプロイ処理も起動し、そのコミットから API のコンテナーイメージがビルドされてレジストリに push されたが、アプリケーションのコードは変わっていなかった（同）。
- **Jenkins とリリース署名鍵**：Adoptium の Jenkins は `ci-jenkins-pipelines` の `master` から `build_job_generator.groovy` を読み込むため、`master` への直接 push が Jenkins の実行するコードを変える。コードは17以上の Jenkins 認証情報 ID の取得、Temurin のリリースファイルに署名する `sign_temurin_gpg` ジョブの作業フォルダーや一時ファイルの確認、Linux／Windows の JDK 17 リリースジョブへの定期実行タイマー追加、Jenkins スクリプトコンソールへのアクセス確認などを試みた。Jenkins のログは確認できておらず、実行されたかは不明で、最後のペイロードにはデコードの不具合があった（[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)、[SafeDep](https://safedep.io/blog/adoptium-ci-secrets)）。
- **マーケットプレイス掲載情報の再署名**：`marketplace-data` には、Adoptium Marketplace 向けの Temurin 掲載情報が JSON で置かれ、それぞれに `TEMURIN_RSA_PRIVATE` による RSA 署名が付く。`adoptium-bot` は PR #336「probe957: temporary marketplace data integrity test [will be reverted]」で、Temurin 17.0.21.1+2 Linux x64 の `link` を `93ymtz.dnslog[.]cn` 上の HTTP アドレスに変え、ファイルに署名し直した。StepSecurity は Adoptium 自身の検証ワークフローにある公開鍵で新しい署名を OpenSSL で検証し、いずれも有効だった。掲載情報の SHA-256 と署名リンクは元のアーカイブのまま残っていたため、これらを照合するクライアントは異なるファイルを拒否する。この鍵はマーケットプレイスの掲載情報に署名するもので、Temurin のリリースに署名する GPG 鍵とは別である（[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)、[The Hacker News](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html)）。

## 攻撃・侵入経路

```mermaid
flowchart LR
  A[侵害されたとみられる<br/>ボットアカウント2つ] -->|自分のブランチへ<br/>ワークフローを push| B[GitHub Actions が<br/>レビューなしで実行]
  B -->|秘密情報を10進数に変換して出力| C[公開 Actions ログから<br/>秘密情報を取得]
  C -->|マーケットプレイス署名鍵| D[Temurin 17 掲載情報の<br/>ダウンロード先を外部ホストへ変更し再署名]
  C -->|Artifactory の認証情報| E[packages.adoptium.net へ<br/>調査用ファイルをアップロード]
  A -->|production ブランチへ直接 push| F[OIDC で Azure にログイン<br/>Contributor 権限]
  A -->|ci-jenkins-pipelines の master へ直接 push| G[Jenkins の認証情報と<br/>GPG 署名ジョブを探索]
```

**事実**：2つのボットアカウントがどのように侵害されたかは確認されていない。`api.adoptium.net` の4つのコミットメッセージはペネトレーションテストに言及し、そのうち1つは「authorized pentest」としているが、Adoptium による公開の確認は見つかっていない。SafeDep は、Jenkins の認証情報や GPG 鍵が漏えいしたか、ほかの漏えいした秘密情報が使われたか、変更されたダウンロード先に誰かがアクセスしたかも未確認としている（[SafeDep](https://safedep.io/blog/adoptium-ci-secrets)、[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)、[The Hacker News](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html)）。

## なぜ防げなかったか・構造的要因の考察

- **自動化アカウントが「信頼された書き込み主体」になっている**：ボットアカウントはリリース作業を自動化するために広い書き込み権限を持つ。今回は、そのアカウントが自分のブランチにワークフローを置くだけで秘密情報を読めるジョブを実行でき、既定ブランチやデプロイ用ブランチへの直接 push もできた。人のレビューを前提にした保護が、人ではないアカウントの操作には働いていなかったことになる。
- **マスキングは漏えい防止の仕組みではない**：ログマスキングは、ログに偶然出力された秘密情報を隠すための機能であり、出力する側が形式を変えれば回避できる。今回は Base64 が隠されたあと10進数に切り替えられており、マスキングを前提に秘密情報の露出を許す設計は成り立たない。
- **配布経路ごとに検証の強さが違う**：Temurin は GitHub リリース、パッケージリポジトリ、Docker イメージ、マーケットプレイスなど複数の経路で配布される。StepSecurity の整理では、RPM は各パッケージの GPG 署名で守られる一方、Debian パッケージは個別に署名されていない。同じ配布物でも、経路によって改ざんを検知できる条件が異なる。
- **掲載情報の署名と配布物の検証のずれ**：マーケットプレイスの掲載情報には有効な署名が付いていたが、記載されたチェックサムは元のアーカイブのものだった。署名の検証だけでダウンロード先を信用せず、取得したファイル自体のチェックサムや署名を確かめる運用が、書き換えの影響を抑える。

## 運用者向けの具体的な対策と検知ポイント

1. **配布物の検証**（[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）
   - ダウンロードした Temurin のアーカイブについて SHA-256 チェックサムを既知の値と照合する。
   - `actions/setup-java` v6 では `verify-signature: true` を設定する。v4 は検証せず、v5 は指定した場合のみ検証する。
   - apt の利用者は、Adoptium による認証情報のローテーションとリポジトリ内容の確認が示されるまで、新規インストールと更新の一時停止を検討する。
2. **CI の権限と秘密情報の置き場所**（[SafeDep](https://safedep.io/blog/adoptium-ci-secrets)）
   - 1つのボットが書き込めるリポジトリの数を制限する。
   - ボットアカウントに対しても、既定ブランチへの直接 push を防ぐ。
   - 署名鍵やリリース用の秘密情報は、GitHub の Environment に保存して必須レビュアーを設定し、承認なしにジョブが読めないようにする。
3. **検知**（[StepSecurity](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)）
   - ボットアカウントによる、新しいブランチへのワークフロー追加や、既定ブランチ・デプロイ用ブランチへの直接 push を監査ログで確認する。
   - 実行後すぐに削除された Actions の実行記録や、マージされずに削除されたブランチがないかを確認する。
   - ビルドランナーや開発端末で `dnslog.cn` とそのサブドメインへの通信を確認・遮断する。
   - 2026年12月24日 21:49 JST 以降のジョブログで、`packages.adoptium.net` からのインストールや `adoptopenjdk/*` イメージの取得を確認する。

## 参考リンク

- [SafeDep — Eclipse Temurin JDK Metadata Signing Key and Infrastructure Secrets Leaked（2026年12月24日）](https://safedep.io/blog/adoptium-ci-secrets)
- [StepSecurity — Adoptium CI Incident: Two Bot Accounts Exposed Release Secrets, Reached Azure, and Re-Signed a Temurin Marketplace Listing（2026年12月24日）](https://www.stepsecurity.io/blog/adoptium-ci-compromise-bot-accounts-release-secrets-azure-temurin)
- [GitHub — adoptium/infrastructure#4634: Potential security incident: eclipse-temurin-bot account may be compromised](https://github.com/adoptium/infrastructure/issues/4634)
- [GitHub — adoptium/adoptium.net#1606: Update Adoptium security incident banner（2026年12月25日マージ）](https://github.com/adoptium/adoptium.net/pull/1606)
- [The Hacker News — Leaked Adoptium Key Used to Sign Temurin 17 Marketplace Listing with Altered Download URL（2026年12月25日）](https://thehackernews.com/2026/12/leaked-adoptium-key-used-to-sign.html)
- [Eclipse Adoptium — About](https://adoptium.net/about/)
