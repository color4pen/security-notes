---
title: "easyDNS ― 社内の監視システムから侵入され、顧客情報とAWSキーが流出"
date: 2026-12-01
region: overseas
tags: [easyDNS, 不正アクセス, 個人情報漏えい, パスワードハッシュ, APIキー, クラウド, 管理ツール, AWS]
description: "カナダのドメイン登録・DNS事業者easyDNSは、11月25日に社内の監視システムから侵入され、顧客DBのテーブルと、Route 53連携のために顧客が預けていたAWSキーを読み出されたと公表した。約10万人の連絡先や請求情報の一部、easyMail 28,941メールボックス分のソルトなしSHA-256ハッシュが対象で、預けられたAWSキーは実際に不正利用されたという報告がある。"
---

# easyDNS ― 社内の監視システムから侵入され、顧客情報とAWSキーが流出

## 要点

### 影響を受けるもの

- **easyDNSの顧客**。easyDNSは2026年11月27日、自社のAWSアカウントへの不正なログインと、顧客の情報の流出を公表した（[easyDNS: easyDNS Data Breach](https://easydns.com/blog/2026/11/27/easydns-data-breach/)）。
- 流出した可能性がある情報は顧客ごとに違い、**氏名、メールアドレス、登録住所、電話・FAX番号、請求情報の一部**（定期請求を使う顧客のカード下4桁、有効期限、郵便番号、請求先の氏名・住所・電話番号）（同）。カード番号そのものは取られていないとしている（同）。
- **easyMailを使う顧客は、メールアドレスとメールボックスのパスワードのハッシュ（SHA-256）**も対象。ハッシュにはソルトが付いておらず、弱いパスワードは割り出されるおそれがあるとeasyDNS自身が書いている（同）。
- **easyRoute53連携のためにAWSキーを預けていた顧客**。11月26日朝、顧客から預けたキーが不正に使われたという報告があった（同、[easyDNS: URGENT: Rotate AWS Keys](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/)）。
- 件数はBleepingComputerの報道による：約10万人のアクティブな利用者に通知、それに先立って約550人の顧客（キー約600本）と、easyDNSのAWSアカウント内のサブアカウントのキー150本の持ち主に通知。easyMailのハッシュは28,941メールボックス（14,780ドメイン）分、ほかに使われていないアカウントの送信用SMTPパスワード6,413件を含む古いファイルも対象（[BleepingComputer](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)）。
- 取られていないとされるもの：コントロールパネルのパスワードとそのハッシュ、REST APIキー（Argon2idのハッシュを含む）、ダイナミックDNSのトークン、秘密の質問と回復コード（[easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)）。
- ドメイン、DNS、メール、SSL証明書、Web転送の動作には影響はなかったとしている（同）。

### 今すぐやること

- **easyDNSのコントロールパネルにAWSキーを保存していたなら、すぐにそのキーを作り直して古いキーを無効にする**（[easyDNS: URGENT](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/)）。
- **そのキーの持ち主のAWSアカウントを調べる**。CloudTrailで11月25日以降の操作、作った覚えのないIAMユーザー・キー・ロール・ポリシー、全リージョンのリソース、請求額を確かめる（The Hacker NewsがAWSの対応手順に沿ってまとめた手順：[The Hacker News](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html)）。キーにRoute 53以外の権限が付いていたなら、特に念入りに（考察）。
- **easyMailのパスワードを変える**。同じパスワードを他で使っているなら、そちらも変える（[easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)）。
- **次にコントロールパネルにログインしたら、求められるパスワードの再設定を済ませる**（同）。
- **easyDNSを名乗るメールや、ドメイン・DNS設定の変更を求める連絡に注意する**。連絡先が漏れたため、フィッシングに警戒するよう呼びかけている（同）。

## 登場する組織・サービス

- **easyDNS（easyDNS Technologies Inc.）**：1998年創業のドメイン名登録・DNSホスティングの事業者で、メール（easyMail）やWebホスティング（easyWeb）も提供している（[easyDNS: About](https://easydns.com/about/)）。今回、侵入されて顧客の情報を流出させた当事者。BleepingComputerはカナダの事業者と紹介している（[BleepingComputer](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)）。
- **easyRoute53**：easyDNSのDNSの設定を、AmazonのDNSサービス「Route 53」と同期させる連携機能（[easyDNS: About](https://easydns.com/about/)のDNS Integrations）。カスタム設定では、顧客がAWSのアクセスキーIDとシークレットキーをコントロールパネルに貼り付け、easyDNSがそのキーで顧客のAWSアカウントにDNSの変更を書き込む（[The Hacker News](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html)）。このため、顧客のAWSキーがeasyDNS側に保存されていた。
- **easyMail**：easyDNSのメールサービス（[easyDNS: About](https://easydns.com/about/)）。メールボックスのパスワードのハッシュが流出した。

## 概要

- easyDNSは11月26日（米東部時間）朝、自社のAWSアカウントへの不正なログインに気づき、同時に顧客から預けたAWSキーが不正に使われたとの報告を受けた。すぐにeasyRoute53の利用者に知らせ、連携機能を止めた（[easyDNS: URGENT](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/)）。
- 同日午後5時ごろ（米東部時間）までに侵入口を突き止めて封じ込めたが、その時点で被害がAWSキーだけでは済まないことが分かった（[easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)）。
- CEOのMark E. Jeftovic氏はBleepingComputerに、攻撃者は11月25日朝に**社内の監視システム**から入り、その管理機能を使って複数のサーバーでコマンドを実行し、同日中に顧客DBのテーブルを複製してAWSのAPIキーを読み出したと説明した（[BleepingComputer](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)）。
- 11月30日の追記では、easyMailのパスワードの保存方式をソルト付き・5万回のSHA512-CRYPTに切り替えたこと、暗号資産での支払いを当面止めることを知らせている（[easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)）。

> この記事では、easyDNSの公式ブログ（11月26日・27日と11月30日の追記）を「事実」とし、侵入口と件数はCEOがBleepingComputerに話した内容としてそう明記します。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日時（米東部時間） | 出来事 |
| --- | --- |
| 11月25日（水）朝 | 攻撃者が社内の監視システムに入り、管理機能で複数のサーバーでコマンドを実行（CEOの説明：[BleepingComputer](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)） |
| 11月25日（水）中 | 顧客DBのテーブルを複製し、AWSのAPIキーを読み出す（同） |
| 11月26日（木）朝 | AWSアカウントへの不正なログインと、顧客のAWSキーの不正利用の報告。easyRoute53の利用者に「すぐにキーを作り直して」と通知し、連携を停止（[easyDNS: URGENT](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/)） |
| 11月26日（木）午後5時ごろ | 侵入口を特定して封じ込め。被害がAWSキー以外にも及ぶと判明（[easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)） |
| 11月27日（金） | 情報流出を公表、約10万人に通知（同、[BleepingComputer](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)） |
| 11月29日（日） | easyMailのパスワードの保存方式を変更（[easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)の11月30日の追記） |
| 11月30日（月） | easyRoute53の再開予定を同日中と案内、暗号資産での支払いを停止（同） |

米東部時間の11月26日午後5時は、日本時間の11月27日午前7時。

## 技術的な問題点（根本原因）

### easyDNSが説明していること（事実）

- 入口は**社内の監視システム**で、そのシステムの管理機能を使って複数のサーバーでコマンドを実行できた。システムはすでに止め、そこへの経路も塞いだ（CEOの説明：[BleepingComputer](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)）。
- 攻撃者は顧客DBのテーブルを複製し、AWSのAPIキーを読み出した（同）。easyDNS自身のAWSアカウントにも不正なログインがあった（[easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)）。
- easyMailのパスワードはソルトなしのSHA-256で保存されていた（同）。
- 最近話題のPHPの脆弱性「php2shell」（CVE-2026-109618／CVE-2026-109619）とは関係ないとしている（同）。

### 分かっていないこと

- 攻撃者が最初にどうやって監視システムに入ったのか（認証情報の悪用か、脆弱性か、外部に公開されていたのか）。easyDNSは公表していない（[The Five Nines](https://www.thefivenines.com/security/easydns-breach-exposes-personal-data-of-100-000-users)も同じ点を指摘）。
- 預けられたAWSキーが、顧客のAWSアカウントで実際に何に使われたのか。公表されているのは「不正に使われたという顧客からの報告」までで、具体的な操作は書かれていない（[The Hacker News](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html)）。
- AWSキーがeasyDNS側でどう保存されていたか（暗号化の有無、復号の鍵の置き場所）。

### 考察

- **監視システムは「全サーバーに命令できる場所」になりがち**：監視やサーバー管理のツールは、仕組み上、多くのサーバーに入ってコマンドを実行する権限を持つ。そこを取られると、1か所の侵入がすぐに全体に広がる。今回も、入口から顧客DBとAWSキーの読み出しまで1日以内で進んでいる（CEOの説明に基づく考察）。
- **顧客のAWSキーを長期間そのまま預かる設計**：Route 53連携のために、顧客が発行した長期のアクセスキーを事業者が保存していた。このキーは、顧客が作り直すまで顧客のAWSアカウントでそのまま使える。AWSは、外部のサービスに自分のアカウントを触らせるときは、長期のキーではなくIAMロールと一時的な認証情報を使うよう勧めている（The Hacker Newsが紹介したAWSの第三者アクセスの指針：[The Hacker News](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html)）。
- **パスワードの保存方式の差**：同じ会社の中で、コントロールパネルのパスワードやAPIキーは守られた（APIキーはArgon2id）一方、easyMailだけが古い方式（ソルトなしの高速なハッシュ）だった。古いサービスの保存方式が見直されずに残っていたと考えられる（考察）。

## 攻撃・侵入経路

公表と報道から組み立てた流れ。①の入り方は公表されていない。

```mermaid
flowchart TD
    A[攻撃者] -->|① 方法は未公表| B[easyDNS社内の<br/>監視システム]
    B -->|② 管理機能で<br/>複数のサーバーでコマンド実行| C[社内のサーバー群]
    C -->|③ テーブルを複製| D[顧客DB<br/>連絡先・請求情報の一部<br/>easyMailのハッシュ]
    C -->|③ 読み出し| E[AWSのAPIキー<br/>顧客が預けたeasyRoute53用キー<br/>easyDNSのAWSアカウント]
    E -->|④ 不正利用の報告| F[顧客のAWSアカウント]
    G[easyDNS] -->|11月26日に気づく| H[キーの作り直しを通知<br/>連携停止・監視システム停止<br/>パスワードの強制再設定]
```

## なぜ防げなかったか・構造的要因の考察

- **DNS事業者が「顧客のクラウドの鍵」を持っていた**：DNSの連携という限られた目的のために預けたキーでも、権限の付け方によってはRoute 53以外にも届く。預ける側がキーの権限をRoute 53だけに絞っていたかどうかで、被害の大きさが変わる（考察。The Hacker Newsも同じ点を指摘している）。
- **気づいたのは顧客からの報告**：easyDNSが不正に気づいたのは、顧客から「キーが不正に使われた」という報告があった日の朝だった（[easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)）。侵入から読み出しまでの動きを自社の検知で止められなかったことになる（考察）。
- **連休の時期**：侵入は米国の感謝祭（11月26日）の前日で、easyDNS自身も時期の悪さに触れている（同）。人手が薄い時期は検知と対応が遅れやすい（考察）。

## 運用者向けの具体的な対策と検知ポイント

### easyDNSの利用者

- easyRoute53用のAWSキーを作り直し、古いキーを無効にして削除する。作り直すキーには、Route 53の対象のホストゾーンだけを触れる最小の権限を付ける（[easyDNS: URGENT](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/)。権限の絞り方は考察）。
- AWSのCloudTrailで、古いキーのアクセスキーIDを使った操作を11月25日以降について洗い出す。見覚えのないリージョンでのインスタンス作成、IAMの変更、請求額の急増を確認する（考察）。
- easyMailのパスワードを変える（[easyDNS](https://easydns.com/blog/2026/11/27/easydns-data-breach/)）。
- ドメインのレジストラロックや、レジストラ側の2要素認証の設定を確かめる（考察）。

### 顧客のクラウドの鍵を預かるサービス（今回の教訓として。考察）

- **長期のキーを預からない**：AWSならクロスアカウントのIAMロールと外部ID（ExternalId）を使い、一時的な認証情報で操作する。顧客はロールの信頼関係を消すだけで、いつでもアクセスを止められる。
- **預かる場合は分けて守る**：キーは鍵管理サービスやHSMで暗号化し、連携の処理だけが復号できるようにする。顧客DBと同じ場所に置かない。
- **監視・管理ツールの権限を絞る**：監視システムからのコマンド実行を必要最小限に限り、管理画面は社内のネットワークや多要素認証の後ろに置く。監視システム自体のログイン・操作のログを、別の場所に送って見張る。
- **古いサービスのパスワードの保存方式を棚卸しする**：bcrypt、scrypt、Argon2などの計算に時間のかかる方式に揃える。

## 参考リンク

- [easyDNS: easyDNS Data Breach（2026年11月27日、11月30日追記）](https://easydns.com/blog/2026/11/27/easydns-data-breach/)
- [easyDNS: URGENT: Rotate AWS Keys Stored in easyDNS CP Immediately（2026年11月26日）](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/)
- [easyDNS: About](https://easydns.com/about/)
- [BleepingComputer: easyDNS data breach exposes customer personal info, AWS keys（2026年11月30日）](https://www.bleepingcomputer.com/news/security/easydns-data-breach-exposes-customer-personal-info-aws-keys/)
- [The Hacker News: easyDNS Breach Exposes Customer AWS Keys and Mail Password Hashes, with Key Misuse Reported（2026年11月30日）](https://thehackernews.com/2026/11/easydns-breach-exposes-customer-aws.html)
- [The Five Nines: easyDNS breach exposes personal data of 100,000 users](https://www.thefivenines.com/security/easydns-breach-exposes-personal-data-of-100-000-users)
