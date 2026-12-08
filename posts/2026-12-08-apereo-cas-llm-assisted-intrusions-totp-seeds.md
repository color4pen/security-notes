---
title: "Apereo CAS ― LLMを使う攻撃者が3社のSSOサーバーに侵入"
date: 2026-12-08
region: overseas
tags: [Apereo CAS, 悪用確認, RCE, テンプレートインジェクション, AIエージェント, 認証情報, SAML, 不正アクセス]
description: "CrowdStrikeによると、10月4〜9日に正体不明の攻撃者がLLMのエージェントを使い、米国の物流企業と保険会社2社のApereo CASを相次いで侵害した。入口は9月8日に修正されたCVE番号のない認証不要のSpELインジェクションとみられ、保険会社1社からは約9,000件のTOTPシード、Kerberosのkeytab、SAMLやOAuth/JWTの署名鍵が持ち出された。対策は7.3.8.3以降への更新。"
---

# Apereo CAS ― LLMを使う攻撃者が3社のSSOサーバーに侵入

## 要点

### 何が起きたか

- **LLMを使う攻撃者が、シングルサインオン（SSO）の基盤を3回続けて侵害した**。CrowdStrike Counter Adversary Operationsは、2026年10月4日から9日にかけて、正体不明の攻撃者がLLMの支援を受けながら、米国の物流企業、多国籍の保険会社、米国の保険会社のApereo CASを侵害したと公表した（[CrowdStrike（2026年12月7日）](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。
- **入口とみられるのは、CVE番号のない認証不要のRCE**。CASのテーマ解決の仕組みにあるSpring Expression Language（SpEL）インジェクションで、Apereoが9月8日に開示・修正したものと特徴がよく一致する（同）。CVE番号がないため、脆弱性スキャナーやパッチ管理で見落とされやすかったとCrowdStrikeは指摘し、ApereoにCVEを取るよう勧めた（同）。
- **認証の「鍵束」そのものが持ち出された**。多国籍の保険会社からは、OracleのMFAデータベースにあった約9,000件のTOTPシード、Kerberosのkeytab、SAMLの署名鍵、OAuth/JWTの署名素材が持ち出された。CASが連携するすべてのシステムで、認証トークンの偽造やMFAの回避に使えるものだった（同）。
- **攻撃は回を追うごとに速く、巧妙になった**。3件目では、標的企業独自の暗号化クラスを、サーバーに元からある道具だけで6分足らずで解析し、保存されていた認証情報を復号した（同）。CrowdStrikeは、人が要所で指示を出すLLMのエージェントがほとんどのコマンドを作って実行したと「ほぼ確実」に評価している（同）。

### 影響バージョン

- Apereo CAS 7.3.x。修正版は7.3.8.3（2026年9月8日公開）（[Apereo CAS（2026年9月8日）](https://apereo.github.io/2026/09/08/vuln/)）。
- 開示文によると、カスタムテーマの有無や追加モジュールに関係なく、**CASを動かしているだけで影響を受ける**（同）。

### 今すぐやること

- **CASを7.3.8.3以降に更新する**（[Apereo CAS](https://apereo.github.io/2026/09/08/vuln/)、[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。
- **更新が9月8日より遅れていたなら、侵害を前提に調べる**：CASのJavaプロセスの子プロセス（`sh`、`busybox`、`openssl`、`python3`、`jshell`など）、`authorized_keys`に`root@blackfyre`という鍵が足されていないか、`84.75.40[.]95`との通信（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。
- **侵害が疑われる場合は、CASが持っていた秘密を全部作り直す**：TOTPシード（利用者のMFAの再登録）、SAML・OAuth/JWTの署名鍵、Kerberosのkeytab、LDAPのバインド用パスワード、TLSの秘密鍵（考察。持ち出された物は[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)による）。

## 登場する組織・サービス

- **Apereo CAS（Central Authentication Service）**：Apereo財団が支援するオープンソースのSSO・IDプロバイダー。Webアプリと認証元の間に立って、利用者の認証をまとめて引き受ける。大学発だが企業でも広く使われている（[Apereo](https://www.apereo.org/programs/software/cas)）。今回、侵入口になった製品。
- **CrowdStrike**：エンドポイント保護「Falcon」などを提供するセキュリティ企業（[CrowdStrike](https://www.crowdstrike.com/en-us/about-us/)）。脅威インテリジェンス部門のCounter Adversary Operationsが3件の侵害を観測し、分析を公表した。
- **被害を受けた3社**：米国の物流企業、多国籍の保険会社、米国の保険会社。社名は公表されていない（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。

## 概要

- 攻撃者は既知の組織と結び付けられていない。トルコ語の痕跡がある一方、活動時間帯はUTC+7〜+10（あるいはUTC−8〜−6）に合う（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。
- 侵入後は認証情報の収集と横展開を試みており、CrowdStrikeは、のちのランサムウェア攻撃に向けてアクセスを売る「初期アクセスブローカー」の動きと矛盾しないとみている（同）。
- 使われたモデルについて、CrowdStrikeは、拒否や安全上の注意が一度も出ていないこと、コマンドの複雑さと正確さから、`dealignai/MiMo-V2.6-Flash-RL-UNCENSORED`やZhipu AIの`GLM-5.3`に匹敵するサイバー能力を持つ独自または追加学習のモデルである可能性が高いと、中程度の確度で評価している（同）。

> この記事では、CrowdStrikeの分析とApereo CASの脆弱性開示（いずれも筆者が原文を確認）を「事実」とします。LLMの使用やモデルの種類はCrowdStrikeの評価で、確定した事実ではありません。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日時（日本時間） | 出来事 |
| --- | --- |
| 9月4日 | 匿名の研究者が、ほぼAIによる解析で見つけた問題をCASプロジェクトに報告（[Apereo CAS](https://apereo.github.io/2026/09/08/vuln/)） |
| 9月8日 | Apereoが開示し、7.3.8.3を公開（同） |
| 10月4日 11:26〜 | 1件目：米国の物流企業のコンテナ上のCAS。LDAPを丸ごと取得し、4アカウントのパスワードを上書き、6つの連携アプリ向けのSSOチケットを発行。カーネルの脆弱性CVE-2026-52910でコンテナを抜けようとして3回失敗（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)） |
| 10月5日 12:48〜13:57 | 2件目：多国籍の保険会社。2台を侵害し、約10分で約9,000件のTOTPシードを取得。SSH鍵`root@blackfyre`を仕込み、逆向きトンネルを試したあと、約80のコマンドで痕跡を消す（同） |
| 10月9日 10:22〜11:36 | 3件目：米国の保険会社の3台構成のCASクラスター。74分の1セッションで、独自暗号化クラスの解析と認証情報の復号、ADへの移動、6つのサービスアカウントへのKerberoasting、LAPSのパスワード取得、ワイルドカードTLS証明書の秘密鍵の持ち出し（同） |
| 12月7日 | CrowdStrikeが分析を公表（同） |

## 技術的な問題点（根本原因）

### 入口の脆弱性（事実）

- ログインページ（公開エンドポイント）に細工したテーマ用ヘッダーを送るだけで、認証なしで任意のコマンドを実行できる。値がThymeleafのビュー名に入り、Webflowの式パーサーを経て、制限のないSpEL評価になる。認証情報、利用者の操作、追加モジュール、書き込み可能なファイル、外向き通信のいずれも要らない（[Apereo CAS](https://apereo.github.io/2026/09/08/vuln/)）。
- CrowdStrikeは侵入の瞬間そのものは見ていないが、攻撃者のコマンドはすべてCASのJavaプロセスの子として動いていた。1件では同じCASをテーマ解決のSpELインジェクションで再度攻撃しており、3件とも同じ入口だった可能性が高いとしている（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。

### LLMのエージェントらしさ（CrowdStrikeの評価）

- 環境を数秒でつかみ、うまくいかないと別の方法を次々に試す。2件目では、ネットワークのトンネルを7通りのやり方で立て続けに試した（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。
- 8〜21分の空白のあとで目的ががらりと変わる。取った情報を人が読み、次の段階をエージェントに指示していたとみられる。1件目では段階の切り替え前に`clear`を打っており、人が端末を見ていた（同）。
- 3件で道具（C2のポート、シェル、持ち出し方法）がほぼすべて異なり、回を追うごとに精度が上がった。攻撃ごとに学ぶ仕組みを使っていた可能性がある（同）。

### 3件目の「その場での解析」（事実）

- CASの設定ファイルには、標的企業が独自に作った方式（S2Enc）で暗号化された認証情報があった。攻撃者は`jar`、`unzip`、`python3`、`jshell`だけで、WARの中から該当クラスを探し、文字列を抜き出して呼び出し方を割り出した（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。
- そのクラスをメモリ上の独自ClassLoaderで読み込み、JShellからリフレクションで呼び出してLDAP管理用のパスワードを復号した。ファイルは一つもディスクに書いていない（同）。
- ロードバランサーがコマンドを3台にばらばらに振り分けるため、攻撃者はコマンドを1回で完結する形に作り替えた（同）。

### 考察

- 個々の手口（SpELインジェクション、リバースシェル、Kerberoasting）は新しくない。新しいのは、**相手の環境に合わせて道具をその場で作る速さ**で、独自の暗号化コードのような「その会社にしかない壁」が時間稼ぎにならなくなっている（考察）。
- HashiCorpが12月7日に公開したCIへの攻撃の指標にも`84.75.40[.]249`という、今回のC2（`84.75.40[.]95`）と同じ範囲のアドレスが含まれる（[HashiCorp HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844)）。ただし、どちらの発表も互いの関連に触れておらず、同じ事業者の別の利用者である可能性も十分あるため、筆者は同じ攻撃者とはみていない（考察）。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[攻撃者＋LLMのエージェント<br/>人が要所で指示] -->|テーマ用ヘッダーで<br/>SpELインジェクション| B[Apereo CAS 7.3.x<br/>公開ログインページ]
    B --> C[CASのサービスアカウントで<br/>コマンド実行]
    C --> D[設定ファイル・NFS・DBから<br/>認証情報を収集]
    D --> E[TOTPシード約9,000件<br/>SAML・JWT署名鍵<br/>Kerberos keytab]
    D --> F[LDAP・Active Directory<br/>Kerberoasting・LAPS]
    C --> G[持続化・トンネル<br/>root@blackfyre / 84.75.40.95]
    E -.-> H[CASが連携する全システムで<br/>トークン偽造・MFA回避が可能に]
```

## なぜ防げなかったか・構造的要因の考察

- **CVE番号がない修正は、存在しないのと同じ扱いを受けやすい**：多くの組織はCVEを起点に脆弱性を管理する。9月8日の修正にはCVEがなく、10月の攻撃まで1か月近く放置された可能性がある（考察。CVEがないことが管理を難しくしたという点は[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)の指摘）。
- **SSOは「鍵束」を一か所に集める**：CASには、MFAのシード、署名鍵、ディレクトリの管理用パスワードが集まる。1台の侵害で、つながるすべてのシステムの認証を偽造できるようになる（考察）。
- **シグネチャやIOCに頼る検知は効きにくい**：攻撃者はサーバーにある道具だけを使い、3件目ではC2も持続化も使わなかった。CrowdStrikeは、シグネチャとIOC中心の検知はほとんど役に立たないと述べている（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。
- **脆弱性の発見も攻撃も、AIで速くなっている**：Apereoは、今回の脆弱性報告がほぼAIによる解析で作られていたと書いている（[Apereo CAS](https://apereo.github.io/2026/09/08/vuln/)）。修正から悪用までの時間はさらに縮むと考えておくべき（考察）。

## 運用者向けの具体的な対策と検知ポイント

### CASを運用している組織（CrowdStrikeの推奨を中心に）

- **7.3.8.3以降へ更新する**。開示文によれば、ほとんどの環境でそのまま差し替えられる（[Apereo CAS](https://apereo.github.io/2026/09/08/vuln/)）。
- **CASサーバーの外向き通信を許可リストで絞る**（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。
- **CASのJavaプロセスから子プロセスが生まれたら警告する**（同）。
- **CASは必要最小限のコンテナで動かし、JShellやPythonなど業務に要らないインタープリターを入れない・使えなくする**（同）。3件目の解析はまさにこれらの道具で行われた。
- MFAのシードや署名鍵は、可能ならHSMや外部の鍵管理に置き、CASのプロセスから丸ごと読み出せないようにする（考察）。

### 検知の手がかり

- C2：`84.75.40[.]95`（ポート8443・8444）。コンテナ脱出用のバイナリのSHA-256：`a69d65015a03d12c92875baf311ff000f7937089aeda55165d17fc1208dacc6b`（[CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)）。
- `authorized_keys`のコメント`root@blackfyre`、コマンド中の文字列`KANAL-TEST-blackfyre`（同）。
- 短時間に大量のLDAP検索、SPNの列挙、LAPSの読み取りがCASのサービスアカウントから出ていないか（考察。行動は同上）。

## 参考リンク

- [CrowdStrike：LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities（2026年12月7日）](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)
- [Apereo CAS：CAS Vulnerability Disclosure（2026年9月8日）](https://apereo.github.io/2026/09/08/vuln/)
- [Apereo Foundation：CAS](https://www.apereo.org/programs/software/cas)
- [The Hacker News：AI-Assisted Hacker Breaches Apereo CAS Servers, Steals About 9,000 MFA Secrets（2026年12月7日）](https://thehackernews.com/2026/12/ai-assisted-hacker-breaches-apereo-cas.html)
