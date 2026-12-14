---
title: "Ledger ― 署名用乱数の偏りで秘密鍵が復元されうる欠陥、資金移動を呼びかけ"
date: 2026-12-14
region: overseas
tags: [Ledger, 脆弱性, 暗号資産, ハードウェアウォレット, 注意喚起, Bitcoin, Taproot]
description: "Ledgerは12月11日、端末アプリ用SDKの乱数APIが署名ごとの使い捨て値（nonce）をわずかに偏らせており、同じ鍵で多くの署名をすると秘密鍵を復元されうると公表した。Bitcoinアプリ2.6.0未満でTaproot（bc1p）から送金した口座と、Kaspa・Qtumなど7アプリが対象。修正は11月12日の2.6.0に入っていたが公表は約4週間後で、Ledgerは「悪用と整合する取引」を約1 BTC、Galaxy Researchは25件・5.67 BTCと数えている。"
---

# Ledger ― 署名用乱数の偏りで秘密鍵が復元されうる欠陥、資金移動を呼びかけ

## 要点

### 何が起きたか

- **署名に使う使い捨ての秘密値（nonce）が、わずかに偏っていた**。原因はLedgerのSDK（端末アプリが共通で呼ぶコード）の乱数APIで、「偏りは小さいが、同じ鍵の署名が十分な数あれば鍵を復元できる」とLedger自身が説明している（[Ledger（X、2026年12月11日）](https://x.com/Ledger/status/2131432810787283039)）。
- **端末内のハードウェア乱数生成器は原因ではない**。その出力を必要な範囲の値に変換する処理に問題があった。24語のリカバリーフレーズの生成に使う乱数は影響を受けない（同）。
- **過去の署名はブロックチェーン上に残るため、更新だけでは守れない**。Ledgerは更新後に資金を新しい口座へ移すよう求めている（[Ledger Support](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)、[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)）。
- **悪用とみられる送金がすでに出ている**。Ledgerは「悪用の可能性と整合する取引」を約1 BTCと発表した（[Ledger（X）](https://x.com/Ledger/status/2131354207596744812)）。Galaxy Researchは同じ型の引き出しを25件・5.67 BTCと数えている（[Galaxy Research（X）](https://x.com/glxyresearch/status/2131439309857169701)）。
- **Bitcoinアプリの修正は11月12日の2.6.0にすでに入っていた**。公表はその約4週間後で、研究者の公開警告を受けた形だった（[app-bitcoin CHANGELOG](https://github.com/LedgerHQ/app-bitcoin/blob/2.6.0/CHANGELOG.md)、[Cointelegraph](https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november)）。

### 影響バージョン

- **Bitcoin**：Bitcoinアプリ2.6.0より前のバージョンで、**Taproot口座（bc1p…）から送金したことがある**口座。口座全体を危険とみなす（[Ledger Support](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)）。
  - 対象外：Native SegWit（bc1q）、SegWit（3で始まる）、Legacyの各口座と、受け取りしかしていないTaproot口座（同）。
- **ほかの7アプリ**：Kaspa、Qtum、Acre、Babylon Vault、Core、Hashi、Solar（[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)）。
- **修正版のLedger OS**：Stax 1.11.2、Flex 1.7.2、Nano Gen5 1.2.2、Nano X 2.8.2、Nano S Plus 1.7.2。Nano Sは、Ledger OS 2.1.0上で動く更新版アプリで対応する（同）。

### 今すぐやること

- **更新はLedger Walletからだけ行う**。Ledger OSを更新し、端末の画面で正規品であることを確かめてから、端末アプリを入れ直して最新版か確認する（[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)）。
- **Taproot口座は「更新してから移す」の順で**。Bitcoinアプリを2.6.0にしたうえで、2.6.0の端末で作った新しいリカバリーフレーズへ移すのが推奨。最低でも別の口座かbc1qアドレスへ移す。**同じTaproot口座の次のアドレスでは足りない**（[Ledger Support](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)）。
- **Nano Sの利用者は、すぐにNative SegWit（bc1q）口座へ移す**。早く承認される手数料を付け、元の口座でTaprootを使わない（同）。
- **Ordinals、Inscriptions、Runesを持っている場合は、先にそれらをOrdinals対応のウォレットで新しいリカバリーフレーズへ移し**、そのあと残りのBTCを移す。順序を誤ると失われるおそれがある（同）。
- **7アプリで同じアドレスから多くの署名をした場合も、更新後に新しい口座へ移す**（[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)）。
- Ledgerは、DMや更新リンクを送ったり24語を聞いたりしない。この件に便乗した連絡は詐欺として扱う（同）。

## 登場する組織・サービス

- **Ledger**：暗号資産の秘密鍵を保管して取引に署名するハードウェア端末（Nano、Flex、Staxなど）と、資産を管理するアプリ「Ledger Wallet」を提供する会社（[Ledger](https://www.ledger.com/)）。今回の欠陥を公表した当事者。
- **Ledger SDK**：Ledgerや外部の開発者が端末アプリを作るときに使う共通のソフトウェア開発キット。ここに欠陥があったため、Bitcoin以外のアプリにも影響が及んだ（[Cointelegraph](https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november)、[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)）。
- **Taproot（bc1p）**：2021年に導入されたBitcoinのアドレス形式。OrdinalsやRunesなどのBitcoin上の資産の保管にもよく使われる（[Cointelegraph](https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november)）。署名方式は仕様書BIP-340で定められている（[BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)）。
- **Galaxy Research**：デジタル資産企業Galaxyの調査部門（[The Hacker News](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)）。ブロックチェーンを分析し、影響を受けうるアドレスと引き出しを数えた。
- **Robert Clarke**：Satflowの共同創業者。Taprootアドレスを空にされた利用者を手伝う中で欠陥に気づき、12月11日（日本時間）にXで警告した（[The Hacker News](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)、[Robert Clarke（X）](https://x.com/robertjfclarke/status/2131155113192329631)）。

## 概要

- Ledgerの署名処理では、署名のたびに使う秘密の値が均一な乱数になっていなかった。偏りはわずかでも、同じ鍵の署名がたくさん公開されていれば、それらから鍵を計算できてしまう（[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)）。
- Bitcoinでは、古いBitcoinアプリでTaprootから送金した口座が対象で、Ledgerは更新したうえで資金を移すよう求めている。Kaspa、Qtumなど7アプリも同じSDKの欠陥で影響を受けた（同、[Ledger Support](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)）。
- Bitcoinアプリの修正は11月12日に「一般的なセキュリティ強化」として出ていたが、そのとき利用者に資金を移すよう案内されてはいなかった。案内は研究者の公開警告の後に出た（[Cointelegraph](https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november)）。

> この記事では、LedgerのX投稿とサポート記事、LedgerHQのGitHub、Galaxy ResearchのX投稿、BIP-340（いずれも筆者が原文を確認）を「事実」とします。Cointelegraph、The Hacker Newsの報道に基づく記述はその旨を明記します。筆者の推測や意見は「考察」として分けます。日時は日本時間（JST）です。

## 何が起きたか（時系列）

| 日時（JST） | 出来事 |
| --- | --- |
| 2026年10月8日 | Bitcoinアプリに、Taproot署名のnonceをBIP-340推奨の方式で作る変更が公開で提案される（[LedgerHQ/app-bitcoin #574](https://github.com/LedgerHQ/app-bitcoin/pull/574)） |
| 10月19日 | 同変更がマージされる（同） |
| 11月12日 | Bitcoinアプリ2.6.0が出る。変更履歴に署名方式の変更や資金移動の記載はない（[CHANGELOG](https://github.com/LedgerHQ/app-bitcoin/blob/2.6.0/CHANGELOG.md)） |
| 11月24日 | 1.60 BTCの引き出し。後に持ち主が報告し、Galaxy Researchが同じ型の事例に数える（[Galaxy Research（X）](https://x.com/glxyresearch/status/2131439309857169701)） |
| 12月1日〜10日（UTC） | Galaxy Researchが、報告と同じ型で空にされたTaprootアドレスを22件確認。いずれも61以上の入力に署名していた（[Galaxy Research（X）](https://x.com/glxyresearch/status/2131256214767984912)） |
| 12月11日 7時32分 | Robert ClarkeがXで警告。Taprootアドレスだけが空にされ、同じリカバリーフレーズの他の残高は手つかずだったと報告（[Robert Clarke（X）](https://x.com/robertjfclarke/status/2131155113192329631)） |
| 12月11日 18時40分 | LedgerがBitcoin Taprootの注意喚起。更新したうえで資金を移すよう案内（[Ledger（X）](https://x.com/Ledger/status/2131323321278943706)） |
| 12月11日 20時43分 | Ledgerが、悪用と整合する取引を約1 BTC確認したと発表（[Ledger（X）](https://x.com/Ledger/status/2131354207596744812)） |
| 12月12日 1時55分 | Ledgerが調査完了を発表。原因はSDKの乱数APIで、ほかに7アプリが影響を受けると公表し、修正版OSを公開（[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)） |
| 12月12日 2時21分 | Galaxy Researchが集計を25件・5.67 BTCに更新。12月5日の2.45 BTCの引き出しと、警告後の1件を含む。いずれもまだ動かされていない（[Galaxy Research（X）](https://x.com/glxyresearch/status/2131439309857169701)） |

## 技術的な問題点（根本原因）

### 事実

- **nonceとは**：Schnorr署名やECDSAでは、署名ごとに秘密の使い捨て値（nonce）を使う。BIP-340は、この値は「どの方法で作っても、新しく一様に乱数的で、攻撃者に一部すら予測できないものでなければならない」としている（[BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)）。
- **Ledgerの説明**：SDKの乱数APIで、一部の署名方式の使い捨ての秘密値が十分に一様に分布していなかった。端末のセキュアエレメントにあるハードウェア乱数生成器の出力を、必要な範囲の値に変換する処理に原因があった（[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)）。何署名で危険になるかは示していない。詳しい技術報告は後日出すとしている（同）。
- **観測された閾値**：Galaxy Researchは、1つのアドレスで約55以上の入力に署名すると鍵が露出するとみており、その条件のTaprootアドレスを約5.2万件・1,211 BTCと数えた（取引所とブリッジを除く。Ledgerに限らず全署名者が対象の上限値）（[Galaxy Research（X）](https://x.com/glxyresearch/status/2131256207058837753)）。
- **Bitcoinアプリでの修正**：#574は、Taproot署名で乱数生成器だけに頼るのをやめ、メッセージと追加の乱数から「合成nonce」を作るBIP-340の既定の方式に変えた。あわせて、作った署名を外に出す前に検証する。1回あたり約170ミリ秒かかると見積もられている（[LedgerHQ/app-bitcoin #574](https://github.com/LedgerHQ/app-bitcoin/pull/574)）。BIP-340もこの2つを推奨している（[BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)）。
- **修正と公表のずれ**：Ledgerは、2.6.0は「一般的なセキュリティ強化で、悪用への対応ではなかった」が、結果としてTaprootの問題もふさいだと説明した。いつ欠陥を知ったか、11月に資金移動を案内したかについては答えていない（[Cointelegraph](https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november)）。

### 考察

- 偏ったnonceを使った署名が多数あると、格子を使った計算で秘密鍵を求められることは暗号の分野でよく知られている。わずかな偏りでも、署名の数で補えてしまう。「1つのアドレスで多くの入力に署名した口座」が狙われたことは、この性質と合う。
- 範囲内の値への変換で偏りが出る典型は、乱数を単純に剰余で範囲に収める処理である。ただしBIP-340は、secp256k1では剰余による偏りは観測できないほど小さいとしており（[BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)）、SDKの変換が具体的にどうなっていたかはLedgerの技術報告を待つ必要がある。
- Bitcoinで対象がTaprootに限られる理由を、Ledgerは説明していない。Taprootの署名だけがSDKのハードウェア乱数による経路を使っていた可能性があるが、確認できていない。
- 「同じTaproot口座の次のアドレスでは足りない」理由も説明されていない。口座内のアドレスは共通の親鍵から導かれるため、1つの子の秘密鍵が分かると、口座の公開鍵情報と組み合わせて口座全体の鍵を計算できる場合がある（BIP-32の非強化導出の性質）。Ledgerが「口座全体を危険とみなす」としているのは、この性質を考えた判断とみられる。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[古いBitcoinアプリ等で<br/>Taprootから送金] --> B[偏ったnonceを使った署名が<br/>ブロックチェーン上に公開]
    B -->|同じ鍵で多くの入力<br/>Galaxy推定で約55以上| C[攻撃者が同じ鍵の<br/>署名を集める]
    C --> D[偏りを利用して<br/>秘密鍵を計算]
    D --> E[Taprootアドレスから<br/>資金を引き出し]
    F[アプリ更新だけ] -.->|過去の署名は残る| C
    G[更新後に新しい口座へ移す] -.->|露出した鍵の外へ| E
```

- 攻撃者は端末に触れる必要がない。必要なのは公開されたブロックチェーン上の署名だけである（考察。前提となる仕組みは[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)の説明による）。

## なぜ防げなかったか・構造的要因の考察

- **署名の安全性を、署名のたびの乱数の質だけに頼っていた**：BIP-340は、メッセージと秘密鍵から決まる値に追加の乱数を混ぜる「合成nonce」を既定にしており、乱数に偏りがあっても鍵が漏れにくい。Bitcoinアプリがこの方式に変わったのは10月の#574で、それまでは乱数生成器に頼っていた（事実は[#574](https://github.com/LedgerHQ/app-bitcoin/pull/574)、評価は考察）。
- **共通SDKの欠陥は、使うアプリすべてに及ぶ**：問題がSDKの乱数APIにあったため、Bitcoinだけでなく7つのアプリが更新を必要とした（[Ledger（X）](https://x.com/Ledger/status/2131432810787283039)）。暗号処理を共通部品にまとめると、正しければ全体が安全になる一方、誤りも全体に広がる（考察）。
- **「直したら終わり」にならない種類の欠陥だった**：署名はブロックチェーンに永久に残るため、修正版を入れても露出した鍵は戻らない。11月の修正を「一般的な強化」として出し、資金移動の案内をしなかった間に、11月24日や12月5日の引き出しが起きている（事実は[Cointelegraph](https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november)、[Galaxy Research（X）](https://x.com/glxyresearch/status/2131439309857169701)、評価は考察。Ledgerが欠陥をいつ知ったかは公表されていない）。
- **アドレスの使い回しと多入力の取引が、条件を満たしやすくした**：Ledgerはアドレスの再利用が1つの鍵に署名を積み上げるとして避けるよう勧めている（[Ledger Support](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)）。

## 運用者向けの具体的な対策と検知ポイント

### 利用者・資産を預かる事業者

- 上の「今すぐやること」に従い、**更新 → 新しい口座へ移動**の順で対応する。Taprootで送金したことがあるかは、送金履歴とアドレスの先頭（bc1p）で確かめる（[Ledger Support](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)）。
- 自社でLedger端末を署名に使っている場合は、Taprootや7アプリで同じアドレスから多数署名していないかを台帳で洗い出し、優先して移す（考察）。
- 移した後の受け取り用アドレスは使い回さない（同）。
- 被害を受けたと思う場合はLedger Supportに連絡する（[Ledger（X）](https://x.com/Ledger/status/2131354207596744812)）。

### 署名機器・ウォレットの開発者（考察）

- nonceは、BIP-340の合成nonceやRFC 6979のように、秘密鍵とメッセージから決まる値を土台にし、乱数は追加の材料として混ぜる。乱数生成器の質だけに安全性を預けない。
- 乱数を範囲内の値に変換する処理は、偏りが出ない方法（範囲外を捨ててやり直すなど）を使い、大量に生成した値の分布をテストで確かめる。
- 作った署名を外に出す前に検証する（BIP-340の推奨。[BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)）。
- 署名や鍵生成に関わる修正は、「強化」として黙って出すのではなく、過去の署名で鍵が露出している可能性と、利用者が取るべき行動をあわせて伝える。

## 参考リンク

- [Ledger（X）：Ledger Security Update: Investigation complete, fixes available（2026年12月12日 JST）](https://x.com/Ledger/status/2131432810787283039)
- [Ledger（X）：Ledger security update: Bitcoin Taproot（2026年12月11日 JST）](https://x.com/Ledger/status/2131323321278943706)
- [Ledger（X）：約1 BTCの確認についての中間報告（2026年12月11日 JST）](https://x.com/Ledger/status/2131354207596744812)
- [Ledger Support：Ledger security update: Bitcoin Taproot](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)
- [LedgerHQ/app-bitcoin：Improve BIP-340 conformance（#574）](https://github.com/LedgerHQ/app-bitcoin/pull/574)
- [LedgerHQ/app-bitcoin：CHANGELOG（2.6.0）](https://github.com/LedgerHQ/app-bitcoin/blob/2.6.0/CHANGELOG.md)
- [BIP-340：Schnorr Signatures for secp256k1](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki)
- [Galaxy Research（X）：集計方法](https://x.com/glxyresearch/status/2131256207058837753)、[22件・1.1 BTC](https://x.com/glxyresearch/status/2131256214767984912)、[25件・5.67 BTCへの更新](https://x.com/glxyresearch/status/2131439309857169701)
- [Robert Clarke（X）：Taprootアドレス利用者への警告（2026年12月11日 JST）](https://x.com/robertjfclarke/status/2131155113192329631)
- [Cointelegraph：Ledger Patched Bitcoin Taproot Flaw Weeks Before Disclosure（2026年12月11日）](https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november)
- [The Hacker News：Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys in 8 Crypto Apps（2026年12月12日）](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)
- [Ledger](https://www.ledger.com/)
