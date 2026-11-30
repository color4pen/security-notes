---
title: "Remus Stealer ― 宣伝された「Gmailのゼロデイ」は不正なChrome拡張だった"
date: 2026-11-30
region: overseas
tags: [Remus Stealer, マルウェア, 情報窃取, Chrome, メールアカウント, Gmail, Gen Digital, 注意喚起]
description: "情報窃取マルウェアRemus Stealerの開発者は、パスワード変更やセッションの取り消し後もGmailを読める「Gmailのゼロデイ」を11月8日から宣伝していた。Gen Threat Labsの解析では、実体は「Google Sheets」を名乗る不正なChrome拡張で、Chromeの設定ファイルを書き換えて黙って入れ、開発者モードを有効にし、ログイン中のGmailから未読メールを1分ごとに外へ送っていた。"
---

# Remus Stealer ― 宣伝された「Gmailのゼロデイ」は不正なChrome拡張だった

## 要点

### 影響を受けるもの

- **Remus Stealerの「メール傍受」モジュールに感染した、WindowsのGoogle Chromeの利用者**。モジュールはChromeだけを狙い、不正な拡張機能を入れる（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)）。
- 拡張機能は、同じブラウザでログインしているGmailのアカウント（最大10個）から**未読メールを1分ごとに探し、件名・本文・差出人・被害者のメールアドレスを攻撃者のサーバーへ送る**（同）。
- このモジュールはRemus Stealerのすべてのビルドに入っているわけではなく、一部のビルドにだけ配られている。Gen Threat Labsは、上位の契約者向けの機能ではないかとみている（同）。
- Gmail自体の脆弱性は使われていない。Gen Threat Labsは「Gmailのゼロデイとはとても言えない」と結論づけている（同）。

### 今すぐやること

- **chrome://extensions を開き、見覚えのない拡張機能がないか、デベロッパーモードが勝手にオンになっていないかを確かめる**。今回の拡張機能は「Google Sheets」を名乗り、Googleの「ドキュメント オフライン」の説明文をそのまま使っている。パッケージ化されていない拡張機能を示すアイコンが付く（同、[BleepingComputer](https://www.bleepingcomputer.com/news/security/remus-malware-steals-gmail-messages-via-fake-google-sheets-extension/)）。
- 拡張機能のIDが `cfmepkojgnkahbmgablgdahdomjdppgf` または `mgggekjcdcdaiagafcbdhcdapifehhmc` なら今回のもの（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)）。
- 見つかったら、**パスワードの変更だけで済ませない**。拡張機能が残っている限り、再ログインすればまたメールを読まれる（同）。端末を切り離して駆除し、別のきれいな端末からGoogleのパスワード変更とセッションの取り消しを行う（Hudson Rockの勧め：[Hudson Rock](http://www.infostealers.com/article/remus-stealer-markets-persistent-gmail-access-hudson-rock-investigates/)）。
- 組織では、Chromeのポリシー `ExtensionDeveloperModeSettings` でデベロッパーモードを禁止し、拡張機能を許可リストで管理する（考察。ポリシーはChrome 128以降：[Chrome Enterprise](https://chromeenterprise.google/policies/extension-developer-mode-settings/)）。

## 登場する組織・サービス

- **Remus Stealer**：犯罪者向けに月額で売られている情報窃取マルウェア（インフォスティーラー）。ブラウザ、暗号資産のウォレット、アプリなどから情報を集め、収集の対象は運用者ごとにC2サーバーからの設定で変えられる（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)）。メール傍受の機能は、月1,000ドルとされる「Enterprise」契約向けとして宣伝されていた（[Hudson Rock](http://www.infostealers.com/article/remus-stealer-markets-persistent-gmail-access-hudson-rock-investigates/)）。
- **Gen Digital（Gen）／Gen Threat Labs**：Gen DigitalはNorton、Avast、LifeLockなどの個人向けブランドを持つセキュリティ企業。Gen Threat Labsは同社の研究チームで、新しい脅威や詐欺を分析している（[Gen Digital](https://newsroom.gendigital.com/2026-08-03-Gen-Launches-the-Fearless-Planet-Index)）。今回、メール傍受モジュールを見つけて解析した。
- **Hudson Rock**：情報窃取マルウェアに感染した端末の情報を集めたデータベースをもとに、企業向けの情報を提供するイスラエルの会社（[Hudson Rock](https://www.hudsonrock.com/)）。11月9日、Remusの開発者と利用者に聞き取りをした調査を出した。

## 概要

- 2026年11月8日、Remus Stealerの開発者は、盗んだCookieに頼らず、被害者がパスワードを変えてもすべてのセッションを取り消しても、Gmailの受信箱を読める新機能を地下フォーラムで宣伝し始めた。開発者は、自分たちで見つけたGmailのゼロデイ脆弱性によるものだとしていた（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)）。
- Hudson Rockは開発者と利用者に聞き取りをしたが、開発者は「ブラウザのメモリを使う」としか答えなかった。Hudson Rockは技術的な解析をしておらず、ゼロデイかどうかは判断できないとした（[Hudson Rock](http://www.infostealers.com/article/remus-stealer-markets-persistent-gmail-access-hudson-rock-investigates/)）。
- Gen Threat Labsは11月24日、この機能の実体を突き止めた解析を公開した。脆弱性ではなく、Chromeに黙って入れる不正な拡張機能だった（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)）。Invoke REの研究者も同様の結果を独自に公開した（[BleepingComputer](https://www.bleepingcomputer.com/news/security/remus-malware-steals-gmail-messages-via-fake-google-sheets-extension/)）。

> この記事では、Gen Threat Labsの解析を主な「事実」とし、Hudson Rockの調査とBleepingComputerの報道で補います。Remusの開発者や利用者の主張は、そう明記します。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日付 | 出来事 |
| --- | --- |
| 11月8日 | Remusの開発者が、Gmailの「ゼロデイ」によるメール傍受の機能を地下フォーラムで宣伝し始める（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)） |
| 11月9日 | Hudson Rockが、開発者と利用者への聞き取りをまとめた調査を公開。仕組みは特定できず、ゼロデイとは認めない（[Hudson Rock](http://www.infostealers.com/article/remus-stealer-markets-persistent-gmail-access-hudson-rock-investigates/)） |
| 11月24日 | Gen Threat Labsが、メール傍受モジュールと不正な拡張機能の解析を公開（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)） |
| 11月26日 | BleepingComputerが報道（[BleepingComputer](https://www.bleepingcomputer.com/news/security/remus-malware-steals-gmail-messages-via-fake-google-sheets-extension/)） |

## 技術的な問題点（根本原因）

### Gen Threat Labsの解析で分かっていること（事実：[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)）

**モジュールの配り方**

- メール傍受の機能は、Remus本体には入っていない。本体がC2サーバーから受け取る設定（ChaCha20で暗号化され、複数に分けて届く）の中に、追加のモジュールとして入っている。
- 本体は受け取ったモジュール（Windows用のDLL）を、自分のプロセスのメモリに直接展開して動かす。

**拡張機能を黙って入れる方法**

- 以前のマルウェアは、Chromeを `--load-extension` の起動オプション付きで動かして拡張機能を読み込ませることが多かった。公式のChromeではChrome 137からこのオプションが使えなくなった。
- Remusは代わりに、Chromeのプロファイルの設定ファイル（`Preferences` または `Secure Preferences`）を直接書き換えて拡張機能を登録する。
- Chrome 134からは、パッケージ化されていない拡張機能はデベロッパーモードがオンのときしか動かないため、デベロッパーモードの設定もオンにする。
- 設定ファイルの改ざんを見抜くための値（HMAC-SHA-256で計算する `protection.macs`、`Secure Preferences` では `protection.super_mac` も）を計算し直して、Chromeに改ざんと気づかれないようにする。
- 流れは、拡張機能のZIPを `%TEMP%\<拡張機能ID>.zip` に書き出してPowerShellで展開し、各プロファイルの設定ファイルを書き換え、元のファイルを `.bak` として残し、動いているChromeを終了させてから `--restore-last-session` 付きで起動し直す。
- この設定ファイルの値の計算方法は新しい手口ではなく、2015年から知られ、2020年の論文や2025年のSynacktivの研究でも取り上げられている。

**拡張機能がしていること**

- 「Google Sheets」を名乗り、すべてのサイトへのアクセス権（`<all_urls>`）と、storage・alarmsの権限を求める。処理はバックグラウンドのService Workerで動き、難読化されている。
- 1分ごとに、Gmailの未読メールの一覧（Atomフィード `https://mail.google.com/mail/u/<番号>/feed/atom`）を、ログイン中の最大10アカウント分（`/u/0/`〜`/u/9/`）取りに行く。リクエストには被害者のログイン中のセッションがそのまま使われる。
- 見つけた未読メールは、Gmailの添付ファイル表示用の画面（`?view=att&th=<メールID>&attid=0&disp=comp...`）から生のMIME形式で丸ごと取り出す。
- 件名・本文・差出人・被害者のメールアドレスと、キャンペーンの識別子をHTTPSで攻撃者のサーバーへ送る。添付ファイルの名前は読み取るが、送ってはいない。送れなかったものは間隔を空けて送り直し、送ったものは記録して二重に送らない。

**「パスワード変更後も読める」の正体**

- すべてのリクエストは被害者の正規のGmailのセッションを使うので、セッションを取り消したりログアウトしたりすれば、その間は読めなくなる。ところが拡張機能はブラウザに残っているので、被害者がログインし直すと、また新しいメールを読めるようになる。
- Gen Threat Labsは、これは脆弱性ではなく、サイトへのアクセス権を持つ拡張機能が本来できることだと説明している。

### 考察

- **「ゼロデイ」は売り文句**：開発者の主張は、パスワードを変えた被害者が拡張機能に気づかずにログインし直す、という利用者の行動に頼ったものだった。地下市場での宣伝は誇張が多く、Hudson Rockが慎重な判断を出したように、解析で裏付けるまでは主張をそのまま信じないのが正しい扱い方だった。
- **それでも危険は本物**：拡張機能が残っている限り、ログインし直した後に届く新しいメール（パスワード再設定のリンクや確認コードを含む）を読まれ続ける。メールを持つと、そのメールで再設定できる他のサービスのアカウントも狙える。「パスワードを変えたから大丈夫」という感覚の裏をかく作りになっている。
- **ブラウザの守りの変化への追従**：Chromeは起動オプションでの読み込みを止め、パッケージ化されていない拡張機能にデベロッパーモードを求めるなど、守りを強めてきた。Remusは既知の方法でこれを回り込んでいる。端末の中で利用者の権限で動くマルウェアは、利用者の設定ファイルを書き換えられるので、ブラウザ自身の検査だけでは限界がある。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[Remus Stealerに感染<br/>Windows端末] -->|① C2から設定とモジュールを受け取る| B[メール傍受モジュール<br/>DLLをメモリ上で実行]
    B -->|② ZIPを%TEMP%に展開| C[不正な拡張機能<br/>「Google Sheets」]
    B -->|③ Preferences / Secure Preferences を書き換え<br/>MACを計算し直す・デベロッパーモードをオン| D[Chromeのプロファイル]
    B -->|④ Chromeを終了し<br/>--restore-last-sessionで再起動| D
    D --> C
    C -->|⑤ 1分ごと・最大10アカウント<br/>ログイン中のセッションで| E[Gmail<br/>未読メールのAtomフィード<br/>メールの生データ]
    E -->|⑥ 件名・本文・差出人・アドレス| F[攻撃者のC2サーバー]
    G[被害者がパスワード変更・<br/>セッション取り消し] -.拡張機能は残る.-> H[ログインし直すと<br/>⑤が再開]
```

## なぜ防げなかったか・構造的要因の考察

- **アカウント側の対応と端末側の対応が分かれている**：漏えいに気づいた利用者が最初にするのはパスワード変更とセッションの取り消しで、これはアカウント側の対策。今回のように端末に原因が残っていると、アカウント側だけ直しても繰り返される。Hudson Rockも、端末、アカウントの権限、メールボックスをまとめて調べるよう勧めている（[Hudson Rock](http://www.infostealers.com/article/remus-stealer-markets-persistent-gmail-access-hudson-rock-investigates/)）。
- **拡張機能は利用者からほぼ見えない**：拡張機能のカードとデベロッパーモードのスイッチ以外に、感染の目に見える兆しはない。Googleの製品を名乗っていると、一覧を見ても気づきにくい（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)）。
- **情報窃取マルウェアの「機能の追加販売」**：Remusは本体とは別にモジュールを配り、契約によって機能を変える。本体を解析しても見えない機能があり、検知や解析の側が全体像をつかみにくい（考察）。

## 運用者向けの具体的な対策と検知ポイント

### 個人の利用者

- chrome://extensions で見覚えのない拡張機能、特にGoogleの製品を名乗るのに「パッケージ化されていない」表示のものと、オンになっているデベロッパーモードを確認する（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)）。
- ソフトウェアは信頼できる入手先からだけ入れる（[BleepingComputer](https://www.bleepingcomputer.com/news/security/remus-malware-steals-gmail-messages-via-fake-google-sheets-extension/)）。
- 感染が疑われるときは、端末を駆除してから、別のきれいな端末でGoogleのパスワード変更、ログイン中の端末の確認、セッションと連携アプリの取り消し、転送やフィルタ・委任・復旧用の連絡先の見直しをする（[Hudson Rock](http://www.infostealers.com/article/remus-stealer-markets-persistent-gmail-access-hudson-rock-investigates/)）。

### 組織の管理者（考察を含む）

- **ポリシーで締める**：`ExtensionDeveloperModeSettings` でデベロッパーモードを禁止する（[Chrome Enterprise](https://chromeenterprise.google/policies/extension-developer-mode-settings/)）。拡張機能は許可リスト方式で管理する（考察）。
- **端末で見張る**：Chromeの `Preferences`／`Secure Preferences` をChrome以外のプロセスが書き換える動き、同じ場所にできる `.bak` ファイル、`%TEMP%` 配下の拡張機能IDの名前のフォルダ、Chromeが強制終了されて `--restore-last-session` 付きで起動し直す動きを検知の手がかりにする（[Gen Threat Labs](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)の解析した流れをもとにした考察）。
- **IoCで探す**：拡張機能ID `cfmepkojgnkahbmgablgdahdomjdppgf`・`mgggekjcdcdaiagafcbdhcdapifehhmc`、モジュールと拡張機能のハッシュはGen Threat Labsの記事に載っている（同）。
- **メールを本人確認に使うサービスでは**：メールアドレスだけでパスワードを再設定できる作りは、メールを読まれると守れない。重要なアカウントでは、パスキーや認証アプリなど、メール以外の2要素目を求める（考察）。

## 参考リンク

- [Gen Threat Labs: Exposing the Gmail "Zero-Day" Behind Remus Stealer's Email Interception Feature（2026年11月24日）](https://www.gendigital.com/blog/insights/research/remus-stealer-email-interception-analysis)
- [Hudson Rock（InfoStealers）: Remus Stealer Markets Persistent Gmail Access: Hudson Rock Investigates（2026年11月9日）](http://www.infostealers.com/article/remus-stealer-markets-persistent-gmail-access-hudson-rock-investigates/)
- [BleepingComputer: Remus malware steals Gmail messages via fake Google Sheets extension（2026年11月26日）](https://www.bleepingcomputer.com/news/security/remus-malware-steals-gmail-messages-via-fake-google-sheets-extension/)
- [Chrome Enterprise: ExtensionDeveloperModeSettings](https://chromeenterprise.google/policies/extension-developer-mode-settings/)
- [Gen Digital: Gen Launches the Fearless Planet Index（会社とGen Threat Labsの紹介）](https://newsroom.gendigital.com/2026-08-03-Gen-Launches-the-Fearless-Planet-Index)
- [Hudson Rock](https://www.hudsonrock.com/)
