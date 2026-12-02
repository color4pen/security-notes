---
title: "カナダ外務省 ― 輸出許可システムNEXCOLに不正アクセス"
date: 2026-12-02
region: overseas
tags: [カナダ外務省, NEXCOL, 不正アクセス, サービス停止, AI, 注意喚起, カナダ政府]
description: "カナダ外務省（GAC）は11月25日に、軍事・戦略物資の輸出許可などを申請するWebシステムNEXCOLの侵害に気づき、システムを止めて11月28日に復旧したと11月30日に公表した。政府は数週間にわたりAIを使うツールによるとみられる不正な活動をネットワーク内で検知したとしているが、取られた情報、攻撃者、侵入方法は明らかにしていない。"
---

# カナダ外務省 ― 輸出許可システムNEXCOLに不正アクセス

## 要点

### 影響を受けるもの

- **カナダ外務省（Global Affairs Canada、GAC）の輸出管理システム「NEXCOL（New Export Controls Online）」**。GACは2026年11月25日にNEXCOLに関わるセキュリティ侵害に気づいた（[Global Affairs Canada: Statement by Minister of Foreign Affairs on cyber security breach（2026年11月30日）](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html)）。
- NEXCOLは輸出許可・武器の輸入許可・各種証明書を申請するWebシステムで、申請にはMy NEXCOLアカウントが必要（[NEXCOL](https://www.nexcol-nceel.canada.ca/en/Home-Accueil)）。アナンド外相は11月30日、**影響を受けた利用者に連絡するよう職員に指示した**（[GAC](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html)）。
- 政府全体では「この数週間、AIを使うツールを用いた攻撃者によるとみられる不正な活動を政府のネットワーク内で検知した」としている（[Treasury Board of Canada Secretariat: Statement from the Office of the Chief Information Officer（2026年11月30日）](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html)）。
- **どの情報が見られたり持ち出されたりしたか、攻撃者が誰か、どう入ったかは公表されていない**（両声明に記載なし。BleepingComputerも同じ点を指摘：[BleepingComputer](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/)）。

### 今すぐやること

- **NEXCOLの利用者（カナダへの輸出・輸入の申請をする企業）**：GACからの連絡を確かめる。My NEXCOLアカウントのパスワードを他のサービスと使い回しているなら、そちらも変える（考察）。GACを名乗る連絡には、公式の連絡先（[NEXCOL](https://www.nexcol-nceel.canada.ca/en/Home-Accueil)のヘルプデスク）で確かめてから対応する（考察）。
- **インターネットに公開したシステムを持つ組織**：カナダのサイバーセキュリティセンターと米CISAが、AIを使う攻撃ツールへの備えとして、公開しているシステムの更新を急ぎ、使っていない公開を減らし、フィッシングに強い多要素認証と最小権限を徹底するよう求めている（[Canadian Centre for Cyber Security](https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks)、[CISA（2026年11月30日）](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)）。

## 登場する組織・サービス

- **カナダ外務省（Global Affairs Canada、GAC）**：外交、国際貿易の促進、領事支援などを担うカナダ政府の省（[Global Affairs Canada: Mandate](https://www.international.gc.ca/global-affairs-affaires-mondiales/corporate-ministere/mandate-mandat/index.aspx?lang=eng)）。NEXCOLを運営し、今回侵害を公表した当事者。
- **NEXCOL（New Export Controls Online）**：GACの戦略輸出管理局が運営するWebシステムで、輸出許可、武器の輸入許可、国際輸入証明書（IIC）・到着確認証明書（DVC）などの申請と、申請の管理・追跡ができる（[NEXCOL](https://www.nexcol-nceel.canada.ca/en/Home-Accueil)）。The Hacker Newsは、政府の調達記録で軍事・戦略物資の許可を主に扱う重要なシステムとされ、2025年に5,724件の輸出許可申請を処理したと伝えている（[The Hacker News](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html)）。
- **カナダ財務委員会事務局・政府CIO室（Treasury Board of Canada Secretariat / Office of the CIO）**：政府CIOは、サイバーセキュリティの事案で政府全体の対応を代表する役割（[TBS声明](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html)）。政府ネットワーク内の不正な活動を公表した。
- **カナダ・サイバーセキュリティセンター（Canadian Centre for Cyber Security、Cyber Centre）**：通信安全保障局（CSE）の一部で、サイバーセキュリティの技術的な当局として政府の対応を率いる（[Cyber Centre: About](https://www.cyber.gc.ca/en/about-cyber-centre)）。GACは同センターと協力して対応している（[GAC](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html)）。
- **米CISA（Cybersecurity and Infrastructure Security Agency）**：米国のサイバーセキュリティ・インフラ安全保障庁。11月30日に、AIを使う攻撃フレームワークの悪用への備えをまとめた注意喚起を出した（[CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)）。今回のカナダの件の当事者ではない。

## 概要

- カナダ外務省（GAC）は2026年11月25日、輸出管理システムNEXCOLの侵害に気づいた。政府ネットワーク内の不正な活動を検知した流れの中で見つかったもので、その活動は「AIを使うツールを用いた悪意ある攻撃者によるものとみられる」としている（[GAC](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html)）。
- NEXCOLは保護策の実施とテストのあいだ止められ、11月28日にすべてのサービスが復旧した。11月30日に外相が声明を出し、影響を受けた利用者への連絡を指示した（同）。
- 同じ日に政府CIO室も声明を出し、予防のために公開しているWebページやサービスを一時的に止めることがある、情報が影響を受けたと分かった場合は担当の省から本人に知らせる、と説明した（[TBS](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html)）。

> この記事では、カナダ政府（GAC・財務委員会事務局・Cyber Centre）の公式発表と米CISAの注意喚起を「事実」とし、報道で補った点はそう明記します。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日付（カナダ東部時間） | 出来事 |
| --- | --- |
| 2026年9月29日 | Cyber Centreが、政府のWebサイトなどを狙うAIエージェントとみられる活動の報告について声明。その時点で政府のシステムが侵害された兆候はないとした（[Cyber Centre](https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks)、[The Hacker News](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html)） |
| 11月30日までの数週間 | 政府ネットワーク内で、AIを使うツールによるとみられる不正な活動を検知（[TBS](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html)。始まった日は書かれていない） |
| 11月21日 | Cyber Centreが、AIを使う攻撃ツールの広がりと対策をまとめた注意喚起を更新（ページの更新日：[Cyber Centre](https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks)） |
| 11月25日 | GACがNEXCOLの侵害に気づく。封じ込めと被害の軽減に着手し、NEXCOLを停止（[GAC](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html)） |
| 11月28日 | NEXCOLの全サービスが復旧（同） |
| 11月30日 | 外相声明（利用者への連絡を指示）と政府CIO室の声明を公表（同、[TBS](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html)）。同日、米CISAがAIを使う攻撃フレームワークについての注意喚起を出す（[CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)） |

## 技術的な問題点（根本原因）

### 公表されていること（事実）

- NEXCOLの侵害は、政府ネットワーク内の不正な活動を検知したことから見つかった（[GAC](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html)）。
- 政府は、その活動が「AIを使うツールを用いた攻撃者によるものとみられる」としている（同、[TBS](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html)）。
- 政府CIO室は、Cyber Centreの見方として、攻撃者が自動化・AIのツールで攻撃の複数の段階をつなぎ、多くの標的に繰り返している、手口や脆弱性の多くは既知だがAIで見つけて使うのが速くなり、組織が対応できる時間が短くなっている、と説明している（[TBS](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html)）。
- 対策としてセキュリティの修正を当てるあいだ、公開しているWebページやサービスを一時的に止めることがあるとしている（同）。

### 分かっていないこと

- NEXCOLにどうやって入られたか（脆弱性か、認証情報か）。
- 申請書類、発行された許可、利用者のアカウント情報などが見られたり持ち出されたりしたか。声明は「影響を受けた利用者」に触れているが、何が影響を受けたかは書いていない（[GAC](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html)、[BleepingComputer](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/)）。
- 「AIを使うツール」と判断した根拠と、使われたツールの名前。どちらの声明も根拠を示していない（[The Hacker News](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html)も同じ点を指摘）。
- 政府ネットワークの他のシステムが影響を受けたか、攻撃者が誰か。

### AIを使う攻撃ツールについて公的機関が述べていること（事実）

- Cyber Centreは、攻撃はまだ完全に自律してはおらず、標的と目的を選び作戦を見張るのは人間だが、その間の作業の多くを機械がこなすようになった、と書いている。一部の事例では、**標的を選んでからクラウドの特権アクセスを得るまで3時間かからなかった**（[Cyber Centre](https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks)）。
- 同センターが世界で見つけたAIを使う攻撃ツールの基盤のうち、約46%がARTEX、28%がCyberStrikeAI、14%がPentAGIに関係していた（同）。
- 米CISAは、ARTEX、Cairn、PentAGI、HexStrike、Cyber Strike AIなどを「エージェント型攻撃フレームワーク（AOF）」と呼び、2026年11月時点で米国の連邦機関、州・地方政府、重要インフラで多数の事案に対応したとしている。AOFは攻撃の手口や狙う脆弱性を変えるのではなく、速さと規模を上げる、と書いている（[CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)）。
- **カナダ政府は、NEXCOLの件がこれらの特定のツールによるものだとは言っていない。**

## 攻撃・侵入経路

公表された範囲の流れ。侵入の方法と、NEXCOLの中で何が行われたかは公表されていない。

```mermaid
flowchart TD
    A[攻撃者<br/>AIを使うツールを使ったとみられる] -->|方法は未公表| B[カナダ政府のネットワーク]
    B -->|数週間にわたる不正な活動を検知| C[政府による調査]
    C -->|11月25日に判明| D[NEXCOL<br/>輸出・輸入許可の申請システム]
    D --> E[NEXCOLを停止<br/>保護策とテスト]
    E -->|11月28日| F[全サービス復旧]
    F -->|11月30日| G[公表・影響を受けた利用者へ連絡]
```

## なぜ防げなかったか・構造的要因の考察

- **申請システムは外に開いていなければならない**：NEXCOLは利用者がアカウントを作って申請する仕組みで、インターネットから使えることが前提になる（[NEXCOL](https://www.nexcol-nceel.canada.ca/en/Home-Accueil)）。こうした公開システムは、Cyber Centreが「公開しているものと脆弱なものを基に標的を選べる」と書くAIツールの格好の対象になる（[Cyber Centre](https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks)に基づく考察）。
- **中身が機微な情報**：輸出許可の申請には、何を・どこへ・誰に送るかが書かれる。軍事・戦略物資を扱うシステムなので、個人情報だけでなく、企業の取引や供給の情報として価値がある（考察。実際に何が取られたかは公表されていない）。
- **「数週間」の検知から特定まで**：政府CIO室は数週間にわたって不正な活動を検知していたとしており、NEXCOLの侵害が分かったのは11月25日だった（[TBS](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html)、[GAC](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html)）。Cyber Centreが言う「数時間で特権アクセスまで進む」攻撃に対して、どの時点で何を検知したのかは、今後の公表を待つ必要がある（考察）。
- **「止めて直す」を前提にした対応**：政府が「修正を当てるあいだ公開サービスを一時的に止めることがある」と先に告知したのは、修正が出るより速く悪用される前提に立った判断と読める。Cyber Centreも、AIを使った悪用はベンダーが修正を出す速さを大きく上回るおそれがあると書いている（[Cyber Centre](https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks)に基づく考察）。
- **英国・欧州との関係は不明**：英国の労働年金省のサービス停止や欧州委員会の件もAIを使った攻撃と報じられているが、カナダ政府はそれらとの関係に触れていない（[The Hacker News](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html)）。同じ攻撃者と決めつけるのは早い（考察）。

## 運用者向けの具体的な対策と検知ポイント

### NEXCOLの利用者

- GACからの連絡を待ち、案内に従う。案内が来る前でも、My NEXCOLアカウントのパスワードを他で使い回しているなら変えておく（考察）。
- 申請内容を知っている前提で近づいてくるメールや電話（許可の手続き、追加書類、支払いを口実にするもの）に注意する（考察）。

### 公開システムを運用する組織（Cyber Centre・CISAの勧告から）

- **公開範囲を減らす**：インターネットに出す必要のない管理画面やサービスは外す。外せないものは補う対策（アクセス元の制限など）を置く（[CISA](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)）。
- **修正を急ぎ、危険度の高いものから当てる**。すぐ当てられないなら、そのシステムを外すことも検討する（同）。
- **アカウントと権限**：フィッシングに強い多要素認証、最小権限。公開している機器やサービスプリンシパルには、必要な内部の資源だけを触らせる（同）。
- **ログを分けて守り、見張る**：ログは攻撃者が触れない別のSIEMに集める。短時間に大量の試行が来る、セキュリティツールが止められる、といったAOF特有の動きを監視する（同）。Cyber Centreは、試行錯誤を大量に繰り返す動きがWebのアクセス・エラーログ、APIログ、WAF、認証ログに残りやすいとしている（[Cyber Centre](https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks)）。
- **クラウドのID側を見る**：既存のアプリに新しいシークレットや証明書が足された、アプリに権限が付与された、見慣れないアプリへの同意があった、といった変化に警報を付ける。これらはパスワードを変えても残る（同）。
- **事案後の作業**：公開面を改めてスキャンし、攻撃者が届いた可能性のある認証情報をすべて作り直す。残ったWebシェル、新しいサービスアカウントやアクセスキー、スケジュールされたタスクを探す（同）。
- **数時間で進む事案に備える**：アカウント・アプリ・ネットワーク・サービスを誰が切り離せるかを先に決め、訓練しておく（同）。

## 参考リンク

- [Global Affairs Canada: Statement by Minister of Foreign Affairs on cyber security breach（2026年11月30日）](https://www.canada.ca/en/global-affairs/news/2026/11/statement-by-minister-of-foreign-affairs-on-cyber-security-breach.html)
- [Treasury Board of Canada Secretariat: Statement from the Office of the Chief Information Officer of the Government of Canada on cyber threat activity（2026年11月30日）](https://www.canada.ca/en/treasury-board-secretariat/news/2026/11/statement-from-the-office-of-the-chief-information-officer-of-the-government-of-canada-on-cyber-threat-activity.html)
- [New Export Controls Online System（NEXCOL）](https://www.nexcol-nceel.canada.ca/en/Home-Accueil)
- [Canadian Centre for Cyber Security: Cyber threat actors increasingly use automated and AI-enabled tools in cyber attacks（2026年11月21日更新）](https://www.cyber.gc.ca/en/news-events/cyber-threat-actors-increasingly-use-automated-ai-enabled-tools-cyber-attacks)
- [Canadian Centre for Cyber Security: About the Cyber Centre](https://www.cyber.gc.ca/en/about-cyber-centre)
- [Global Affairs Canada: Mandate](https://www.international.gc.ca/global-affairs-affaires-mondiales/corporate-ministere/mandate-mandat/index.aspx?lang=eng)
- [CISA: Defending Against Malicious Use of Agentic Offensive Frameworks（2026年11月30日）](https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks)
- [BleepingComputer: Canada says AI-driven attack breached its export permit system（2026年12月1日）](https://www.bleepingcomputer.com/news/security/canada-says-ai-driven-attack-breached-its-export-permit-system/)
- [The Hacker News: Hackers Breach Canada's Military Export Permit System in Suspected AI-Assisted Attack（2026年12月1日）](https://thehackernews.com/2026/12/hackers-breach-canadas-military-export.html)
- [The Record: CISA responding to 'numerous' AI attacks on federal, state agencies（2026年12月1日）](https://therecord.media/cisa-says-numerous-attacks-on-govs-artex-cairn-aofs)
