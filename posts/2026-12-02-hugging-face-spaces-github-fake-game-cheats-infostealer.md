---
title: "Hugging Face・GitHub ― 偽のゲームチートのページで情報窃取マルウェアを配布"
date: 2026-12-02
region: overseas
tags: [Hugging Face, GitHub, マルウェア, 情報窃取, ClickFix, AI, Windows, 注意喚起]
description: "JFrogは、Hugging Face Spacesの3,501ページとGitHubの1,559リポジトリが組になってゲームのチートやボットを装い、PowerShellのコマンドを貼り付けさせるか、パスワード付きZIPのインストーラーを実行させていたと報告した。回収した実体は、ブラウザのパスワードやCookie、Roblox・Steamのセッションを盗む情報窃取型のマルウェアで、送り先のサーバーはEthereumのスマートコントラクトから読み出していた。"
---

# Hugging Face・GitHub ― 偽のゲームチートのページで情報窃取マルウェアを配布

## 要点

### 影響を受けるもの

- **Hugging Face SpacesやGitHubで「ゲームのチート・自動化ツール」を探してダウンロードしたWindowsの利用者**。JFrogは、Hugging Face Spacesの3,501ページが、GitHubの1,559リポジトリと組になって偽のチートやボットを宣伝しているのを見つけた（[JFrog Security Research: Game Cheats, Real Theft（2026年12月1日）](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- 被害の始まりは、利用者が案内に従って**PowerShellのコマンドを貼り付けて実行するか、ZIPの中のインストーラーを実行したとき**（同、[The Hacker News](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)）。
- 回収した実体は、ブラウザのパスワード・Cookie・履歴・自動入力・拡張機能のデータ、Roblox・Steamのセッション、クリップボード、画面のスクリーンショットを狙う**情報窃取型のマルウェア**。既知のマルウェアファミリーには結び付けられていない（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- **被害者の数は分かっていない**。数字はおとりのページとリポジトリの数で、感染した端末の数ではない（[The Hacker News](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)）。
- Hugging Faceは該当するSpacesを無効にした。GitHubはそれ以前の約500リポジトリの波をアカウントごと削除しており、報告を受けて調べている（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。

### 今すぐやること

- **チートや自動化ツールのページが示すコマンドを、Win+R・PowerShell・ターミナルに貼り付けない**。テキストを取ってきてそのまま実行するコマンドは強い危険信号（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- 「Verified」の表示、ウイルス対策の「Clean」バッジ、一致するハッシュ値、パスワード付きのZIPを安全の証拠と考えない（同）。
- **すでに実行してしまったら**：端末をネットワークから外し、インシデント対応の支援を受ける。別のきれいな端末から、ブラウザに保存していたアカウント、Steam、Robloxなどのセッションを切ってパスワードとトークンを変える。ダウンロードしたファイルとログは調査のために残す（同）。
- セキュリティ担当者は、JFrogが公開した対象のSpaces・リポジトリ・モデルの一覧と、侵害の痕跡（IOC）で調べる（同）。

## 登場する組織・サービス

- **Hugging Face Spaces**：AIの機械学習のデモを手早く作って公開できるHugging Faceのサービス。Gradio、Docker、静的（static）の3種類から作り方を選べる（[Hugging Face: Spaces Overview](https://huggingface.co/docs/hub/spaces-overview)）。静的なSpaceは普通のWebページを置けるので、おとりのページにAIは必要ない（[The Hacker News](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)）。今回、おとりの入口に使われた。
- **GitHub**：ソースコードを置いて共有するサービス。今回は、オープンソースのツールのように見せるリポジトリと、外部のダウンロードページへ誘導する文書の置き場に使われた（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- **JFrog**：ソフトウェアのビルド成果物（バイナリ）の管理と配布、更新のための開発運用基盤「JFrog Platform」を提供する会社（[JFrog: About](https://jfrog.com/about/)）。同社のセキュリティ研究チームが今回の作戦を見つけて分析し、Hugging FaceとGitHubに報告した（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。

## 概要

- JFrogは、11月29日〜30日（UTC）の約11時間で、攻撃者が2週間前に登録された1,557のGitHubアカウントに1,559のおとりリポジトリを作り、Hugging Faceの175アカウントに3,501のおとりページを置いたことを突き止めた（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- 例として追ったのは、Robloxのスクリプト・自動化ツールを名乗る「Peroxide Script GUI」。Space → GitHubのダウンロード用の文書 → 「確認済みのリリース」を装った外部のページ、とたどらせ、そこでPowerShellのコマンドを貼り付けさせるか、パスワード付きのZIPを落とさせる（同）。
- ZIPの中のインストーラーはGo製で、中に隠したWindowsの実行ファイルをメモリ上で動かす。その実体が情報窃取型のマルウェアで、送り先のサーバーのアドレスはEthereumのスマートコントラクトから読み出す（同）。

> この記事では、JFrogの技術分析を「事実」とし、報道で補った点はそう明記します。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日時 | 出来事 |
| --- | --- |
| 11月中旬 | おとりのリポジトリを置くGitHubアカウント1,557件が登録される（JFrogの言う「2週間前」）（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)） |
| 11月25日 | 最も古い波の跡。Hugging Faceのページに名前だけが残る1リポジトリ（同） |
| 11月27日 | 送り先を記録したスマートコントラクトが書き換えられ、送り先が voltolse[.]com から tefhvibe[.]com に変わる（同） |
| 11月28日ごろ | 前の波（約500リポジトリ）が公開。その後GitHubがアカウントごと削除（同） |
| 11月29日20:50〜30日8:00前（UTC） | 今の波。約30秒に1つのペースで1,485リポジトリを作成（日本時間では11月30日5:50〜17:00前）（同） |
| 11月30日 | JFrogがスマートコントラクトを照会し、送り先が tefhvibe[.]com であることを確認（同） |
| 12月1日 | JFrogが分析を公開。Hugging Faceが該当Spacesを無効にしたと追記（同） |

## 技術的な問題点（根本原因）

### 信用を借りる入口（事実）

- 入口はHugging FaceのSpaceとGitHubのリポジトリで、どちらも利用者になじみのあるドメイン。GitHubのリポジトリは、アカウント同士で約34万個のスターを付け合い、1リポジトリあたり約200個のスターで信用できそうに見せていた（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- Hugging Face側の175アカウントの多くは2025年に作られた古いもので、本物のX・GitHub・LinkedInへのリンクを持つものもあり、一部は乗っ取られたアカウントとみられる（同）。
- 外部のリリースページは「Verified Windows x64 Release」とSHA-256の値、「Clean (0/72)」のバッジを表示していた。ハッシュは実際のファイルと一致したが、それはファイルが宣伝どおりのものだと示すだけで安全の証明にはならない。バッジを裏付けるスキャン結果は見つからなかった（同）。

### 利用者自身に実行させる（事実）

- ページは「インストールのコマンドをコピーし、Win+Rで貼り付けてEnter」と指示する。いわゆるClickFixの手口で、利用者の操作でPowerShellが起動する。コマンドは `irm`（Invoke-RestMethod）で取ってきたテキストを `iex`（Invoke-Expression）でそのまま実行し、ウィンドウは隠される（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- ページのJavaScriptは `navigator.webdriver` を調べ、WebGLのGPUの識別子やブラウザの情報を集めてから、利用者の操作の後でコマンドを取ってくる。自動の調査を避ける工夫とみられる（同）。
- コマンドで取ってくるローダーは「互換性チェック」と称して、GPU名、端末の識別子、CPU数、メモリ、ディスク、ユーザー名、OS、動いているプロセス名を送り、サーバーの返事をそのまま実行する。JFrogが試した偽の端末情報には「最新です」としか返らず、この経路の次の段階は回収できていない（同）。

### ZIPの中身（事実）

- ZIP（PIN 5852）には `PeroxideScriptGUI-Setup.exe`、Microsoftの署名付きのランタイムDLL 2つ、説明・設定ファイル、起動用のCMDが入っていた。CMDはPowerShellの経路に戻る（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- EXEはGo製の包みで、中に埋め込んだ315,760バイトの符号化データを、ビット回転・反転・半分の入れ替えなど6つの操作で元のWindows実行ファイルに戻し、同じプロセスのメモリ上で動かす（同）。

### 送り先をブロックチェーンに置く（事実）

- 実体は、Ethereumの正規の公開RPC（rpc.mevblocker.io）経由でスマートコントラクトの `domain()` を読み、今の送り先のアドレスを得る。コントラクトの持ち主は、マルウェアを作り直さずに送り先を変えられる（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- コントラクトはこれまでに14回書き換えられていた。読み取りは取引記録を残さないため、コントラクトを調べても被害者の数や持ち出しの量は分からない（同）。

### 分かっていないこと

- 実際に感染した人の数と、盗まれたアカウントがどう使われたか（[The Hacker News](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)）。
- PowerShellの経路で配られる次の段階の中身。JFrogは回収できていない（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- 攻撃者が誰か。JFrogは特定していない。

## 攻撃・侵入経路

JFrogが追った「Peroxide Script GUI」の流れ。

```mermaid
flowchart TD
    A[Hugging Face Space<br/>偽のチートの紹介ページ] --> B[GitHubリポジトリ<br/>スター約200で信用を演出]
    B -->|ダウンロードの文書| C[外部のリリースページ<br/>Verified・Clean 0/72を表示]
    C -->|経路1：ClickFix| D[Win+RでPowerShellを貼り付け<br/>irmで取得しiexで実行]
    D --> E[ローダーが端末の情報を送信<br/>サーバーの返事を実行]
    C -->|経路2| F[PIN付きZIP<br/>Go製インストーラー]
    F --> G[メモリ上で情報窃取型マルウェアを実行]
    G -->|送り先を読む| H[Ethereumのスマートコントラクト<br/>rpc.mevblocker.io経由]
    G -->|盗んだ情報を送る| I[攻撃者のサーバー<br/>ブラウザの認証情報・Cookie<br/>Roblox・Steamのセッション]
```

## なぜ防げなかったか・構造的要因の考察

- **「AIのプラットフォーム」がただのWebホスティングとして使われた**：Spacesは静的なページも置けるので、AIのデモの場がそのまま無料で信用のあるドメインのおとりページになった（[Hugging Face: Spaces Overview](https://huggingface.co/docs/hub/spaces-overview)、[The Hacker News](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)に基づく考察）。AIのモデルの安全性の検査は、こうした「ページの中身」には届きにくい（考察）。
- **使い捨ての大量投入**：GitHubは前の波を削除していたが、攻撃者は2週間前に作ったアカウントで約11時間に1,500近いリポジトリを作り直した。JFrogも、1つの波は1〜2日もてばよく、次の波が置き換える前提だとみている（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。削除が追いつかない速さで作られる以上、プラットフォームの対応だけでは防ぎきれない（考察）。
- **チートを探す人は警告を無視しやすい**：チートやボットはそもそもウイルス対策ソフトに止められがちなソフトなので、「パスワード付きのZIPで配る」「コマンドを貼り付けて入れる」といった普通でない案内が不自然に見えにくい（考察）。
- **送り先を差し替えられる**：送り先をブロックチェーンに置くと、ドメインを止められても、コントラクトを書き換えるだけで次のドメインに移れる。14回書き換えられていたのはその表れと読める（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)に基づく考察）。
- **盗まれたセッションは多要素認証を素通りしやすい**：Cookieやセッションのトークンを盗まれると、パスワードを変えただけでは使われ続けることがある。JFrogがセッションの取り消しを先に挙げているのはそのため（考察）。

## 運用者向けの具体的な対策と検知ポイント

### 利用者・家庭

- チートや自動化ツールのページが外部のサイトへ誘導し、コマンドの実行やパスワード付きのインストーラーを求めてきたら、そこでやめる（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- 実行してしまった場合は、上の「今すぐやること」の手順で、端末を切り離し、別の端末からセッションを切ってパスワードを変える（同）。

### 企業のセキュリティ担当者

- **ClickFixの検知**：Win+Rの実行履歴（RunMRU）や、`explorer.exe` から起動した `powershell.exe` で `irm`・`iex`・`Invoke-RestMethod`・`Invoke-Expression` を含むものを監視する（考察）。必要がなければ、一般の利用者のPowerShellの実行を制限する（考察）。
- **IOCで調べる**：JFrogが公開した、rateclue[.]com・simpol[.]info・buggergame[.]onl・tefhvibe[.]com・voltolse[.]com・devpse[.]wikiなどのドメイン、Ethereumのコントラクト `0x999941b74F6bbc921D5174A5b29911562cd2D7CF`、SHA-256のハッシュ値（外側のEXE `88101c26…005c`、実体 `14d3ae07…c481f` など）を、プロキシ・DNS・EDRのログで探す（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。
- **ブロックチェーンへの問い合わせ**：業務で使っていない端末から、`rpc.mevblocker.io` などのEthereumのRPCへの通信が出ていないかを見る（考察）。
- **社内でHugging Face・GitHubからダウンロードする場合**：JFrogが公開した対象のSpaces・リポジトリ・モデルの一覧と照らし合わせる（[JFrog](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)）。業務用のPCでゲームのチートなどを入れないよう、利用規程とアプリの許可リストで縛る（考察）。

## 参考リンク

- [JFrog Security Research: Game Cheats, Real Theft: Malware Lures Across 3,500+ Hugging Face Spaces（2026年12月1日）](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)
- [Hugging Face: Spaces Overview](https://huggingface.co/docs/hub/spaces-overview)
- [JFrog: About](https://jfrog.com/about/)
- [The Hacker News: Hackers Flood Hugging Face and GitHub With 5,000+ Fake Game Cheat Malware Lures（2026年12月1日）](https://thehackernews.com/2026/12/hackers-flood-hugging-face-and-github.html)
