---
title: "Microsoft 365 ― 他社ドメインを名乗る偽メールがSPF・DMARCを通過"
date: 2026-12-15
region: overseas
tags: [Microsoft 365, フィッシング, なりすましメール, 悪用確認, 設計上の欠陥, メールセキュリティ, SoftSeal, ADV260002]
description: "Guardioが「SoftSeal」と名付けた手口で、攻撃者は無料のMicrosoft 365テナントのオンプレミス用受信コネクタとEnhanced Filteringを組み合わせ、GitHubやCiscoなど101ブランドの本物のアドレスを名乗るメールを送った。MicrosoftがARCで署名した偽の判定でSPF・DMARCを通過し、10月以降に数千万通が届いたとGuardioは推定する。Microsoftは12月6日に対策を展開し、ADV260002を公開した。"
---

# Microsoft 365 ― 他社ドメインを名乗る偽メールがSPF・DMARCを通過

## 要点

### 何が起きたか

- **攻撃者が自分で作ったMicrosoft 365テナントから、自分の持っていないドメインを名乗るメールを送れた**。受信側のSPFとDMARCの検査を通り、正規のメールに見えた（[Microsoft ADV260002（2026年12月10日）](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)）。
- **実際に悪用された**。Guardioによると、2026年10月からGitHub、Cisco、Accenture、Hilton、American Airlines、UBSなど101ブランドを名乗るフィッシングが送られ、Guardioが見ただけで5万通超、全体では数千万通と推定する（[Guardio（2026年12月14日）](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)）。Microsoftも、この手口が偽装メールの送信に使われていたことを認めている（[Microsoft](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)）。
- **ブランド側は何も破られていない**。名乗られた組織の環境への侵入はなく、その組織のMicrosoft 365の送信ログにも出ない（同）。
- **Microsoftは12月6日に対策を展開した**。この形のメールが受信側で認証に失敗するよう、Microsoft Defender for Office 365に全世界で封じ込めのルールを入れ、攻撃者のテナントにも措置を取った（[Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)、[Microsoft](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)）。

### 対象

- Guardioによると、SPFレコードに `spf.protection.outlook.com` を含むドメインなら、どれでも名乗られ得た。世界の上位1万ドメインの約6分の1にあたる（[Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)）。

### 今すぐやること

- **利用者側で必要な対応はない**。Microsoftの対策は自動で適用される（[Microsoft](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)）。
- **自社ドメインの送信元すべてでDKIM署名し、DMARCを `quarantine` か `reject` にする**。DMARCの集計レポートで、自社ドメインを名乗る見知らぬ送信元を確認する（同）。
- **Enhanced Filtering for Connectorsを止める必要はない**。Microsoftは設定の変更を求めていない（同）。

## 登場する組織・サービス

- **Microsoft 365 / Exchange Online**：Microsoftのクラウド型のメール・グループウェアのサービス。Exchange Online Protection（EOP）とMicrosoft Defender for Office 365がメールの検査を担う（[Microsoft Learn](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/enhanced-filtering-for-connectors)）。
- **Enhanced Filtering for Connectors**：メールがMicrosoft 365に届く前に、別のスパム対策ゲートウェイやオンプレミスのExchangeを通る構成向けの機能。最後の中継元ではなく、その前の本当の送信元のIPアドレスで検査する（「スキップリスティング」とも呼ぶ）（同）。
- **Guardio**：個人向けに、ログインや端末、日々のネット利用を守るセキュリティ製品を提供する企業（[Guardio](https://guard.io/about)）。今回の手口を見つけてMicrosoftに報告し、「SoftSeal」と名付けた（[Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)）。

## 概要

- 攻撃者は無料のMicrosoft 365テナントに「オンプレミスのメールサーバー」として借りたVPSをつなぎ、Enhanced Filteringの設定で、偽のヘッダーに書いたブランドのIPアドレスに対してSPFを検査させた（[Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)）。
- Microsoftはその「SPF合格」の判定をARCで署名し、共有の送信サーバーから送り出した。ブランドのSPFがMicrosoft 365の送信サーバーを許可しているため、受信側のSPFとDMARCも通った（同）。
- Guardioは11月9日に報告し、Microsoftは12月5日に問題を認め、6日に対策を展開した。12月10日（米国時間）に勧告ADV260002を公開した（同、[Microsoft](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)）。

> この記事では、MicrosoftのADV260002とMicrosoft Learnの文書、Guardioの解析（いずれも筆者が原文を確認）を「事実」とします。筆者の推測や意見は「考察」として分けます。日付は各出典の表記に従います。

## 何が起きたか（時系列）

| 日付 | 出来事 | 出典 |
| --- | --- | --- |
| 2026年10月 | 101ブランドを名乗るフィッシングが始まる | [Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands) |
| 11月9日 | GuardioがMicrosoft（MSRC）に報告し、完全な報告書を送る | 同 |
| 停止までの30日間 | 76ブランドの4万通超に加速 | 同 |
| 12月5日 | Microsoftが問題を確認 | 同 |
| 12月6日 | Microsoftが定例の更新日を待たずに対策を展開。キャンペーンが止まる | 同、[The Hacker News](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html) |
| 12月10日（米国時間） | MicrosoftがADV260002を公開 | [Microsoft](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002) |
| 12月14日（米国時間） | Guardioが解析を公開 | [Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands) |

## 技術的な問題点（根本原因）

### 事実

- Microsoftは、Enhanced Filtering for Connectorsが「特定の受信コネクタの構成で届いたメールを、外部に中継する前にどう評価するか」を悪用する手口だと説明している（[Microsoft](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)）。
- Enhanced Filteringは本来、メールが他のゲートウェイを経由してから届く構成で、最後の中継元ではなく、その前の送信元のIPアドレスを使って検査するための機能（[Microsoft Learn](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/enhanced-filtering-for-connectors)）。
- Guardioによると、次の4つの標準機能が、それぞれ前の段階でドメインの所有が確かめられたと仮定してつながった（[Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)）。
  1. **オンプレミス用の受信コネクタ**：ハイブリッド構成で自社のメールサーバーを「組織の内部」として扱う仕組み。攻撃者は借りたVPSをTLS証明書で認証させた。IPアドレスで照合するコネクタでは他社ドメインを名乗るメールが拒否されるため、証明書で認証させたという。ここを通ったメールには `FromEntityHeader: HybridOnPrem` という内部の印が付く。
  2. **Enhanced Filtering（`EFSkipLastIP`）**：実際の接続元のIPを無視し、`Received:` ヘッダーにある前の段のIPでSPFを検査する。攻撃者は自分のVPSから直接送るので、このヘッダーを好きに書ける。ブランドのSPFレコードにあるIPを書けば `spf=pass` になる。ただしIPの評判の検査はあり、Guardioの試験では評判の低いIPは拒否された。
  3. **ARC署名**：Exchangeはこの偽の判定を `ARC-Authentication-Results` に記録し、`mx.microsoft.com` の正規のARC署名を付けた。
  4. **共有の送信サーバー**：通常、テナントが持っていないドメインのメールを中継するときは、送信者のアドレスを書き換える仕組み（SRS）が働き、DMARCが合わなくなる。今回は書き換えが起きず、`Return-Path` はブランドのドメインのままだった。メールはMicrosoftの共有の送信サーバーから出て、ブランドのSPFがそれを許可しているため、受信側でSPFとDMARCが通った。
- 攻撃者はメールフローのルールで `Received:` ヘッダーを消し、偽のヘッダーとExchangeの内部の経路を隠した（同）。
- Microsoftの文書は、オンプレミス組織からの受信コネクタはインターネットへの大量のメールの中継を想定しておらず、そうした使い方は「機能の誤用」だとしている。一方Guardioは、クラウドのテナントにその制限があるとは確認できず、無料試用のテナントでも制限なく再現できたと述べている（[Microsoft Learn](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/inbound-connector-faq)、[The Hacker News](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html)）。

### 考察

- 根本は、**「このテナントがこのドメインを使ってよいか」を誰も確かめていなかった**ことだと考える。コネクタ、Enhanced Filtering、ARC、送信の各段階は、どれも単独では正しく動いていた。
- SPFの `include:spf.protection.outlook.com` は「Microsoft 365の送信サーバー全体」を許可する。自社のテナントだけを許可するものではない。共有の送信基盤では、SPFは「どの事業者から送られたか」しか示せず、「どの利用者から送られたか」は事業者側の作り込みに頼っている。今回はそこが崩れた。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A["攻撃者"] -->|"無料のMicrosoft 365テナントを作成"| B["攻撃者のテナント"]
    C["借りたVPS"] -->|"オンプレミス用の受信コネクタ<br/>（TLS証明書で認証）"| B
    C -->|"From: noreply@github.com<br/>偽のReceived:にGitHubのSPFのIP"| B
    B -->|"Enhanced Filteringが<br/>偽のIPでSPFを検査"| D["spf=pass / dmarc=pass と判定<br/>Microsoftが ARC で署名"]
    D -->|"SRSの書き換えなし<br/>Return-Pathはブランドのまま"| E["Microsoftの共有の送信サーバー"]
    E --> F["受信側（例：Gmail）<br/>SPF・DMARCとも合格で受信箱へ"]
```

**事実（Guardioが示した実際のヘッダーの例）**

- `Return-Path: noreply@github.com`、受信側の `Authentication-Results` は `spf=pass dmarc=pass header.from=github.com`（[Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)）。
- Microsoftの内部ヘッダーでは、実際の接続元（`CIP:`）は攻撃者のサーバーで、SPFの検査に使われたIP（`H:`）はGitHubのSPFにあるIPだった（同）。
- `X-OriginatorOrg` は `UNICEFUSA11.onmicrosoft.com`。UNICEF USAに見せかけて攻撃者が登録した無料のテナントで、UNICEFとは関係ない（同）。

## なぜ防げなかったか・構造的要因の考察

**考察**

- **ブランド側の「正しい設定」が役に立たなかった**。Guardioによれば、名乗られたブランドはメール認証を正しく設定していた（[Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)）。DMARCはSPFかDKIMのどちらかが合えば通るため、共有の送信サーバーを許可するSPFが通れば、DKIMの署名がなくても通ってしまう。
- **ARCへの信頼が裏目に出た**。ARCは、転送などで途中の検査結果を後ろに伝えるための仕組みで、受信側は大手の署名を信頼しがち。署名そのものは本物で、署名された「中身」が攻撃者の書いたものだった。
- **ハイブリッド構成のための例外が、誰でも作れるテナントで使えた**。オンプレミスからの中継を「内部」とみなす設計は、自社のサーバーだけがつながる前提で成り立つ。無料の試用テナントでもその前提を満たせたことが、悪用の入口になった。
- **送信側のログに残らない**。メールは名乗られた組織から出ていないので、その組織は自分の送信ログでは気づけない（[Microsoft](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)）。DMARCの集計レポートを読む体制がないと、なりすましに気づく手段がほとんどない。

## 運用者向けの具体的な対策と検知ポイント

### Microsoftの推奨

- 自社が送るすべてのドメイン・サブドメインで、オンプレミスのサーバーや外部サービスから送るメールも含めてDKIM署名する（[Microsoft](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)）。
- 各ドメインにDMARCレコードを置き、正規の送信元が認証に通るのを確かめたら、ポリシーを `quarantine` か `reject` に上げる（同）。
- DMARCの集計レポートを定期的に見て、自社ドメインを名乗る想定外の送信元を探す（同）。
- Microsoftは、さらに長期的な安全策を、まず監視だけのモードで試している。メールの流れに影響する変更はメッセージセンターなどで事前に知らせるとしている（同）。

### 受信したメールの検知（Guardioの指標）

- 次の組み合わせを持つメールを探す（[Guardio](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)）。
  - `X-Forefront-Antispam-Report` の `H:` のIPが接続元（`CIP:`）と違う
  - `SFP:1501`
  - `FromEntityHeader: HybridOnPrem`
  - `Return-Path` が `From:` のドメインと同じ
  - `X-OriginatorOrg` のテナントが、そのドメインと無関係

### 考察

- 受信側では、SPF・DMARCの合格を「送信者が本物」の証拠として扱いすぎない。本文中のリンク先のドメインや、ログインを急がせる文面に注意する教育は、今回のような場合にも有効だと考える。
- DMARCで `p=reject` にしていても、今回の手口そのものは防げなかったと考える（DMARCが通ってしまうため）。それでもMicrosoftがDKIMとDMARCの強化を勧めるのは、他の多くのなりすましを防ぐ基本だからで、今回の件と分けて理解するのがよい。
- Microsoft 365でオンプレミス用の受信コネクタやEnhanced Filteringを使っている組織は、それが今も必要か、どのIPや証明書を信頼しているかを見直す機会にしてよい。

## 参考リンク

- [Microsoft：ADV260002 Microsoft guidance on email spoofing through Exchange Online inbound connector configurations（2026年12月10日）](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)
- [Guardio：“SoftSeal” – Microsoft 365 flaw let phishers forge brands（2026年12月14日）](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)
- [The Hacker News：Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication（2026年12月14日）](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html)
- [Microsoft Learn：Enhanced Filtering for Connectors in Exchange Online](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/enhanced-filtering-for-connectors)
- [Microsoft Learn：Inbound connector FAQ](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/inbound-connector-faq)
- [Microsoft Learn：Set up DKIM](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dkim-configure)
- [Microsoft Learn：Set up DMARC](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-dmarc-configure)
- [Guardio：About](https://guard.io/about)
