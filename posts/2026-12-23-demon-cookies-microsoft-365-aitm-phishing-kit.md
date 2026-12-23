---
title: "Demon Cookies ― MFAを回避するMicrosoft 365向けAitMフィッシングキットを確認"
date: 2026-12-23
region: overseas
tags: [Demon Cookies, アカウント乗っ取り, 悪用確認, フィッシング, AitM, Microsoft 365, Entra ID]
description: "メールセキュリティ企業のZeroBECが、MFAを有効にしたMicrosoft 365アカウントを乗っ取る未報告のAitM（Adversary-in-the-Middle）フィッシングキット「Demon Cookies」を確認・公表した。Adobe Sign依頼を装うPDFとカレンダー招待で誘導し、ブラウザ内で完結する偽の9桁確認コード画面を経由して偽ログインページへ遷移させ、直後に管理パネル側IPから同一アカウントへの不審なサインインを行っていた。"
---

# Demon Cookies ― MFAを回避するMicrosoft 365向けAitMフィッシングキットを確認

## 要点

### 影響対象

- **Microsoft 365（Microsoft Entra ID）** を利用する組織・ユーザー。特にパスワード＋アプリ通知・OTP 等の従来型 MFA（フィッシング耐性のない MFA）を利用しているアカウントが、AitM（Adversary-in-the-Middle）によるセッション乗っ取りの標的となる（[ZeroBEC（2026年12月22日）](https://zerobec.com/blog/demon-cookies-microsoft-365-aitm-phishing-kit)、[The Hacker News（2026年12月22日）](https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html)）。
- 2026年12月11日に観測されたキャンペーンでは、Adobe Sign の署名依頼を装う PDF と、リマインダー付きカレンダー招待（ICS）を組み合わせたメールが送付されていた（同）。

### 今すぐやること

- **Microsoft Entra サインインログの確認**：短時間に同一アカウントへ連続する2回のサインイン（特に2回目が通常と異なる海外 IP、例えば今回観測された `94[.]154[.]32[.]198` 等）がないか確認する（[ZeroBEC](https://zerobec.com/blog/demon-cookies-microsoft-365-aitm-phishing-kit)）。
- **侵害確認時の封じ込めとメールボックス調査**：不審なサインインを確認した場合は直ちにアクティブセッションを失効し、`MicrosoftGraphActivityLogs` と Exchange 監査ログを突き合わせて、メール閲覧、不正な受信トレイ（転送・削除）ルールの追加、本人以外の返信送信がないか調査する（同）。
- **メール・プロキシでの IoC 遮断とフィッシング耐性 MFA への移行**：`noacss[.]pk` や `f1maimigp[.]com` などの観測ドメイン・ハッシュをメールゲートウェイやプロキシで検索・遮断し、中長期的には FIDO2／パスキー等のフィッシング耐性 MFA（Phishing-Resistant MFA）を優先導入する（同）。

## 登場する組織・サービス

- **ZeroBEC**：ACOD（Agentic Context on Demand）と呼ぶ AI エンジンを用いたメールセキュリティ・BEC（ビジネスメール詐欺）対策サービスを提供するセキュリティ企業。今回の Adobe Sign 偽装キャンペーンをブロック・解析し、「Demon Cookies」の存在と IoC を公表した（[ZeroBEC](https://zerobec.com/)、[ZeroBEC Blog](https://zerobec.com/blog/demon-cookies-microsoft-365-aitm-phishing-kit)）。
- **Demon Cookies**：ZeroBEC が今回初めて報告した Microsoft 365 向けの AitM フィッシングキット。ポート 8443 で動作する Flask／Werkzeug 製の管理パネル（「DEMON v3.5.9 – Cookies Panel」）を備え、フランスを含む計7か国で稼働パネルが確認された（[ZeroBEC Blog](https://zerobec.com/blog/demon-cookies-microsoft-365-aitm-phishing-kit)）。

## 攻撃の仕組みと被害状況

### 事実

- **PDF とカレンダー招待を組み合わせた二段構えの誘導**：ZeroBEC が2026年12月11日に観測したフィッシングメールは、プレーンテキスト本文に「e-Sign Delivered」の2語のみを含み、資金契約書を装う PDF と支払いリマインダーのカレンダー招待（ICS）を添付していた。メール内の3つの MIME パート（`text/calendar`、`application/ics`、`application/pdf`）に計8か所の同一誘導先 URL（`hxxps://noacss[.]pk/dev/assets/hgh/esign`）が埋め込まれており、カレンダーには会議15分前に再通知する `VALARM`（`-PT15M`）が設定されていた（[ZeroBEC Blog](https://zerobec.com/blog/demon-cookies-microsoft-365-aitm-phishing-kit)）。
- **iCalendar の折り返しによる検知回避**：カレンダーパート内の `CONFERENCE` フィールドでは、ホスト名とパスが23行目と24行目にまたがって折り返されており、単純な1行単位の文字列検索では8か所中2か所の URL を見落とす構造になっていた（同）。
- **ブラウザ内で完結する偽の9桁確認コード**：誘導先の偽 Adobe Sign ページ（`/esign/secureshare.html`）はメールアドレス入力後に9桁の確認コードを表示し、別ポップアップ画面（`verify.html`）への入力を求める。同ページのスクリプト（`secureshare.js`）はまず `office_poll.php` へ POST 送信を試み、失敗するとクライアント側関数 `generateCodeClientSide()` に切り替えてブラウザ上で9桁コードを生成し、`localStorage`／`sessionStorage` に有効期限15分（900,000ミリ秒）のレコードを保存する。ポップアップ側はそのローカル保存値と照合しただけで検証完了とみなし、`postMessage` で親画面へ通知して偽の Microsoft 365 ログインページ（`98oiukjq[.]f1maimigp[.]com`、フォールバック設定は `av[.]f1maimigp[.]com`）へ遷移させた（同）。
- **既存キットとのコード共通点と判別の難しさ**：`secureshare.js` はデバイスコードフィッシングキット「DEBULL」と7つの関数名・11の変数名が一致し、一部関数は正規化後のテキスト類似度が95%を超えていた。また `office_poll.php` を呼び出す構造は認証情報収集キット「JIVS」へ誘導する DocuSign 偽装検体とも共通していた。しかし DEBULL が Microsoft 発行の OAuth デバイスコードを使うのに対し、Demon Cookies の確認コードはブラウザ内だけで生成・検証されるため、Entra ID 側には OAuth デバイス認証の痕跡が残らない（同）。
- **AitM による連続サインインと管理パネル**：偽ログインページでの入力後、同一アカウントに対して Microsoft 365 へのサインインがほぼ連続して2回発生し、2回目の送信元がフランスの IP アドレス（`94[.]154[.]32[.]198`）だった。同 IP のポート 8443 には Flask／Werkzeug で構築された Demon Cookies v3.5.9 の運用者向け管理パネル（6桁認証コード保護付き）が稼働しており、パネルコード内に残された設計メモから AI 支援開発の痕跡も確認された。さらにトルコ、ドイツ、オランダ、ルーマニア、スペイン、シンガポールでも計6台の同型パネルが確認されている（同、[The Hacker News](https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html)）。

### 考察

- 偽の9桁確認コード画面を挟む狙いは、単なる心理的な信頼性演出にとどまらない。自動化された URL スキャナーやサンドボックスは、メールアドレス入力→コード読み取り→ポップアップ画面への転記→`postMessage` 経由のリダイレクトという複数ステップの人間操作を完了しにくいため、最終段の Microsoft 365 偽ログインページ（`98oiukjq[.]f1maimigp[.]com`）を自動解析から隠蔽する「多段ゲート」として機能している。
- スクリプト内に記載されたフォールバック先（`av[.]f1maimigp[.]com`）と実際にブラウザが到達したログイン先サブドメイン（`98oiukjq[.]f1maimigp[.]com`）が異なる点は重要である。静的にコードから抽出したドメインだけでプロキシ検索を行うと、実際に被害者が踏んだサブドメインを見逃すおそれがある。

## 侵入経路

ZeroBEC の解析に基づく、メール到達から Microsoft 365 アカウント乗っ取りまでの流れは以下の通りである。

```mermaid
flowchart LR
  A[攻撃者] -->|Adobe Sign偽装PDF＋<br/>リマインダー付きICS招待| B[受信者のメール・カレンダー]
  B -->|リンク開封・または15分前通知で再表示| C[偽Adobeページ<br/>noacss.pk / secureshare.js]
  C -->|office_poll.php失敗時に<br/>ブラウザ内で9桁コード生成・検証| D[ポップアップ検証<br/>verify.html / localStorage]
  D -->|postMessage通知後に遷移| E[偽M365ログインページ<br/>98oiukjq.f1maimigp.com]
  E -->|認証情報＋MFA後のセッション窃取| F[Demon Cookies v3.5.9<br/>管理パネル 94.154.32.198]
  F -->|直後に同一アカウントで2回目のサインイン| G[Microsoft 365 / メールボックス侵害]
```

## 構造的要因の考察

- **デバイスコード型と AitM 型の境界が曖昧になりつつある**：同じフロントエンドのテンプレート（`secureshare.js` や `office_poll.php`）を流用しながら、遷移先次第で DEBULL（OAuth デバイスコード型）、JIVS（認証情報窃取型）、Demon Cookies（AitM 型）へと切り替わるモジュール化が進んでいる。インシデント対応側が「9桁コードを見たからデバイスコードフィッシングだ」と決めつけて Entra ID の OAuth 認可ログだけを探すと、AitM によるセッション乗っ取りを見落とす罠になる。
- **カレンダー招待（ICS）の「時間差再浮上」**：メール受信直後に開封されなくても、数日後の会議リマインダー（`VALARM`）でデスクトップ通知として再表示されるため、メールゲートウェイの初期チェックを通過した後にユーザーの警戒心が薄れたタイミングでクリックさせやすい。

## 対策と検知

- **Entra ID と Microsoft Graph ログの精密な突合**：AitM では正規サインインと攻撃者側サインインが数秒〜数分差で連続するため、ユーザー名と時刻だけの絞り込みでは操作主体を取り違えやすい。ZeroBEC は、`MicrosoftGraphActivityLogs.SignInActivityId` と Microsoft Entra の `UniqueTokenIdentifier`（対話型・非対話型サインインの双方）を結合し、不審な IP からのサインインに紐づく `AppId`・`RequestMethod`・`RequestUri`・`ResponseStatusCode` を特定する手順を推奨している（[ZeroBEC Blog](https://zerobec.com/blog/demon-cookies-microsoft-365-aitm-phishing-kit)）。
- **メール・カレンダーのパースと IoC 検索**：ICS 添付・`text/calendar` パートの行折り返しを展開（unfold）した上で URL 検査を行う。今回のキャンペーン関連 IoC として以下が公表されている（同）。
  - 誘導 URL・ドメイン：`noacss[.]pk`、`av[.]f1maimigp[.]com`、`98oiukjq[.]f1maimigp[.]com`（および `f1maimigp[.]com` 配下の他サブドメイン）
  - 観測されたサインイン・パネル IP：`94[.]154[.]32[.]198`
  - メール SHA-256：`5d458ce6c1bb54d4fea00641225726a680273d578e561d6cf1f5d14a04bfb0ca`
- **フィッシング耐性認証の展開**：AitM プロキシはパスワードや TOTP・プッシュ通知型 MFA を中継できてしまうため、ドメインバインドされた FIDO2 セキュリティキーやパスキー、Windows Hello for Business などのフィッシング耐性 MFA と、準拠デバイスを要求する条件付きアクセスポリシーの導入が最も確実な予防策となる。

## 参考リンク

- [ZeroBEC — Inside Demon Cookies, a New Microsoft 365 AiTM Phishing Kit（2026年12月22日）](https://zerobec.com/blog/demon-cookies-microsoft-365-aitm-phishing-kit)
- [The Hacker News — New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite MFA（2026年12月22日）](https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html)
- [ZeroBEC — Agentic Email Security](https://zerobec.com/)
