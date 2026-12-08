---
title: "HashiCorp ― CIで不正な活動、新しいリリースを一時制限"
date: 2026-12-08
region: overseas
tags: [HashiCorp, Terraform, サプライチェーン, GitHub Actions, CI/CD, 認証情報, 不正アクセス, 注意喚起]
description: "12月5日、HashiCorpのボットアカウント2つから、Vault・Packer・AWS／Google／Azureのプロバイダーなど12のリポジトリに秘密情報を盗むワークフローが置かれた。Aikidoは少なくとも6リポジトリから署名用の鍵・Terraform Registryの同期トークン・開発者サイトのVercelトークンなどが外に出たと分析。HashiCorpは12月7日（日本時間8日）に公表し、配布済みの版に改ざんの証拠はないとしつつ、新しいリリースを制限して認証情報を交換している。"
---

# HashiCorp ― CIで不正な活動、新しいリリースを一時制限

## 要点

### 何が起きたか

- **HashiCorpが自社CIへの不正な活動を認めた**。2026年12月5日にCI（継続的インテグレーション）で悪意のある可能性がある活動を見つけ、ビルド・署名・配布に使う認証情報への不正アクセスの有無を調べている。影響を受けた認証情報を特定して交換中で、念のため新しいソフトウェアのリリースを制限している（[HashiCorp HCSEC-2026-64（2026年12月7日）](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)）。
- **配布済みの版には、今のところ改ざんの証拠はない**。HashiCorpは「公開済みのコミュニティ版・エンタープライズ版が侵害された証拠は見つかっていない」とし、調査に応じて評価を更新するとしている（同）。
- **研究者の分析では、乗っ取られたボットアカウント2つが使われた**。Aikido Securityによると、`hc-github-team-secure-vault-core`と`hashibot-web`が12のリポジトリにGitHub Actionsのワークフローや Go のテストを置き、CIの秘密情報とクラウド用のIDトークンを盗んだ（[Aikido（2026年12月7日）](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。
- **外に出たとみられるのは、リリースを作って署名し公開するための一式**。署名用の鍵（`HC_RELEASES_KEY_PROD`など）、署名サービスSignoreの認証情報、Artifactoryのトークン、Terraform Registryへの同期トークン、複数のGitHubトークン、開発者サイトのVercel APIトークンなど（同）。Aikidoは既定ブランチ、リリース、開発者サイトの本番に不正なコードは見つけていない（同）。HashiCorpの公表文は、どの認証情報が盗まれたかを明らかにしていない。

### 影響を受ける製品

- Aikidoが挙げたのは、Vault、Consul、Packer、AWS／Google／Azure／HCPのTerraformプロバイダーと、インストール手順を載せる developer.hashicorp.com（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。
- StepSecurityによると、日本時間12月8日1:23の時点で、影響を受けたプロジェクトは事件後に1つもリリースを出していない。最新版はterraform-provider-aws v6.75.0（12月3日）、terraform-provider-azurerm v5.16.0（12月3日）、terraform-provider-google／google-beta v8.12.0（11月17日）、terraform-provider-hcp v0.115.0（10月22日）、Consul v2.1.1（12月1日）、Vault v2.2.2（11月12日）（[StepSecurity（2026年12月7日）](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。

### 今すぐやること

- **自動更新を止め、版を固定する**。Terraformは依存関係ロックファイル（`.terraform.lock.hcl`）で版とチェックサムを固定してコミットし、Dependabot・Renovate・`terraform init -upgrade`・`latest`タグによる更新をいったん止める（[HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)、[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。
- **12月5日より前に公開された版を使う**。新しい版が出たら、署名が通るかだけでなく、タグ・変更履歴・告知が正規のリリース経路にそろっているかを確かめる（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。
- **プロバイダーは公式の配布経路（Terraform Registry）から取る**。Webページのインストール手順をそのままコピーせず、別の情報源と突き合わせる（[HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)、[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。
- **HashiCorpのGitHub Actionsはタグでなくコミットハッシュで固定する**。StepSecurityは30のアクション用リポジトリでタグの移動や新しいリリースがないことを確認したうえで、今のタグが指すコミットに固定するよう勧めている（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。
- **ログで侵害の指標を探す**：HashiCorpが公開した`154.192.25[.]245`、`32.197.127[.]15`、`84.75.40[.]249`、`euploading[.]com`、`app.lhr[.]life`（[HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)）。

## 登場する組織・サービス

- **HashiCorp**：インフラの構築を自動化するTerraformや、秘密情報を管理するVaultなどを開発する企業。2025年2月にIBMが買収を完了した（[IBM Newsroom（2025年2月27日）](https://newsroom.ibm.com/2025-02-27-IBM-Completes-Acquisition-of-HashiCorp,-Creates-Comprehensive,-End-to-End-Hybrid-Cloud-Platform)）。今回、自社のCIとボットアカウントを悪用された当事者。
- **Terraformプロバイダー**：TerraformがAWS・Google Cloud・Azureなどを操作するためのプラグイン。インストール時にTerraformが署名とロックファイルのチェックサムを検証する（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。署名の鍵が盗まれたとみられるため、署名の検証だけでは安心できなくなった。
- **Aikido Security**：コード、クラウド、実行環境の脆弱性を見つけて直すセキュリティ製品を提供する欧州の企業（[Aikido](https://www.aikido.dev/about)）。今回の件を最初に公表した。
- **StepSecurity**：CI/CD、オープンソースのパッケージ、開発者の端末などをソフトウェアサプライチェーン攻撃から守る製品を提供する企業（[StepSecurity](https://www.stepsecurity.io/)）。GitHubの公開データから攻撃の流れを組み立て直した。

## 概要

- 攻撃者は、HashiCorpのボットアカウントの書き込み権限を使い、**新しいブランチにだけ**秘密情報を盗むワークフローを置いた。既定ブランチの保護は効かず、ワークフローはブランチへのpushだけで動いた（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。
- GitHubの不審ワークフロー検知は一部の実行を止めたが、攻撃者は約80分で手口を6回変え、最後は外部への通信を使わず、成果物（アーティファクト）とログに秘密情報を残すやり方に切り替えた（同）。
- 盗まれたとみられる認証情報は、まだ配布に使われた形跡はない。危ないのは「次のリリース」だというのが、Aikidoと StepSecurity の共通した見方（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)、[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。

> この記事では、HashiCorpの公表文、AikidoとStepSecurityの分析（いずれも筆者が原文を確認）を「事実」とします。盗まれた認証情報の中身は研究者がGitHubのログやメタデータから推定したもので、HashiCorpは確認していません。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日時（日本時間） | 出来事 |
| --- | --- |
| 12月5日 8:01 | Vaultの正規のボットによる毎時の同期が、この時刻を最後に止まる（12月4日23:01 UTC）（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)） |
| 12月5日 22:59 | `hc-github-team-secure-vault-core`が`hashicorp/vault`にブランチ`probe-6223-vault-31`をpush。ワークフロー`docs-check`が8つの秘密情報をlhr.lifeのトンネルへ送る（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)、[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)） |
| 12月5日 23:07〜 | azurermプロバイダーで全秘密情報の送信とOIDCトークンの取得を試し、プルリクエストを開いてリポジトリ自身のテストに不正なGoのテストを実行させる（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)） |
| 12月5日 23:16 | AWS／Google／Google Betaのプロバイダーへの同じワークフローは、GitHubが保留（action_required）にして実行されず（同） |
| 12月5日 23:21 | `hashibot-web`がVaultとConsulに空のブランチを作り、十数秒後に1つ目のボットが同じリポジトリへpush。2つのアカウントを同じ操作者が使っていたとみられる（同） |
| 12月6日 0:17〜0:20 | `echo hello`だけの「カナリア」で実行できるか確かめてから、外部通信なしで秘密情報をbase64にして1日保持のアーティファクトに保存（同） |
| 12月6日 3:47〜 | `hashibot-web`が開発者サイト（dev-portal）のプレビューURL登録スクリプトを書き換え、Vercelのトークンなどをwebhook.siteへ送る。Packerでは AWS の鍵を16進でログに出す（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)、[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)） |
| 12月7日 | Aikidoが分析を公表（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。StepSecurityがGitHubの公開データから組み立てた時系列を公表（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)） |
| 12月8日 3:51 | HashiCorpがセキュリティ速報HCSEC-2026-64を公表（18:51 UTC）（[HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)） |

## 技術的な問題点（根本原因）

### ブランチをpushできれば、秘密情報を読める（事実）

- GitHub Actionsでは、ブランチをpushできるIDなら、そのブランチにワークフローを置いて、リポジトリの秘密情報をすべて読み、リポジトリが信頼されているクラウドのOIDCトークンも要求できる。ワークフローは既定ブランチに届く必要がないため、`main`のブランチ保護は役に立たない（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。
- 今回のワークフローは`toJSON(secrets)`、`github.token`、実行環境の変数をまとめて外へ送り、AWS STS、Azure、GoogleのWorkload Identity、HashiCorp社内のCI用Vault向けにOIDCトークンを取ろうとした（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。

### 乗っ取られたのは長期のトークンを持つ「人間扱い」のボット（事実）

- 2つのアカウントはGitHub Appではなく、通常のユーザーとして作られたボット（machine user）で、2020〜2021年から使われていた。`hc-github-team-secure-vault-core`はVaultの`main`とリリース用ブランチに直接pushし、Vaultプラグインのリリースも出していた（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。
- StepSecurityは、Vault側のボットのトークンとみられる`ELEVATED_GITHUB_TOKEN`が、Vaultの17のワークフロー（`ci.yml`、`build.yml`、`test-go.yml`など）から参照されていると指摘する。同じリポジトリからのプルリクエストのたびに動くジョブで、そこで使う外部のアクションやGoの依存ライブラリのどれからでも読める状態だった（同）。
- 最初のトークンがどう盗まれたかは分かっていない（同）。HashiCorpも説明していない。StepSecurityは、`hashibot-web`のトークンは攻撃の途中で盗まれた可能性があるとの仮説を示している（同）。

### 秘密情報の伏せ字を、符号化でかわした（事実）

- GitHubはログに出た秘密情報の値を伏せ字にするが、符号化したものは伏せない。azurermのテストはAzureの証明書とパスワードをbase64で、Packerのワークフローは AWS の鍵を16進でログに出した（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。
- 送り出しの経路は、外部サーバーへのPOST、lhr.lifeのトンネル、webhook.site、1日保持のアーティファクト、公開ログの5つ（同）。

### 防げたところもある（事実）

- CI用のVaultはGitHubがホストするランナーからの接続を拒み、ログインは成功しなかった。AWS STSは一部のロール引き受けを拒否した。GitHubの不審ワークフロー検知は一部の実行を保留にし、自前ランナー向けのジョブは取り消された（[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。

### 分かっていないこと

- 最初のボットの認証情報がどう取られたか。
- HashiCorpが実際にどの認証情報を交換したか、署名用の鍵を作り直したか。
- 非公開リポジトリ`hashicorp/vault-enterprise`に何かが書き込まれたか。攻撃者はそのリポジトリのブランチを再利用ワークフローとして呼び出そうとしていた（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[攻撃者] -->|経路は不明| B[ボットのトークン<br/>hc-github-team-secure-vault-core]
    B -->|新しいブランチにpush| C[GitHub Actionsのワークフロー<br/>docs-check などの名前]
    B -->|プルリクエストを開く| D[リポジトリ自身のテストで<br/>不正なGoテストを実行]
    C --> E[秘密情報・OIDCトークン]
    D --> E
    E -->|POST・トンネル・webhook.site| F[攻撃者のサーバー]
    E -->|base64や16進でログ・アーティファクトへ| G[GitHub上に残る]
    E --> H[hashibot-webのトークン?<br/>途中で盗まれた可能性]
    H -->|開発者サイトのプレビュー| I[Vercelトークン]
    E -.->|まだ使われた形跡なし| J[署名・公開して<br/>改ざん版を配布するおそれ]
```

## なぜ防げなかったか・構造的要因の考察

- **「ブランチ保護」と「秘密情報の保護」が別物になっている**：多くの組織は`main`への変更をレビューで守るが、秘密情報はどのブランチのワークフローからも読める設定のままになりやすい。今回、リリース用の鍵が使い捨てのブランチから読めたのは、その隙間を突かれたもの（考察。[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)は、リリース用の秘密情報を保護ブランチに限ったEnvironmentへ移すべきだったと指摘）。
- **長く使うボットのトークンは、置かれた場所の数だけ盗まれる機会がある**：17のワークフローから参照されるトークンは、そのどれか1つ、あるいはそこで動く依存関係のどれか1つから漏れうる（考察。[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。
- **検知はあったが止める仕組みではなかった**：HashiCorp自身の「Workflow Security Audit」チェックは不正なプルリクエストのたびに失敗を報告したが、助言扱いで他のジョブは動き続けた（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。攻撃は土曜日に行われた（同）。週末に誰も見ない警告は、止める仕組みとしては働かない（考察）。
- **公開ワークフローが「盗む物の一覧」になった**：攻撃者が名前を指定して読んだ秘密情報は、日付入りの名前も含めて、すべて公開リポジトリのワークフローに書かれていた（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。ただし社内のCI用Vaultのホスト名などは公開コードになく、攻撃者は別の情報源も持っていた（同）。
- **署名は「誰が作ったか」を示すだけ**：署名鍵とリリース用トークンがそろって盗まれると、正しい署名付きの改ざん版を作れる。利用者側は署名に加えて、正規の経路・タイミング・変更履歴で確かめるしかない（考察。[Aikido](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)）。

## 運用者向けの具体的な対策と検知ポイント

### HashiCorp製品を使う側

- 上の「今すぐやること」に加え、CIの中で`terraform init`を実行するジョブが、ロックファイルなしで最新のプロバイダーを取ってこないかを確かめる（考察）。
- HashiCorpの続報（HCSEC-2026-64の更新）で、認証情報の交換と新しい署名鍵の扱いが示されるまで、自動更新の再開を待つ（考察）。

### 自分のGitHub Actionsを守る側（StepSecurityの提案を中心に）

- **リリース用の秘密情報はEnvironmentに移し、`main`や`release/*`のデプロイジョブからしか読めないようにする**（[StepSecurity](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)）。
- **クラウド側のOIDC信頼ポリシーで、リポジトリだけでなくブランチ（`ref`や`job_workflow_ref`）も条件にする**。`repo:<org>/<repo>:*`だけを見る設定なら、今回のトークン要求は通っていた（同）。
- **人間扱いのボットと長期のPATをやめ、権限を絞った短命トークンのGitHub Appに置き換える**（同）。
- **既定以外のブランチでの`.github/workflows/`、`.github/actions/`、新しい`*_test.go`などの追加・変更を通知し、セキュリティチェックは失敗したら止まるようにする**（同）。
- **ボットのコミットで、これまでに使われたことのない作者メールアドレスが現れたら警告する**。攻撃者のコミットは、正規のボットが一度も使っていない`@ibm.com`のアドレスで、最初のpushで検知できた（同）。
- **ランナーの外向き通信を許可リストで絞る**。ただし、アーティファクトやログに符号化して残す手口は防げないので、それだけに頼らない（同）。

## 参考リンク

- [HashiCorp：HCSEC-2026-64 - Security Update Regarding HashiCorp CI Systems（2026年12月7日）](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)
- [Aikido Security：Stolen HashiCorp release keys put Terraform and Vault users at risk（2026年12月7日）](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)
- [StepSecurity：Six Payloads in 80 Minutes: How the HashiCorp CI Attacker Adapted When GitHub Pushed Back（2026年12月7日）](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)
- [The Register：HashiCorp's keys to the kingdom allegedly nicked in GitHub raid（2026年12月7日）](https://www.theregister.com/security/2026/12/07/hashicorps-keys-to-the-kingdom-allegedly-nicked-in-github-raid/5314969)
- [IBM Newsroom：IBM Completes Acquisition of HashiCorp（2025年2月27日）](https://newsroom.ibm.com/2025-02-27-IBM-Completes-Acquisition-of-HashiCorp,-Creates-Comprehensive,-End-to-End-Hybrid-Cloud-Platform)
