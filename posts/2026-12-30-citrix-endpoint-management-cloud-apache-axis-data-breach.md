---
title: "Citrix Endpoint Management ― クラウドへの侵入で顧客データ流出"
date: 2026-12-30
region: overseas
tags: [Citrix Endpoint Management, CVE-2026-90436, Apache Axis, 不正アクセス, 個人情報漏えい, 既知の脆弱性, クラウド, 認証情報]
description: "Citrixは、2026年12月24日に攻撃者がApache Axis 1.4の既知の脆弱性CVE-2026-90436を悪用し、Endpoint Managementのクラウドサービスから一部顧客のデータをコピーしたと公表した。端末情報や位置情報の履歴、認証情報などが含まれ得るため、すべてのクラウド利用者に認証情報の交換を求めている。"
---

# Citrix Endpoint Management ― クラウドへの侵入で顧客データ流出

## 要点

### 影響バージョン

- Citrix Endpoint Management（CEM）クラウドサービス：Citrixが脆弱なコンポーネントを取り除き、全顧客を新しいサーバーへ移行済み。ただし、利用者側での認証情報の交換が必要（[Citrixのインシデント報告](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。
- オンプレミス版のXenMobile Server：Citrixの勧告は、影響範囲を10.15 Rolling Patch 15より前、および10.16 Rolling Patch 10より前としている。同勧告の対処欄は、10.15 Rolling Patch 15 Hotfixおよび10.16 Rolling Patch 10 Hotfix、または各系列のそれ以降のリリースの導入を求めている（[Citrix CTX697472](https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html)）。

### 今すぐやること

- CEMクラウドの利用者は、Citrixから連絡を受けていなくても、CEMに設定したAPIキー、トークン、証明書、ディレクトリ連携の認証情報、Wi-FiとVPNのパスワードを交換する（[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。
- 2026年12月24日以降、CEMで登録した端末とCEM経由で作成したアカウントに見覚えのない動きがないか確認する（同）。
- XenMobile Serverの運用者は至急修正版を導入する。未対策のサーバーへの攻撃が確認されている（[Citrix CTX697472](https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html)）。

## 登場する組織・サービス

- **Citrix / Citrix Endpoint Management**：CitrixはCloud Software Group傘下の企業で、CEMは組織がアプリや端末を一元管理するための製品。利用者情報や端末情報、他システムと連携するための認証情報を預かっており、今回はCitrixが運用するクラウド版が侵害された（[Citrixの製品ページ](https://www.citrix.com/products/citrix-endpoint-management/)、[Citrixのインシデント報告](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)、[Citrix CTX697472](https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html)）。
- **XenMobile Server**：CEMのオンプレミス版で、利用組織が自社の環境に設置して運用する。同じ脆弱性の影響を受けるが、今回のクラウドからのデータ流出には関係していない（[Citrixのインシデント報告](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。
- **Apache Axis**：システム間でXML形式のメッセージをやり取りするSOAPをJavaで実装したライブラリ。1.x系はサポートが終了している（[Apache Axis](https://axis.apache.org/axis/)、[Apache Axisの告知](https://www.openwall.com/lists/oss-security/2026/11/06/12)）。

## 概要

- 2026年12月24日、攻撃者がCEMクラウドの本番サーバーに侵入し、一部顧客のデータをコピーした（[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。
- 入口は、11月6日に公表され、11月18日にCISAの悪用確認済み脆弱性カタログ（KEV）に追加されていた脆弱性だった（[Apache Axis](https://www.openwall.com/lists/oss-security/2026/11/06/12)、[CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)）。
- Citrixは封じ込めが完了したとしており、攻撃者の特定には至っていない。影響を受けた顧客の数は公表していない（[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)、[SecurityWeek](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/)）。

## 何が起きたか（時系列）

| 日付 | 出来事 | 出典 |
| --- | --- | --- |
| 2026年11月6日 | Apache Axisプロジェクトが、サポート終了済みのAxis 1.xの脆弱性CVE-2026-90436を公表 | [Apache Axis](https://www.openwall.com/lists/oss-security/2026/11/06/12) |
| 11月13日 | Confluence Data CenterとN-able N-centralへの悪用が報告される | [当サイトの既報](https://color4pen.github.io/security-notes/notes/2026-11-17-apache-axis-cve-2026-90436-confluence-n-central-exploited/) |
| 11月18日 | CISAがCVE-2026-90436をKEVに追加 | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) |
| 12月24日 | 攻撃者がCEMクラウドの本番環境に不正アクセスし、顧客データをコピー | [Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/) |
| 12月28日 | CitrixがXenMobile Server向けの勧告CTX697472と、クラウド侵害の報告を公開 | [Citrix CTX697472](https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html)、[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)、[SecurityWeek](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/) |

## 技術的な問題点（根本原因）

**事実（Apache Axis）**

- CVE-2026-90436は、受信したSOAPのエラーメッセージ（Fault）を処理する際に、認証なしで第三者がクラスを読み込ませたり生成させたりできる脆弱性。SOAP Faultに`<detail><exceptionName>`があると、Axisはその名前のクラスを読み込み、文字列の`<data>`要素もあれば、AxisFault型かどうかを確かめる前にインスタンスを生成する。クラスを読み込むだけで静的初期化処理が動くため、アプリケーションに利用できるクラスがあればリモートでコードを実行される（[Apache Axis](https://www.openwall.com/lists/oss-security/2026/11/06/12)）。
- この処理は対象サービスの解決中に行われ、サービスごとのハンドラーより前に実行される。そのため、サービスに設定した認証ハンドラーでは防げない（同）。
- 影響を受けるのはAxis 1.4までの1.x系。Apache Axisプロジェクトは1.xの修正リリースを出す予定はないとして、別のSOAPエンジンへの移行などを勧めている（同）。

**事実（Citrix）**

- Citrixは、CEMクラウドで使っていた第三者コンポーネントのApache Axis 1.4が悪用されたと説明している。Citrixは脆弱なコンポーネントをクラウドから取り除いた（[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)、[Citrix CTX697472](https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html)）。
- 顧客側に保存されていたデータのうち、暗号化されていた値も含め、Citrixは影響を受けた顧客について保存していたすべての認証情報と鍵を漏えいしたものとして扱っている（[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。

## 攻撃・侵入経路

**事実（Citrix）**

- 攻撃者はCVE-2026-90436でCEMクラウドのサーバー1台を制御下に置き、そのサーバーから本番環境の他の部分へ進んだ。到達したのはサービス用の認証情報、顧客データベース、バックアップデータ。最初のサーバーから内部へどう移動したかの詳細は公表されていない（[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。
- 流出した可能性のある情報は顧客によって異なり、ユーザー名、メールアドレス、携帯電話番号、位置情報の履歴を含む端末情報、ディレクトリとゲートウェイの設定、サービスに設定された認証情報・トークン・証明書・鍵が挙げられる（同）。
- Citrixは、CitrixやCloud Software Groupの他の製品・サービスにアクセスされた証拠はないとしている（同）。
- 別の勧告でCitrixは、対策をしていないXenMobile Serverへの同じ脆弱性の悪用も観測したと述べている。こちらはクラウドの流出とは別の問題としている（[Citrix CTX697472](https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html)、[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。

```mermaid
flowchart LR
  A[攻撃者] -->|CVE-2026-90436| B[CEMクラウドのサーバー1台]
  B --> C[サービス用の認証情報]
  B --> D[顧客データベース]
  B --> E[バックアップデータ]
  D --> F[顧客データのコピー]
  E --> F
```

**事実（Citrixの対応）**

- Citrixは攻撃者のアクセスを排除して接続元を遮断し、攻撃に使われたサーバーを隔離して調査用に保全した。サービスを新しいサーバー上に再構築し、攻撃者がアクセスできた可能性のあるCitrix管理下の認証情報、鍵、証明書を交換した。監視は継続している（[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。

## なぜ防げなかったか・構造的要因の考察

**考察**

- 脆弱性の公表から侵入まで約7週間あり、その間に他社製品での悪用とCISA KEVへの追加があった。外部に公開しているサービスでは、悪用が確認された脆弱性、特にサポート終了済みの部品を、通常の保守サイクルより優先して除去すべきだったと考えられる。Citrixがなぜ12月24日までAxis 1.4を残していたのかは公表されていない。
- サポートが終わったライブラリは、脆弱性が見つかっても通常の更新では直らない。製品への組み込みをやめるか独自に修正を当てる必要があり、対応に時間がかかりやすい。部品表（SBOM）などで古い部品の所在を把握し、サポート終了時点で置き換え計画を立てておくことが重要になる。
- 1台のサーバーへの侵入が、顧客データベースだけでなくバックアップやサービス用の認証情報にまで及んだ。本番データを処理するサーバーから到達できる範囲を分け、バックアップを別の権限で管理すれば、被害を小さくできると考えられる。
- 端末管理サービスは、多くの顧客のディレクトリ、Wi-Fi、VPN、端末管理用の秘密情報を一か所に集める。保存時に暗号化していても、サービス自身が利用するために復号できる構成なら、サービスへの侵害で平文と同様に扱われるおそれがある。今回、Citrixが暗号化された値も漏えい扱いとしたことから、顧客は保存データの暗号化だけに頼らず、預ける認証情報自体の権限を絞る必要がある。
- 侵入は12月24日のクリスマスイブに起きた。休暇中でも、悪用確認済みの脆弱性に対応する担当者と手順を決めておくことが望ましいが、攻撃者が休暇を狙ったかどうかは分からない。

## 運用者向けの具体的な対策と検知ポイント

**事実（Citrixの推奨）**

CEMクラウドの利用者は、Citrixからの個別連絡の有無にかかわらず、次の対応をとる（[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。

1. Apple VPPとDEPのトークンを含め、CEMに設定したAPIキーとアクセストークンを交換する。
2. APNs証明書など、CEMに関連する証明書を更新または交換する。
3. CEMのLDAP設定にあるLDAPバインド用サービスアカウントのパスワードを含め、CEMに設定した、またはCEMを通じて払い出したActive DirectoryとMicrosoft Entra IDの認証情報をリセットする。
4. 端末ポリシーに設定したWi-FiとVPNのパスワードを変更する。
5. 2026年12月24日以降、CEMで登録した端末と、CEMを通じて払い出したアカウントを確認する。
6. 氏名、メールアドレス、携帯電話番号を使ったフィッシングに注意するよう利用者に伝える。
7. CEMに保存しているデータについて、適用される法令上の個人データに当たるか、自組織に通知義務があるかを判断する。

Citrixの勧告は、クラウド利用者がCVE-2026-90436そのものを修正する作業は不要としているが、上記の認証情報の交換は別途必要である（[Citrix CTX697472](https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html)、[Citrix](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)）。XenMobile Serverの運用者は修正版を導入する。Citrixは、緩和策としてNetScalerのWebアプリケーションファイアウォール用の新しいシグネチャにも言及している（[Citrix CTX697472](https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html)）。

**検知の手がかり（考察）**

- CEMで使っていたLDAPサービスアカウントやEntra IDのアカウントについて、Citrixの接続元以外からの認証、パスワード変更、権限の追加をディレクトリの監査ログで調べる。
- CEMの管理者と端末の一覧を交換前の状態と照合し、見覚えのない管理者、端末登録、ポリシー変更がないかを確認する。
- Wi-FiとVPNの認証ログでは、2026年12月24日以降の異常な接続を調べる。共有パスワードを変更する場合は、変更が全端末に行き渡るまで接続できなくなる端末が出ないよう、配布手順を先に決めておく。
- XenMobile Serverは、更新前のログを保全したうえで、サーバープロセスから起動した不審な子プロセスや、外部への予期しない通信がないかを確認する。更新しただけでは、更新前に侵入されていたかどうかは分からない。

## 参考リンク

- [Citrix — Notice of Security Incident: Citrix Endpoint Management Cloud Service（2026年12月28日）](https://community.citrix.com/techzone-blogs/110_security-updates/notice-of-security-incident-citrix-endpoint-management-cloud-service-r1675/)
- [Citrix — CTX697472: Citrix Security Advisory for Impact of CVE-2026-90436 on Citrix Endpoint Management - XenMobile Server（2026年12月28日）](https://support.citrix.com/external/article/CTX697472/citrix-security-advisory-for-impact-of-c.html)
- [oss-security — CVE-2026-90436: Apache Axis 1.x (EOL)（2026年11月6日）](https://www.openwall.com/lists/oss-security/2026/11/06/12)
- [CISA — Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [SecurityWeek — Citrix Cloud Service Hacked via Known Apache Vulnerability（2026年12月29日）](https://www.securityweek.com/citrix-cloud-service-hacked-via-known-apache-vulnerability/)
- [Citrix — Citrix Endpoint Management](https://www.citrix.com/products/citrix-endpoint-management/)
- [Apache Axis](https://axis.apache.org/axis/)
- [当サイトの既報 — Apache Axisの脆弱性とConfluence・N-centralへの悪用](https://color4pen.github.io/security-notes/notes/2026-11-17-apache-axis-cve-2026-90436-confluence-n-central-exploited/)
