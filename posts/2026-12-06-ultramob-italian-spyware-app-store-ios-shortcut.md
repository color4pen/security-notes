---
title: "UltraMob ― イタリア製スパイウェアがApp Storeで約半年配布"
date: 2026-12-06
region: overseas
tags: [UltraMob, Robco, スパイウェア, フィッシング, スマホアプリ, iOS, サンドボックス回避, 注意喚起]
description: "イタリアの非営利団体Osservatorio Nessunoが、伊携帯会社のサポートを装ってAndroid・iPhoneに入り込むスパイウェア「UltraMob」を報告した。iOS版は電波確認アプリ「MySupport」としてApp Storeで2026年4月から10月まで更新され続け、ショートカットと引き換えコードで初めて動き出す作りで、v1.1.7は公開済みのサンドボックス回避（bad_query）でWhatsAppの履歴まで読もうとしていた。同団体はイタリアの新しい監視ソフト業者Robco SpAによるものとしている。"
---

# UltraMob ― イタリア製スパイウェアがApp Storeで約半年配布

## 要点

### 影響を受けるもの

- **イタリアの利用者を狙った、Android・iPhone両方のスパイウェア「UltraMob」**。Osservatorio Nessunoが2026年11月30日に分析を公開した。調べた版はAndroid版2.9.1と、iOS版1.1.4〜1.1.7（[Osservatorio Nessuno（2026年11月30日）](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)）。
- **iOS版はApp Storeで配られていた**。アプリ名は「MySupport」（バンドルID `com.mkv.MobAssistance`）、開発者名は「MKV Srls」。携帯電話の基地局に届くかを調べる道具を装い、2026年4月2日の1.0.2から9月30日の1.1.7まで11回更新されていた（同）。Appleは10月1日に連絡を受けて調べ、10月7日にApp Storeから取り下げた（同）。
- Sensor Towerの統計では、アプリの公開は2026年3月31日、ダウンロードは5,000未満（[The Hacker News（2026年12月5日）](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)）。**実際に感染させられた人の数は分かっていない**。
- **iOS版のv1.1.7は、公開済みの欠陥（bad_query）でアプリの隔離（サンドボックス）を抜け、WhatsAppの会話データベースを読もうとしていた**。この欠陥が効くのはiOS 26.0〜26.6.1とiOS 27.0 beta 4だけで、更新していない端末に限られる（[Osservatorio Nessuno](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)）。
- Android版はGoogle Playではなく、伊携帯会社のサポートページを真似た偽サイトからAPKとして配られていた（同）。

### 今すぐやること

- **iPhoneはiOSを最新にする**。bad_queryが効くのは古い版だけ（[Osservatorio Nessuno](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)）。
- **iPhoneで「ショートカット」アプリを開き、自分で作っていないショートカットがないかを見る**。「設定」→「プライバシーとセキュリティ」で、マイク・連絡先・写真・位置情報を使えるアプリを確かめる（同の推奨）。
- **Androidで「設定」→「ユーザー補助（アクセシビリティ）」を開き、心当たりのないアプリがオンになっていないかを見る**。「Smart Support」や設定アプリに似た「Impostazioni」という名前のアプリ、パッケージ名 `com.smart.scan` などが手がかり（同）。
- **WhatsApp・Signal・Telegramの「リンク済みデバイス」と、Googleアカウントのログイン中の端末を確認する**（同）。
- 狙われた心当たりがある人（記者や活動家など）は、**アプリをすぐ消さずに**支援団体に相談する。端末を残しておけば調査に使える（同）。
- 企業の担当者は、DNS・プロキシのログで `supportassistances[.]com`・`mobassistance[.]com` とそのサブドメイン、IPアドレス `80.211.135.203` への通信を探す（同のIOC）。

## 登場する組織・サービス

- **Osservatorio Nessuno**：イタリアの非営利団体で、ボランティアだけで運営されている。プライバシーや匿名性などのデジタルの権利を守る活動をしており、活動家や記者への技術支援、監視技術の調査、Torの中継ノードの運営などをしている（[Osservatorio Nessuno](https://osservatorionessuno.org/)）。今回、UltraMobを見つけて分析し、公表した。
- **Robco SpA／MKV Srls／Makrovision Srl**：Osservatorio Nessunoが、UltraMobの背後にいるとした3社。Robco SpAは「これまで知られていなかったイタリアのスパイウェア業者」、Makrovision Srlは以前から監視の分野で事業をしてきた会社、MKV SrlsはApp Storeの開発者名に使われた、すでに清算済みの会社とされ、3社は同じ管理者につながっている（[Osservatorio Nessuno](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)）。3社による説明や公式サイトでの事業説明は確認できなかった。
- **ショートカット（Shortcuts）**：iPhoneなどに標準で入っているAppleのアプリで、複数のアプリの操作をつなげた手順（ショートカット）を作り、ワンタップで実行できる（[Apple: ショートカット ユーザガイド](https://support.apple.com/guide/shortcuts/welcome/ios)）。今回、スパイウェアを動かすスイッチとして使われた。Apple側の不具合ではない。
- **Very Mobile、TIM、Vodafone、WindTre、Lyca Mobile、Kena Mobileなど**：偽サイトで名前を使われたイタリアの携帯電話会社。各社が侵害されたわけではない（[Osservatorio Nessuno](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)）。

## 概要

- Osservatorio Nessunoは、2026年1月12日にサンドボックスサービスTriageへ最初の検体が上げられたのを機に、2月から調べ始めた。10月1日に協力先を通じてAppleに連絡し、Appleは独自に調べて10月7日にアプリを取り下げた。分析の公開は11月30日（[Osservatorio Nessuno](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)）。
- 同団体は、**イタリアの「低価格スパイウェア」がApp Storeに直接載っていたのを見つけたのは、知る限り初めて**だとしている（同）。
- 偽サイトは携帯会社のサポートページの複製のほか、国の医療機関であるIstituto Ortopedico Rizzoliのカルテページ、宝くじ「Lotto」のサイトを真似たものもあった。Lottoの偽サイトは2026年のハロウィーン直前に作られ、AIで生成したとみられる内容で、Amazonギフト券が当たるとうたってアプリを入れさせようとしていた（同）。

> この記事では、Osservatorio Nessunoの分析を「事実」とし、ダウンロード数はThe Hacker NewsがSensor Towerの統計として伝えたものです。帰属（どの会社が作ったか）は同団体の見立てで、会社側の反論や説明は確認していません。筆者の推測や意見は「考察」として分けます。

## 技術的な問題点（根本原因）

### iOS版：審査を通る見た目と、あとから動く仕組み（事実）

[Osservatorio Nessuno](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)による。

- **アプリだけでは何もしない**。普段は基地局の確認ツールとして動き、スパイ機能はショートカットを実行し、「Pro」版の引き換えコードを入れたあとに初めて動き出す。
- 偽サイトの `configios` サブドメインが、iCloudで共有されたショートカットのURLを返す。ショートカットはアプリのインテント（`GetNearestTowerCell`）に「5G」という文字列を渡し、アプリはC2のURLと、暗号化した端末IDを返す。端末IDが空のうちはC2が `false` を返し、そこで止まる。
- 引き換えコードを入れると、アプリはC2から `activationCode` を受け取り、端末内に埋め込まれた鍵とのXORで端末IDを作ってキーチェーンに保存する。以後ショートカットを動かすと、WebSocketでC2（`support.mobassistance[.]com`）につながる。プッシュ通知用のトークンも送る。
- 同団体は、この引き換えの仕組みを「ダウンロードした全員を感染させないため」とみており、コードは電話やSMSなど別の手段で渡されていると推測している。
- **権限は「便利機能」でだまして取る**。数字を読み上げて復唱させる「音声テスト」でマイクを、「重複した連絡先・写真の整理」で連絡先と写真を許可させる。位置情報（常に許可）やカレンダーも求める。
- できることは、マイクの録音（画面を消した状態や裏で続け、ロック解除で止める。無音のMP3を流し続けてOSに止められないようにする）、連絡先・位置情報・写真と動画の吸い出し。データはZIPにまとめ、MinIO（S3互換のストレージ）に上げる。ストレージの認証情報はアプリに埋め込まれていた。
- **v1.1.7は公開済みのサンドボックス回避「bad_query」を組み込んだ**。GitHubで公開されているPoCとほぼ同じ形で、別のアプリのApp Groupの中にあるWhatsAppの会話データベース（`ChatStorage.sqlite`）を読み、会話・メッセージ・添付・グループのメンバーをJSONにする。効くのはiOS 26.0〜26.6.1とiOS 27.0 beta 4に限られる。

### Android版：アクセシビリティを握って端末を操る（事実）

同じく[Osservatorio Nessuno](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)による。

- 偽サイトの「Smart Scan」ボタンからAPKを入れさせる。偽サイトの1つは、Google Play プロテクトを切って提供元不明のアプリを許可する手順まで案内していた（[The Hacker News](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)）。
- **4段階の作り**。①ドロッパーが2段目を入れる。②2段目は「SIMの開通確認」を装ってアクセシビリティの権限を求める。ドロッパーから入れる形にすることで、提供元不明のアプリにアクセシビリティを与えさせない「制限付き設定」を回避する。権限を取ると、アクセシビリティで画面を勝手に押して、通知の読み取り、全ファイルへのアクセス、電池の最適化の除外、Play プロテクトの無効化などを次々に許可させる。その間は偽の待機画面を重ね、音量をゼロにする。③権限を保ったまま同じパッケージ名の3段目に入れ替え、ランチャーから姿を消し、設定アプリに似たアイコンで「Impostazioni（設定）」を名乗る。④証拠を消すときは、権限も中身もない空のアプリで上書きする。
- できることは、マイクの録音、カメラの撮影、指定したアプリの画面撮影、録画、ファイルの吸い出し、開いたアプリの記録、主要ブラウザーの閲覧履歴、Gmailの通知、WhatsApp・Telegram・Messengerで開いた会話の読み取り。消そうとすると透明な層を重ねて操作を妨げる。
- 携帯会社ごとのアイコンや配色をまとめて持ち、設定1つで装う会社を切り替えられる。

### 分かっていないこと

- 誰が、何人に対して使ったのか。引き換えコードがどう渡されていたか（同団体の推測にとどまる）。
- App Storeの審査で何が見られ、何が見落とされたか。Appleは取り下げたこと以外を公表していない（筆者が確認した範囲）。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[運用者] -->|携帯会社・医療機関・宝くじを装う| B[偽サイト<br/>supportassistances.com]
    A -->|電話やSMSなど?<br/>推測| K[引き換えコード]
    B -->|Android| C[APKを手動で入れる<br/>Play プロテクトを切らせる]
    C --> D[2段目: アクセシビリティを取得<br/>権限を自動で許可]
    D --> E[3段目: 設定アプリに偽装<br/>録音・撮影・チャット読み取り]
    B -->|iOS| F[iCloud共有のショートカット]
    G[App Store: MySupport<br/>基地局確認ツールを装う] --> F
    K --> G
    F -->|5Gを渡す・端末IDを確認| H[C2 mobassistance.com<br/>WebSocket]
    G -->|音声テスト・重複整理で権限を取る| I[録音・位置・連絡先・写真]
    G -->|v1.1.7 bad_query<br/>iOS 26.6.1以前| J[WhatsAppの会話DB]
    E --> L[MinIOに送信]
    I --> L
    J --> L
```

## なぜ防げなかったか・構造的要因の考察

- **審査のときに「無害」でいられる設計**：iOS版は、ショートカットと引き換えコードという外からの合図がなければスパイ機能を動かさない（[Osservatorio Nessuno](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)）。審査や自動解析で中身を動かしても、ふつうの電波確認アプリにしか見えなかった可能性が高い（考察）。
- **権限の「目的の説明」が当てにならない**：iOSは利用者に許可を求める仕組みだが、「音声テスト」「重複の整理」のように、許可が自然に見える機能を用意すれば、利用者は納得して許可してしまう。許可の画面だけでは悪用を見抜けない（考察）。
- **ショートカットが「審査の外」の指示書になる**：アプリ本体は審査を通り、悪意のある手順は後から共有されるショートカットとC2の応答に置かれていた。アプリとショートカットの組み合わせ全体を見る仕組みはない（考察）。
- **公開済みの欠陥が数か月で組み込まれる**：bad_queryは公開されたPoCを使った「n-day」だった（同）。高価なゼロデイがなくても、更新していない端末なら他のアプリの隔離を越えられる。スパイウェアの低価格化と、OS更新の遅れが重なると被害が広がる（考察）。
- **Androidの守りを、利用者の手で外させる**：Play プロテクトや制限付き設定はあるが、偽サイトの案内やドロッパーを挟む手口で回避された（同）。携帯会社の「サポート」を名乗ることで、設定変更を求められても不自然に感じにくい（考察）。

## 運用者向けの具体的な対策と検知ポイント

### 個人（とくに記者・活動家など）

- iOS・Androidとも最新に保つ。知らない「サポート」から、アプリやショートカットを入れたりコードを入力したりするよう求められたら応じない（考察）。
- 上の「今すぐやること」の確認を行い、電池の減りが急に早くなっていないかも見る（[Osservatorio Nessuno](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)の推奨）。

### 企業のセキュリティ担当者

- **IOCで探す**：IP `80.211.135.203`、ドメイン `supportassistances[.]com`・`mobassistance[.]com` とサブドメイン、`dmapkcrashrepo.firebasestorage.app`、Androidのパッケージ名 `com.smart.scan.installer`・`com.smart.scan`・`com.app.smart.scan`、プロセス名 `smart_support_accessibility_service`、iOSのバンドルID `com.mkv.MobAssistance`（同）。携帯会社ごとにAPKが違うため、ハッシュだけに頼らないよう同団体は注意している。
- **MDMで見る**：業務端末で、アクセシビリティ権限を持つ見慣れないアプリ、提供元不明のアプリの許可、Play プロテクトの無効化を検出する（考察）。iOSのOSの版数を管理し、古いままの端末を洗い出す（考察）。
- **相談窓口を決めておく**：「携帯会社のサポート」を名乗る連絡で端末設定を変えさせる手口があることを社員に伝え、迷ったら相談する先を決めておく（考察）。

## 参考リンク

- [Osservatorio Nessuno: UltraMob: Android and iOS Spyware framework（2026年11月30日）](https://osservatorionessuno.org/blog/2026/11/ultramob-android-and-ios-spyware-framework/)
- [The Hacker News: Commercial iPhone Spyware UltraMob Went Undetected on Apple's App Store for Six Months（2026年12月5日）](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)
- [Osservatorio Nessuno（団体のトップページ）](https://osservatorionessuno.org/)
- [Apple: ショートカット ユーザガイド](https://support.apple.com/guide/shortcuts/welcome/ios)
