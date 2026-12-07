---
title: "Redwire ― 委託先から盗んだデータの本人に直接メールして恐喝"
date: 2026-12-07
region: overseas
tags: [Redwire, LifeStance, Liberty Mutual, 委託先, 個人情報漏えい, 要配慮個人情報, リークサイト, 注意喚起]
description: "新しいデータ恐喝グループRedwireが、米メンタルヘルス事業者LifeStance Healthの患者向け連絡ツールの委託先や、米保険大手Liberty Mutualのアプリで写真提出に使う委託先から盗んだとするデータを公開し、患者や契約者本人にメールで「会社が払わなかったので公開した」と知らせている。LifeStanceは氏名・電話番号・メールアドレスなどの流出を認め、Have I Been Pwnedは170万件のメールアドレスを登録した。Liberty Mutualは委託先の件を調査中としている。"
---

# Redwire ― 委託先から盗んだデータの本人に直接メールして恐喝

## 要点

### 影響を受けるもの

- **LifeStance Healthの患者（とスタッフ）**。LifeStanceは、外部の「患者エンゲージメント（患者とのやりとり）」委託先が侵害され、委託先のシステムに保存されていたLifeStanceのデータに不正アクセスがあったと公表した。患者の氏名、電話番号、メールアドレスと「その他の限られた項目」（精査中）が含まれるという（[LifeStance: Notice of Third-Party Vendor Data Incident（2026年12月3日更新）](https://www.lifestance.com/patient-update)）。
- **攻撃者が患者に直接連絡している**。LifeStanceは、攻撃者から「データにアクセス・ダウンロードできる」というリンク付きのメッセージを受け取った患者がいると説明し、リンクを開かないよう求めている（同）。
- **Have I Been Pwned（HIBP）は170万件のメールアドレスを登録**。HIBPは、Redwireが公開したデータに患者とスタッフのメールアドレス170万件と、氏名、電話番号、担当の医療者、保険会社、予約日、数十万件のアンケート回答・口コミ・サポート問い合わせが含まれていたとし、「センシティブな流出」に分類した（[Have I Been Pwned: LifeStance](https://haveibeenpwned.com/Breach/LifeStance)）。LifeStanceの説明（氏名・電話・メールなど）より項目が多い。
- **Liberty Mutualの住宅保険の請求者**。Liberty Mutualは、モバイルアプリの住宅保険請求で写真の提出に使っている外部委託先の件を調査していると、BleepingComputerに説明した。影響は「アプリ内のその委託先サービスで写真を出した人」に限られ、SMSやメールで送った写真は対象外だという（[BleepingComputer（2026年12月6日）](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)）。Liberty Mutual自身の公表文は筆者は確認できていない。

### 今すぐやること

- **患者・顧客の立場なら**：Redwireを名乗るメールのリンクは開かない。Torブラウザで自分のデータを探したり、ファイルをダウンロードしたりしない（LifeStanceはマルウェアなどのおそれがあるとしている。[LifeStance](https://www.lifestance.com/patient-update)）。担当医・保険・予約日などを知っている体の電話やSMSによる詐欺に注意する（考察）。
- **個人情報を委託先に預けている企業なら**：問い合わせ対応、アンケート、口コミ、予約リマインド、写真提出など「本体のシステムの外」にある委託先に、どの項目をどれだけの期間預けているかを洗い出す（考察）。
- **恐喝の連絡を受けた企業なら**：攻撃者が顧客本人に連絡してくる前提で、顧客向けの告知文と問い合わせ窓口を先に用意する（考察）。

## 登場する組織・サービス

- **Redwire**：新しく現れたデータ窃取型の恐喝グループ。盗んだデータを公開すると脅して支払いを求め、払った企業には削除ログや侵入方法のレポートを渡すとリークサイトのFAQで主張している（[BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)）。HIBPは「ランサムウェアグループ」と表記しているが、システムを暗号化したという報告は筆者は確認できていない。
- **LifeStance Health**：米国で子どもから大人までの外来メンタルヘルス医療を、対面とオンライン診療で提供する会社。精神科医、心理士、看護師、セラピストが所属する（[LifeStance: About](https://lifestance.com/about-us/)）。患者データを外部の患者エンゲージメント委託先に預けており、その委託先が侵害された。
- **患者エンゲージメント委託先（社名非公表）**：LifeStanceが患者とのやりとりに使っている外部事業者。LifeStanceによれば、同社の電子カルテにはアクセスできない立場だった（[LifeStance](https://www.lifestance.com/patient-update)）。
- **Liberty Mutual**：世界各地で事業を行う損害保険（プロパティ・アンド・カジュアルティ）会社（[Liberty Mutual: Corporate Information](https://www.libertymutualgroup.com/about-lm/corporate-information/overview)）。住宅保険の請求で写真の提出に使う委託先が今回の調査対象（[BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)）。委託先の名前は答えていない。
- **Have I Been Pwned（HIBP）**：流出したデータに自分のメールアドレスが含まれていないかを調べられるサービス（[Have I Been Pwned: About](https://haveibeenpwned.com/About)）。LifeStanceの件を「センシティブ」に分類しており、本人確認したメールアドレスやドメインの所有者しか検索結果を見られない（[HIBP: LifeStance](https://haveibeenpwned.com/Breach/LifeStance)）。

## 概要

- Redwireは、恐喝に応じなかったとする企業のデータをリークサイトで公開し、**データに含まれる患者や契約者本人へメールを送って公開を知らせる**。Liberty Mutualの顧客に届いたメールは「Liberty Mutualに内々に連絡したが、あなたの情報にはお金を払う価値がないと判断された」と書き、支払いは求めずにリークサイトへ誘導していた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)）。
- BleepingComputerは、Redwireが**米ロチェスター大学医療センター（URMC）**の研究データ340万件を公開したと主張するメールも確認している。がん、HIV、メンタルヘルス、自殺、妊娠、遺伝などの研究に関する記録だとされるが、URMCは取材に答えていない（同）。これらの医療機関の件が、共通の委託先の侵害によるものかは分かっていない（同）。

> この記事では、LifeStanceの公表文とHIBPの登録内容（いずれも筆者が直接確認）を「事実」の中心とします。Liberty Mutualの説明とRedwireのメールの内容は、BleepingComputerの報道に頼っています。攻撃者が主張する件数は、企業が認めたものではありません。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日時 | 出来事 |
| --- | --- |
| 12月1日 | RedwireがリークサイトでLifeStanceを「公開済み」として掲載。約210万件の患者記録などを主張（[BreachNews](https://breachnews.com/breaches/lifestance-health-redwire-data-leak-claim/)による。攻撃者の主張） |
| 12月2日 | HIBPがLifeStanceの件を登録（170万件のメールアドレス）（[HIBP](https://haveibeenpwned.com/Breach/LifeStance)） |
| 12月4日 11:24（日本時間） | LifeStanceが委託先の侵害についての告知を更新（米東部時間12月3日21:24）（[LifeStance](https://www.lifestance.com/patient-update)） |
| 12月4日（米国時間・金曜） | Liberty Mutualの顧客にRedwireからメールが届く（[BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)） |
| 12月7日 6:01（日本時間） | BleepingComputerが、Liberty Mutualが委託先の件を調査中と報道（同） |

## 技術的な問題点（根本原因）

### 分かっていること（事実）

- LifeStanceの件は、**委託先のシステムの中で起きて、委託先の中で閉じていた**とLifeStanceは説明する。同社の電子カルテや自社システムへの不正アクセスはなく、社会保障番号、保険証券番号、金融情報、カルテ（診療記録、診断、処方、請求）が含まれる兆候はないとしている（[LifeStance](https://www.lifestance.com/patient-update)）。
- ただしHIBPが確認したデータには、**担当の医療者、保険会社、予約日、アンケートの回答、口コミ、サポートへの問い合わせ**が含まれていた（[HIBP](https://haveibeenpwned.com/Breach/LifeStance)）。カルテそのものでなくても、メンタルヘルスの受診歴が分かる情報である。
- Liberty Mutualの件で攻撃者が持っていると主張するのは、契約者の氏名、住所、物件の詳細と状態、請求情報、家の内外や屋根の写真（約25万7,000枚）で、47GB分を公開したとしている（[BleepingComputer](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)）。Liberty Mutualは件数や範囲を認めていない。

### 分かっていないこと

- 委託先の名前と、どうやって侵入されたか（両社とも非公表）。
- LifeStanceとLiberty Mutual、医療機関の件で、同じ委託先や同じ手口が使われたか。
- 攻撃者がメールアドレスの一覧をどう使ってメールを送ったか（送信元、送信基盤）。

### 考察

- 「本体のカルテは無事」という説明は正しくても、**患者との連絡・アンケート・口コミ・問い合わせを扱う周辺のツールには、受診の事実や悩みの中身が自然に集まる**。メンタルヘルスでは、受診している事実そのものが守るべき情報になる（考察）。
- 保険の写真提出も同じで、**請求の手続きのために撮った家の中の写真が、住所と一緒に委託先に置かれていた**ことになる。防犯上の情報（間取り、家財、出入口）を含みうる（考察。Liberty Mutualは中身を認めていない）。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[Redwire] -.->|侵入方法は非公表| B[委託先のSaaS<br/>患者エンゲージメント／写真提出]
    B --> C[委託先に置かれた<br/>患者・契約者のデータ]
    C --> D[企業に恐喝の連絡<br/>（攻撃者の主張）]
    D -->|支払いなし| E[リークサイトで公開]
    E --> F[本人へメール<br/>「会社が払わなかった」]
    F --> G[患者・契約者が企業に問い合わせ<br/>企業の評判と通知の負担]
    F -.-> H[便乗詐欺・<br/>マルウェアへの誘導のおそれ]
```

## なぜ防げなかったか・構造的要因の考察

- **周辺ツールの委託先は「重要システム」として見られにくい**：電子カルテや基幹システムの委託先は審査されても、アンケート、口コミ収集、予約リマインド、写真のアップロードといったツールは、部門単位で導入されやすい。それでも本人の連絡先と、受診や請求の文脈が同時に入っている（考察）。
- **恐喝の圧力を「本人」経由でかける**：これまでの恐喝は、企業にリークサイトや報道を通じて圧力をかけていた。本人に直接知らせると、企業が通知を準備する前に問い合わせが殺到し、支払いの判断を急がせる。企業に払わせるための手段として本人を使っている（考察）。
- **攻撃者のメールそのものが次の攻撃になりうる**：リンク付きのメールは、データの確認を装ったマルウェア配布やフィッシングにも転用できる。LifeStanceがリンクを開かないよう求めているのはこのため（[LifeStance](https://www.lifestance.com/patient-update)、考察）。

## 運用者向けの具体的な対策と検知ポイント

### 委託先を管理する側

- **委託先に渡すデータを用途に合わせて減らす**：予約リマインドに担当医の名前は要るか、アンケートに受診歴をひも付ける必要があるか、写真は請求処理が終わったら消せるかを見直す（考察）。
- **周辺ツールも委託先の一覧に入れる**：部門が契約したSaaSを含め、個人情報を預けているサービスを洗い出し、保存期間、アクセス権、ログの提供、侵害時の通知期限を契約で決める（考察）。
- **委託先から自社への連携を最小にする**：今回LifeStanceは委託先が電子カルテに入れなかったことで被害を狭められた。委託先からの接続や、委託先が持つ自社のAPIキーの権限を絞る（考察）。

### インシデント対応の準備

- **本人への連絡が先に来る前提で動く**：攻撃者が本人に連絡した場合の告知文、問い合わせ窓口、FAQ（リンクを開かない、ダウンロードしない、自社は認証情報を聞かない）を準備しておく（考察。LifeStanceの告知はこの形になっている）。
- **HIBPのドメイン検索を使う**：自社のドメインのメールアドレスが流出データに含まれていないかを、HIBPのドメイン所有者向けの検索で確かめる（[HIBP: LifeStance](https://haveibeenpwned.com/Breach/LifeStance)）。

## 参考リンク

- [LifeStance Health: Notice of Third-Party Vendor Data Incident（2026年12月3日更新）](https://www.lifestance.com/patient-update)
- [Have I Been Pwned: LifeStance Data Breach](https://haveibeenpwned.com/Breach/LifeStance)
- [BleepingComputer: Liberty Mutual investigates data breach after hackers email customers（2026年12月6日）](https://www.bleepingcomputer.com/news/security/liberty-mutual-investigates-data-breach-after-hackers-email-customers/)
- [BreachNews: Redwire Claims LifeStance Leak of 2.1M Patient Records](https://breachnews.com/breaches/lifestance-health-redwire-data-leak-claim/)
- [LifeStance Health: About](https://lifestance.com/about-us/)
- [Liberty Mutual: Corporate Information Overview](https://www.libertymutualgroup.com/about-lm/corporate-information/overview)
- [Have I Been Pwned: About](https://haveibeenpwned.com/About)
