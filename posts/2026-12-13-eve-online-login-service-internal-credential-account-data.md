---
title: "EVE Online ― ログイン基盤の内部認証情報を使われアカウント情報が流出"
date: 2026-12-13
region: overseas
tags: [EVE Online, Fenris Creations, 認証情報, 個人情報漏えい, 不正アクセス]
description: "EVE Onlineの開発元Fenris Creations（旧CCP Games）は12月11日、第三者が12月5日に同社のWebサイトの一つからログインサービス用の内部認証情報を入手し、アカウント情報を大量に収集したと公表した。大半のアカウントでメールアドレス、ユーザー名、キャラクター名が、主に2019年6月以前に作られた一部のアカウントでは氏名と生年月日も取られ、キャラクター同士や実在の人物との結び付きが知られうる。発覚は4日後の12月9日。パスワードと決済情報は含まれない。"
---

# EVE Online ― ログイン基盤の内部認証情報を使われアカウント情報が流出

## 要点

### 何が起きたか

- **ログインサービスの「内部認証情報」が、自社のWebサイトの一つから取られた**。第三者が12月5日（土）にそれを入手し、アカウント情報を大量に収集した（[EVE Online（2026年12月11日）](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)）。
- **気づいたのは4日後**。12月9日（水）に発覚し、同日に脆弱性をふさぎ、認証情報を全システムで差し替えた（同）。
- **キャラクターと「中の人」が結び付く**。メールアドレス、アカウントのユーザー名、キャラクター名がまとめて取られたため、どのキャラクターが同じアカウントに属するかが分かり、一部ではその人の実名まで分かる（同）。
- **パスワード、決済情報、キャラクターや資産・ISK（ゲーム内通貨）へのアクセスは含まれない**。アカウントが乗っ取られた形跡もないとしている（同）。

### 影響を受ける範囲

- **大半のアカウント**：メールアドレス、アカウントのユーザー名、キャラクター名（[EVE Online](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)）。
- **一部のアカウント**（主に2019年6月より前に作られたもの）：上記に加えて氏名と生年月日（同）。
- **EVE Vanguard**の利用者も、同じEVEアカウントを使うため対象になりうる（同）。
- 影響を受けた人数は公表されていない（[BleepingComputer](https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/)）。

### 今すぐやること（プレイヤー）

- **EVEアカウントとメールアカウントの両方で二要素認証を有効にする**。同社は、過去に乗っ取られたEVEアカウントの多くはメールアカウントの侵害から起きていたとしている（[EVE Online](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)）。
- **EVEのパスワードを他所でも使っていたら変える**。どのメールアドレスにEVEアカウントがあるかが知られたため、他所で漏れたパスワードを試される恐れがある（同）。
- **キャラクター名や実名を出して信用させようとする連絡を疑う**。Fenris Creationsはパスワード、認証コード、決済情報を求めない。メールのログインリンクは使わず、eveonline.com かランチャーから入る（同）。
- **生年月日を「秘密の質問」にしているサービスがあれば別のものに変える**（同）。
- キャラクター同士や本人との関係を隠していた人は、**その結び付きはもう知られていると考える**（同）。

## 登場する組織・サービス

- **Fenris Creations（旧CCP Games）**：アイスランドのゲーム開発会社（[BleepingComputer](https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/)）。1997年にレイキャビクで創業し、2003年5月にEVE Onlineを公開した（[Fenris Creations](https://www.fenris.com/)）。今回の被害企業。
- **EVE Online**：プレイヤー同士がコーポレーションやアライアンスを作り、経済、戦争、領土支配、諜報や潜入を繰り広げるSFのMMORPG（[BleepingComputer](https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/)）。
- **EVE Vanguard**：同社のゲームで、EVEのアカウントを使う（[EVE Online](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)）。
- **アイスランドのデータ保護当局**：同社が通知の手続きを始めた（同）。

## 概要

- 同社は12月11日、公式サイトにお知らせを出し、影響を受けたプレイヤー全員にメールで知らせている。氏名と生年月日も取られたアカウントには、その旨を書いた別のメールが届く（[EVE Online](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)）。
- 本物のメールにはログインリンクはなく、情報の入力も求めない（同）。
- データが公開された形跡は見つかっていない。公開を知った場合は知らせるとしている（同）。攻撃者が接触や恐喝をしてきたかは分かっていない（[BleepingComputer](https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/)）。

> この記事では、EVE Online公式のお知らせとFenris Creationsの会社説明（いずれも筆者が原文を確認）を「事実」とします。BleepingComputerの報道に基づく記述はその旨を明記します。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日付 | 出来事 |
| --- | --- |
| 2026年12月5日（土） | 第三者が同社のWebサイトの一つからログインサービス用の内部認証情報を入手し、アカウント情報を大量に収集（[EVE Online](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)） |
| 12月9日（水） | 同社が発覚。同日に脆弱性をふさぎ、認証情報を全システムで差し替え（同） |
| 12月11日（金） | 公式サイトで公表し、プレイヤーへのメール通知を開始。アイスランドのデータ保護当局への通知手続きを開始（同） |

## 技術的な問題点（根本原因）

### 事実

- **公表されていること**：内部の認証情報が「Webサイトの一つ」から取られ、それでログインサービスからアカウント情報が大量に集められた。同社は「脆弱性をふさいだ」と表現している（[EVE Online](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)）。
- **公表されていないこと**：どのWebサイトか、認証情報の種類（APIキー、サービスアカウントなど）、どう取り出されたか、何件取られたか（[EVE Online](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)、[BleepingComputer](https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/)）。

### 考察

- 「Webサイトから内部認証情報が取られた」という形は、Webサイトがログインサービスに問い合わせるための認証情報を、サイトのコードや設定、配信されるファイルの中に持っていた場合に起きやすい。今回がそうだったかは公表されておらず、断定はできない。
- 一つの認証情報で「大半のアカウント」の情報を集められたことから、その認証情報には、Webサイトの用途に必要な範囲を大きく超える読み取り権限が付いていたとみられる。
- 取られた項目そのものは一般的でも、EVEでは「誰がどのキャラクターか」自体に価値がある。漏れた情報の影響は、項目の機微さだけでなく、組み合わせで何が分かるかで決まる。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[第三者] -->|12月5日| B[Fenris Creationsの<br/>Webサイトの一つ（非公表）]
    B --> C[ログインサービス用の<br/>内部認証情報を入手]
    C --> D[ログインサービスから<br/>アカウント情報を大量に収集]
    D --> E[メール・ユーザー名・キャラクター名<br/>一部は氏名・生年月日]
    E -.-> F[キャラクター同士・実在の人物の<br/>結び付きが判明しうる]
    G[12月9日 発覚] --> H[脆弱性をふさぎ<br/>認証情報を全システムで差し替え]
```

## なぜ防げなかったか・構造的要因の考察

- **「内部」用の認証情報が外から届く場所にあった**：取られた場所がWebサイトである以上、その認証情報は外部の人が触れうるところに置かれていたことになる（考察。取得元がWebサイトである点は[EVE Online](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)）。
- **大量の収集に4日間気づかなかった**：アカウント情報が「大量に」集められていたにもかかわらず、発覚は4日後だった（同）。一つの認証情報からの読み取り量や頻度の異常を検知する仕組みが弱かった可能性がある（考察）。
- **古いアカウントほど多くの項目を持っていた**：氏名と生年月日が取られたのは主に2019年6月以前のアカウント（同）。以前は集めていた項目が、使われないまま残っていた可能性がある（考察）。

## 運用者向けの具体的な対策と検知ポイント

### Fenris Creationsが行った対策

- 脆弱性をふさぎ、漏れた内部認証情報を差し替えた。影響を受けたサービスに保護を追加し、関係するアカウントとネットワークアドレスをブロックした。同種の脆弱性を探すため、システム全体の見直しを始めた（[EVE Online](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)）。

### 考察（サービス運営者として）

- Webサイトやクライアントに配る設定・コードに、バックエンド用の認証情報が入っていないかを点検する。フロントエンドが必要とする処理は、サーバー側の中継を通し、権限を絞った専用の認証情報で行う。
- ログインサービスやアカウントDBにアクセスする認証情報ごとに、通常の読み取り件数を把握し、急増したら警告する。
- 使っていない個人情報（古いアカウントの氏名・生年月日など）は消すか、別の場所に分ける。
- 匿名性に価値があるサービスでは、「どの識別子が同じ人に属するか」という結び付き自体を保護対象として扱う。

## 参考リンク

- [EVE Online：Important EVE Online Security Update – 11 December 2026（2026年12月11日）](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026)
- [BleepingComputer：EVE Online data breach exposes players' real-world identities（2026年12月12日）](https://www.bleepingcomputer.com/news/security/eve-online-data-breach-exposes-players-real-world-identities/)
- [Fenris Creations](https://www.fenris.com/)
