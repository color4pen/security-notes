---
title: "G.SKILL ― 公式サイトのダウンロードリンクが改ざんされマルウェア配布"
date: 2026-12-05
region: overseas
tags: [G.SKILL, サプライチェーン, マルウェア, バックドア, 不正アクセス, Windows, 注意喚起]
description: "PCメモリ大手G.SKILLの公式サイトで、Trident Z系のライティング制御ソフトのダウンロードリンクが12月1日登録の外部ドメインgskill[.]cfdに付け替えられ、Windows向けのバックドアが配られていた。正規の署名付きアプリTwake Desktopの中のJavaScriptを書き換えて動かす手口で、侵入の時期や経路、被害者の数は分かっておらず、G.SKILLは公式な説明を出していない。"
---

# G.SKILL ― 公式サイトのダウンロードリンクが改ざんされマルウェア配布

## 要点

### 影響を受けるもの

- **G.SKILLの公式サイト（gskill.com）から、Trident Z／Trident Z5／Ripjaws M5 RGB向けのライティング制御ソフトをダウンロードして実行したWindowsの利用者**。ダウンロードリンクが外部ドメイン `gskill[.]cfd` に付け替えられ、そこからバックドアが配られていたことをBleepingComputerが独自に確認した（[BleepingComputer（2026年12月4日）](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)）。
- 付け替えられていたのは、同ソフトのv1.00.38・v1.00.37・v1.00.35・v1.00.31の4つのリンク（[NEXSIGHT CYBER WIRE（2026年12月5日）](https://cyber.nexsight.co/articles/2026/12/05/gskill-official-downloads-hijacked-windows-backdoor-2026-12-05/)。同誌が12月5日朝に公式ページで直接確認）。ほかのダウンロードページも書き換えられたかは分かっていない（考察。全体の一覧は公表されていない）。
- `gskill[.]cfd` は**2026年12月1日に登録**されたドメイン。11月23日のアーカイブでは、同じファイルはG.SKILLの公式ドメインから配られていた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)）。
- **サイトがいつ・どう侵害されたか、何人がダウンロードしたか、追加で何が入れられたかは分かっていない**。BleepingComputerの問い合わせにG.SKILLは答えていない（同）。

### 今すぐやること

- **G.SKILLのサイトからのソフトのダウンロードは、G.SKILLが説明を出すまで控える**（[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)）。
- **最近（少なくとも11月23日以降）ライティング制御ソフトを入れた場合**：`TechMaxliteTechSoft` というフォルダーや、スタートアップに見慣れないアプリ（Twake）がないかを確かめる（同）。
- **入れてしまった場合**：端末を乗っ取られたものとして扱い、ネットワークから外し、別のきれいな端末からパスワードを変える。何を実行されたか分からないため、Windowsの再インストールが望ましい（同）。
- 企業の担当者は、DNS・プロキシのログで `gskill[.]cfd` と `privatel11ayer[.]com` への通信を探す（同に記載のIOCに基づく）。

## 登場する組織・サービス

- **G.SKILL（G.SKILL International Enterprise Co., Ltd.）**：1989年創業、台北に本拠を置く高性能メモリモジュールのメーカーで、ゲーミング周辺機器、PCケース、CPUクーラーも扱う（[G.SKILL: About](https://www.gskill.com/about)）。今回、公式サイトのダウンロードリンクを書き換えられた当事者。
- **Trident Z Lighting Control**：G.SKILLのTrident Z／Trident Z5／Ripjaws M5 RGBシリーズのメモリのRGBライティングを制御するWindows用ソフト（[G.SKILL: ダウンロードページ](https://www.gskill.com/download/1502180912/1551690847/Trident-Z--Trident-Z5--Ripjaws-M5-RGB-Family)）。今回、偽物にすり替えられたおとり。
- **Twake Desktop**：オープンソースの業務用コラボレーション基盤Twake Workplace（チャット、ドライブ、メールなど）のデスクトップアプリ（[Twake](https://twake.app/)）。BleepingComputerによれば、実行ファイルはCozy Cloudの署名付きの正規品で、攻撃者はその中身の一部だけを書き換えて悪用した（[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)）。Twake側に問題があったわけではない。

## 概要

- 2026年12月4日（米東部時間）、BleepingComputerは、読者から「G.SKILL公式サイトのダウンロードリンクが外部ドメイン `gskill[.]cfd` を指している」と通報を受けた。読者はブラウザ拡張uBlock Originがそのドメインを遮断したことで気づいた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)）。
- BleepingComputerはリンクの書き換えと、外部ドメインがマルウェアを配っていることを独自に確認した。配られていたのは、正規の署名付きアプリを使ってJavaScriptのバックドアを動かすインストーラーだった（同）。
- Redditでも、ライティング制御ソフトを入れたらスタートアップに見知らぬアプリが現れたという報告や、被害に遭ったという書き込みがあった（同）。
- 筆者が2026年12月5日12時ごろ（日本時間）に同じダウンロードページを確認した時点では、ソフト本体の行は消え、利用ガイドのPDFだけが載っていた（[G.SKILL: ダウンロードページ](https://www.gskill.com/download/1502180912/1551690847/Trident-Z--Trident-Z5--Ripjaws-M5-RGB-Family)）。G.SKILLによる説明は見つからず、誰がいつ直したのかは分からない。

> この記事では、BleepingComputerの独自確認・分析と、公式ページの状態（アーカイブ、NEXSIGHT CYBER WIREの確認、筆者の確認）を「事実」とし、G.SKILLの公式発表はまだないことを前提にしています。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日付 | 出来事 |
| --- | --- |
| 2026年11月23日 | アーカイブ上では、ライティング制御ソフトはG.SKILLの公式ドメインから配られていた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)） |
| 12月1日 | `gskill[.]cfd` がNiceNIC経由で登録される。ハンガリーのIPアドレス `91.219.238[.]66` のサーバーに置かれていた（同） |
| 12月4日（米東部時間） | BleepingComputerが読者の通報を受けて確認し、報道。G.SKILLは問い合わせに答えていない（同） |
| 12月5日朝（日本時間） | NEXSIGHT CYBER WIREが、4バージョンのリンクがまだ `gskill[.]cfd` を指していることを確認（[NEXSIGHT CYBER WIRE](https://cyber.nexsight.co/articles/2026/12/05/gskill-official-downloads-hijacked-windows-backdoor-2026-12-05/)） |
| 12月5日12時ごろ（日本時間） | 筆者の確認では、ソフト本体の行がページから消えている（[G.SKILL](https://www.gskill.com/download/1502180912/1551690847/Trident-Z--Trident-Z5--Ripjaws-M5-RGB-Family)） |

## 技術的な問題点（根本原因）

### マルウェアの仕組み（事実）

BleepingComputerの分析による（[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)）。

- 書き換えられたリンクの先はZIPで、中に**署名のないMSIインストーラー**が入っている。インストーラーは `TechMaxliteTechSoft` というフォルダーにファイルを置き、自動で起動するよう設定されている。
- 入るのは、クラウドのファイル同期アプリ**Twake Desktopの正規の署名付き実行ファイル（Twake.exe）**。攻撃者は実行ファイル自体には手を付けず、`resources` フォルダーの **`app.asar`** の中の `gui/main.js` を書き換えた。Twake.exeが起動すると、この改ざんされたJavaScriptを自動で読み込むため、**署名付きの正規プログラムが攻撃者のコードを動かす**ことになる。
- 起動すると、Windowsへのログオン時に自動起動するよう設定し、端末ごとの識別子を作る。C2サーバー `privatel11ayer[.]com` に、コンピューター名、Windowsのユーザー名、識別子、キャンペーンの識別子らしきものを送る。
- キャンペーンの識別子の一つ「`gskill03`」はインストーラーに同梱されたテキストファイルにあり、G.SKILLのサイト経由の感染を見分けるためとみられる（BleepingComputerの見立て）。
- 約3分ごとに命令を取りに行き、**任意のJavaScriptの実行や、追加のマルウェアのダウンロードと実行**ができる。

### 分かっていないこと

- G.SKILLのサイトのどこに入られたか（CMSや管理画面、配布用のストレージ、アカウントなど）。リンクがいつ書き換えられたか（11月23日〜12月4日の間としか言えない）。
- ダウンロードした人の数、ライティング制御ソフト以外にすり替えられたファイルがあるか。
- 感染した端末に追加で何が送り込まれたか、攻撃者は誰か。

## 攻撃・侵入経路

報道で確認できる範囲の流れ。G.SKILLのサイトへの侵入方法は分かっていない。

```mermaid
flowchart TD
    A[攻撃者] -->|方法は不明| B[G.SKILL公式サイト<br/>ダウンロードページ]
    A -->|12月1日に登録| C[偽の配布元 gskill.cfd<br/>ハンガリーのサーバー]
    B -->|リンクを付け替え| C
    U[利用者] -->|公式ページでダウンロード| B
    C --> D[ZIP内の署名なしMSI]
    D --> E[TechMaxliteTechSoft フォルダー<br/>正規の署名付き Twake.exe]
    E -->|改ざんした app.asar の main.js を読み込む| F[JavaScriptのバックドア<br/>ログオン時に自動起動]
    F -->|約3分ごと| G[C2 privatel11ayer.com<br/>端末情報を送信・命令を受け取る]
    G --> H[任意のJavaScript実行<br/>追加マルウェアの導入]
```

## なぜ防げなかったか・構造的要因の考察

- **「公式サイトから入れる」が安全の根拠にならなかった**：利用者は正しい手順（メーカーの公式ページからダウンロード）を守っていた。ページの見た目も説明文も変わらず、リンクの行き先だけが変わっていたため、普通の利用者が気づくのは難しい（考察。[NEXSIGHT CYBER WIRE](https://cyber.nexsight.co/articles/2026/12/05/gskill-official-downloads-hijacked-windows-backdoor-2026-12-05/)もページの見た目に不審な点はなかったとしている）。
- **ダウンロードを外部ドメインに向けても止まらない作り**：本物のファイルは公式ドメインで配られていたのに、似た名前の別ドメインへのリンクがそのまま公開されていた。配布ページの変更を検知する仕組みや、配布先を自社のドメインに限る確認があれば、早く気づけた可能性がある（考察）。
- **周辺機器ソフトは署名の確認が甘くなりやすい**：インストーラー自体は署名なしだった（[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)）。RGB制御のような小さなユーティリティは、以前から署名の警告を気にせず入れられがちで、「いつもの警告」として流された可能性がある（考察）。
- **署名付きアプリの中のJavaScriptは署名で守られない**：Electron系のアプリは、実行ファイルが署名されていても `app.asar` の中のスクリプトを書き換えれば別の動きをさせられる。今回はそれを「署名付きの正規プログラムに攻撃者のコードを動かさせる」ために使った（BleepingComputerの分析に基づく考察）。実行ファイルの署名だけを見る許可リストやEDRのルールでは見逃しやすい。
- **ゲーマー・自作PC層が標的**：メモリを入れ替えたときに入れる定番のソフトで、利用者の多くは個人のゲーミングPC。一方で業務用PCや開発者の自宅PCに入っていることもあり、そこから認証情報が盗まれれば組織への入口になりうる（考察）。

## 運用者向けの具体的な対策と検知ポイント

### 利用者

- G.SKILLが説明を出すまで、同社サイトからソフトを入れない。すでに入っている正規版のライティング制御ソフトを更新しない（[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)に基づく）。
- 最近入れたなら、`TechMaxliteTechSoft` フォルダー、Twakeのスタートアップ登録、タスクマネージャーの「スタートアップ アプリ」を確認する。見つかったら、ネットワークから外し、別の端末からパスワードとセッションを作り直し、Windowsを入れ直す（同）。

### 企業のセキュリティ担当者

- **IOCで探す**：ドメイン `gskill[.]cfd`・`privatel11ayer[.]com`、IPアドレス `91.219.238[.]66`、改ざんされた `app.asar`（SHA-256 `bf878c05d10404c1f778c4e72771f7dd3d5488e008ad1c1ad80fd6e21f556d29`）と `gui/main.js`（`9ee40187db95128483518fb102b432e15ee9383c404342733c666a8d11d3d281`）を、DNS・プロキシ・EDRのログで探す（[BleepingComputer](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)）。
- **業務で使わない署名付きアプリの出現を見る**：Twake.exeのように、社内で使っていない正規アプリが `%LOCALAPPDATA%` などのユーザー領域に入り、ログオン時に起動するようになった端末を洗い出す（考察）。
- **Electronアプリの改ざんを見る**：`resources\app.asar` が配布元と違うハッシュになっていないかを、EDRやファイル整合性の監視で見る（考察）。
- **周辺機器ソフトの扱いを決める**：業務PCにRGB制御などのユーティリティを入れるなら、配布元・ハッシュ・署名を確認した版だけを社内で配る（考察）。

### 自社サイトでソフトを配っている企業

- 配布ページのリンク先が自社のドメイン（または契約しているCDN）以外に変わったら警報が出るよう、ページの変更を監視する（考察）。
- 配布ファイルのハッシュと署名をページに載せ、インストーラーには必ずコード署名をする。管理画面やCMSのアカウントに多要素認証を付け、変更の履歴を残す（考察）。

## 参考リンク

- [BleepingComputer: G.SKILL website hacked to distribute malware in software downloads（2026年12月4日）](https://www.bleepingcomputer.com/news/security/gskill-website-hacked-to-distribute-malware-in-software-downloads/)
- [NEXSIGHT CYBER WIRE: G.SKILL公式サイトのソフト配布リンクが改ざん（2026年12月5日）](https://cyber.nexsight.co/articles/2026/12/05/gskill-official-downloads-hijacked-windows-backdoor-2026-12-05/)
- [G.SKILL: Trident Z / Trident Z5 / Ripjaws M5 RGB Family Lighting Control Software ダウンロードページ](https://www.gskill.com/download/1502180912/1551690847/Trident-Z--Trident-Z5--Ripjaws-M5-RGB-Family)
- [Internet Archive: 上記ページの2026年11月23日の保存記録](https://web.archive.org/web/20261123213639/https://www.gskill.com/download/1502180912/1551690847/Trident-Z--Trident-Z5--Ripjaws-M5-RGB-Family)
- [G.SKILL: About](https://www.gskill.com/about)
- [Twake](https://twake.app/)
