---
title: "通販詐欺キャンペーン ― 条件を満たす訪問者にだけ偽店舗を表示"
date: 2026-12-29
region: overseas
tags: [不正取引, フィッシング, Webスキミング, ECサイト, クレジットカード]
description: "Check Pointは、家具などの割引広告から、広告経由かどうか、端末、地域によって選ばれた訪問者にだけ偽の小売サイトを見せる詐欺を報告した。共通のJavaScriptを読み込むサイトは約13,500件あり、その約90%が悪性に分類されたが、すべてが同じ運営者とは限らない。"
---

# 通販詐欺キャンペーン ― 条件を満たす訪問者にだけ偽店舗を表示

## 要点

### 発表された事実

- Check Point Exposure Managementは2026年12月28日、家具や日用品の割引広告を使った偽通販の調査結果を公表した。広告、ブランドになりすます店舗、決済画面が別々の基盤に分かれていた（[Check Point](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/)）。
- 条件に合わない訪問者には、店舗を利用できないという表示が返されることがあった（同）。

### 今すぐやること

- （考察）割引広告から購入する前に、販売元の公式サイトを自分で開いて同じ商品や価格を確認する。購入手続きの途中で別のドメインに移った場合は、カード情報やパスワードを入力しない。
- ブランドを守る担当者は、個々の偽店舗のドメインだけでなく、広告に使われる店舗、外部スクリプトの配信元、決済先まで追跡する（[Check Point](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/)）。

## 登場する組織・サービス

- **Check Point**：企業や政府向けにネットワーク、クラウド、ワークスペースなどのセキュリティ製品を提供する企業（[Check Point](https://www.checkpoint.com/about-us/)）。今回の調査は、ブランド保護のための監視を提供するCheck Point Exposure Managementの研究者が行った（[調査報告](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/)）。
- **Shopify**：オンラインや店舗での販売に使われるECプラットフォーム（[Shopify](https://www.shopify.com/about)）。調査された詐欺では、Shopify上の店舗が広告の入口として使われていた。Check Pointの報告は、Shopify自体が侵害されたとは述べていない（[調査報告](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/)）。

## 概要

- 調査は11月下旬、ある小売業者になりすます約20の疑わしいドメインから始まった（[Check Point](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/)）。
- 共通のJavaScriptを検索すると、2026年7月から12月の間に約13,500のウェブサイトが見つかり、約90%が悪性に分類された（同）。
- Check Pointは、この数字は共通ソフトウェアの広がりを示すもので、すべてのサイトが単一のキャンペーンや運営者に属するという証拠ではないと説明している（同）。

## 何が起きたか（時系列）

| 時期 | 出来事 | 出典 |
| --- | --- | --- |
| 2025年 | 関連する共有基盤でも、季節に沿った悪性ページの動きが観測された | [Check Point](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/) |
| 2026年7月〜12月 | 共通のJavaScriptを使う約13,500のウェブサイトが観測された期間 | 同 |
| 2026年11月下旬 | 約20の疑わしいドメインから調査を開始 | 同 |
| ブラックフライデー前 | ブラックフライデーを題名にした店舗が540サイトに現れ、イベントの3〜4週間前に準備のピークがあった | 同 |
| 2026年12月28日 | Check Pointが調査結果を公表 | 同 |

## 技術的な問題点（仕組み）

**事実（Check Point）**

- 最初に購入者を引きつけるのは、多くの場合、特定の商品と価格である。移動先のドメインには、なりすまされる小売業者との関係が明らかでないものもあった。ブランド名の略称、国名コード、販促の言葉を組み合わせたドメインもあった（[Check Point](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/)）。
- Check Pointは、この構造を「反転したなりすまし（inverted impersonation）」と説明している。広告側には一般的な名称の店舗を見せ、選ばれた訪問者が購入手続きを進めた先で、別のドメインにあるなりすまし店舗に出会う（同）。
- 調査したURLには、商品識別子や、Googleのショッピング画面への商品カタログ同期と整合する追跡パラメータが含まれていた。研究者は、これらが前面の店舗、広告、なりすまし先を結び付けていると評価している（同）。
- 店舗は、訪問者がどう来たか、端末の特徴、地域を確認していた。条件として、広告関連の識別子、モバイルブラウザの特徴、対象国との一致が観測された（同）。

## 攻撃・誘導経路

```mermaid
flowchart TD
  A[家具や日用品の割引広告] --> B[前面の店舗<br/>Shopify上の一般的な名称の店]
  B -->|外部ホストの難読化されたスクリプト| C{訪問者の条件を判定}
  C -->|条件に合わない| D[利用できないという表示]
  C -->|条件に合う| E[ブランドになりすます店舗]
  E --> F[別基盤の決済画面]
  F --> G[カード情報の窃取や<br/>不正な支払いの徴収に使われ得る]
```

**事実（Check Point）**

- Shopify上の前面の店舗は、外部ホストから難読化されたJavaScriptを読み込んでいた。静的解析では、訪問者を選んで転送し、購入に関する操作を横取りする機能が確認された（[Check Point](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/)）。
- 決済用スクリプトは、カートの内容、価格、合計額、店舗の情報を別の送信先へ運べた。決済画面の親ドメインは通常のShopify店舗に見えたが、決済用のサブドメインはShopifyの外部の基盤を指していた（同）。
- 認証情報を収集できるログインページと、カード情報の窃取や不正な支払いの徴収に使える別の決済フローも確認された（同）。
- 分析時点で、なりすまし店舗はフィッシングや詐欺として検出されていたが、前面の店舗と決済基盤はセキュリティベンダーに検出されていなかった（同）。

**考察**

- 上の図は、報告された各構成要素の関係を簡略化したもので、すべての被害者が同じ順序で画面を移動したことを示すものではない。

## 構造的要因の考察

**考察**

- なりすましサイトの検出は、有名ブランドに似たドメイン名を探す方法に頼りやすい。今回の入口は商品と価格で人を集め、ブランド名は購入の後半で現れるため、広告の入口だけを調べても、どのブランドが装われているか分かりにくい。
- 審査担当者や自動調査が広告を経由せず直接アクセスすると、利用停止のような表示が返る。その結果を安全の根拠にしてしまうと、詐欺サイトを見逃す。
- 外部スクリプトの配信元を変えれば、前面の店舗を変えずに転送先を変更できると報告されている。処分しやすい店舗ドメインだけを停止しても、残った構成要素で別の店舗を作れると考えられる。
- Shopifyのような広く使われるEC基盤の上に入口があることや、Shopify店舗に見える親ドメインがあることで、購入者が見慣れたサービスとして受け止める可能性がある。

## 運用者向けの具体的な対策と検知ポイント

**事実（Check Point）**

- 偽の店舗が表示されない場合でも、共通のJavaScript `order_runtime.js` は読み込まれていた。特定のパス `/skins/system/order_runtime.js` を読み込むサイトは約4,000件、ファイル名による広い検索では約13,500件だった（[Check Point](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/)）。
- 同一のスクリプトファイルで結び付くドメイン群があった一方、バージョンの違いや共有CDNのアドレスだけでは共通の運営者とは判断できない。Check Pointは、ホスティング、命名、スクリプトの動作、共通の送信先を組み合わせて調べた（同）。
- 監視は買い物のピーク前に始め、個別ドメインを削除した後も続ける。前面の店舗、スクリプトの配信元、決済基盤を追跡し、購入者が見た画面、そこへ至った経路、スクリプト、購入操作の送信先を関連付けて記録することを推奨している（同）。

**検知と利用者対応（考察）**

- WebプロキシのログやURLスキャンの結果で、上記のパスへのアクセスを探す。ただし、このファイル名だけで悪性と判断せず、前後の遷移先と合わせて確認する。
- 不審な広告を調べる際は、広告を通じて到達した経路を保全し、実際の購入や個人情報の入力は行わずに、遷移先のドメインと読み込まれたスクリプトを記録する。
- EC事業者は、自社の広告アカウントや、自社名を使う広告を監視するだけでなく、広告審査に通報する際に最終的な決済先も含める。
- この種のサイトでカード情報を入力した人は、カード会社に連絡して利用状況を確認する。パスワードを入力した場合は変更し、同じパスワードを使う他のサービスも変更する。

## 参考リンク

- [Check Point — Cloaked Shopping Scam Hides Fake Stores Behind Ordinary-Looking Ads（2026年12月28日）](https://blog.checkpoint.com/exposure-management/cloaked-shopping-scam-hides-fake-stores-behind-ordinary-looking-ads/)
- [Check Point — About Us](https://www.checkpoint.com/about-us/)
- [Shopify — About Shopify](https://www.shopify.com/about)
