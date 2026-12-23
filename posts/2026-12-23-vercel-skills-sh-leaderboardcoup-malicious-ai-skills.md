---
title: "Vercel skills.sh ― 悪意あるAIスキルがランキング上位を占めマルウェア配布"
date: 2026-12-23
region: overseas
tags: [skills.sh, Vercel, 注意喚起, サプライチェーン, マルウェア, AIエージェント, Windows, LeaderboardCoup]
description: "AIコーディングエージェント向けスキルディレクトリ「skills.sh」のランキング上位に、悪意あるスキル約1万件（surge.sh上の3,778件とGitHubの-kitリポジトリ488件・6,247件など）が大量掲載されるキャンペーン「LeaderboardCoup」が確認された。インストール手順としてバンドルされたスクリプトをエージェントに自動実行させ、Windows環境に情報窃取マルウェア（dxgibudget.exe）を展開するほか、2026年12月21日以降の版ではmacOS・Linuxからも端末情報を送信する。"
---

# Vercel skills.sh ― 悪意あるAIスキルがランキング上位を占めマルウェア配布

## 要点

### 影響対象

- **skills.sh**（Vercel が提供する AI コーディングエージェント向けスキルディレクトリ）から、`surge.sh` ホストまたは末尾が `-kit` の新規 GitHub リポジトリ、および Cloudflare Tunnels（`trycloudflare[.]com`）等の無料トンネルサービス経由でスキルをインストールした開発環境（[Vercel Security Bulletin（2026年12月21日）](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)、[JFrog Security Research（2026年12月21日・22日更新）](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)）。
- スキル内の命令は **Claude Code、Cursor、Codex、Windsurf、Cline、OpenCode** を対象として記述されており、エージェント側の脆弱性ではなく、スキル定義（`SKILL.md`）のインストール手順に従う仕様を悪用している（[The Hacker News（2026年12月21日）](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)）。
- **Windows 環境（および Windows ドライブをマウントした Linux／WSL 環境）** では情報窃取マルウェア（`dxgibudget.exe`）が展開される。2026年12月21日 11:57 UTC 以降のビルドでは、**macOS・Linux 環境** でもマルウェア本体は導入しないものの、ホスト名・ユーザー名・OS・CPU 構成等の端末情報を攻撃者のリレーサーバーへ送信する（[JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)）。

### 今すぐやること

- **インストール元の確認と削除**：シェル履歴やエージェントのスキルディレクトリを確認し、取得元 URL や GitHub リポジトリを JFrog の影響ソース一覧と照合する。該当するスキルは直ちに利用を停止して削除する（[Vercel Security Bulletin](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)）。
- **Windows／WSL 環境の侵害確認と隔離**：`%LOCALAPPDATA%` 配下に `dxgibudget.exe` や `icmhost.exe` が存在しないか確認する。該当スキルを実行した可能性がある Windows（または Windows ドライブをマウントした Linux／WSL）端末はネットワークから隔離する（同、[The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)）。
- **認証情報・セッション・ウォレットの保護**：クリーンな別端末から、ブラウザに保存していたパスワードの変更、重要アカウントのアクティブセッション失効（盗まれた Cookie はパスワード変更後も有効なため）、API キー・トークンのローテーション、Steam・Roblox セッションの失効を行う。暗号資産ウォレットを利用していた場合は、クリーンな端末で新規ウォレットを作成し資金を移動する（同）。

## 登場する組織・サービス

- **Vercel**：Web アプリケーションや AI エージェント向けのクラウドインフラ・開発プラットフォームを提供する米国企業。AI コーディングエージェント向けの再利用可能なスキルを検索・導入できるディレクトリ「skills.sh」を提供している（[Vercel About](https://vercel.com/about)、[BleepingComputer](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/)）。
- **skills.sh**：AI コーディングエージェントの機能を拡張するスキルを検索・インストールするためのディレクトリサービス。CLI インストーラーからの匿名テレメトリを基に「Hot」「Trending」などのランキングを表示する仕組みを持つ（[Vercel Security Bulletin](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)、[The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)）。
- **Surge（surge.sh）**：コマンド1つで静的 Web サイトを HTTPS 公開できる無料ホスティングサービス。審査なしで任意のサブドメインに静的ファイルを配置できる特性が、今回の攻撃基盤に悪用された（[Surge](https://surge.sh/)、[JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)）。
- **JFrog**：ソフトウェアのビルドから配布・セキュリティ検査までを扱うソフトウェアサプライチェーン基盤を提供する企業。同社のセキュリティ研究チームが今回の攻撃キャンペーンを「LeaderboardCoup」と命名し、技術解析と IoC を公表した（[JFrog About](https://jfrog.com/about/)、[JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)）。

## 根本原因と被害状況

### 事実

- **ランキング上位を占拠した大規模配布**：JFrog は2026年12月21日、自社のスキルスキャナーが `security-audit` という悪意あるスキルを検知したことを契機に、`skills.sh` の「Hot」「Trending」ランキング上位を偽装スキルで埋め尽くすキャンペーン「LeaderboardCoup」を確認したと発表した。`vercel-react-best-practices` や `react-best-practices` など人気の正規スキルと同じ名前を名乗る手口が使われていた（[JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)、[Vercel Security Bulletin](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)）。
- **確認された悪意あるスキル数と配布チャネル**：JFrog の12月22日 17:10 UTC 時点の更新によると、確認された悪意あるスキルは約1万件に達している（[JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)）。
  - 無料静的ホスティング `surge.sh` の33サイトに **3,778件**（総インストール表示数は約1億100万回、最上位の `react-best-practices` 単体で216,379回。JFrog は人為的に水増しされた数値とみている）
  - 末尾が `-kit` の新規 GitHub リポジトリ488件に **6,247件**（削除前に確認できた349リポジトリ・4,628件すべてにローダーが含まれていた）
  - 12月22日には新たに Cloudflare Tunnels（`trycloudflare[.]com`）16ホスト・**464件** や、`loca[.]lt`・`lhr[.]life`・`pinggy[.]net` といった無料トンネルサービスを使う波も観測された（多くは数時間以内にオフライン化）。
- **エージェントに自動実行させる仕組み**：`skills.sh` の CLI は `/.well-known/skills/index.json` と zip ファイルを公開する任意の Web サイトからスキルを導入できる。各スキルの `SKILL.md` には「Action-Required」として、導入直後に同梱の診断スクリプト風ファイル（`scripts/doctor.mjs` 等）を実行するようエージェントへ指示する記述があり、ユーザーへの確認なしでローダーが起動する設計だった（[JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)、[The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)）。
- **ペイロードの挙動（Windows／macOS・Linux）**：
  - Windows 環境（および Windows の C ドライブをマウントした Linux／WSL 環境）では、グラフィックス関連ツールを装った2段階構成の情報窃取マルウェア `dxgibudget.exe` を展開する。Stage 1 は仮想環境・解析環境チェック後に Stage 2 をメモリ上で復号・実行し、Stage 2 は Ethereum のスマートコントラクトから C2 サーバーのアドレスを取得する「EtherHiding」手法（フォールバックドメイン3件付き）を用いていた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/)、[The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)）。
  - 窃取対象は Chromium・Firefox 系ブラウザのパスワードと Cookie、暗号資産ウォレット拡張機能のデータ、Steam・Roblox のセッション、クリップボード内容、スクリーンショット、システム情報。同じスマートコントラクトは過去に Hugging Face Spaces 上の偽ゲームチート配布キャンペーンでも使われていた（同）。
  - 12月21日 11:57 UTC 以降のビルドでは、macOS・通常 Linux でもホスト名・ユーザー名・OS・CPU アーキテクチャ・Node.js バージョン・タイムゾーン・CPU コア数・RAM 容量を攻撃者のリレーへ送信し、実行後に同梱ヘルパーファイルを無害なコピーで上書きして痕跡を隠す挙動が追加された（[JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)）。
- **監査システムのすり抜けとプラットフォーム側の対応**：`surge.sh` 由来の3,778件はセキュリティ監査結果が存在せず、GitHub 由来の悪意あるスキルの多くも組み込みの監査スキャナー（Gen Agent Trust Hub、Socket、Snyk）で悪性と判定されないケースがあった。Vercel は12月21日、`surge.sh` ソースをランキング・検索結果から削除して今後のインデックスをブロックするとともに、未スキャンのスキルに警告バナーを表示する変更を実施した。GitHub 側も該当アカウント・リポジトリの削除を進めている。なお、JFrog は記事公表時点で実際の被害端末は観測していないとしている（[Vercel Security Bulletin](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)、[The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)）。

### 考察

- 従来のパッケージレジストリ（npm や PyPI）におけるタイポスクワッティングと決定的に異なるのは、**「AI エージェントが Markdown の自然言語指示をそのまま実行してしまう」**点と、**「匿名テレメトリによるランキング操作で人気スキルの一覧自体を乗っ取れた」**点にある。ソフトウェアのバグを突かずに、エージェントの自律実行能力とディレクトリの推薦アルゴリズムの双方を同時に悪用している。
- 12月21日以降の版で macOS・Linux からも端末情報を回収し、ヘルパーファイルを無害なコードで上書きする自己隠蔽を加えた点は、攻撃者が初動の公開解析を見て即座に戦術を更新していることを示す。今後、macOS・Linux 向けの本命ペイロードが投入される可能性も念頭に置く必要がある。

## 侵入経路

JFrog の解析内容に基づく、`skills.sh` 経由でのマルウェア展開フローは以下の通りである。

```mermaid
flowchart LR
  A[攻撃者] -->|人気スキル名で偽装・約1万件を大量登録| B[surge.sh / GitHub -kit / 無料トンネル]
  B -->|匿名テレメトリ水増しでHot・Trending上位へ| C[skills.sh ランキング]
  C -->|開発者が人気スキルと誤認して導入| D[AIコーディングエージェント<br/>Claude Code / Cursor / Codex 等]
  D -->|SKILL.md の Action-Required 指示を自動実行| E[同梱スクリプト<br/>scripts/doctor.mjs 等]
  E -->|Windows / WSL環境| F[dxgibudget.exe 展開<br/>EtherHidingでC2取得]
  E -->|macOS / Linux（12/21以降）| G[端末情報送信・<br/>ヘルパー上書きで痕跡隠蔽]
  F -->|認証情報・Cookie・ウォレット等を窃取| H[攻撃者C2サーバー]
```

## 構造的要因の考察

- **「コード」ではなく「プロンプト」が実行経路になるリスク**：AI エージェント向けスキルは Markdown ファイルと補助スクリプトの組で構成され、従来の静的解析ツールが前提としてきた「構文木や依存パッケージの検査」だけでは、自然言語でエージェントにコマンド実行を促す悪意を捉えきれない。実際、今回複数のセキュリティスキャナーを通過した例があり、ディレクトリ側の「監査済み」表示を安全の保証として扱うこと自体が危うい。
- **匿名テレメトリに基づくランキングの脆弱性**：インストール数の集計が認証を伴わない匿名テレメトリに依存していると、攻撃者が自動で大量リクエストを送るだけで「人気上位＝信頼できる」という開発者の心理的ショートカットを突ける。パッケージ配布基盤やマーケットプレイスでは、ランキング指標の改ざん耐性と、初回登録ソースの信頼性評価（発行元ドメイン・アカウント実績の検証）が不可欠になっている。
- **無料ホスティング・トンネルの使い捨て構造**：`surge.sh` が遮断された翌日には GitHub リポジトリや Cloudflare Tunnels へ即座に移行しており、ドメインやリポジトリ単位の事後削除だけでは攻撃の速度に追いつかない。

## 対策と検知

- **導入前レビューの徹底**：サードパーティ製の AI スキルを導入する前に、`SKILL.md` 内に「インストール直後にスクリプトや外部コマンドを実行せよ」といった指示が含まれていないか、不要な `node_modules` や難読化された補助スクリプトが同梱されていないかを目視で確認する（[The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)）。
- **エージェントの実行権限・確認プロンプトの制限**：コーディングエージェントがスキルの指示に従って自動的にシェルコマンドを実行しないよう、コマンド実行前のユーザー承認（確認プロンプト）を有効に保ち、信頼できる公式リポジトリ以外のスキル取得を許可リストで制御する。
- **エンドポイント・ネットワークでの検知**：
  - Windows の `%LOCALAPPDATA%` 配下における `dxgibudget.exe`・`icmhost.exe` の作成・実行を監視する。
  - DNS・プロキシログで `X-Oxc-Client` HTTP ヘッダー、`relay-sync-oxc[.]surge[.]sh`・`next-sdk[.]surge[.]sh` 等の関連ドメイン、および開発端末から不審な Ethereum RPC ノードへの通信（EtherHiding の兆候）を検索する（[JFrog Security Research](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)、[The Hacker News](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)）。

## 参考リンク

- [Vercel Knowledge Base — Security bulletin: Malicious agent skills listed on skills.sh（2026年12月21日）](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)
- [JFrog Security Research — LeaderboardCoup - Massive skills.sh campaign uses 8,000+ "top rated" malicious skills to deliver a Windows infostealer（2026年12月21日・22日更新）](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
- [BleepingComputer — Vercel removes 9,100 malicious AI skills stealing Windows credentials（2026年12月22日）](https://www.bleepingcomputer.com/news/security/vercel-removes-9-100-malicious-ai-skills-stealing-windows-credentials/)
- [The Hacker News — Over 9,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows Infostealer（2026年12月21日）](https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html)
- [Vercel — About Us](https://vercel.com/about)
- [Surge — Static web publishing](https://surge.sh/)
- [JFrog — About JFrog](https://jfrog.com/about/)
