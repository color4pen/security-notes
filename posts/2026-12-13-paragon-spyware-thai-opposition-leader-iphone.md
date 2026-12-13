---
title: "Paragon ― タイ野党党首のiPhoneが選挙期間中に繰り返し感染"
date: 2026-12-13
region: overseas
tags: [Paragon, スパイウェア, 標的型攻撃, iOS, 不正アクセス, Citizen Lab, PRETZELBASKET]
description: "トロント大学のCitizen Labは12月10日、タイの最大野党・人民党のナタポン党首のiPhoneが、2026年2月の総選挙前後から6月までに少なくとも5回、Paragon社のスパイウェアに侵害されたと高い確度で結論づけた。2月の感染でiOSのシステムファイルが書き換えられ、メッセージの持ち出しなどの機能は再起動やiOSの更新後も残る設定だった。最初の侵入はAppleのサービス経由とみられ、顧客（運用者）は特定されていない。"
---

# Paragon ― タイ野党党首のiPhoneが選挙期間中に繰り返し感染

## 要点

### 何が起きたか

- **タイ最大野党の党首のiPhoneが、2026年に繰り返しハッキングされていた**。トロント大学のCitizen Labは、人民党（People's Party）のナタポン・ルアンパンヤウット（Natthaphong Ruengpanyawut）党首の端末が、首相候補として選挙戦を戦っていた時期とその後の政治的な節目に侵害されたと公表した（[Citizen Lab（2026年12月10日）](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)）。
- **Paragon社の「傭兵型スパイウェア」によるものと高い確度で判断**。ただし、Paragonのどの顧客が使ったかは特定していない（同）。
- **再起動やiOSの更新を越えて残る設定だった**。メッセージの持ち出しを含む一部の機能がそう構成されており、2月から証拠の採取が始まった11月まで、途切れずにアクセスが続いていた可能性がある（同）。
- **2月の感染がOSのファイルを書き換え、その後の3回の侵入はその書き換えを足場にしていた**（同）。

### 狙われた端末・条件

- 特定のバージョンの脆弱性ではなく、**個人を狙い撃ちにした攻撃**。Citizen Labは、2月の最初の侵入はAppleのサービスを通じて行われ、その後のAppleの変更でこの経路は緩和されているとみている。サービス名は明かしていない（[Citizen Lab](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)）。
- Appleは、このような攻撃が向けられるのはごく少数の個人で、多くはジャーナリスト、活動家、政治家、外交官だとしている（[Apple](https://support.apple.com/en-us/102174)）。

### 今すぐやること（狙われうる立場の人）

- **Appleの脅威通知（Threat Notification）を本物か確かめ、真剣に受け止める**。本物の通知はリンクのクリックやパスワードの入力を求めない。account.apple.com にサインインすると、通知があればページ上部に表示される（[Apple](https://support.apple.com/en-us/102174)）。
- **ロックダウンモードを有効にし、専門家の支援を受ける**。Appleは、通知を受けた人にAccess NowのDigital Security Helpline（24時間対応）への相談を勧めている（同）。
- **iOSを最新に保つ**（同）。ただし今回の端末では、一度入ったスパイウェアが更新後も残る設定だったため、更新だけで既存の感染が消えるとは限らない（考察。永続性の記述は[Citizen Lab](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)）。通知を受けたら、端末を専門家に調べてもらうのが確実（考察）。

## 登場する組織・サービス

- **Citizen Lab**：トロント大学のムンク国際問題・公共政策大学院にある研究機関。デジタル空間における民主主義、人権、安全保障への新しい脅威を調べている（[Citizen Lab](https://citizenlab.ca/about/)）。今回、本人の依頼で端末を解析し、同意を得て結果を公表した（[Citizen Lab](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)）。
- **Paragon**：スパイウェアの開発企業。The Hacker Newsは、イスラエルで創業し、2024年から米国のプライベートエクイティ会社が所有する監視ツールの業者と説明している（[The Hacker News](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)）。ロイターの問い合わせには応じていない（同）。
- **ナタポン・ルアンパンヤウット氏と人民党**：同氏は2019年に初当選したタイの政治家で、野党・人民党の党首（[Citizen Lab](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)）。2月8日の総選挙に首相候補として臨み、党は第2党だった（[The Hacker News](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)）。
- **Apple**：iPhoneとiOSの提供元。傭兵型スパイウェアに個別に狙われた可能性がある利用者へ「脅威通知」を送っている（[Apple](https://support.apple.com/en-us/102174)）。
- **iLawとDigital Reach**：Citizen Labと共同で調査を行っているタイの団体（[Citizen Lab](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)、[The Hacker News](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)）。

## 概要

- ナタポン氏は11月3日、「Appleは、あなたが傭兵型スパイウェアの攻撃の標的になっていることを検知しました」というAppleの脅威通知の画面を公開していた。当時はどのスパイウェアかは分かっておらず、政府の報道官は国家の関与を示唆する野党の主張を根拠がないとしていた（[The Hacker News](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)）。
- Citizen Labの報告で、使われたのがParagonのスパイウェアだったことが示された。調査は継続中で、2月の感染に関係するタイの電話番号が端末上で見つかっているが、詳細は示されていない（[Citizen Lab](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)）。
- Paragonのスパイウェアは2025年、イタリアのジャーナリストらの事件で初めてiPhone上で確認された。このときはメッセージアプリのゼロクリックの欠陥（iOS 18.3.1で修正）が使われ、再起動や更新を越えて残る仕組みは報告されていなかった（[The Hacker News](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)）。

> この記事では、Citizen Labの報告とAppleのサポート文書（いずれも筆者が原文を確認）を「事実」とします。The Hacker Newsの報道に基づく記述はその旨を明記します。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

Citizen Labが確認した侵入の時期と、同じ頃の政治の動き（[Citizen Lab](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)）。これ以外の日に侵入があった可能性も否定されていない（同）。

| 時期（ごろ） | 侵入 | 同じ頃の出来事 |
| --- | --- | --- |
| 2026年2月4日 | 感染 | 総選挙前の人民党の最終集会の2日前 |
| 2月9日 | 感染 | 選挙の翌日。同氏が選挙結果の調査を求める会見。政府は、不敬罪の改正を目指したことが不正にあたるとして、同氏ら44人の政治家の名前を挙げる |
| 3月13日 | 追加の侵入 | 議会の初招集の前日 |
| 5月19日 | 追加の侵入 | 同氏が緊急勅令をめぐり憲法裁判所に申し立て（5月14日に野党党首に就任） |
| 6月26日 | 追加の侵入 | 6月28日の地方選挙の2日前。不敬罪改正をめぐる最高裁の審理の数日前 |
| 11月3日 | ― | 同氏がAppleの脅威通知を公表（[The Hacker News](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)） |
| 11月〜 | ― | 解析用の証拠採取が始まる |
| 12月10日 | ― | Citizen Labが公表 |

## 技術的な問題点（根本原因）

### 事実

- **最初の入口はAppleのサービス**：Citizen Labは、2月の最初のアクセスがAppleのサービスを通じて得られ、その後のAppleの変更でこの経路は緩和されていると評価している（[Citizen Lab](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)）。どのサービスか、ユーザーの操作が要ったかは書かれていない。
- **OSを書き換えて次の侵入の足場にした**：3回の追加の侵入は、2月の感染がOS内のファイルに加えた変更を利用していた。Paragonのスパイウェアは、将来の侵入をしやすくするようOSを書き換えた可能性がある（同）。追加の侵入の目的は分かっておらず、インプラントの更新や維持、痕跡の消去、新しい機能の読み込みが考えられるとしている（同）。
- **iOSの機能を乗っ取って監視を続ける**：Citizen Labによれば、Paragonのスパイウェアは、iOS内の機能を乗っ取って継続的な監視を可能にし、通話履歴やSignal、WhatsAppなどのチャットのメッセージをアップロードできる（同）。
- **2つの指標で特定した**：活動の型「PRETZELBATH」と、iOSに加えられた永続的な変更の一群「PRETZELBASKET」。いずれもイタリアの事件の解析で見つかり、2025年にParagonによるものと結論づけたもの（同）。

### 考察

- 2025年のイタリアの事件では再起動や更新を越える仕組みが報告されていなかったのに対し、今回は永続化が確認された（イタリアの件は[The Hacker News](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)による）。「再起動すれば消える」ことを期待した対処は、今回の端末には効かなかったことになる。
- 「OSファイルの書き換えを足場に後から何度も入り直す」作りは、入口の脆弱性が修正されても、すでに入られた端末への再侵入を許す。入口がふさがったことと、端末がきれいになったことは別の問題である。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[運用者（顧客は未特定）] -->|2月4日・9日ごろ| B[Appleのサービス経由で最初の侵入<br/>（サービス名は非公表）]
    B --> C[Paragonのスパイウェアが感染]
    C --> D[iOSのシステムファイルを書き換え<br/>PRETZELBASKET]
    D --> E[再起動・iOS更新後も<br/>メッセージ持ち出しなどが継続]
    D -->|3月13日・5月19日・6月26日ごろ| F[書き換えを足場に追加の侵入<br/>目的は未解明]
    E --> G[通話履歴やSignal・WhatsAppの<br/>メッセージをアップロード可能]
```

## なぜ防げなかったか・構造的要因の考察

- **防ぐ側が気づく手段が限られる**：Appleは、何をきっかけに通知を出すかは攻撃者に手がかりを与えるため明かせないとしている（[Apple](https://support.apple.com/en-us/102174)）。今回も、通知が出たのは11月で、Citizen Labの見立てでは感染は2月から続いていた可能性がある（[Citizen Lab](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)）。本人が異変に気づける余地はほとんどない（考察）。
- **商用スパイウェアは顧客を隠せる**：Citizen Labは顧客を特定していない（同）。業者が製品を売り、運用は顧客が行う形では、誰が誰を狙ったかが表に出にくい（考察）。
- **政治の節目に合わせた侵入**：確認された侵入はいずれも選挙や議会、裁判などの節目と重なっていた（同）。タイでは2020年10月〜2021年11月にも、NSO GroupのPegasusで少なくとも30人の活動家や学者、弁護士らが侵害され、一部は抗議活動などの直前だったことを、Citizen Labが2022年に報告している（[The Hacker News](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)）。

## 運用者向けの具体的な対策と検知ポイント

### Appleの推奨

- 脅威通知を受けたら真剣に受け止め、ロックダウンモードを有効にし、Access NowのDigital Security Helplineなど専門家の支援を受ける（[Apple](https://support.apple.com/en-us/102174)）。
- 通知が届いていなくても、狙われていると考える十分な理由があればロックダウンモードを使う（同）。
- 通知が本物かは、メールのリンクではなく account.apple.com に自分でサインインして確かめる（同）。

### 考察

- 政治家、記者、人権活動家などを抱える組織は、Appleの脅威通知が届いたときの連絡先と、端末の解析を頼める先（Citizen LabやAccess Nowなど）を前もって決めておく。
- 今回のように更新後も残る感染がありうるため、通知を受けた端末は、更新で済ませず解析と、必要なら端末の入れ替えまでを検討する。
- 本人だけでなく、秘書や家族など周辺の端末も狙われうる前提で考える。

## 参考リンク

- [Citizen Lab：Thai Opposition Leader Hacked With Paragon Spyware During 2026 Elections（2026年12月10日）](https://citizenlab.ca/research/thai-opposition-leader-hacked-with-paragon-spyware-during-2026-elections/)
- [Apple：About Apple threat notifications and protecting against mercenary spyware](https://support.apple.com/en-us/102174)
- [The Hacker News：Thai Opposition Leader's iPhone Hacked With Spyware Built to Survive Reboots and iOS Updates（2026年12月11日）](https://thehackernews.com/2026/12/thai-opposition-leaders-iphone-hacked.html)
- [Citizen Lab：About](https://citizenlab.ca/about/)
