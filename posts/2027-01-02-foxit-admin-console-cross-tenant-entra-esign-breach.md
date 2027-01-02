---
title: "Foxit ― 管理コンソールの侵害が電子署名サービスにも波及"
date: 2027-01-02
region: overseas
tags: [Foxit, 不正アクセス, 情報漏えい, 委託先, 認可不備, 認証情報, Entra ID, SaaS]
description: "攻撃者はFoxit Admin Consoleのテナント間の認可不備を悪用し、顧客の連携設定や認証情報にアクセスした。Foxitは1月2日（JST）までに、Foxit eSignでの文書ダウンロードや、Foxit Accountのメールアドレスとサインイントークンへの不正アクセスも確認したと公表した。"
---

# Foxit ― 管理コンソールの侵害が電子署名サービスにも波及

## 要点

### 影響範囲

- FoxitはFoxit Admin Consoleの脆弱性に緊急修正を適用済みだが、修正しても既存の認証情報は失効しない。侵害はMicrosoft、Google、Oktaとの連携設定や認証情報に及ぶ可能性がある（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)、[Foxitステータス](https://status.foxit.com/)）。
- Foxit eSignではアカウントへの不正アクセス、文書のダウンロード、一部API認証情報の不正利用が確認された。Foxit Accountでは一部利用者のメールアドレスとサインイントークンへの不正アクセスが確認された（[Foxitステータス](https://status.foxit.com/)）。

### 今すぐやること

- 不審な活動が見当たらない場合も、Microsoft Entra IDでFoxitのディレクトリ同期用クライアントシークレットを、古いものや交換用のものも含めて削除する。Foxitが安全と確認するまで、新しいシークレットの作成や同期の再開はしない（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)）。
- Foxit eSign APIを利用している組織は、API認証情報とアクセストークンを交換し、連携先を更新したうえで、古い認証情報が使えないことを確認する（[Foxitステータス](https://status.foxit.com/)）。
- サービスプリンシパルのサインインログと監査ログを、保存期間が過ぎる前にエクスポートして保全する（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)）。

## 登場する組織・サービス

- **Foxit**：PDFなどの文書を扱うソフトウェアを提供する企業（[Foxit](https://www.foxit.com/company/)）。
- **Foxit Admin Console**：組織全体のFoxit製品・サービスと利用者を管理するためのコンソール。外部のIDプロバイダーによるSAMLシングルサインオンや利用者の同期を設定でき、そのための連携情報を保持している（[Foxit](https://kb.foxit.com/s/articles/4685946393108-Foxit-Admin-Console-Setup-Quick-Start)、[Foxitステータス](https://status.foxit.com/)）。
- **Foxit eSign**：PDFなどの文書を送信し、電子署名を行うFoxitのサービス（[Foxit](https://www.foxit.com/esign/)）。
- **Microsoft Entra ID**：利用者、デバイス、アプリなどを認証し、アクセスを管理するMicrosoftのクラウドサービス（[Microsoft Learn](https://learn.microsoft.com/en-us/entra/fundamentals/whatis)）。
- **Huntress**：24時間体制のセキュリティ監視と対応を提供するマネージドセキュリティ企業。保護対象のテナントで不正なサインインを確認した（[Huntress](https://www.huntress.com/why-huntress)）。

## 概要

- 攻撃者はFoxit Admin Consoleで、テナントをまたいでアクセスできてしまう認可の脆弱性を悪用した。アクセスされた情報には、SAML SSOの認証情報と、ディレクトリ同期に使われる一部のMicrosoft Entra IDクライアントシークレットが含まれる（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)、[Foxitステータス](https://status.foxit.com/)）。
- Huntressは2026年12月31日、単一のIPアドレスから多数の顧客テナントのFoxitアプリへ、クライアントシークレットによるサインインがあったと報告した（[Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)）。
- Foxitは2027年1月2日05:00（JST）の更新で、影響がeSignやFoxit Accountなどにも広がっていることを明らかにした（[Foxitステータス](https://status.foxit.com/)）。

## 何が起きたか（時系列）

| 日時（JST） | 出来事 | 出典 |
| --- | --- | --- |
| 2026年11月24日（Foxitの記載日） | 今回の事案に関連する不正な活動が確認されている最初の日 | [Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/) |
| 2026年12月30日 07:52 | FoxitがAdmin Consoleで異常な活動を検知 | [Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/) |
| 2026年12月31日 09:00 | FoxitがAdmin Consoleに緊急修正を適用 | [Foxitステータス](https://status.foxit.com/) |
| 2026年12月31日 16:00〜16:34ごろ | Huntressが確認した、Foxitアプリへの不正なサインイン | [Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit) |
| 2026年12月31日（Foxitの記載日） | Foxitが既知の攻撃元IPアドレスを遮断し、顧客への通知を開始 | [Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/) |
| 2027年1月2日 05:00 | Foxitが追加の影響サービスを公表 | [Foxitステータス](https://status.foxit.com/) |

**事実**

Huntressの最初の調査では100テナントへの試行があり、75テナントでサインインが成功していた。その後の調査で、影響を受けたテナントはさらに増えたという（[Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)）。影響を受けた顧客全体の数は、Foxitが引き続き調査している（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)）。

## 技術的な問題点（根本原因）

**事実**

- Foxitは原因を、Admin Consoleにおけるテナント間の認可の脆弱性としている。公表資料では、コード上の具体的な不具合や、最初に管理コンソールへ入った方法は説明されていない（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)）。
- Foxitは、これまでの調査では以前に公表した複数の脆弱性との関連を示す証拠はないとしている（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)）。
- 流出したクライアントシークレットでアクセスできる範囲は、そのアプリに与えられた権限によって異なる。多くのFoxitの設定はディレクトリの読み取り権限で、利用者、グループ、所属情報が対象になる。追加の権限やEntraのロール、Azureのロール割り当てがあるアプリでは危険性が高まる（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)、[Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)）。

**考察**

- Admin Consoleは複数の顧客組織が利用するSaaSで、各顧客の認証基盤と連携するための認証情報を預かっている。テナント間の分離が破られると、1つのサービスへの攻撃が、連携先である多数の顧客環境への正規の認証に変わる。

## 攻撃・侵入経路

**事実**

12月31日の活動について、The Hacker Newsが伝えたHuntressの報告では、16:18〜16:26（JST）に各テナントでMicrosoft Graphのトークンを要求してシークレットを試し、16:27〜16:34（JST）に、有効だったシークレットでAzure Resource Manager、Key Vault、Storage、Cognitive Services、Machine Learning、Exchange Onlineなどのトークンを要求した（[The Hacker News](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html)）。Huntressは、トークンの要求だけではデータにアクセスされたとは判断できず、取得されたトークンで何にアクセスされたかは確認していないとしている（[Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)）。

```mermaid
flowchart TD
  A[攻撃者] --> B[Foxit Admin Consoleのテナント間認可不備を悪用]
  B --> C[顧客の連携設定と認証情報にアクセス]
  C --> D[Microsoft Entra IDのクライアントシークレット]
  C --> E[SAML SSOなどの認証情報]
  D --> F[多数の顧客テナントでFoxitアプリとしてサインイン]
  F --> G[Microsoft GraphやAzureなどのトークンを要求]
```

FoxitはeSignとFoxit Accountでの不正アクセスも公表しているが、Admin Consoleの侵害からこれらに至った具体的な経路は、確認した資料では示されていない（[Foxitステータス](https://status.foxit.com/)）。

## なぜ防げなかったか（構造的要因の考察）

**考察**

- SaaS側で脆弱性を修正しても、顧客のテナントに登録されたシークレットは顧客側でしか削除できない。Foxitが修正と認証情報の失効が別であることを強調している点は、他のSaaS連携でも同じ問題が起こりうることを示している。
- ディレクトリ同期に使うシークレットの削除だけでは、SAMLによるサインインは無効にならない。1つの製品に複数の連携方式があると、対応すべき認証情報も分散し、1か所の対処で完了したと誤認しやすい。
- アプリケーションによるサインインは、利用者のサインインとはログの区分が異なる。利用者がMFAを使っていても、クライアントシークレット自体を持つアプリの認証には適用されないため、アプリ単位の監視が必要になる。
- 最初の不正な活動とされた11月24日から、Foxitが異常を検知した12月末まで1か月以上ある。調査は継続中で、この間に何が行われたかは公表されていないが、SaaS事業者だけでなく、連携を受ける顧客側でも異常を検知できる体制が望ましい。
- 11月24日までさかのぼるには、保存期間が短いログでは足りない場合がある。Foxitがログの事前保全を求めていることからも、調査を始める前にエクスポートしておくことが重要になる。

## 対策と検知

**事実（Foxit、Huntress）**

- Entra管理センターの「アプリの登録」から対象アプリを開き、「証明書とシークレット」でFoxitのディレクトリ同期用シークレットを削除する。アプリがFoxit以外の名前になっている場合がある（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)、[Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)）。
- Huntressは予防措置としてFoxitアプリを無効化したが、シークレットを削除せずに再有効化すると、盗まれたシークレットが再び使える。一部のテナントでは無効化を確認できていない（[Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)）。
- サインインログのサービスプリンシパルの項目で、既知の攻撃元 `149.88.98[.]71` とユーザーエージェント `python-requests/2.34.2` を確認する。このIPアドレスだけに調査を限定しない（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)、[Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)）。
- アプリのAPI権限、管理者の同意、Entraのディレクトリロール、Azureのロール、Key Vaultのアクセスポリシーを確認し、不要な権限を削除する。Azureのロール、メール権限、書き込み権限があるアプリは優先して調査する（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)、[Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)）。
- Entraの監査ログ、Microsoft Graphのアクティビティログ、Azureのアクティビティログで、データアクセス、追加された認証情報、証明書、フェデレーション資格情報、権限の変更を調べる（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)、[Huntress](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)）。
- SAML SSOの設定はIDプロバイダーの管理者と確認する。ほかの連携でも、認証情報が流出した疑いがあれば接続先で失効させ、連携を停止する（[Foxitアドバイザリ](https://www.foxit.com/support/security-advisories/)）。
- Foxitは、パスワードのリセットだけではFoxit Accountの既存セッションは終了しないとし、影響を受けたトークンの無効化を進めている（[Foxitステータス](https://status.foxit.com/)）。

**考察**

- MSPなど複数の顧客を管理する事業者は、通知を受けた顧客だけでなく、全顧客のFoxit連携を一覧にして対応状況を記録する。
- 外部SaaSに渡すアプリには、必要な最小限の権限だけを与え、メールやAzureリソースへの権限を追加しない。利用可能な場合は、サービスプリンシパルの接続元をSaaS事業者が公表するIPアドレスに制限することを検討する。

## 参考リンク

- [Foxit — Security Advisory: Coordinated Cyberattack Affecting Foxit Systems, Including Foxit Admin Console（2026年12月31日）](https://www.foxit.com/support/security-advisories/)
- [Foxit Status — Foxit Data Security Incident（2027年1月1日更新、UTC）](https://status.foxit.com/)
- [Huntress — 2026 - December - Foxit](https://support.huntress.io/hc/en-us/articles/59151618217235-2026-December-Foxit)
- [The Hacker News — Foxit Confirms Admin Console Breach, Urges Microsoft Entra Users to Revoke App Secrets（2027年1月1日）](https://thehackernews.com/2027/01/foxit-confirms-admin-console-breach.html)
- [Foxit — Admin Console: Setup Quick Start](https://kb.foxit.com/s/articles/4685946393108-Foxit-Admin-Console-Setup-Quick-Start)
