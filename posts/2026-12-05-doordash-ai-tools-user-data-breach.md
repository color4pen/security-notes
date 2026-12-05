---
title: "DoorDash ― AIツールを使った不正アクセスで利用者情報が漏えい"
date: 2026-12-05
region: overseas
tags: [DoorDash, 不正アクセス, 個人情報漏えい, 脆弱性, AI, 注意喚起]
description: "米フードデリバリー大手DoorDashは、攻撃者が自動化されたAIツールでシステムの脆弱性を突き、氏名・メール・電話番号・配達先などの利用者情報にアクセスしたと12月3日に公表した。一部の配達員（Dasher）は配達件数や紹介ボーナスの情報も対象で、パスワードやカード情報は含まれないとしているが、影響人数と脆弱性の中身は明らかにしていない。"
---

# DoorDash ― AIツールを使った不正アクセスで利用者情報が漏えい

## 要点

### 影響を受けるもの

- **DoorDashの利用者**。攻撃者が「自動化されたAIツール」を使ってアクセスし、利用者の情報が見られた（[DoorDash: What to know about a recent DoorDash security incident](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)）。
- 対象の大半は**連絡先の情報**で、氏名、メールアドレス、電話番号、配達先の住所や受け渡し場所（同）。
- **一部の配達員（Dasher）**は、配達した・割り当てられた件数、初めて配達した日、一部の紹介ボーナスの金額も対象になった可能性がある（同）。
- **パスワード、銀行口座の完全な情報、決済カードの情報は含まれない**。Dasherの公的な身分証の番号や運転免許証の情報も含まれない（同）。
- **影響人数、突かれた脆弱性の中身、攻撃者は公表されていない**（同、[BleepingComputer（2026年12月3日）](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)）。SecurityWeekは、影響は米国・オーストラリア・カナダ・ニュージーランドの利用者に及び、DeliverooとWoltは影響を受けていないと伝えている（[SecurityWeek（2026年12月4日）](https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/)）。

### 今すぐやること

- **DoorDashの利用者・Dasher**：DoorDashを名乗るメール・SMS・電話に注意する。名前や住所を知っているからといって本物とは限らない。DoorDashはパスワードやログインコードを求めないとしている（[DoorDash](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)）。
- パスワードは漏れていないため変更は必須ではないが、他のサービスと使い回しているなら別のものにする（同の推奨に基づく）。
- 不審な連絡はリンクを踏まず、アプリから直接DoorDashに問い合わせる（同）。

## 登場する組織・サービス

- **DoorDash**：飲食店、食料品店、コンビニ、小売店などの商品を注文者に届けるデリバリーのプラットフォーム（[DoorDash](https://about.doordash.com/en-us)）。The Recordは米国最大のフードデリバリーアプリと伝えている（[The Record](https://therecord.media/doordash-data-breach-used-ai-tools)）。今回、不正アクセスを公表した当事者。
- **Dasher**：DoorDashで配達を請け負う配達員の呼び名（[DoorDash](https://about.doordash.com/en-us)、[BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)）。一部のDasherは配達実績や紹介ボーナスの情報も対象になった。

## 概要

- DoorDashは2026年11月に、権限のない者がAIツールを使って利用者の情報にアクセスしたことに気づいた。アクセスを遮断し、調査を始め、影響を受けたシステムを修正した（[DoorDash](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)）。
- 調査では「権限のない者が自動化されたAIツールを使ってアクセスした」とされる。DoorDashは脆弱性を塞いだとしており、脆弱性が使われたことを認めている（同）。
- 影響を受けた利用者に直接通知し、法執行機関に連絡し、外部のセキュリティ会社を入れた。12月3日に公表した（同、[BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)）。
- DoorDashの広報は「AIは攻撃のやり方も、企業の守り方も変えている」とし、AIを使って脆弱性を見つけて直す取り組みを広げるとしている（[BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)、[DoorDash](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)）。

> この記事では、DoorDashの公式FAQと、同社が報道機関に示した通知・声明（BleepingComputer・SecurityWeek・The Recordが引用）を「事実」とします。報道の間で食い違う点はそう明記します。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日付 | 出来事 |
| --- | --- |
| 2026年10月22日〜11月25日 | BleepingComputerが見た通知では、攻撃者がこの期間に**DoorDashのシステムの脆弱性を探っていた**（[BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)）。SecurityWeekは同じ期間を**攻撃者がシステムにアクセスできた期間**と書いている（[SecurityWeek](https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/)）。最初に入られた日はBleepingComputerによれば公表されていない |
| 11月 | DoorDashが不正な活動に気づき、遮断・調査・修正（[DoorDash](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)） |
| 12月3日（米国時間） | FAQを公開し、影響を受けた利用者に通知（同、[BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)） |

## 技術的な問題点（根本原因）

### 公表されていること（事実）

- 攻撃者は**自動化されたAIツール**を使ってアクセスした（[DoorDash](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)）。
- DoorDashは「脆弱性を塞いだ」としており、入口はシステムの脆弱性だった（同。BleepingComputerも「AIツールで脆弱性を突いた」と伝えている：[BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)）。
- 取られたのは連絡先と配達先が中心で、パスワードや決済情報には届いていない（[DoorDash](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)）。

### 分かっていないこと

- **どのシステムの、どんな脆弱性か**。AIツールが未知の脆弱性を見つけたのか、既知の手口を自動で繰り返しただけなのかも分からない（[The Register](https://www.theregister.com/cyber-crime/2026/12/04/ai-wielding-crooks-help-themselves-to-doordash-user-data/5314694)も同じ点を指摘）。
- どのAIツールか、AIと判断した根拠は何か。
- 影響人数。注文者（顧客）や加盟店が対象に含まれるか。BleepingComputerは、Dasherが影響を受けたことは確認されたが、顧客や加盟店については明らかでないとしている（[BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)）。FAQは「利用者（users）」とし、配達先の住所も対象としている（[DoorDash](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)）。
- 攻撃者が誰で、目的が何か。DoorDash自身も分からないとしている（同）。

## 攻撃・侵入経路

公表された範囲の流れ。脆弱性の中身と、どのシステムから何を取られたかの詳細は公表されていない。

```mermaid
flowchart TD
    A[攻撃者<br/>自動化されたAIツール] -->|10月22日〜11月25日<br/>脆弱性を探る| B[DoorDashのシステム]
    B -->|脆弱性を突く<br/>中身は未公表| C[利用者の情報]
    C --> D[氏名・メール・電話<br/>配達先の住所・受け渡し場所]
    C --> E[一部のDasher<br/>配達件数・初回配達日・紹介ボーナス]
    F[DoorDash] -->|11月に検知| G[遮断・調査・修正]
    G -->|12月3日| H[公表・利用者へ通知<br/>法執行機関へ連絡]
```

## なぜ防げなかったか・構造的要因の考察

- **「探られている期間」が1か月あった**：BleepingComputerの書き方どおりなら、攻撃者は10月22日から11月25日まで脆弱性を探り続けていた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)）。AIツールによる探索は試行の数が多く、ログには残りやすいはずだが、検知が11月までずれた理由は分からない（考察）。
- **AIは攻撃を「速く・多く」する**：米CISAは、AIを使う攻撃フレームワークは手口や狙う脆弱性を変えるのではなく、速さと規模を上げると書いている（[CISA（2026年11月30日）](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)）。DoorDashの件がそうしたツールによるものかは公表されていないが、大規模なWebサービスほど、小さな欠陥が短時間で見つけられて使われる前提に立つ必要がある（考察）。
- **「AIのせい」は説明の代わりにならない**：最近は英国の労働年金省、カナダ外務省、米国法曹協会などもAIを使った攻撃を公表している（[The Register](https://www.theregister.com/cyber-crime/2026/12/04/ai-wielding-crooks-help-themselves-to-doordash-user-data/5314694)、[当ノートのカナダ外務省の記事](/security-notes/notes/2026-12-02-canada-nexcol-export-permit-system-breach/)、[The Record](https://therecord.media/american-bar-extended-website-outage-ai-attacks)）。どの組織も脆弱性の中身は示しておらず、他の運用者が自分のシステムを点検する手がかりは少ない（考察）。
- **配達先の住所は単なる連絡先より重い**：配達先や受け渡し場所は、自宅や職場の位置そのもの。氏名・電話番号と合わせて、本物らしい詐欺の連絡や、場合によっては物理的なつきまといにも使われうる（考察）。

## 運用者向けの具体的な対策と検知ポイント

### 利用者・Dasher

- DoorDashを名乗る連絡で、リンク、ログインコード、決済情報、「アカウントの確認」を求めるものは無視し、アプリから問い合わせる。DoorDashは、AIで詐欺の文面が自然になっており、整った文面は本物の証拠にならないと注意している（[DoorDash](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)）。

### 大規模なWebサービスを運用する企業

- **探索の段階で気づく**：短時間に多数のエンドポイントやパラメーターを試す動き、エラー応答の急増を、WAF・APIゲートウェイ・アプリのログで監視する（考察。CISAもAOF特有の短時間・大量の試行を見るよう求めている：[CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)）。
- **一度に取れる量を絞る**：利用者情報を返すAPIに、1件ずつの権限確認と件数の上限、異常な量の読み出しへの警報を付ける（考察）。
- **自分たちも先に探す**：DoorDashが言うように、AIを使った脆弱性探しを自社の公開面に当て、攻撃者より先に見つけて直す（[DoorDash](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)に基づく考察）。
- **事案後は公開面を改めて点検する**：攻撃者が届いた可能性のある認証情報を作り直し、残された足場がないかを確かめる（[CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)）。

## 参考リンク

- [DoorDash: What to know about a recent DoorDash security incident](https://help.doordash.com/en-us/dashers/article/dx-november-2026-security-incident)
- [BleepingComputer: DoorDash discloses data breach caused by AI-powered cyberattack（2026年12月3日）](https://www.bleepingcomputer.com/news/security/doordash-discloses-data-breach-caused-by-ai-powered-cyberattack/)
- [SecurityWeek: DoorDash User Information Compromised in AI-Assisted Attack（2026年12月4日）](https://www.securityweek.com/doordash-user-information-compromised-in-ai-assisted-attack/)
- [The Record: DoorDash says AI tools used to steal user data（2026年12月4日）](https://therecord.media/doordash-data-breach-used-ai-tools)
- [The Register: AI-wielding crooks help themselves to DoorDash user data（2026年12月4日）](https://www.theregister.com/cyber-crime/2026/12/04/ai-wielding-crooks-help-themselves-to-doordash-user-data/5314694)
- [CISA: Defending Against Malicious Use of Agentic Offensive Frameworks（2026年11月30日）](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)
- [DoorDash: Products](https://about.doordash.com/en-us)
