---
title: "Ansible Galaxy ― 本番環境への侵入でコレクション配布を停止"
date: 2026-12-29
region: overseas
tags: [Ansible Galaxy, 不正アクセス, サプライチェーン, ゼロデイ, 認証情報, CI/CD, サービス停止]
description: "Ansibleの自動化コードを配布するAnsible Galaxyで、12月7日にゼロデイ脆弱性を悪用した侵入があったとLavaが公表した。StepSecurityの分析では、アップロードされたコードがサーバー上で実行され、クラウドやデータベースの認証情報、利用者のGitHub OAuthトークンが狙われた。調査した1,026版では悪意ある変更は見つかっていない。"
---

# Ansible Galaxy ― 本番環境への侵入でコレクション配布を停止

## 要点

### 影響範囲

- Lavaは、2026年12月7日以降にAnsible Galaxyから直接、またはミラーやキャッシュを経由してダウンロードしたコレクションの完全性を確認するよう求めている（[Lava](https://lava.security/blog/ansible-galaxy-compromise)）。
- 調査した範囲で、利用者がインストールするコレクションへの悪意ある変更は見つかっていない。攻撃コードが実行されたのはGalaxyのサーバー側で、コレクションのインストールによって実行されたわけではない（[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
- 利用者によるアップロードを受け付ける自前運用の galaxy_ng や Private Automation Hub も、StepSecurityが対策の対象として挙げている（同）。

### 今すぐやること

- Galaxy で GitHub を使ってログインしたことがある場合は、GitHub の設定で「Ansible Galaxy」OAuthアプリの認可を取り消し、公開用の Galaxy API トークンを更新する（[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
- 12月7日以降のダウンロードを調べ、CIのキャッシュや内部リポジトリを削除・再同期せずに保全する（同）。
- 保存しておいたファイルを、承認時のハッシュや公開元のソースなど、Galaxy以外の情報と照合する（[Lava](https://lava.security/blog/ansible-galaxy-compromise)、[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。

## 登場する組織・サービス

- **Ansible / Ansible Galaxy**：Ansibleは、サーバーやネットワーク機器の設定、アプリケーションの配置などを自動化するオープンソースのツール。Ansible Galaxyは、その自動化コードをコレクションやロールとして共有する公開レジストリで、今回侵害された配布基盤（[Lava](https://lava.security/blog/ansible-galaxy-compromise)）。
- **Ansible Community**：Ansibleのコミュニティ。Ansible Galaxyを無償のコミュニティサイトとして説明しており、今回のインシデントと停止措置を公表した（[Ansible Community Forum](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041)）。
- **Red Hat**：Linuxや自動化などのオープンソース製品を提供する企業（[Red Hat](https://www.redhat.com/en/about/company)）。Lavaから今回の報告を受け、同じ取り込み処理を使う自社のAutomation Hubもホストしている（[Lava](https://lava.security/blog/ansible-galaxy-compromise)、[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
- **Lava**：データセンター向けのセキュリティ製品を提供する企業（[Lava](https://lava.security/)）。今回の侵害を発見して報告した（[Lavaの報告](https://lava.security/blog/ansible-galaxy-compromise)）。
- **StepSecurity**：開発端末、レジストリ、リポジトリ、CI/CDを悪意あるパッケージから守るソフトウェアサプライチェーンのセキュリティ企業（[StepSecurity](https://www.stepsecurity.io/)）。攻撃内容の分析と、公開されていたコレクションの検証を行った（[StepSecurityの分析](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。

## 概要

- Lavaは2026年12月26日、攻撃者がゼロデイ脆弱性を悪用してAnsible Galaxyの本番基盤を侵害したことを発見し、同日Red Hatに報告した（[Lava](https://lava.security/blog/ansible-galaxy-compromise)）。
- Ansible Communityは12月28日にセキュリティインシデントを公表し、サイト停止、認証情報の更新、全セッションの無効化を行ったと説明した（[Ansible Community Forum](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041)）。
- StepSecurityは公開ミラーに残った攻撃者のアップロードから経緯を分析した。Red Hat自身は根本原因を公表していない（[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。

## 何が起きたか（時系列）

| 日時（JST） | 出来事 | 出典 |
| --- | --- | --- |
| 12月7日 18:11〜18:22 | 1つの名前空間から、Galaxyの取り込み処理内でコードを実行する目的のアップロードが14件行われた | [StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure) |
| 12月26日 | Lavaが侵害を発見し、Red Hat Product Securityに報告 | [Lava](https://lava.security/blog/ansible-galaxy-compromise) |
| 12月27日 01:25 | Galaxyを停止。当初は保守として告知 | [StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure) |
| 12月28日 04:24 | Red Hatが、取り込み処理で文書生成用のコマンドを実行しない設定変更を公開リポジトリに記録 | [StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure) |
| 12月28日 23:20 | Ansible Communityの告知が更新され、セキュリティインシデントと封じ込め措置を説明。調査中はサイトを停止したままとした | [Ansible Community Forum](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041) |

## 技術的な問題点（根本原因）

**事実（Lava）**

- Lavaは、侵入に使われたのはゼロデイ脆弱性だとしている。Red Hatとの調整のため、脆弱性の技術的な詳細は公開していない（[Lava](https://lava.security/blog/ansible-galaxy-compromise)）。

**事実（StepSecurity）**

- StepSecurityの分析によると、公開者がコレクションをアップロードすると、Galaxyの取り込み処理（import worker）は文書ページを作るために `ansible-doc` を実行していた。このツールは、共通の文書部品やプラグインを解決するためにコレクション内のPythonファイルを読み込むため、それらのファイルの最上位に書かれたコードが取り込み処理の中で実行される（[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
- 取り込み処理は、GalaxyのPostgreSQLデータベースのパスワード、ストレージへのアクセス権、Kubernetesのサービスアカウントトークンを持っていた。このため、Galaxyの公開アカウントを持つ者がGalaxyのサーバー上でコードを実行できる状態だったと同社は分析している（同）。
- 12月27日（UTC）にRed Hatがこの処理を無効にした設定変更は、Red HatがホストするAutomation Hubの配備設定に対するものだった。Automation Hubと自前運用のものも含め、同じ取り込み処理が使われている。Automation Hubで悪用されたかどうかは明らかになっていない（同）。

## 攻撃・侵入経路

```mermaid
flowchart TD
  A[攻撃者] -->|細工したコレクションをアップロード| B[Ansible Galaxy]
  B --> C[取り込み処理が文書生成のために<br/>Pythonコードを読み込む]
  C --> D[取り込み処理の認証情報にアクセス]
  D --> E[クラウド・Kubernetes・データベース]
  E --> F[利用者のGitHub OAuthトークンや<br/>管理者のパスワードハッシュを検索]
  D -->|Galaxyのインポートエラーログ| A
```

**事実（StepSecurity）**

- 攻撃者のコードは、環境変数、クラウドの認証情報、設定ファイル、Kubernetesのトークンを調べ、続いてKubernetesクラスタ内の情報を列挙した。後の段階ではデータベースに接続し、利用者のGitHub OAuthトークン、管理者アカウントのパスワードハッシュ、連携済みGitHubアカウントの件数を問い合わせていた（[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
- 結果は標準エラー出力に書き出され、処理は意図的に失敗させられていた。Galaxyはインポートエラーのログをアップロードした人に表示するため、攻撃者はそこから結果を読み取れた。外部の指令サーバーは使われておらず、防御側が遮断できるネットワーク上の指標はない（同）。
- 使われた名前空間は6月から存在し、通常のコレクションが公開されていた。所有者が行ったのか、アカウントが乗っ取られたのかは分からない（同）。
- StepSecurityは、「攻撃者がAWSアクセスキーと管理者の認証情報を入手した」という内容を公開報道として紹介している。攻撃者が認証情報をその後どう使ったかは分かっていない（同）。Lavaは、攻撃の速さからAIツールが使われた可能性に触れているが、断定はしていない（[Lava](https://lava.security/blog/ansible-galaxy-compromise)）。

**事実（配布物の検証）**

- StepSecurityは、12月7日から26日までに公開された1,026のコレクション版を回収し、公開元のgitタグまたは前の版と比較した。依存関係の変更も調べ、ダウンロード可能なコレクションに悪意ある変更は見つからなかった（[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
- 人気のある150コレクションについては、2つの独立したミラーを比較した。公式のAnsibleコンテナイメージに含まれるコレクションを実行した試験でも、予期しない通信や永続化は見られなかった（同）。
- ただし、同社は完全に安全とはしていない。回収できなかった差し替えアーカイブ、旧形式のロールが参照するリポジトリの変更、ミラーの最終更新後の変更、特定の利用者にだけ異なる内容が配布された場合は確認できていない（同）。

## なぜ防げなかったか・構造的要因の考察

**考察**

- 文書を生成する処理が、外部から投稿されたコードを実行する処理になっていた点が根本にあると考えられる。自動取り込みや検査のような補助的な処理でも、信頼できないコードを実行すれば、公開レジストリの内部権限に届き得る。こうした処理は、クラウドやデータベースの認証情報を持たない隔離環境に分けるべきだったと考えられる。
- インポートエラーのログは、公開者が失敗の原因を知るための通常の機能である。今回はそれが情報の持ち出しに使われた。外部への不審な通信を監視するだけでは、サービス自身の画面を通じた持ち出しは見つけにくい。
- Ansibleの自動化は、多数のサーバーやネットワーク機器に高い権限で変更を加える。配布元が侵害されると、利用者がコードを検査して承認した同じバージョン名でも、後から取得した中身が同じとは限らない。コミュニティのコレクションは署名されておらず、アーカイブ自身に含まれるファイル一覧との照合では、アーカイブごと差し替えられた場合を検出できない。
- 最初の攻撃から発見まで約3週間あり、その間もGalaxyはダウンロードを提供していた。このような配布基盤の侵害では、利用者が自分の取得記録を残していなければ、影響範囲を後から確定できない。

## 運用者向けの具体的な対策と検知ポイント

**事実（研究者の推奨）**

1. Red Hatが影響したバージョンの有無を公表するまで、Galaxyの再開後も再ダウンロードせず、手元のコピーを使う。対象には、固定していた古いバージョンの再取得や、使い捨てのCIランナーでの取得も含める（[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
2. 初回のビルドで保存したアーカイブやログを保全する。再取得したファイルは現在配布されている内容を示すだけで、当時受け取った内容とは限らない（[Lava](https://lava.security/blog/ansible-galaxy-compromise)）。
3. 保存したアーカイブのSHA-256を承認時の値と比較する。なければ、公開元のgitタグやGitHubリリース、承認済みビルドのコピーと比較する。依存関係の一覧（`MANIFEST.json`、`requirements.txt`）も前回使った版と比べる（[Lava](https://lava.security/blog/ansible-galaxy-compromise)、[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
4. ロールについては、想定したGitHubリポジトリから取得されたか確認する（[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
5. 説明できない差異があれば使用を止め、その自動コードが実行されたすべてのホストを調査対象にする。CIの秘密情報だけでなく、クラウド、SSH、Ansible Vault、ネットワーク機器の認証情報も更新する（[Lava](https://lava.security/blog/ansible-galaxy-compromise)、[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。
6. 自前のgalaxy_ngなどで利用者のアップロードを受け付けている場合は、修正が提供されるまで取り込み設定で `run_ansible_doc = False` にする。12月7日以降の取り込みを確認し、取り込み処理が持つ認証情報を更新する（[StepSecurity](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)）。

**検知の手がかり（考察）**

- CIやプロキシのログから、`galaxy.ansible.com` への通信や、ビルドごとの `ansible-galaxy install` の実行を抽出すると、対象期間に取得したジョブを特定できる。
- 自前のレジストリでは、短時間に同じ公開者が繰り返しアップロードしてインポートエラーになっている記録や、エラーログに認証情報の名前やデータベースの内容が含まれていないかを確認する。
- 今後のビルドでは、承認したアーカイブ自体とハッシュを組織内に保存し、固定したハッシュと一致する場合だけインストールする運用にすると、再配布時の差し替えを検出しやすい。

## 参考リンク

- [Ansible Community Forum — galaxy.ansible.com is currently down（2026年12月28日更新）](https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041)
- [Lava — Lava Uncovers Breach of Ansible’s Official Registry（2026年12月28日）](https://lava.security/blog/ansible-galaxy-compromise)
- [StepSecurity — Ansible Galaxy Compromise: What We Verified Across 1,026 Collection Versions, and How to Check Your Exposure（2026年12月28日）](https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure)
- [Lava — Data Center Security](https://lava.security/)
- [StepSecurity — 公式サイト](https://www.stepsecurity.io/)
- [Red Hat — About](https://www.redhat.com/en/about/company)
