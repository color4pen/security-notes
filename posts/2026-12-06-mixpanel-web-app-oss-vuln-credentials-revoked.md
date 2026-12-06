---
title: "Mixpanel ― Webアプリの外部OSSの脆弱性を突かれ不正アクセス"
date: 2026-12-06
region: overseas
tags: [Mixpanel, 不正アクセス, 委託先, 脆弱性, SaaS, 認証情報, OAuthアプリ, 注意喚起]
description: "製品分析SaaSのMixpanelが、Webアプリで使う外部のオープンソースソフトウェアの脆弱性を突かれ、一部の顧客に影響する不正アクセスがあったと12月4日に公表した。全ユーザーをログアウトさせ、旧APIシークレット・OAuthトークン・サービスアカウントを無効にし、エクスポート／クエリAPIではプロジェクトシークレットでの認証をやめた。脆弱性の名前、影響を受けた顧客の数、漏れたデータは明らかにしていない。"
---

# Mixpanel ― Webアプリの外部OSSの脆弱性を突かれ不正アクセス

## 要点

### 影響を受けるもの

- **Mixpanelの顧客の一部**。Mixpanelは、Webアプリケーションで使っている外部のオープンソースソフトウェアの脆弱性が原因で、攻撃者にシステムへ入られたと2026年12月4日（米国時間）に公表した（[BleepingComputer（2026年12月5日）](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)が引用するMixpanelのセキュリティアップデート）。影響があったと分かった顧客には直接連絡したとしている（同）。
- **どのソフトウェアの、どの脆弱性か、何社が影響を受けたか、どのデータが漏れたかは公表されていない**。MixpanelはBleepingComputerの質問に答えていない（同）。
- **顧客のAPI連携に実害が出ている**。12月1日（米国時間）から、エクスポート／クエリAPIへの認証が失敗するようになり、**以前のAPIシークレット、GDPR用／OAuthトークン、サービスアカウントは元に戻さない**とMixpanelは告知した（[Mixpanel Status: Authentication issues affecting query/export endpoints](https://www.mixpanelstatus.com/incidents/6n0cjkcm95tv)）。
- エクスポート／クエリAPIでは、**プロジェクトシークレットでの認証をやめ、サービスアカウントだけを受け付ける**形に変わった。OAuthでつないだ外部アプリの許可も取り消された（[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)）。

### 今すぐやること

- **Mixpanelから通知が来ていないかを確かめる**。影響があった顧客には直接連絡済みとされる。認証情報や支払いを求めるフィッシングメールに注意するよう、Mixpanelは呼びかけている（[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)）。
- **Mixpanelのエクスポート／クエリAPIを使うスクリプト・定期エクスポート・DWH連携を洗い出し、新しい認証情報に切り替える**。サービスアカウントを作り直すか、APIシークレットを再発行する。古い認証情報では失敗し続ける（[Mixpanel Status](https://www.mixpanelstatus.com/incidents/6n0cjkcm95tv)）。エクスポート／クエリAPIはサービスアカウントで認証する（[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)、[Mixpanel Docs: Service Accounts](https://docs.mixpanel.com/reference/service-accounts)）。
- **OAuthでMixpanelにつないでいた外部ツールを、つなぎ直す前に必要か見直す**（考察）。
- **自社のプロダクトからMixpanelに何を送っているかを確認する**。メールアドレスなどの個人情報をイベントやユーザー属性に入れていれば、今回の影響範囲が分かったときに通知の要否を判断する材料になる（考察）。

## 登場する組織・サービス

- **Mixpanel**：利用者の行動をリアルタイムで分析できる、セルフサービス型のデジタル分析（プロダクト分析）プラットフォーム（[Mixpanel Trust Center](https://trust.mixpanel.com)）。企業は自社のWebサイトやアプリにSDKを組み込み、利用者の操作をイベントとして送って分析する。今回、自社のWebアプリを侵害された当事者で、顧客企業から見ると分析を任せている委託先にあたる。
- **OpenAI**：2025年11月のMixpanelの前回の侵害で影響を受けた顧客の一社。APIの管理画面（platform.openai.com）のWeb分析にMixpanelを使っており、その後Mixpanelの利用をやめた（[OpenAI（2025年）](https://openai.com/index/mixpanel-incident/)）。今回の件で影響を受けたかは分からない。

## 概要

- **前回の侵害から約1年**：Mixpanelは2025年11月8日にSMSを使ったフィッシング（スミッシング）を検知し、一部顧客に影響する不正アクセスを公表していた（[Mixpanel（2025年）](https://mixpanel.com/blog/sms-security-incident/)）。OpenAIは、攻撃者が顧客を特定できる情報と分析情報のデータセットを持ち出したと説明している（[OpenAI](https://openai.com/index/mixpanel-incident/)）。
- **今回の対応**：脆弱性をふさぎ、攻撃者の接続を遮断し、全ユーザーをログアウトさせ、念のため社内の認証情報を入れ替えた。エクスポート／クエリAPIでのプロジェクトシークレット認証を無効にし、OAuthでつないだ外部アプリの許可を取り消し、キャッシュされたコンテンツを消して、さらされたデータに誰も触れない状態にしたという。調査には外部の専門家が加わっている（[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)）。

> この記事では、Mixpanelのステータスページ（筆者が直接確認）と、BleepingComputerが引用したMixpanelのセキュリティアップデートを「事実」とします。セキュリティアップデートが載っているMixpanelのTrust Centerは、JavaScriptで表示されるページのため筆者は本文を直接読めておらず、その内容は報道の引用に頼っています。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

時刻は日本時間（ステータスページの太平洋時間から換算）。

| 日時 | 出来事 |
| --- | --- |
| 12月2日 7:42 | ステータスページに「エクスポート／クエリAPIで認証が失敗している」と掲載。サービスアカウントを新しく作れば戻るとした（[Mixpanel Status](https://www.mixpanelstatus.com/incidents/6n0cjkcm95tv)） |
| 12月3日 3:44 | 「以前のAPIシークレット、GDPR用／OAuthトークン、サービスアカウントは元に戻さない」と告知。APIシークレットは再発行しても、まだ使えないとした（同） |
| 12月3日 11:29 | 再発行したAPIシークレットでの接続を再開（同） |
| 12月3日〜5日 | 「調査中」の更新が続く（同） |
| 12月4日（米国時間） | Trust Centerでセキュリティアップデートを公表（[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)） |
| 12月5日 12:30 | 「必要な手順をとった顧客については解決した」とし、詳細はTrust Centerを見るよう案内（同） |

- IT Business Digestは、Mixpanelが12月5日に追加した時系列として、メディアのアップロード用エンドポイントへの攻撃が11月26日に始まり、11月30日に不審な動きを見つけ、12月1日に原因を特定したと伝えている（[IT Business Digest（2026年12月6日）](https://itbusinessdigest.com/mixpanel-security-breach-service-accounts/)）。筆者はMixpanelの原文でこの時系列を確認できていない。

## 技術的な問題点（根本原因）

### 分かっていること（事実）

- 原因は**Webアプリケーションが使っている外部のオープンソースソフトウェアの脆弱性**で、すでにふさいだ（[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)が引用するMixpanelの説明）。
- 対応として、APIの認証情報（APIシークレット、OAuthトークン、サービスアカウント）を一斉に無効にした（[Mixpanel Status](https://www.mixpanelstatus.com/incidents/6n0cjkcm95tv)）。ステータスページの稼働状況グラフが止まったように見えたのはこの認証エラーのためで、APIそのものの停止はなかったとしている（同）。
- プロジェクトシークレットは、Mixpanelのドキュメントですでに「非推奨」とされ、2027年3月3日に完全に廃止される予定だった（[Mixpanel Docs: Project Secret](https://docs.mixpanel.com/reference/project-secret)）。今回、エクスポート／クエリAPIについては前倒しで使えなくなった（[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)）。

### 分かっていないこと

- どのOSSの、どの脆弱性か（CVE番号を含む）。攻撃者がWebアプリの中で何に触れられたか。
- 顧客の分析データやAPIの認証情報を持ち出されたか。影響を受けた顧客の数。

### 考察

- 対応の中身から、攻撃者が**顧客のAPI認証情報やOAuthトークンに触れられた可能性を、Mixpanelが否定できなかった**と読める。そうでなければ、全顧客の認証情報を「戻さない」形で無効にするのは負担が大きすぎる（考察。Mixpanelはそう説明していない）。
- 「キャッシュされたコンテンツを消した」という説明は、Webアプリが生成したファイルや画像などがキャッシュに残り、外から読める状態だった可能性をうかがわせる（考察）。

## 攻撃・侵入経路

公表と報道から分かる範囲の流れ。脆弱性の種類と、攻撃者が何をしたかは分かっていない。

```mermaid
flowchart TD
    A[攻撃者] -->|外部OSSの脆弱性<br/>詳細は非公表| B[MixpanelのWebアプリ]
    B --> C{触れられた可能性<br/>範囲は非公表}
    C --> D[一部顧客のアカウント・データ]
    C --> E[キャッシュされたコンテンツ]
    F[Mixpanelの対応] --> G[脆弱性を修正・接続を遮断]
    F --> H[全ユーザーをログアウト<br/>社内の認証情報を入れ替え]
    F --> I[旧APIシークレット・OAuth・<br/>サービスアカウントを無効化]
    I --> J[顧客の連携が認証エラー<br/>12月1日〜]
```

## なぜ防げなかったか・構造的要因の考察

- **分析SaaSには、多くの企業のデータが集まる**：SDKで送られる行動データに、メールアドレスや氏名などの属性を一緒に送る企業は多い。1社の分析基盤が破られると、多数の顧客企業の利用者データにまで影響が広がりうる。2025年の件でも、OpenAIなど複数の企業が利用者に通知した（考察。[OpenAI](https://openai.com/index/mixpanel-incident/)）。
- **長く使える共有シークレットが残っていた**：プロジェクトシークレットは期限のない共有の鍵で、Mixpanel自身が非推奨にしていたが、廃止は2027年3月の予定だった（[Mixpanel Docs](https://docs.mixpanel.com/reference/project-secret)）。古い認証方式を残す期間が長いほど、侵害されたときに無効にしなければならない範囲が広がる（考察）。
- **障害の告知と、セキュリティの告知が分かれた**：ステータスページでは12月1日（米国時間）から「認証の問題」として扱われ、セキュリティ事案だと分かる説明が出たのは12月4日だった（[Mixpanel Status](https://www.mixpanelstatus.com/incidents/6n0cjkcm95tv)、[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)）。調査中に詳細を伏せる事情はありうるが、顧客は理由が分からないまま認証情報の作り直しを迫られ、自社のリスク評価が遅れた可能性がある（考察）。
- **自社のコードではなく、依存するOSSが入口になった**：Webアプリが使う外部のOSSの脆弱性が原因とされる。依存するソフトウェアの脆弱性情報を追い、早く直す体制が、SaaS事業者の守りの中心になっている（考察）。

## 運用者向けの具体的な対策と検知ポイント

### Mixpanelを使っている企業

- **連携の棚卸しと切り替え**：エクスポート／クエリAPIを使う全ての処理を、新しいサービスアカウントに移す。サービスアカウントは必要なプロジェクトだけに絞り、役割を最小にし、有効期限を付ける（[Mixpanel Docs: Service Accounts](https://docs.mixpanel.com/reference/service-accounts)を踏まえた考察）。
- **認証情報の保管場所を見直す**：古いAPIシークレットがソースコード、CI、ノートブック、BIツールなどに残っていないかを探し、消す（考察）。
- **送っているデータを減らす**：Mixpanelに送るイベントやユーザー属性に、メールアドレス・氏名・電話番号などが入っていないかを確認し、分析に要らないものは送らないようにする（考察）。
- **通知の準備**：Mixpanelから影響の通知を受けた場合は、どのプロジェクトのどの項目が対象かを書面で確かめ、個人情報保護の担当と共有する（考察）。
- **フィッシングへの注意を社内に伝える**：Mixpanelを名乗り、認証情報や支払いを求めるメールに注意する（[BleepingComputer](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)）。

### SaaSを提供する側

- 非推奨にした認証方式は、廃止の日を待たずに、新規発行の停止や利用状況の通知で早めに減らす（考察）。
- 認証情報を一斉に無効にするときは、ステータスページでも「セキュリティ上の理由」であることを早めに伝え、顧客が自社のログを調べられるようにする（考察）。

## 参考リンク

- [Mixpanel Status: Authentication issues affecting query/export endpoints](https://www.mixpanelstatus.com/incidents/6n0cjkcm95tv)
- [Mixpanel Trust Center: Updates](https://trust.mixpanel.com/updates)
- [BleepingComputer: Mixpanel discloses new security breach impacting customers（2026年12月5日）](https://www.bleepingcomputer.com/news/security/mixpanel-discloses-new-security-breach-impacting-customers/)
- [IT Business Digest: Mixpanel security breach: will your export jobs still run?（2026年12月6日）](https://itbusinessdigest.com/mixpanel-security-breach-service-accounts/)
- [Mixpanel Docs: Service Accounts](https://docs.mixpanel.com/reference/service-accounts)
- [Mixpanel Docs: Project Secret [Deprecated]](https://docs.mixpanel.com/reference/project-secret)
- [Mixpanel: 2025年11月のセキュリティインシデント](https://mixpanel.com/blog/sms-security-incident/)
- [OpenAI: What to know about a recent Mixpanel security incident（2025年）](https://openai.com/index/mixpanel-incident/)
