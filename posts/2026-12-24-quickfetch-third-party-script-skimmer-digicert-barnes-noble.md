---
title: "QuickFetch ― 外部ベンダーのスクリプト改ざんで大手サイトにカードスキマー"
date: 2026-12-24
region: overseas
tags: [QuickFetch, Webスキミング, サプライチェーン, クレジットカード, ECサイト, 委託先]
description: "ECサイトのセキュリティ企業Sansecは、カードスキミンググループQuickFetchが、サイトに読み込まれる外部ベンダーのJavaScriptを改ざんするサプライチェーン攻撃で、12月21日にプライバシーソフトのClaripのスクリプトを介してBarnes & Nobleなど、12月22日に翻訳サービスOneLinkの設定ファイルを介してDigiCertのショッピングカートにスキマーを仕込んだと報告した。スキマーは盗んだカード情報をRSA鍵で暗号化し、WebRTCで送信する。"
---

# QuickFetch ― 外部ベンダーのスクリプト改ざんで大手サイトにカードスキマー

## 要点

### わかったこと

- Sansecは、カードスキミンググループ **QuickFetch** が、サイトに読み込まれる外部ベンダーのスクリプトを改ざんし、12月21日にBarnes & Nobleなどで、12月22日にDigiCertのショッピングカートでスキマーを配信したと報告した（[Sansec（2026年12月22日）](https://sansec.io/research/quickfetch-supply-chain-attacks)）。
- 12月21日には、プライバシーソフト事業者Claripがホストする2つのスクリプトが変更され、Barnes & Noble、SparkNotes、Paper Source、Tattered Cover、Joseph-Beth、Music & Arts、Musician's Friendで読み込まれた。両スクリプトは同日中に報告され、除去された（同）。
- DigiCertでは、翻訳サービスOneLink（TransPerfect）が顧客ごとにホストする設定ファイル内のカスタムJavaScriptに攻撃者のコードが追加されていた。Sansecが確認した他の77のOneLink顧客の設定ファイルは改ざんされていなかった（同）。
- DigiCertのショッピングカートのスキマーは、支払いボタンが押されるとカード番号、有効期限、CVV、氏名、住所、電話番号、メールアドレスを収集する（同）。

### サイト運営者向け

- 自社サイトが読み込む外部ベンダーのスクリプトについて、内容の変更を監視し、変更があれば確認する（考察。Sansecが報告した手口に基づく）。
- Sansecは、QuickFetchに関連するサーバーとドメインの侵害指標（IoC）を公開している（[BleepingComputer（2026年12月23日）](https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/)）。

## 登場する組織・サービス

- **Sansec**：オランダ・ユトレヒトを拠点に、オンラインショップのマルウェア検査や保護を手がけるECセキュリティ企業で、本件を調査・公表した（[Sansec About](https://sansec.io/about)）。
- **QuickFetch**：少なくとも2026年6月から活動が確認されているカードスキミンググループで、11月以降に使っているローダーの名前からSansecが名付けた（[Sansec](https://sansec.io/research/quickfetch-supply-chain-attacks)）。
- **DigiCert**：PKI、DNS、証明書ライフサイクル管理を統合したプラットフォームを提供するデジタル信頼（証明書など）の企業。本件では、同社サイトのショッピングカートにスキマーが仕込まれた（[DigiCert About](https://www.digicert.com/about)、[Sansec](https://sansec.io/research/quickfetch-supply-chain-attacks)）。
- **Clarip**：プライバシーガバナンス、AIガバナンス、同意管理を提供する企業。本件では、同社がホストするスクリプトが改ざんされ、Barnes & Nobleなどのサイトで読み込まれた（[Clarip](https://www.clarip.com/)、[Sansec](https://sansec.io/research/quickfetch-supply-chain-attacks)）。
- **OneLink（TransPerfect）**：多くの大企業のサイトで動作するTransPerfectの翻訳サービス。顧客ごとの設定ファイルに、顧客サイトで実行されるカスタムJavaScriptを含められる（[Sansec](https://sansec.io/research/quickfetch-supply-chain-attacks)）。

## 概要

- QuickFetchは、少なくとも2026年6月から小さなネットショップを狙い、10月にサプライチェーン攻撃へ移り、12月には大手小売やチケット販売サイトを狙うようになった。
- 12月21日〜22日には、ClaripのスクリプトとOneLinkの設定ファイルを経由して、Barnes & NobleやDigiCertなどのサイトにスキマーが配信された。
- 攻撃者はクラウドストレージ上の正規JavaScriptに1行または1ブロックのコードを加え、ローダーを読み込ませる。
- ローダーはチェックアウトページでのみ動作し、WebRTC経由でスキマーを受け取り、盗んだ情報を同じ経路で送る。

## 何が起きたか（時系列）

| 日付 | 出来事 |
| --- | --- |
| 2026年6月5日 | Sansecのクローラーが、英国の小さなネットショップでこのグループを初めて検知（[Sansec](https://sansec.io/research/quickfetch-supply-chain-attacks)） |
| 10月 | ソフトウェアベンダーが顧客向けにホストするスクリプトにコードを加えるサプライチェーン攻撃を開始（同） |
| 10月8日〜11日 | 映画チケット販売のFandangoのチェックアウトページでスキマーが確認され、Fandangoは翌月、カード情報などが露出した可能性を顧客に通知（同） |
| 12月21日 | Claripがホストする2つのスクリプトが変更され、Barnes & Nobleなど複数サイトで読み込まれた。同日中に報告・除去（同） |
| 12月22日 | SansecがDigiCertのショッピングカートでQuickFetchのカードスキマーを発見。OneLinkの設定ファイル経由（同） |
| 12月23日 | オーストラリアのファッション小売Supréのチェックアウトで、分析サービスSkyGlueのスクリプト経由のスキマーを確認。家具店Homaryでは広告企業Precisoのスクリプト経由（同） |

## 技術的な問題点（根本原因）

**事実（Sansec）**

- 10月以降、改ざんされたファイルの多くはAmazon S3、Microsoft Azure、Google Cloudのクラウドストレージにあった。攻撃者はファイルの残りをそのまま残し、多くの場合1顧客分のファイルだけを変更する。ある事例では新しいファイルも追加しており、ストレージ自体への書き込み権限が必要になる。3つのクラウドプロバイダーで同じ手法が通用したことから、Sansecは盗まれたストレージのキー、または誰でも書き込める状態で放置されたストレージが使われたとみている（[Sansec](https://sansec.io/research/quickfetch-supply-chain-attacks)）。
- グループは標的ごとにローダーを作り、標的のドメインとチェックアウトのパスをコードに書き込む。ファイル名はサイトがすでに使っているスクリプトに似せている（同）。
- スキマーの動作は次のとおり（同）。
  1. 短いコードが、標的にちなんだ名前やサイトのファイルに似せた名前のサーバーからスクリプトを読み込む。
  2. ローダーがページのアドレスを確認し、標的ストアのチェックアウトページ以外では何もしない。
  3. ローダーが攻撃者のサーバーへWebRTC接続を開く。
  4. サーバーがこの接続でカードスキマーを送り、ローダーが実行する。スキマーはファイルとして現れない。
  5. スキマーがカード情報をRSA鍵で暗号化し、同じ経路で送り返す。
- WebRTCの通信はHTTPリクエストではないため、リクエストだけを監視するツールでは窃取が見えない。Content Security Policyの `connect-src` はWebRTCをブロックしない（同）。
- スキマーは盗んだカード情報を公開RSA鍵で暗号化する。対応する秘密鍵の持ち主だけが読めるため、この鍵を使うすべての攻撃のカードは1つのグループに届く（同）。

**考察**

- サイト運営者が自分のサーバー上のファイルを点検しても、外部ベンダーがホストするスクリプトの改ざんは見つけにくい。チェックアウトページで実行されるスクリプトの供給元が複数あるほど、改ざんの入口も増える。
- スキマーがファイルとして配信されず、通信もHTTPではないため、ファイルスキャンやHTTPログに基づく監視だけでは検知しにくい。

## 攻撃・侵入経路

```mermaid
flowchart TD
  A[QuickFetch] -->|ストレージのキー窃取または<br/>書き込み可能なストレージ（Sansecの推定）| B[外部ベンダーがホストする<br/>正規JavaScript・設定ファイル]
  B -->|1行のコードを追加| C[Claripのスクリプト /<br/>OneLinkの顧客別設定ファイル など]
  C -->|サイト訪問者のブラウザで読み込み| D[標的サイト<br/>Barnes & Noble、DigiCert など]
  D -->|チェックアウトページでのみ動作| E[ローダー]
  E -->|WebRTC接続| F[攻撃者のサーバー]
  F -->|スキマーを送信（ファイルとして現れない）| E
  E -->|カード情報をRSA鍵で暗号化して送信| F
```

## なぜ防げなかったか・構造的要因の考察

- **信頼された第三者スクリプトが単一障害点になる**：翻訳、同意管理、分析、広告などのサービスは、多数の顧客サイトに共通のスクリプトを配信する。そのホスト側のファイルが1つ書き換えられると、複数の顧客サイトに同時に影響が及ぶ。Claripの事例では、2つのスクリプトが複数のサイトで読み込まれていた。
- **顧客別の設定にカスタムJavaScriptを入れられる設計**：OneLinkの顧客別設定ファイルにカスタムJavaScriptを含められる仕組みは、利便性がある一方で、そのファイルが書き換えられると顧客サイト上で任意のコードが動く経路になる。
- **チェックアウトページの保護と監視の難しさ**：スキマーはチェックアウトページでのみ動き、WebRTCを使うため、通常のページ監視やHTTPベースの監視では見逃しやすい。

## 運用者向けの具体的な対策と検知ポイント

1. **外部スクリプトの棚卸しと監視**：チェックアウト・決済ページで読み込まれる外部スクリプトと、その配信元を一覧化し、内容の変更を検知する仕組みを用意する（考察）。
2. **配信元ストレージの保護**：自社や委託先がスクリプトをホストするクラウドストレージについて、書き込み権限、アクセスキーの管理、公開範囲を確認する（考察。Sansecの推定に基づく）。
3. **ブラウザ側の通信の監視**：HTTPリクエストだけでなく、WebRTCを含むブラウザからの外部通信を把握できる監視を検討する（考察。Sansecが指摘した検知の難しさに基づく）。
4. **IoCの活用**：Sansecが公開したQuickFetch関連のサーバー・ドメインを、サイトやネットワークのログで確認する（[BleepingComputer](https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/)）。

## 参考リンク

- [Sansec — QuickFetch supply chain attacks hit DigiCert and Barnes & Noble（2026年12月22日）](https://sansec.io/research/quickfetch-supply-chain-attacks)
- [BleepingComputer — DigiCert, Barnes & Noble sites compromised to steal credit cards（2026年12月23日）](https://www.bleepingcomputer.com/news/security/digicert-barnes-and-noble-sites-compromised-to-steal-credit-cards/)
- [Sansec — About](https://sansec.io/about)
- [DigiCert — About](https://www.digicert.com/about)
- [Clarip](https://www.clarip.com/)
