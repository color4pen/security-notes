---
title: "Meta Muse ― App Storeの偽アプリ5本が2FA後のFacebookセッションを窃取"
date: 2026-12-20
region: overseas
tags: [Meta Muse, アカウント乗っ取り, フィッシング, なりすまし, スマホアプリ, iOS, AIエージェント, 認証情報]
description: "AppleのApp StoreでMetaのAIエージェント「Muse」を装う偽iOSアプリ5本が確認された（現在は削除済み）。無害なAIツールとして審査を通過した後、外部サーバー（support-url.fly.dev）からの遠隔設定で挙動を切り替え、アプリ内ブラウザに正規のFacebookログイン画面を開かせて2FA認証完了後のセッション情報を窃取する。ベトナム語の管理画面を持つフィッシング基盤でBundle ID単位の配信制御が行われていた。"
---

# Meta Muse ― App Storeの偽アプリ5本が2FA後のFacebookセッションを窃取

## 要点

### 何が起きたか

- **AppleのApp Store上に、MetaのAIエージェント「Muse」やFacebook広告管理ツールを装ってFacebookアカウントを乗っ取る偽iOSアプリ5本が公開されていた**と、セキュリティ研究者のHussein Saleh氏が報告した（[The Hacker News（2026年12月19日）](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)）。
- **5本はすべて同一のバックエンド（`support-url.fly.dev`）で動作しており、記事公開時点でApp Storeからはすでに削除されている**（同）。
- **App Store審査時は無害なAIツールとして振る舞って通過し、公開後に外部サーバーからの遠隔設定で挙動を切り替える仕組みだった**。App Storeで「Muse」「Facebook」「ads manager」と検索した際、有料広告枠の最上部にMetaの正規Museロゴを悪用した偽アプリが表示されるケースもあったとされる（同）。
- **切り替え後はアプリ内ブラウザで正規のFacebookログイン画面を開かせ、利用者が二要素認証（2FA）を含めてログインした直後の有効なセッション情報を攻撃者サーバーへ送信する**。これにより攻撃者はパスワードや再度の2FAなしにアカウントへログインでき、Facebookページ、広告アカウントと広告予算、アカウントセンター経由で連携されたInstagramやWhatsAppにも到達しうる（同）。

### 影響を受けた偽アプリ一覧

確認された5本は以下のとおり（いずれもApp Storeから削除済み）（[The Hacker News](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)）。

| アプリ名 | Bundle ID |
| --- | --- |
| Muse Agent - Advertisers | `com.elinorfairmont.museagentchatads` |
| Agen AI – Profit Tracker | `com.dragon.agenprofit` |
| Business Manager Pilot AI | `com.businesspopup.pilot` |
| Muse: AI Agent - AI Assistant | `com.muse.companion` |
| Muse Ai Prompt Helper: Agent | `com.nine.mice.assistant` |

### 今すぐやること

- **上記の5アプリのいずれかをインストールした覚えがある場合は直ちにアンインストールする**（[The Hacker News](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)）。
- **パスワード変更だけでは窃取済みセッションが無効にならない場合があるため、信頼できる別端末からFacebookの「他のセッション」をすべてログアウトしたうえでパスワードを変更する**（同）。
- **Facebookの広告アカウントやページ、アカウントセンターで連携しているInstagram・WhatsAppに不審な管理者追加や広告出稿がないか確認する**（考察）。

## 登場する組織・サービス

- **Meta Muse**：Metaが2026年9月に公開した個人向けAIエージェント。Web、iOS・Androidアプリ、WhatsAppから利用でき、メールやカレンダーなど連携サービスを通じた作業を行える（[Muse公式ブログ](https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)、[The Hacker News](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)）。今回は正規ロゴや名称を悪用されたなりすまし対象。
- **Hussein Saleh**：今回の偽Meta Museアプリ5本と、背後にある遠隔切り替え型フィッシング基盤（`support-url.fly.dev`）を調査・報告したセキュリティ研究者（[The Hacker News](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)）。

## 根本原因と攻撃の仕組み

### 事実

- **遠隔設定によるApp Review回避**：偽アプリは審査提出時には無害なAIツールとして振る舞うため、Appleのアプリ審査を通過する。App Store公開後、アプリが外部サーバー `support-url.fly.dev` へ接続してFacebookログイン用の画面キットを取得し、リアルタイムに挙動をMetaログイン画面へ切り替える（[The Hacker News](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)）。
- **アプリ内ブラウザによる正規ログイン後のセッション窃取**：切り替え後の画面にある「Log in to with Facebook」ボタンを押すと、アプリ内のブラウザウィンドウで正規のFacebookログイン画面が開く。利用者が認証情報と2FAを入力して正規ログインを完了した瞬間、発行されたセッション情報をアプリ側が捕捉して攻撃者サーバーへ送信する（同）。
- **2FAが効かない理由**：2FAはセッションが発行される前の認証段階で消費されるため、認証完了後のライブセッションをそのまま奪う手口では2FAを再度発火させずに乗っ取れる。そのため単純なパスワード変更だけでは攻撃者のセッションを切れない場合がある（同）。
- **サービス化されたベトナム語フィッシング基盤**：`support-url.fly.dev` にはオープン登録可能な管理パネルが存在し、ベトナム語のフロントエンドで「アカウントごとに1ダッシュボード、Bundle ID単位でアプリ登録、アプリごとのホスト画面アップロード、リアルタイム切り替え」といった機能を提供していた。関連アプリ群の販売者名にもベトナム語名が見られたという（同）。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[無害なAIツールとしてApp Store審査を通過<br/>Meta Museロゴ・検索広告を悪用] --> B[公開後に support-url.fly.dev から<br/>遠隔設定でFacebookログインキットを取得]
    B --> C[利用者がアプリ内ブラウザで<br/>正規Facebookログイン＋2FAを完了]
    C --> D[発行直後のライブセッションをアプリが捕捉し<br/>攻撃者サーバーへ送信]
    D --> E[攻撃者がパスワード・2FAなしでログイン<br/>広告アカウント・ページ・連携Instagram/WhatsAppへ到達]
```

## 構造的要因の考察

- **ストア審査と実行時挙動のギャップ**：AppleのApp Storeは厳格な審査で知られるが、静的検査や審査時点の動的検査だけでは「公開後にサーバー側のスイッチでWebViewの挙動を差し替える」アプリを完全に防ぎきれない。今回のようにBundle ID単位で切り替えをサービス化した基盤が存在すると、1本削除されても別アカウント・別Bundle IDで短期間に再投入されやすい。
- **App Store検索広告の悪用による信頼の借用**：利用者は「App Storeで検索して一番上に出てきた公式ロゴのアプリ」を正規と誤認しやすい。とくにMeta Museのように新機能（Interestsなど）で話題になっている直後は検索需要が増えるため、広告出稿とロゴ盗用を組み合わせた偽アプリが効果を持ちやすい。
- **アプリ内WebViewでの認証に伴うリスク**：OAuthやSNS連携をOS標準の認証セッション（`ASWebAuthenticationSession` など）ではなくアプリ独自のWebViewで開かせた場合、アプリ本体がCookieやセッション情報を直接読み取れる構造になりうる。正規のFacebookログイン画面が表示されるため、利用者側がフィッシングと見抜くのは極めて難しい。

## 対策と検知

### 確認されているIOC・対処（事実）

- **フィッシング基盤ドメイン**：`support-url[.]fly[.]dev`（[The Hacker News](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)）
- **悪性iOSアプリのBundle ID**：
  - `com.elinorfairmont.museagentchatads`
  - `com.dragon.agenprofit`
  - `com.businesspopup.pilot`
  - `com.muse.companion`
  - `com.nine.mice.assistant`（同）
- **利用者向け対処**：該当アプリの即時削除、信頼できる端末からの全セッション強制ログアウト、パスワード変更（同）。

### 組織・運用者向けの検知ポイント（考察）

- **MDMインベントリの棚卸し**：企業の広報・マーケティング部門などFacebookページや広告アカウントを運用する端末をMDMで管理している場合、上記5つのBundle IDがインストールされていないか直ちに確認する。
- **通信ブロックとログ確認**：DNS・プロキシ・モバイル脅威対策（MTD）で `support-url[.]fly[.]dev` への通信をブロックし、過去の通信履歴がないか調査する。
- **発行元の確認徹底**：App Storeからアプリを入れる際は検索結果の「広告」表示やアイコンだけで判断せず、開発元（Meta Platforms, Inc. など正規法人名）とレビュー・公開履歴を確認する運用を周知する。

## 参考リンク

- [The Hacker News ― Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts Despite 2FA（2026年12月19日）](https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html)
- [Muse公式ブログ ― Security and safety for AI agents: Our approach with Muse](https://muse.ai/blog/security-and-safety-for-ai-agents-our-approach-with-muse)
