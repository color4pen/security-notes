---
title: "College Board ― アカウント作成と財政援助申請のシステムに侵入された"
date: 2026-11-29
region: overseas
tags: [College Board, 不正アクセス, 個人情報漏えい, アカウント乗っ取り, 委託先, 脆弱性, ARTEX, AI]
description: "SATやAPを運営する米College Boardは、新規アカウント作成と財政援助の申請（CSS Profile）に使うシステムに侵入され、一部の利用者の氏名・メールアドレスなどを見られ、パスワードのリセットも仕掛けられたと発表した。同団体は、AIツールで専門家向けアカウントの登録ページの脆弱性を見つけられたと報道機関に説明しており、新規登録とCSS Profileは止めている。"
---

# College Board ― アカウント作成と財政援助申請のシステムに侵入された

## 要点

### 影響を受けるもの

- **College Boardの一部の利用者のアカウント**。College Boardは2026年11月27日（米国時間）、学生と専門家（教育関係者など）が新しいアカウントを作るシステムと、財政援助の申請CSS Profileを出すシステムに不正なアクセスがあったと発表した（[College Board](https://newsroom.collegeboard.org/securityupdate)）。
- 攻撃者は一部の利用者の基本的なアカウント情報を見られ、場合によってはパスワードのリセットを始められた（同）。College BoardはBleepingComputerに、見られたのは登録時の氏名やメールアドレスなどだと説明している（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。
- 影響を受けたのは利用者全体のごく一部とされる（同、[Reuters（StreetInsider転載）](https://www.streetinsider.com/Reuters/Cyberattack+on+SAT+administrator+College+Board+exposed+user+data%2C+organization+says/27409617.html)）。人数は公表されていない（11月29日時点）。
- 試験の成績と問題の保管庫に不正にアクセスされた証拠は今のところない（[College Board](https://newsroom.collegeboard.org/securityupdate)）。
- CSS Profileの申請内容（家計の収入や税の書類などを含みうる）にどこまで影響があったかは調査中（[Reuters（StreetInsider転載）](https://www.streetinsider.com/Reuters/Cyberattack+on+SAT+administrator+College+Board+exposed+user+data%2C+organization+says/27409617.html)）。College Boardは、提出された財政援助の情報を保管する外部の委託先でも、同じ時期に別の侵害があり、今回の攻撃とつながっているとみているとBleepingComputerに説明した（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。

### 今すぐやること

- **College Boardからのパスワードリセットの案内に備える**。College Boardは影響を受けた学生と、SATの試験監督などの専門家に順次パスワードのリセットをかけるとしている。調査が進めば追加のリセットもありうる（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。
- 届いた案内のリンクは開かず、公式サイトに自分でアクセスしてサインインする。氏名とメールアドレスが漏れた人は、College Boardを名乗るフィッシングの標的になりやすい（考察）。
- 身に覚えのないパスワード変更の通知が来た人は、すぐにパスワードを再設定し、同じパスワードを使っている他のサービスも変える（考察）。
- 既存のアカウントには機能を絞って安全にアクセスできる。新規アカウントの作成とCSS Profileは一時停止中で、再開は案内される（[College Board](https://newsroom.collegeboard.org/securityupdate)）。申請の締め切りが近い人について、College Boardは申請を終える方法や締め切りの延長を検討しているとしている（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。

## 登場する組織・サービス

- **College Board**：120年以上前にできた米国の非営利の会員制組織で、SATやAPといったプログラムを始めた。毎年700万人以上の学生に、高校から大学・仕事への道を案内しているとしている（[College Board](https://about.collegeboard.org/)）。今回、侵入を受けて発表した当事者。
- **CSS Profile**：College Boardが運営する財政援助の申請。大学や奨学金の団体が、連邦政府以外の援助を決めるのに使い、毎年140億ドル以上の援助につながっているとしている（[College Board: CSS Profile](https://cssprofile.collegeboard.org/)）。今回停止されたサービスの一つ。
- **ARTEX**：AIでペネトレーションテスト（侵入テスト）を自動で進めるフレームワークで、公開停止後も攻撃者に使われている。この欄の記事では、[GitHubで漏れた鍵からのAzure侵入](/security-notes/notes/2026-11-09-artex-github-secret-search-entra-service-principal-key-vault/)や[AIアプリのAPIキー収集](/security-notes/notes/2026-11-17-artex-ai-gateway-provider-key-theft-amazon-madpot/)で取り上げた。College Boardの広報担当者はReutersに、初期の調査では攻撃者がARTEXを使ったとみられると話した（[Reuters（StreetInsider転載）](https://www.streetinsider.com/Reuters/Cyberattack+on+SAT+administrator+College+Board+exposed+user+data%2C+organization+says/27409617.html)）。

## 概要

- College Boardの発表は「初期の評価では、この活動には、世界の他の大きな組織のシステムに入るのに最近使われている高度なAIツールが関わっていた」としている（[College Board](https://newsroom.collegeboard.org/securityupdate)）。
- College BoardはBleepingComputerに、攻撃者はAIを使ったツールで**専門家向けアカウントの登録ページの脆弱性**を見つけ、それを突いてシステムに入ったと説明した（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。
- 検知の後、College Boardは利用者を守る措置をとり、既存のセキュリティ対策を強めた。外部のセキュリティ専門家と調査している（[College Board](https://newsroom.collegeboard.org/securityupdate)、[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。
- 攻撃者から連絡（脅迫など）は来ておらず、犯行声明も確認されていない（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。

> この記事では、College Boardの発表ページと、同団体が報道機関（BleepingComputer、Reuters、CBS News）に説明した内容を「事実」としています。利用者の体験はBleepingComputerの取材とRedditの投稿に基づくもので、そう明記します。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日付（米国時間） | 出来事 |
| --- | --- |
| 11月26日（感謝祭） | 学生が、身に覚えのないパスワード変更の通知を受け取る。通知ではニュージャージー州ノースバーゲンの端末から変更されたとされ、Redditにも同じ場所からの変更の報告が並ぶ（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)） |
| 11月27日 | College Boardが発表ページを公開（午後8時30分ET更新＝日本時間28日10時30分）。新規アカウント作成とCSS Profileを止める（[College Board](https://newsroom.collegeboard.org/securityupdate)） |
| 11月28日 | BleepingComputer、Reuters、Washington Post、CBS Newsなどが報道（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)、[CBS News](https://www.cbsnews.com/news/college-board-cyberattack-financial-aid-accounts/)） |
| 12月1日 | 早いところで財政援助の申請締め切り（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)） |
| 12月5日 | SATの試験日。College Boardは試験を運営する専門家に情報を伝える予定（同） |

## 技術的な問題点（根本原因）

### College Boardが説明していること（事実）

- 入口は**専門家向けアカウントの登録ページの脆弱性**で、AIを使ったツールで見つけられた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。
- 入られたのは、アカウントを作るシステムとCSS Profileの申請システム（[College Board](https://newsroom.collegeboard.org/securityupdate)）。
- 攻撃者は基本的なアカウント情報を見ることができ、パスワードのリセットを始めることもできた（同）。

### 利用者の側で見えたこと（BleepingComputerの取材とRedditの投稿）

- 通知を受けた学生の一人は、自分でアカウントを取り戻してパスワードを再設定できた。一方で、元のパスワードでサインインできず、自分でのリセットもできなくなったという学生もいた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。
- 保護者の一人は、子どもがすでにCSS Profileを出し、家族の納税申告書をIDOC（College Boardの書類提出サービス）に上げていたため、どれだけの間、何を見られたか分からないと話している（同）。

### 分かっていないこと

- 登録ページの脆弱性がどんな種類のもので、なぜそれが既存のアカウントの情報の閲覧やパスワードのリセットにまでつながったのか。
- パスワードのリセットが、攻撃者がアカウントを乗っ取るためのものだったのか、そのあとアカウントの中の情報（CSS ProfileやIDOCに出した書類）を見られたのか。
- 外部の委託先の名前と、そこで何が見られたか。

### 考察

- 登録ページは、ログイン前の誰でも触れる場所にある。そこの欠陥が「既存の利用者の情報を見る」「他人のパスワードのリセットを始める」につながったのなら、登録の処理と、既存アカウントを扱う処理の間で、権限の分け方が足りなかった可能性がある（どちらも推測で、College Boardは詳細を出していない）。
- パスワード変更の通知がすべて同じ場所から出ていたという利用者の報告は、攻撃者が自分で一つずつ操作したというより、まとめて処理したことをうかがわせる。ただし通知に出る場所はIPアドレスからの推定で、攻撃者の本当の居場所ではない。
- 攻撃が感謝祭の祝日で、サポート窓口が閉まっていた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。利用者が自分で取り戻せなかった場合、窓口が開くまで手がなかったことになる。

## 攻撃・侵入経路

公表された情報から組み立てた流れ。②から③・④への経路と、⑤との関係の詳細は公表されていない。

```mermaid
flowchart TD
    A[攻撃者<br/>ARTEXとみられるAIツール] -->|① 脆弱性を見つける| B[専門家向けアカウントの登録ページ]
    B -->|② 脆弱性を突く| C[アカウント作成のシステム<br/>CSS Profileの申請システム]
    C -->|③| D[一部利用者の基本情報<br/>氏名・メールアドレスなど]
    C -->|④| E[パスワードのリセット<br/>一部の学生がサインインできなくなる]
    E -.影響は調査中.-> F[CSS Profile・IDOCの<br/>申請内容や書類]
    A -.同時期・関連とみられる.-> G[財政援助の情報を保管する<br/>外部の委託先での別の侵害]
```

## なぜ防げなかったか・構造的要因の考察

- **AIで欠陥探しが速くなっている**：College Boardは、最近他の大きな組織に入るのに使われたAIツールが関わったとみている（[College Board](https://newsroom.collegeboard.org/securityupdate)）。CBS Newsは、ここ数週間で米連邦機関を含む有名な組織への攻撃が相次ぎ、米当局者の一部がAIの役割の大きさを指摘していると伝えている（[CBS News](https://www.cbsnews.com/news/college-board-cyberattack-financial-aid-accounts/)）。ARTEXのようなツールは、ログイン前に触れられるページを網羅的に試す作業を速くする。登録ページやパスワード再設定のような「ログイン前の機能」は、これまで以上に早く欠陥を見つけられる前提で守る必要がある（考察）。
- **季節で価値が上がるデータ**：攻撃は大学出願の時期で、CSS Profileには社会保障番号、世帯収入、資産、税の書類などが集まる（[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。締め切り前に止めにくいサービスほど、守りと復旧の計画が重要になる（考察）。
- **委託先にも同じデータがある**：財政援助の情報は外部の委託先にも保管されていて、そこでも同時期に侵害があった（同）。データを預ける先が増えるほど、どこか一つの弱さで同じ情報が漏れうる（考察）。

## 運用者向けの具体的な対策と検知ポイント

### College Boardの利用者

- 案内メールや通知のリンクからではなく、自分で公式サイトを開いてサインインし、パスワードを変える（考察）。
- 申請の締め切りが近い場合は、出願先の大学や奨学金の団体に、CSS Profileが止まっていることを伝えて相談する（College Boardは解決策や延長を検討中：[BleepingComputer](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)）。

### 会員登録やパスワード再設定の機能を持つサービス（今回の教訓として。考察）

- **ログイン前の機能を重点的に試す**：登録、パスワード再設定、招待、メールアドレス変更のAPIで、他人のアカウントを指定できないか、入力値で処理の対象を差し替えられないかを、AIを使った検査も含めて自分たちで先に試す。
- **リセットの連続を見張る**：短時間に多くのアカウントでパスワードのリセットや変更が起きたら、同じIPアドレスや同じ端末からでなくても警報を出す。リセットの完了には、元のメールアドレスへの確認を必須にする。
- **休日でも取り戻せる手順**：アカウントを取られた利用者が、窓口が閉まっていても自分で取り戻せる経路と、運用側が一斉にリセットや凍結をかけられる手順を用意しておく。
- **委託先とのデータの持ち方を見直す**：同じ申請データを委託先にも持たせるなら、何をどれだけの期間持たせるかを絞り、侵害時の連絡と調査の手順を契約で決めておく。

## 参考リンク

- [College Board: Security Incident Updates（2026年11月27日、米国時間）](https://newsroom.collegeboard.org/securityupdate)
- [College Board: About](https://about.collegeboard.org/)
- [College Board: CSS Profile](https://cssprofile.collegeboard.org/)
- [BleepingComputer: College Board confirms data breach after unauthorized password changes（2026年11月28日）](https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/)
- [Reuters（StreetInsider転載）: Cyberattack on SAT administrator College Board exposed user data, organization says（2026年11月28日）](https://www.streetinsider.com/Reuters/Cyberattack+on+SAT+administrator+College+Board+exposed+user+data%2C+organization+says/27409617.html)
- [CBS News: College Board financial aid profiles, student registration hit by cyberattack during college application season](https://www.cbsnews.com/news/college-board-cyberattack-financial-aid-accounts/)
- [The Washington Post: College Board says it is investigating possible AI hack（2026年11月28日）](https://www.washingtonpost.com/nation/2026/11/28/college-board-says-it-is-investigating-possible-ai-hack/)
