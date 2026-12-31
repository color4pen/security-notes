---
title: "NIST ― 公開鍵暗号の移行日程を前倒し"
date: 2026-12-31
region: overseas
tags: [NIST, NSA, 注意喚起, 証明書, VPN, AI]
description: "米国の5機関は2026年12月30日、AIの研究機関による数学的な発見を受け、DSAやP-256、Ed25519などを優先して移行するよう求めた。NISTはP-256やEd25519を非推奨とし、2027年末以降は新たな署名や鍵確立への使用を認めない方針を示した。"
---

# NIST ― 公開鍵暗号の移行日程を前倒し

## 要点

### 対象となる暗号方式

- 特に脆弱として直ちに緩和が求められているもの：DSA、廃止済みのDiffie-Hellmanグループ（IKEのグループ22、23、24など）、楕円曲線のペアリングを使う暗号（[NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)）。
- 同様に移行を早めるもの：P-384とP-521以外の素体上の楕円曲線暗号（P-256を使うECDHやECDSA、Ed25519など）。NISTは、長期的な移行対象としてRSAやP-384以上の楕円曲線も含めている（[NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)、[NIST](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)）。

### 今すぐやること

- DSA、廃止済みのDiffie-Hellmanグループ、ペアリング暗号の使用箇所を洗い出し、承認された暗号への変更や追加の保護策を講じる（[NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)）。
- TLS証明書のチェーンにECDSA P-256の認証局が含まれていないか確認する。該当する公開サイトは、2027年3月15日より前に証明書を交換する（[Google Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)）。
- 長期保存する機密情報、認証や信頼の基盤となる鍵、インターネットに公開されたシステムを優先して移行計画を作る（[NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)）。

## 登場する組織・サービス

- **NSA（米国家安全保障局）**：信号情報とサイバーセキュリティを担い、米国政府の暗号を主導する機関。共同声明を掲載した（[NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)）。
- **NIST（米国立標準技術研究所）**：米商務省に属する研究機関。暗号アルゴリズムの承認状況と移行日程を定めており、今回その日程を改定した（[NIST](https://www.nist.gov/about-nist)、[移行日程](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)）。
- **CISA（米サイバーセキュリティ・インフラストラクチャセキュリティ庁）**：米国のサイバーおよび物理的な重要インフラのリスク低減を担う機関（[CISA](https://www.cisa.gov/about)）。
- **ONCD（国家サイバー長官室）**：大統領にサイバーセキュリティ政策を助言する国家サイバー長官の組織（[ホワイトハウス](https://www.whitehouse.gov/oncd/)）。
- **Google Chrome**：Googleのウェブブラウザ。公開認証局のECDSA P-256鍵を含む証明書チェーンへの信頼を、2027年3月15日から取りやめる予定を発表している（[Google Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)）。

## 概要

- 2026年12月30日、米国のODNI、ONCD、NSA、CISA、NISTが、耐量子暗号（PQC）への移行を優先すべき暗号方式を具体的に示した（[NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)）。
- 理由は、米国の先端的なAI研究機関による数学的な発見が、従来の公開鍵暗号の一部にリスクをもたらすため。米国の評価は変わっていないが、より緊急性を高めて移行するよう求めている（同）。
- 同日、NISTは暗号アルゴリズムの移行日程を改定した。最近の研究を評価したうえで、NISTの耐量子暗号標準の安全性には引き続き自信があるとしている（[NIST](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)）。

## 何が起きたか（時系列）

| 日付 | 出来事 | 出典 |
| --- | --- | --- |
| 2026年6月 | 耐量子暗号への移行を加速する大統領令14412に署名 | [NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) |
| 12月2日 | ONCD、NSA、CISAが最初の共同声明を発表。直近の進展は、直ちに広がる脅威ではないと評価 | [CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities) |
| 12月3日 | Google Chromeが、ECDSA P-256の認証局を含む証明書への信頼を2027年3月15日からやめる予定を発表（12月11日に対象範囲を補足） | [Google Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/) |
| 12月30日 | 米5機関が対象アルゴリズムを示した共同声明を発表。NISTが移行日程を改定 | [NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)、[NIST](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition) |
| 12月30日 | 英国NCSCが、米国の発表は耐量子暗号への移行の基本的な判断を変えるものではないとしつつ、英国の助言に沿った対応を改めて促進 | [NCSC](https://www.ncsc.gov.uk/news/statement-on-algorithms-requiring-post-quantum-cryptography-migration) |

## 技術的な問題点（根本原因）

**事実（米政府機関・NIST）**

- 12月2日の声明によると、先端的なAIモデルが数学の問題を解く能力を示し、米国のAI企業が現在使われている暗号の一部に影響する発見を伝えた。政府側は、問題の詳細や攻撃の現実性について、これらの声明では説明していない（[CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)、[NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)）。
- NISTは今回の移行加速の理由として、暗号を解読できる規模の量子コンピューターに向けた進展と、従来の公開鍵暗号に影響する今回の暗号解析の進展の両方を挙げている（[NIST](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)）。

**事実（NISTの移行日程）**

| 時期 | 状態の変更 |
| --- | --- |
| 現在 | P-256、Ed25519を含む384ビット未満の楕円曲線暗号は非推奨。FIPS 186型のパラメーターを使う有限体Diffie-HellmanとMQVは使用不可 |
| 2027年12月31日より後 | 上記の楕円曲線暗号は使用不可。ただし、既に保護された情報についての署名検証と鍵の再計算は例外 |
| 2028年12月31日より後 | RSAや、P-384以上の楕円曲線など、量子コンピューターに弱いその他の公開鍵暗号が非推奨 |
| 2032年12月31日より後 | 量子コンピューターに弱い公開鍵暗号は、原則として使用不可になる予定 |

出典：[NIST](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)、[NISTの移行日程](https://csrc.nist.gov/projects/crypto-transitions/timelines)。「非推奨」は引き続き使用できるもののリスクがあり、利用者が慎重に評価する必要がある状態を指す（[NISTの移行日程](https://csrc.nist.gov/projects/crypto-transitions/timelines)）。今回の日程は、従来のSP 800-131AとNIST IR 8547の移行指針に優先する（[NIST](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)）。

**考察**

- 今回の声明は、量子コンピューターの完成を待つという従来の時間軸に加え、数学的な解析の進展も移行を急ぐ理由になったことを示している。ただし、詳細が公表されていないため、P-256やEd25519が現時点で実際に解読できるとまでは言えない。

## 影響が及ぶ経路

**事実**

- 12月2日の声明は、今回の能力が通信やデジタルインフラを守る暗号システムに関わると説明している（[CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)）。今回の声明は移行の優先順位を決める要素として、長期にわたり機密を保つ必要があるデータ、信頼基盤と認証を支える鍵、内部システムとインターネット公開システムの違いなどを挙げている（[NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)）。
- ウェブでは、Chromeが信頼するルートストアにつながる証明書チェーンの中で、認証局がECDSA P-256鍵を使っていると、2027年3月15日からChromeが警告ページを表示する予定。ローカルで信頼されているプライベートPKIは、この変更の対象外（[Google Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)）。

```mermaid
flowchart LR
  A[AI研究機関による数学的な発見] --> B[従来の公開鍵暗号の一部にリスク]
  B --> C[長期保存する機密データ]
  B --> D[認証・信頼基盤の鍵と電子署名]
  C --> E[耐量子暗号または暫定的に承認された暗号へ移行]
  D --> E
```

**考察**

- 一般に、鍵交換に使う暗号が破られると、保存されていた過去の通信を後から解読されるおそれがある。署名に使う暗号が破られると、サーバーやソフトウェアのなりすましや改ざんにつながる。このため、長期間秘密にすべき通信から優先する根拠がある。ただし、今回の発見でこれらが実際に起きたという報告ではない。

## なぜ対応が難しいか（構造的要因の考察）

**考察**

- 公開鍵暗号は、TLS、VPN、SSH、ソフトウェアの署名、認証基盤など、多くの場所に組み込まれている。利用組織が把握していない機器やライブラリにも使われ得るため、単一の更新プログラムを適用するだけでは移行を完了できない。
- Chromeの変更が示すように、ウェブサイト運営者は、自分のサーバー鍵だけでなく、認証局やホスティング事業者の対応にも依存する。通信相手のシステムが新しい方式に対応していなければ切り替えられないため、相互接続のための調整も必要になる。
- NISTは2027年末、2028年末、2032年末と段階を分けている。P-384などへの暫定移行を行うと、その後にもう一度耐量子暗号へ移行する作業が発生し得る。一方、すぐには耐量子暗号に対応できないシステムでは、暫定策が必要になる。

## 対策と確認ポイント

**事実**

- 米5機関は、NISTの耐量子暗号標準への移行を求め、中間段階としてNISTの改訂指針で引き続き承認されているアルゴリズムへの移行を認めている。国家安全保障システムの所有者には、CNSA 2.0への移行、またはそれが実装されるまでのCNSA 1.0の利用を示している（[NSA共同声明](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)）。
- NISTが挙げる移行先は、ML-KEM（FIPS 203）、ML-DSA（FIPS 204）、SLH-DSA（FIPS 205）。NISTはアルゴリズムと用途ごとの状態をJSONとCSVでも提供し、新しい研究結果に応じて更新するとしている（[NIST](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)）。
- Chromeは、証明書チェーンの交換に加え、サーバー自身の鍵をECDSA P-256から移し、ハイブリッド鍵合意X25519MLKEM768を採用することを強く勧めている（[Google Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/)）。

**考察**

- 棚卸しでは、証明書だけでなく、SSH鍵、コード署名鍵、JWTなどの認証トークン、VPNの設定も確認する。アルゴリズム名と曲線、用途（署名・検証、鍵交換）、保護するデータの保存期間を記録すると、上記の優先順位を付けやすい。
- TLSの監視では、サーバーが提示する証明書チェーンと、実際にネゴシエーションされた鍵交換方式を継続的に確認する。旧方式を残している設定は、互換性の維持とリスクを比較して段階的に無効化する。

## 参考リンク

- [NSA — USG Follow-Up Joint Statement on Post-Quantum Cryptography（2026年12月30日）](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/)
- [NIST — Accelerating Cryptographic Algorithm Transition Timelines（2026年12月30日）](https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition)
- [NIST — Cryptographic Algorithm Transitions](https://csrc.nist.gov/projects/crypto-transitions/timelines)
- [CISA — Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities（2026年12月2日）](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- [Google — Keeping HTTPS Connections Safe in Chrome（2026年12月3日、11日更新）](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
- [NCSC — NCSC statement on algorithms requiring post-quantum cryptography migration（2026年12月30日）](https://www.ncsc.gov.uk/news/statement-on-algorithms-requiring-post-quantum-cryptography-migration)
- [BleepingComputer — NSA confirms weaknesses in ECC, DSA, and Diffie-Hellman cryptography（2026年12月30日）](https://www.bleepingcomputer.com/news/security/nsa-confirms-weaknesses-in-ecc-dsa-and-diffie-hellman-cryptography/)
