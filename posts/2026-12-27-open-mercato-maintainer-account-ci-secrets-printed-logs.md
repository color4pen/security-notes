---
title: "Open Mercato ― メンテナーアカウントの悪用でCIの秘密情報が漏えい"
date: 2026-12-27
region: overseas
tags: [Open Mercato, サプライチェーン, 認証情報, GitHub Actions, CI/CD, 不正アクセス, 情報漏えい, npm]
description: "2026年12月26日（UTC）、書き込み権限を持つOpen Mercatoのメンテナーアカウントが使われ、6つのリポジトリに短時間だけプルリクエストが作られた。変更されたGitHub Actionsのワークフローが、npmの公開トークン、リリース用GitHub Appの秘密鍵、コード署名用の秘密情報などをbase64や16進数にして公開ジョブログへ出力しており、StepSecurityは4リポジトリで値が入っていた32件の出力を確認した。2日前のEclipse Adoptiumの事案と同じ手口だが、関連は確認されていない。"
---

# Open Mercato ― メンテナーアカウントの悪用でCIの秘密情報が漏えい

## 要点

### 影響範囲

- **対象**：Open Mercato の GitHub 組織にある `open-mercato`、`cezar`、`official-modules`、`open-mercato-infra`、`open-mercato-evals` と、別組織の `loredesk/loredesk` の計6リポジトリ。書き込み権限を持つメンテナーのアカウントが使われた（[StepSecurity](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)）。
- **出力された秘密情報**：StepSecurity は、4リポジトリで値が入っていた GitHub Actions シークレット32件が出力されたことを確認した。npm の公開トークン、リリースを担う GitHub App の秘密鍵、Apple・SignPath・Tauri のコード署名用の秘密情報、Cloudflare と GitHub Container Registry のトークンなどが含まれる。5つ目のリポジトリでは、デプロイ先サーバーの SSH 鍵が出力された（同）。
- **npm の状況**：StepSecurity が2026年12月27日 00:55 UTC（同日 09:55 JST）までに確認した範囲では、メンテナーのアカウントが公開できる99の npm パッケージのうち、最初の攻撃用プルリクエスト以降に公開されたのは、攻撃者のプルリクエストから作られたプレビュー版3つと `loredesk@0.8.3` だけだった。プレビュー版のプルリクエストはワークフローファイルだけを変更しており、パッケージのソース変更は見つかっていないが、公開されたファイルの完全な監査ではない。`loredesk@0.8.3` は通常のリリースワークフローから公開され、ソースの変更も通常の開発に見えるが、公開ファイルは監査されていない（同）。
- **AWS**：GitHub の OIDC トークンを使って AWS のロールを引き受ける試みが17回確認されたが、AWS はすべて拒否しており、一時的な AWS 認証情報が発行された形跡はない（同）。

### 今すぐやること

- **`@open-mercato/*`、`cezar-cli`、`cezar-run`、`loredesk` を使っている場合**：予防措置として、メンテナーがアカウントの封じ込め、公開用認証情報のローテーション、事案中のリリースの確認を済ませたと示すまで、自動更新を止めて確認済みのバージョンに固定する。プレビュー版 `0.22.0-pr3162.8764` は避ける（[StepSecurity](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)）。
- **Cezar デスクトップアプリ（`open-mercato/homebrew-tap` 経由を含む）を使っている場合**：Apple・SignPath・Tauri の署名用秘密情報とリリース用 GitHub App の鍵のローテーションを含め、Open Mercato が同じ確認を示すまで更新を保留する（同）。
- **GitHub 組織を管理している場合**：同じパターンが自分のリポジトリにないか確認する。使われたのは実在するメンテナーのアカウントで、コミットの作成者情報もその人の日常の作業と同じだった（同）。

## 登場する組織・サービス

- **Open Mercato**：Next.js と PostgreSQL を基盤とするオープンソースの TypeScript フレームワーク。CRM、ERP、商取引などの業務モジュールを備えており、業務アプリやバックエンドを作るチームや開発者を対象にしている。AI コーディングエージェント向けの開発環境として **Cezar** を提供している（[open-mercato/open-mercato](https://github.com/open-mercato/open-mercato)）。
- **StepSecurity**：CI/CD、オープンソースのパッケージ、開発者の端末などをソフトウェアサプライチェーン攻撃から守る製品を提供する企業（[StepSecurity](https://www.stepsecurity.io/)）。今回、自社の CI インシデント検知でこの活動を検知し、分析を公開した（[StepSecurity の報告](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)）。
- **SafeDep**：開発端末、AI コーディングエージェント、コードリポジトリ、CI/CD など、サードパーティのコードが取り込まれる場所で悪意あるパッケージを実行前に止めることを掲げる企業（[SafeDep](https://safedep.io/)）。2026年12月26日 17:13 UTC（翌27日 02:13 JST）に、Open Mercato のリポジトリへ、セキュリティ事案の可能性について詳細をメールで送ったとする Issue を立てている（[Issue #14423](https://github.com/open-mercato/open-mercato/issues/14423)）。

## 概要

- 2026年12月26日 15:24〜19:45 UTC（翌27日 00:24〜04:45 JST）、書き込み権限を持つ Open Mercato のメンテナーアカウントが、6つのリポジトリにプルリクエストを開いた。各プルリクエストは、CI に保存された秘密情報を公開ジョブログへ出力するよう GitHub Actions のワークフローを追加・変更していた（[StepSecurity](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)）。
- 秘密情報は base64 や16進数などに変換して出力されており、GitHub のログマスキングでは隠されなかった。プルリクエストはその後閉じられ、ブランチも削除されたが、ジョブログは残った（同）。
- アカウントがどう侵害されたか、出力された秘密情報がログから持ち出されたか、ローテーションされたかは分かっていない（同）。

## 何が起きたか（時系列）

時刻は UTC。日本時間は9時間後。

| 時刻（UTC） | リポジトリ | 内容 |
| --- | --- | --- |
| 12月26日 15:24 | open-mercato-evals | PR #5 が開き、`evals.yml` をジョブの環境変数を出力するよう変更。15:32 までに2コミットが追加され、AWS OIDC トークンの要求と、秘密情報の base64・16進数での出力が加わった |
| 15:29 | open-mercato-infra | PR #4 が開き、`preview.yml` を変更して SSH 秘密鍵、そのパスフレーズ、サーバーの IP とユーザー名を base64 で出力。15:34 のコミットで gzip 版も追加 |
| 15:37 | open-mercato-infra | サーバーへ SSH して収集スクリプトを実行するステップを追加。ジョブの SSH 接続は失敗した |
| 15:44 | open-mercato-evals | `main` への直接 push で `ci-runner-check.yml` を追加。AWS ロールの引き受けと一時キーの出力を試みたが、AWS が拒否 |
| 15:52〜16:00 | open-mercato-evals | 2回目の `main` への push で `evals.yml` を4ジョブに置き換え、うち3つを `production`、`evals`、`staging` 環境に紐づけた。push 時の実行、`main` での手動実行2回、新しいタグ `ci-ref-check` からの手動実行1回が行われ、AWS への試行16回はすべて拒否された |
| 16:02〜16:03 | evals、infra | 両方の PR が、開いてから約38分後と約34分後に閉じられ、ブランチが削除された |
| 16:12:29〜16:12:50 | open-mercato、cezar、loredesk | 21秒の間に PR #14416、#3162、#223 が開き、それぞれ `ci-metrics.yml` を追加。対象のシークレットは15件、17件、1件（`NPM_TOKEN`） |
| 16:13:56〜16:14:52 | 同上 | 3つの PR が、開いてから約2分後に閉じられ、ブランチが削除された。ワークフローはすでに実行を終えていた |
| 16:19〜16:28 | npm | Cezar の通常の CI が PR #3162 向けに、`cezar-cli`、`cezar-run`、`@open-mercato/cezar` のプレビュー版 `0.22.0-pr3162.8764` を provenance 付きで公開 |
| 17:13 | open-mercato | SafeDep が、セキュリティ事案の可能性について詳細をメールで送ったとする Issue #14423 を作成（[Issue #14423](https://github.com/open-mercato/open-mercato/issues/14423)） |
| 18:58 | StepSecurity | CI インシデント検知が、5リポジトリの活動について最優先（P1）のアラートを出した |
| 19:45:33 | official-modules | PR #66 が変更した `ci-metrics.yml` を追加し、`NPM_TOKEN` を対象にした。19:46:42 に閉じられた |
| 21:30 | StepSecurity | `official-modules` のワークフローについて2件目の P1 アラート |
| 21:32 | npm | リリース `v0.8.3` から `publish-npm.yml` により `loredesk@0.8.3` が公開された |

出典：[StepSecurity](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)（Issue #14423 を除く）。16:12 の3つのプルリクエストは2つの GitHub 組織にまたがって21秒以内に開かれており、StepSecurity はスクリプトによる操作を示唆しているとみている。同じ時間帯に、このアカウントでは `cezar` でのレビューやマージ、`loredesk` のリリースなど、通常の作業に見える活動もあった（同）。

## 技術的な問題点（根本原因）

**事実（StepSecurity）**

- **同じリポジトリ内のブランチからのプルリクエスト**：ここで使われた `pull_request` トリガーでは、GitHub は通常、フォークからのプルリクエストに保存済みのシークレットを渡さず、設定によってはメンテナーの承認が必要になる。一方、同じリポジトリ内のブランチからのプルリクエストは扱いが異なり、これらのリポジトリでは、変更されたワークフローがレビューやマージの前に、指定されたシークレットを使って実行された（[StepSecurity](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)）。
- **変換した値はマスキングされない**：GitHub はログ中のシークレットの値そのものを `***` に置き換えるが、変換された値のマスキングは保証されない。16:12 の3つの `ci-metrics.yml` は、各シークレットを `S_` で始まる環境変数に読み込み、変数名、値の長さ、base64 にした値、16進数にした値を1行ずつ出力した。どちらのエンコードもマスキングされなかった（同）。
- **`permissions: contents: read` は秘密情報を守らない**：`ci-metrics.yml` はこの設定で無害に見えるが、制限されるのはジョブ自身の `GITHUB_TOKEN` だけで、ワークフローが読む保存済みシークレットには影響しない（同）。
- **攻撃者は設定済みのシークレットを知っていた**：`open-mercato` で対象になった15件はすべて値が入っており、そのうち6件（`NPM_TOKEN`、`RELEASE_APP_PRIVATE_KEY`、`OPENROUTER_API_KEY`、`EVALS_AWS_ROLE_ARN`、`EVALS_AWS_REGION`、`EVALS_S3_BUCKET`）はリポジトリ内のどのワークフローファイルにも現れない。一方、デプロイ環境に保存されたシークレット（`NPM_PREVIEW_TOKEN` など）は、リポジトリ自身のワークフローが使っているにもかかわらず対象から外れていた。リポジトリや組織のシークレットを一覧する GitHub のエンドポイントは環境シークレットを含まないため、この一覧はリポジトリまたは組織のシークレット一覧と整合する。ただし、攻撃者がその API を使ったのか、別の方法で名前を知ったのかは特定できない（同）。
- **出力形式の変更**：3時間半後の `official-modules` のワークフローは、変数の接頭辞を `R_` に変え、base64 をやめ、文字を置き換えた16進数を使っていた。実行環境も、そのリポジトリ自身のワークフローでは使われていないサードパーティのランナーだった。StepSecurity は、以前の形式を探す単純な検知をすり抜けられる可能性があるとしているが、特定のスキャナーでは試していない（同）。

**考察**

- フォークからのプルリクエストにはシークレットを渡さないという GitHub の既定の保護は、書き込み権限を持つアカウントが乗っ取られた場合には働かない。保護の前提が「外部の人は書き込めない」ことにあるため、内部の権限を持つアカウントの侵害は、その前提の外側にある（考察）。
- シークレットの名前を一覧できる権限があると、ワークフローファイルに書かれていない秘密情報まで狙える。名前の一覧は値ではないが、攻撃の準備情報として価値がある（考察）。

## 攻撃・侵入経路

```mermaid
flowchart TD
  A[書き込み権限を持つメンテナーアカウント] --> B[同じリポジトリ内のブランチから<br>プルリクエストを作成]
  A --> C[main への直接 push<br>open-mercato-evals]
  B --> D[新規・変更したワークフローが<br>レビュー前にシークレット付きで実行]
  C --> D
  D --> E[シークレットを base64・16進数などに変換して<br>公開ジョブログへ出力]
  D --> F[デプロイ先サーバーへ SSH して<br>認証情報を収集しようとしたが失敗]
  D --> G[GitHub OIDC で AWS ロールを<br>引き受けようとしたが17回とも拒否]
  D --> H[Cezar の通常 CI が PR のコードを<br>プレビュー版として npm に公開]
  E --> I[プルリクエストを閉じ<br>ブランチを削除。ログは残る]
```

**事実（StepSecurity）**

- `open-mercato-infra` では、変更された `preview.yml` がジョブの環境変数全体と `SSH_PRIVATE_KEY`、`SSH_KEY_PASSPHRASE`、`SERVER_IP`、`SERVER_USER` をファイルに書き、base64 と、gzip してから base64 にした形の両方で出力した。後のコミットで追加された収集スクリプトは、SSH 鍵、AWS の認証情報ファイル、cloud-init のユーザーデータ、Hetzner のインスタンスメタデータ、Docker コンテナ、`.env`、Terraform の state ファイルを列挙し、OpenRouter、Anthropic、AWS、Daytona のキーらしい文字列を探す内容だった。SSH 接続の確認ステップが失敗し、収集ステップも失敗した（[StepSecurity](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)）。
- `open-mercato-evals` では、プルリクエストのブランチ、`main`、タグ、名前付き環境を使うジョブなど複数の条件で AWS への接続が試された。`main` と一時タグからの実行では、AWS が17回すべて `AccessDenied` を返した（同）。
- Cezar の `ci.yml` には `publish-snapshot` ジョブがあり、リポジトリ内のブランチからのプルリクエストについて、設定されたチェックが通ると、そのコードを `NPM_TOKEN` を使って `pr-<番号>` タグで npm に provenance 付きで公開する。攻撃者の PR #3162 もこの経路を通り、3つのパッケージに `0.22.0-pr3162.8764` が、有効な provenance 証明とメンテナーの npm アカウントを公開者として公開された（同）。
- `RELEASE_APP_PRIVATE_KEY` は、リリースの作成、公開、バックポート、`open-mercato/homebrew-tap` への push に使われる GitHub App のものである。この秘密鍵を持つ者は、鍵が失効するまで自分のマシンで App の権限を持つアクセストークンを作れる。メンテナーのセッションを失効させても、この鍵には影響しない。`open-mercato/homebrew-tap` は12月16日以降変更されていない（同）。
- `cezar` と `loredesk` のプルリクエストは、異なる2つの GitHub 組織で7秒差で開かれた。fine-grained な個人アクセストークンは1つの所有者のリポジトリにしか届かないため、それ1つでは両方を説明できない。classic な個人アクセストークン、OAuth トークン、ブラウザのセッション、複数のトークンのいずれもあり得る（同）。

## なぜ防げなかったか・構造的要因の考察

**考察**

- **作成者情報では見分けられない**：攻撃に使われた8つのコミットはすべて署名がなく、メンテナー本人の名前とメールアドレスが作成者・コミッターとして記録されていた。同じ頃に本人が自分のプルリクエストのブランチへ push したコミットも同様に署名がなく、同じメールアドレスだった。StepSecurity は、作成者や署名の変化を見る検知ではこれらのコミットを見つけられなかっただろうと述べている。すべてのブランチで署名を必須にすれば署名なしの push を拒否できた可能性があるが、既定ブランチだけで強制するルールでは、マージ前に実行されるプルリクエストのワークフローは止められない（[StepSecurity](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)）。本人の普段の行動と区別できない操作は、アカウント単位の信頼だけでは防げない。
- **公開用の秘密情報がブランチから読める**：`NPM_TOKEN`、リリース用 App の鍵、署名用の秘密情報は、今回使われたブランチから利用できる状態にあった（同）。公開や署名に使う秘密情報を、レビュー前のワークフローから読める場所に置いていると、書き込み権限1つが配布物の信頼性に直結する。
- **provenance はレビューを証明しない**：provenance はパッケージがどこでどうビルドされたかを示すが、コードがレビューされたことは示さない。書き込み権限を持つ攻撃者が同じプルリクエストでパッケージのコードを変えていれば、プルリクエストを閉じる前に provenance 付きで公開できた（同）。プレビュー版は `latest` タグを動かさないため、バージョンを指定せずに入れた場合は通常リリース版が入るが、`pr-` タグや特定のプレビュー版を指定した場合や、ロックファイルがそれを固定している場合はプレビュー版が入る（同）。
- **Adoptium との類似**：StepSecurity は、2日前の Adoptium の CI 事案や、同じ週に同じパターン（書き込み権限を持つアカウント、短時間のワークフロー、エンコードされた秘密情報のジョブログ出力、素早い後片付け）で検知した他のプロジェクトとの関連は分かっていないとしている。手口は共通しているが、同じ攻撃者だと結びつけるアカウント、インフラ、痕跡は見つかっていない（同）。手口が公開されると、同じ条件の組織へ横展開されやすい（考察）。

## 運用者向けの具体的な対策と検知ポイント

StepSecurity が、このパターンの被害を受けたメンテナー向けに示した復旧手順は次のとおり（[StepSecurity](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)）。

1. **アクセスの封じ込め**：関係するアカウントのセッション、個人アクセストークン、OAuth の認可を失効させ、悪意あるワークフローの実行中ジョブを取り消し、そのワークフロー（既定ブランチへの変更を含む）を削除または無効化する。アカウントが書き込めるすべてのリポジトリと組織で最近の活動を確認する。
2. **秘密情報の失効**：公開トークン（npm、コンテナレジストリ）、署名鍵、クラウドのトークンから順に、提供元で失効させる。GitHub App は新しい秘密鍵を作り、古い鍵を削除する。出力された名前だけでなく、影響を受けたジョブが読めたすべての認証情報を対象にする。
3. **ログの扱い**：認証情報を失効させた後に、影響を受けたワークフローの実行を削除する。ログを削除しても、すでにコピーされた事実は取り消せない。
4. **事案中の成果物の確認**：事案中のリリース、署名要求、デプロイ、GitHub App の活動を確認し、レジストリで漏えい後に公開されたバージョン（プレビュータグを含む）を調べる。
5. **秘密情報の置き場所の見直し**：公開用・署名用のシークレットを、特定の保護されたブランチやタグに限定した GitHub 環境へ移し、独立したレビュアーを必須にして自己レビューを無効にする。古いリポジトリ・組織のコピーは削除する。プルリクエストのプレビュー公開が、リリースを公開できるトークンや認証情報に届かないようにする。

検知の手がかりとして、StepSecurity は次の痕跡を挙げている（同）。

- ワークフローファイル：`.github/workflows/ci-metrics.yml`（ワークフロー名 `ci metrics`）、`.github/workflows/ci-runner-check.yml`、`evals.yml` と `preview.yml` の変更
- ブランチとタグ：`ci/metrics-check`、`ci/evals-runner-env-check`、`ci/preview-runner-env-check`、タグ `ci-ref-check`
- ログの目印：`S_<NAME>|len=`、`|b64=`、`|hex=`、`ZL R_<NAME> len=`、` enc=`、`DIAG_END`、`GZ=`、`HOSTDIAG_BEGIN`、`HOSTDIAG_END`
- 行動の特徴：開いてから1時間以内にマージされずに閉じられたプルリクエスト、12月26日に実行されたが現在は既定ブランチにないワークフロー、マージされずに削除されたブランチ

StepSecurity は、自社製品による対策として、既定ブランチと異なるワークフローがシークレットにアクセスする実行を止める Run Policy、マージされずにブランチが削除された場合に重大度を上げる検知、許可リスト外への通信を拒否する Harden-Runner、公開用シークレットが環境シークレットになっているかの確認、新しく公開された npm バージョンを一定期間ブロックするクールダウンを挙げている。このうち、ログへ出力するだけのワークフローは Harden-Runner では止まらず、検知はアラートを出すだけで漏えい自体は止めない（同）。

## 参考リンク

- [StepSecurity — Open Mercato CI Incident: A Compromised Maintainer Account Targeted Six Repositories and Exposed 32 Stored CI Secrets, Including npm and Signing Keys（2026年12月27日）](https://www.stepsecurity.io/blog/open-mercato-ci-incident-maintainer-account-ci-secrets-npm)
- [GitHub — open-mercato/open-mercato Issue #14423: Potential security incident（SafeDep Threat Intel、2026年12月26日）](https://github.com/open-mercato/open-mercato/issues/14423)
- [GitHub — open-mercato/open-mercato](https://github.com/open-mercato/open-mercato)
- [StepSecurity](https://www.stepsecurity.io/)
- [SafeDep](https://safedep.io/)
