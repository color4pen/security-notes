---
title: "React2Keys ― React2Shellを突いてサーバーの秘密情報を集める攻撃作戦"
date: 2026-12-01
region: overseas
tags: [React2Keys, CVE-2025-55182, 既知の脆弱性, RCE, APIキー, AI, 悪用確認, 情報漏えい]
description: "CloudSEKは、Next.jsなどの未修正のサーバーをReact2Shell（CVE-2025-55182）で乗っ取り、環境変数や.envからクラウド・AI・DB・決済・暗号資産の鍵を集める作戦「React2Keys」を報告した。11月9〜19日の10日間で約400組織・1万9,000超のホストから5万件超の認証情報が盗まれ、作業はAIの助けで自動化され、盗んだClaude CodeのトークンやクラウドのキーはAIの利用や次の攻撃に回されていたという。"
---

# React2Keys ― React2Shellを突いてサーバーの秘密情報を集める攻撃作戦

## 要点

### 影響を受けるもの

- **React Server Componentsを使うWebアプリ（Next.jsなど）を、修正版にしないまま公開しているサーバー**。CloudSEKは、React2Shell（CVE-2025-55182）を使って認証なしでサーバー上のコードを実行し、秘密情報を集める作戦を「React2Keys」と名づけて2026年11月30日に報告した（[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)）。
- 被害は**400を超える組織**のCI/CD・クラウド・AIの基盤に及び、数十の国・TLDにまたがる。業種や地域を絞った攻撃ではないとしている（同）。
- 報道によると、作戦の期間は**11月9日〜19日の10日間**で、**1万9,000を超えるホストから5万件を超える認証情報**が盗まれた（CloudSEKの報告を伝えた[BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)、[CNBC TV18](https://www.cnbctv18.com/technology/hackers-steal-more-than-50000-digital-keys-in-10-days-india-second-most-affected-20044601.htm)）。内訳はアプリのキー20,636件、認証情報9,581件、DBの認証情報7,778件、クラウドの認証情報7,777件、AIの認証情報2,989件、決済の認証情報2,091件など（[CNBC TV18](https://www.cnbctv18.com/technology/hackers-steal-more-than-50000-digital-keys-in-10-days-india-second-most-affected-20044601.htm)）。
- 影響を受けるReactのパッケージは react-server-dom-webpack／-parcel／-turbopack の19.0、19.1.0、19.1.1、19.2.0（[React: Critical Security Vulnerability in React Server Components](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)）。
- CloudSEKは、同じ道具がOdoo（CVE-2026-25137）やWordPress（CVE-2026-63030、CVE-2026-60137）を狙うモードも持っていたと報告している（[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)）。

### 今すぐやること

- **CloudSEKの確認ツールで、自社のドメインや業務用メールアドレスが被害に含まれていないか調べる**（[CloudSEK React2Keys Exposure Monitor](https://exposure.cloudsek.com/react2keys)）。
- **Reactのパッケージを19.0.1／19.1.2／19.2.1以降に、Next.jsをそれぞれの系列の修正版（例：15.5.10、16.0.11、16.1.5）に上げる**（[React](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)）。
- **修正だけでは足りない。動いていたサーバーの秘密情報はすべて漏れた前提で作り直す**：クラウドのキー、AIサービスのキー、DB、レジストラ、決済、メッセージングのトークン、シークレット管理サービスへの接続用の認証情報まで（[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)）。
- **authorized_keysに知らないSSH鍵が足されていないか調べる**。攻撃者は自分のSSH公開鍵（コメント「bluelocale-foothold」）を置いて居座っていた。CloudSEKは検知用のSigmaルールに鍵の値を載せている（同）。
- **クラウドとAIの利用履歴を見る**：CloudTrailなどの監査ログで、見覚えのないIAMユーザー、Bedrockのモデルアクセスの変更、予定外のインスタンスやLambdaの作成、AIサービスの急な利用増を確かめる（同）。

## 登場する組織・サービス

- **CloudSEK**：インド発のサイバーセキュリティ企業で、デジタルリスクの監視（XVigil）や攻撃対象領域の監視（BeVigil）などの製品と脅威インテリジェンスを提供している（[CloudSEK: About Us](https://www.cloudsek.com/about-us)）。今回、攻撃者の基盤に入り込んで作戦の全体を調べ、報告した。
- **React Server Components／React2Shell（CVE-2025-55182）**：React Server Componentsは、Reactのコンポーネントをサーバー側で動かす仕組み。2025年12月3日に公表されたCVE-2025-55182は、サーバーに届いたデータの解釈の欠陥で、認証なしにサーバー上でコードを実行できる（CVSS 10.0）（[React](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)）。「React2Shell」はこの脆弱性の通称。
- **Next.js**：Reactでサーバー側の処理も書けるWebフレームワーク。Reactのアドバイザリで、脆弱なパッケージを含む影響を受けるフレームワークとして最初に挙げられている（同）。
- **React2Keys**：CloudSEKがこの作戦につけた名前。目的が「鍵（Keys）を盗み、確かめ、順位をつけてため込むこと」であることから名づけた（[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)）。攻撃者の素性は公表されていない。

## 概要

- CloudSEKは攻撃者とその基盤に接触し、190万行の持ち出しログ、被害者ごとの結果フォルダ、90万を超えるファイルからなる道具一式、スキャンの台帳を手に入れ、標的探しから盗んだ鍵の選別まで、作戦の流れ全体を描き出した（[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)）。
- CloudSEKによると、作戦はほぼ全自動で、各段階にAIの助けが使われている（同）。
- 国別では、ブラジル（22.9%）、インド（18.4%）が多く、ドイツ、ロシア、フランスなども含まれる（[CNBC TV18](https://www.cnbctv18.com/technology/hackers-steal-more-than-50000-digital-keys-in-10-days-india-second-most-affected-20044601.htm)、[CloudSEK Exposure Monitor](https://exposure.cloudsek.com/react2keys)）。

> この記事では、CloudSEKの報告（2026年11月30日）を「事実」とします。作戦の期間と件数は報告の図表に載っているもので、本文はそれを伝えたBleepingComputerとCNBC TV18を出典にします。CloudSEKが攻撃者の基盤から得た資料に基づく分析で、ほかの組織による独自の確認は見当たりません。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日付 | 出来事 |
| --- | --- |
| 2025年12月3日 | ReactがCVE-2025-55182を公表し、19.0.1・19.1.2・19.2.1で修正（[React](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)） |
| 2025年12月以降 | 公表から数時間で中国系の攻撃者が悪用を始め、その後もランサムウェア、ボットネット、クリプトマイニング、自動化された認証情報の窃取に使われてきた（[BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)） |
| 2026年11月9日〜19日 | React2Keysの作戦が動いた10日間（CloudSEKの報告を伝えた同） |
| 2026年11月24日 | CloudSEKが攻撃者のSSH鍵を検知するSigmaルールを作成（ルールの日付：[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)） |
| 2026年11月30日 | CloudSEKが報告を公開し、確認ツールを公開（同） |

## 技術的な問題点（何が使われたか）

### 標的探し（事実：[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)）

- 攻撃者は、**6つの公開の証明書透明性（CT）ログ（運営はGoogle、Cloudflare、DigiCert、Sectigo）を3分ごとに見張り**、新しく発行されたTLS証明書のドメインを標的の候補にしていた。証明書を取ってから数分でスキャンの対象になりうる。
- ドメインを重複なく並べ、すでに乗っ取ったサーバーのネットワークからNext.jsかどうかを判定する。通るのは約3%。
- Cloudflareに攻撃を止められた場合に備え、失敗した応答からCloudflareの背後にある元のサーバーを探す仕組みも持っていた。

### 侵入（事実：同）

- Server Actionに届くどこかのURLへ、細工したデータを入れたPOSTを認証なしで1回送るだけで、Node.jsのプロセスの中で攻撃者のJavaScriptが動く（プロトタイプ汚染を使う）。
- 実行結果は、Next.jsの本番用のエラー処理が返すエラーの「digest」欄に入って戻ってくる。アプリ自身のエラー処理が持ち出しの通り道になっていた。
- 認証用のミドルウェアでリダイレクトされるアプリでも、リダイレクト先に同じデータを送り直すため、修正済みと誤って判断されない。

### サーバー内での収集と横展開（事実：同）

- 実行環境（Kubernetesのポッド、Lambda、ECS Fargate、PM2など）を見分け、すべての環境変数を秘密情報らしいパターンと照らし合わせ、.envファイル、クラウドの認証情報ファイル、SSH鍵、Kubernetesのサービスアカウントのトークンを読む。
- **静的なキーがなくても**、AWSではコンテナのメタデータやEKS Pod Identityから一時的な認証情報を取り、Azureではマネージドアイデンティティのトークンを取る。GCPでは盗んだサービスアカウントのキーでOAuthトークンを作る。
- DBのドライバーをその場で入れて被害者自身のPostgreSQL・Redis・MongoDBに接続し、Gitのリポジトリを履歴ごと持ち出す。盗んだGitHubのトークンで組織全体をコード検索し、AnthropicのキーやAWSの秘密、秘密鍵などを探す。
- ある被害者では、環境にあったシークレット管理サービス（Infisical）の接続用の認証情報から、保管されていた秘密情報をすべて引き出した。
- 攻撃者のSSH公開鍵をauthorized_keysに足して居座る。脆弱性を直しても、このアクセスは消えない。

### 盗んだ鍵の選別と再投資（事実：同）

- 盗んだ秘密情報は金銭的な価値の見積もりで順位をつけ、優先順に実際に使えるかを確かめる。残高のないAIのキーも捨てずに記録する。暗号資産の取引所11社のキーは、取引や出金ができるかで分ける。
- 確かめるのにもAIのサービスを使った：盗んだOpenRouterのキーをClaudeの4つのモデルで試す、Azure AI Foundry上のClaudeを試す、OpenAI Codexで被害者のネットワークの中からキーを試す、Gemini APIで試す、など。盗んだ**Claude CodeのOAuthトークン**は更新して、被害者の契約でAIを使っていた。
- 盗んだAWSの認証情報でBedrockの利用申請フォームを送り、制限されたClaudeのモデルを使えるようにするスクリプトもあった。
- 盗んだクラウドのトークンでHetznerのサーバーやAWS Lambdaのスキャン用の作業機を作り、次の攻撃に回していた。攻撃者が使っていたTelegramのボットのトークン9本のうち8本は、被害者から盗んだものだった。
- 道具の一部はAIエージェントの仕組みの「.hermes/skills」というパスを読み込んでいて、AIエージェントの枠組みが使われていることがうかがえる、とCloudSEKは書いている。

### 考察

- **新しいのは脆弱性ではなく、規模と速さ**：React2Shellは1年近く前に公表され、修正もある。それでも、CTログで「今日立ち上がったばかりのサイト」を数分で見つけて試す仕組みにかかると、古い雛形や依存関係のまま公開したサイトは公開直後から狙われる。
- **AIの鍵は「すぐお金になる」**：AIサービスのキーやClaude Codeのトークンは、盗んだその場で使え、請求は被害者に行く。攻撃者がAIのキーを優先して確かめ、残高まで記録しているのは、AIの鍵が売り物・使い道として価値を持つようになったことを示している（CloudSEKの報告に基づく考察）。
- **「静的なキーを置いていないから安全」ではない**：メタデータやPod Identityから一時的な認証情報が取れるため、アプリの実行ロールに広い権限があれば、キーを置いていなくても同じことが起きる。

## 攻撃・侵入経路

CloudSEKの報告に基づく流れ。

```mermaid
flowchart TD
    A[攻撃者の自動化された道具<br/>AIの助けを使う] -->|① CTログを3分ごとに監視| B[新しく証明書を取ったドメイン]
    B -->|② Next.jsかどうかを判定<br/>約3%が通る| C[未修正のNext.jsなどのサーバー]
    C -->|③ React2Shell<br/>認証なしのPOST1回| D[Node.jsプロセスでコード実行]
    D -->|④ 環境変数・.env・SSH鍵<br/>K8sトークンを収集| E[秘密情報]
    D -->|⑤ メタデータ・Pod Identity<br/>マネージドID| F[クラウドの一時認証情報]
    E --> G[DB・Git・GitHubの組織<br/>シークレット管理サービスへ横展開]
    D -->|⑥ authorized_keysに鍵を追加| H[修正後も残る裏口]
    E --> I[価値で順位づけ・有効性を確認<br/>AIサービスで試す]
    F --> I
    I -->|⑦ 再投資| J[被害者のクラウドで<br/>スキャン用の作業機を作る]
    J --> A
```

## なぜ防げなかったか・構造的要因の考察

- **アプリのプロセスが「すべての鍵」を持っている**：環境変数や.envに、そのアプリが使うあらゆる秘密が入っている構成では、アプリの中でコードを1回実行されるだけで、クラウド・DB・決済・AIの鍵がまとめて出ていく。シークレット管理サービスを使っていても、接続用の認証情報がアプリから読めるなら同じこと（CloudSEKも「秘密を一か所に集めても、その鍵がアプリから読めれば守れなかった」と指摘している）。
- **公開直後のサイトの依存関係**：CTログからの標的探しは、新しく作ったサイトほど早く狙われることを意味する。テンプレートや古いロックファイルから作ったプロジェクトが、修正前のReact／Next.jsのまま公開されると、公開した日に見つかる（考察）。
- **修正しても終わらない**：鍵の作り直しと裏口の削除をしない限り、脆弱性を直した後も攻撃者のアクセスは続く。React2Shellのように悪用が長く続く脆弱性では、「直したか」だけでなく「その前に入られていないか」を確かめる必要がある（考察）。

## 運用者向けの具体的な対策と検知ポイント

### Next.jsなどReact Server Componentsを使うサービス

- 依存関係を確認する：`npm ls react-server-dom-webpack react-server-dom-parcel react-server-dom-turbopack next` などで、脆弱な版（19.0、19.1.0、19.1.1、19.2.0）が残っていないか見る。Next.jsは使っている系列の修正版へ（[React](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)）。
- 2025年12月以降、修正前の版で公開していた期間があれば、その間に入られた前提で、サーバーにあった秘密情報をすべて作り直す（[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)）。
- 全ホストのauthorized_keysを調べ、CloudSEKのSigmaルールにある鍵（コメント「bluelocale-foothold」）や見覚えのない鍵を消す。cronとSSHのログイン履歴も見る（同）。
- Webサーバーのログで、Server Actionへの異常なmultipartのPOSTと、それに続く500エラーの多発を探す（考察）。

### クラウドとAIの鍵の扱い（今回の教訓として。CloudSEKの勧めを含む）

- アプリはrootで動かさず、アプリごとに秘密情報を分け、同じホストに複数のアプリを載せない（[CloudSEK](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)）。
- Kubernetesのサービスアカウント、EKS Pod Identity／IRSAのロール、Azureのマネージドアイデンティティの利用状況を見直し、IAMロールの権限を絞る（同）。
- CloudTrailなどで、新しいIAMユーザー、Bedrockのモデルアクセスの変更、予定外のインスタンスやLambdaの作成を監視する。AIサービスは利用上限と請求のアラートを設定する（同。上限の設定は考察）。
- 本番の秘密情報を環境変数に直接置かず、必要なときに短時間だけ有効な認証情報を取る仕組みに寄せる（考察）。

## 参考リンク

- [CloudSEK: React2Keys: AI-Powered React2Shell Campaign Steals 50,000+ AI, Cloud, Database, Payment, Registrar, and Crypto Keys from 19K+ Victims（2026年11月30日）](https://www.cloudsek.com/blog/react2keys-react2shell-ai-powered-credential-theft)
- [CloudSEK: React2Keys — Exposure Monitor](https://exposure.cloudsek.com/react2keys)
- [CloudSEK: About Us](https://www.cloudsek.com/about-us)
- [React: Critical Security Vulnerability in React Server Components（2025年12月3日、2026年1月26日更新）](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)
- [BleepingComputer: AI-powered React2Keys campaign steals secrets from 400 organizations（2026年11月30日）](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/)
- [CNBC TV18: Hackers steal more than 50,000 digital keys in 10 days, India second most affected（2026年11月30日）](https://www.cnbctv18.com/technology/hackers-steal-more-than-50000-digital-keys-in-10-days-india-second-most-affected-20044601.htm)
- [Dark Reading: 'React2Keys' Campaign Plunders Org Credentials via React2Shell](https://www.darkreading.com/application-security/react2keys-campaign-credentials-react2shell)
