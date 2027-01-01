---
title: "EtherHiding ― Unit 42がブロックチェーンC2の追跡手法を公開"
date: 2027-01-01
region: overseas
tags: [EtherHiding, 悪用確認, マルウェア, ボットネット, ClickFix, ルーター, WordPress]
description: "Unit 42は、Aeternum、Smargaft、ClearFake、ErrTrafficがPolygonやBNB Smart Chainのスマートコントラクトから指令先を取得する仕組みを分析した。攻撃者がC2を更新する際の公開トランザクションから、運営者のウォレットや関連する攻撃基盤を追跡できると報告した。"
---

# EtherHiding ― Unit 42がブロックチェーンC2の追跡手法を公開

## 要点

### 影響範囲

- Unit 42が取り上げた4つの攻撃は、古いルーターやDVRの脆弱性、侵害されたウェブサイト、利用者をだます偽の確認画面などを通じて広がる。特定の1製品に限られる問題ではない（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

### 今すぐやること

- Unit 42が公開したコントラクトアドレスなどの侵害指標を使い、端末や通信の記録を調査する（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。
- ブロックチェーンのRPC通信を検査できる場合は、コントラクトアドレスと関数の識別子を取り出す。関数の識別子だけで悪意を断定せず、作成者などと合わせて判断する（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

## 登場する組織・サービス

- **Unit 42**：Palo Alto Networksの脅威研究、インシデント対応、セキュリティコンサルティングを行う組織。今回の分析を公表した（[Unit 42](https://unit42.paloaltonetworks.com/)）。
- **Polygon、BNB Smart Chain**：パブリックなブロックチェーン。BNB Smart ChainはEthereum仮想マシンと互換性があり、スマートコントラクトを実行できる。今回の攻撃者は両者を指令情報の保管場所に使っていた（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)、[BNB Chain](https://www.bnbchain.org/en/bnb-smart-chain)）。
- **LenAI**：Unit 42が、AeternumとErrTraffic V3の共通の開発者と判断した攻撃者の名称。Unit 42は同名の生成AIツールとは別であると注記している（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

## 概要

- EtherHidingは、マルウェアの指令サーバー（C2）の情報をブロックチェーン上のスマートコントラクトに置く手法である（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。
- 感染端末による読み取りは無料で、ブロックチェーン上に記録が残らない。一方、運営者が指令先を変更するには署名付きのトランザクションが必要で、公開記録が残る（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。
- Unit 42は2026年12月31日（JSTでは2027年1月1日）、この非対称性を利用した調査方法を公表した（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

## 何が起きたか（時系列）

| 時期 | 出来事 | 出典 |
| --- | --- | --- |
| 2026年8月 | Unit 42が、C2をPolygonに置くボットネットAeternumの研究を公表 | [Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/) |
| 2026年を通じた過去1年 | Unit 42によると、攻撃者が従来のウェブホスティングから公開ブロックチェーンへC2を移す動きが加速 | [Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/) |
| 2027-01-01 00:00 JST | Unit 42が4つの攻撃キャンペーンの分析と追跡手法を公表 | [Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/) |

今回の報告は新しい単一のインシデントではなく、複数の攻撃に共通する基盤を分析したものである。

## 技術的な問題点（根本原因）

**事実**

従来のC2は攻撃者が管理するウェブサーバー、ドメイン、IPアドレスに依存しており、防御側はドメインの差し押さえやホスティング事業者による停止で対処できる。EtherHidingでは、攻撃者は分散したブロックチェーン上のスマートコントラクトを情報の受け渡し場所にする。Unit 42は、停止させられる単一のサーバーがないこと、そして正規のWeb3アプリケーションと通信先が共通であるため一律に遮断しにくいことを挙げている（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

**事実**

マルウェアは公開RPC（外部からブロックチェーンのデータを読むための接続先）にJSON-RPC形式のリクエストを送る。リクエストにはコントラクトのアドレスと、呼び出す関数を示す4バイトの識別子が含まれる。コントラクトのストレージは公開されており、ソースコード上で非公開と宣言された変数も読み取れる（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

**事実**

| 攻撃 | 指令情報の取得先 | 侵入・配布の特徴 |
| --- | --- | --- |
| Aeternum | Polygon上の22のコントラクト | GitHubから追加のDLLを取得し、Telegramを通じて端末情報を送信 |
| Smargaft | BNB Smart Chain。14の公開RPCを切り替えて利用 | ルーターやDVRの既知の脆弱性を悪用し、ワームのように拡散 |
| ClearFake | BNB Smart Chainのテストネット | 侵害されたウェブサイトに偽のCAPTCHAを表示し、利用者にコマンドを実行させる |
| ErrTraffic V3 | Polygon | WordPressのmu-pluginにPHPバックドアを設置し、偽のエラー画面や更新画面を表示 |

出典：[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)

## 攻撃・指令経路

**事実**

ClearFakeとErrTrafficは、偽の確認画面などで利用者自身にコマンドを実行させるClickFixを使う。ClearFakeは2種類の情報窃取マルウェアSectopRATとACRStealerを配布する。Smargaftは仮想ファイルシステムを使ってプロセス情報を隠し、システムのシェルスクリプトに自分自身を追記して永続化する（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

```mermaid
flowchart TD
  O[攻撃者のウォレット] -->|署名付きトランザクションで指令先を更新| S[スマートコントラクト]
  S -. 公開された書き込み履歴 .-> D[防御側が更新履歴と運営者を追跡]
  V[偽の確認画面・既知の脆弱性] --> M[感染端末または侵害サイトのスクリプト]
  M -->|公開RPCへ読み取りリクエスト| S
  S -->|現在の指令先や配布先を返す| M
  M --> C[C2サーバー・追加マルウェアの配布先]
```

**事実**

ClearFakeとErrTrafficは、ブロックチェーンから取得したデータに固定のXORキーを適用して内容を隠す。Unit 42が調べたClearFakeのコントラクトでは、この処理を解除すると配布先のURLが得られた（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

**事実**

Unit 42が詳しく調べたAeternumのコントラクトへの書き込みは、すべて同じウォレットから行われていた。あるAeternumのコントラクトでは、7日間に5回指令先が変更されていた。管理者のウォレットをたどると、その運営者が作成した別のコントラクトも見つかった。ErrTraffic V3はAeternumと同じコントラクトのバイトコードを共有しており、共通の管理者ウォレットと合わせて、Unit 42は両者をLenAIに結び付けている（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

## なぜ防げなかったか・構造的要因の考察

**考察**

ドメインやIPアドレスの評判に基づく防御は、攻撃者が専用の基盤を持つことを前提にしている。EtherHidingでは、最初の問い合わせ先が正規の共有サービスになるため、接続先の評判だけでは悪意を判断できない。共有サービス全体を遮断すれば正規の利用にも影響するため、運用者は通信の内容や通信元のプロセスまで見る必要がある。

**考察**

ブロックチェーンの改ざんしにくさは、攻撃者にとっては停止されにくいという利点であり、防御側にとっては証拠が消えないという利点でもある。ただし、この利点を生かすには、最初に端末やウェブページからコントラクトのアドレスを見つける必要がある。感染端末の読み取り自体はチェーンに残らないため、オンチェーンの調査だけで被害端末を特定することはできない。

**考察**

Smargaftが2013年や2020年に登録された脆弱性を使っていることからも、指令基盤が新しくなっても、侵入の入口は従来のまま残っていることがわかる。入口を塞ぐ基本的な対策の重要性は変わらない。

## 対策と検知

**事実（Unit 42が示した調査・検知の手がかり）**

- 取得した通信から、公開RPCへの読み取りリクエストを探し、対象のコントラクトアドレスと関数の識別子を確認する（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。
- コントラクトへの書き込み履歴を監視すると、現在のC2だけでなく、過去の変更履歴や管理者のウォレットも把握できる。公開されているブロックチェーンのデータを使う（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。
- 関数の識別子だけで判定しない。攻撃者が関数名を変えれば識別子は変わり、逆に一般的な名前の関数は多数の正規コントラクトにも存在する。ストレージの構成やコントラクトの作成者と組み合わせて判断する（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。
- Unit 42は報告書に、各攻撃のコントラクトアドレスなどの侵害指標を掲載している（[Unit 42](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)）。

**考察**

- 業務で使わない端末やサーバーから、公開ブロックチェーンのRPCへの通信がないかを確認する。特に、通常そのような通信をしないプロセスからの接続を調べる。
- ウェブサイトでは、身に覚えのないインラインJavaScriptや、mu-pluginディレクトリの新しいPHPファイルを調べる。
- ルーターとDVRのファームウェアを更新し、サポートが終了した機器は交換する。
- ウェブサイトや偽の確認画面に表示されたコマンドを「ファイル名を指定して実行」などに貼り付けないよう、利用者に周知する。
- C2の指令先が頻繁に変わるため、過去に確認したC2のドメインだけでなく、コントラクトの現在の内容を定期的に確認して遮断対象を更新する。

## 参考リンク

- [Unit 42: Smart Contracts, Smarter Malware: Unmasking On-Chain Command-and-Control Campaigns](https://unit42.paloaltonetworks.com/etherhiding-blockchain-c2-threat-hunting/)
- [Unit 42](https://unit42.paloaltonetworks.com/)
- [BNB Smart Chain](https://www.bnbchain.org/en/bnb-smart-chain)
