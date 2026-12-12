---
title: "GitHub ― 汚染されたVS Code拡張から内部リポジトリが流出"
date: 2026-12-12
region: overseas
tags: [GitHub, 不正アクセス, 情報漏えい, サプライチェーン, 開発者狙い, 認証情報, アクセストークン, GitHub Actions, 秘密情報管理, Nx Console]
description: "GitHubは12月10日、5月の侵害の最終報告を公表した。社員の端末で自動更新された拡張機能「Nx Console」v18.95.0がGitHub CLIのトークンを盗み、攻撃者は内部リポジトリ約4,300件を複製し、11件のリポジトリでActionsを動かして秘密情報を抜き出した。社内リポジトリに含まれていた一部の顧客情報について、該当する企業顧客に通知した。"
---

# GitHub ― 汚染されたVS Code拡張から内部リポジトリが流出

## 要点

### 何が起きたか

- **入口は、社員の端末で自動更新されたエディタの拡張機能だった**。2026年5月18日、VS Code拡張「Nx Console」の不正な版（v18.95.0）が、GitHub社員のノートPCからGitHub CLIのOAuthトークンを盗み、攻撃者のサーバーに送った（[GitHub（2026年12月10日）](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。
- **内部リポジトリ約4,300件が複製された**。5月時点の発表（約3,800件）から、追加の調査で増えた。攻撃者はさらに、11件の内部リポジトリでGitHub Actionsのワークフローを勝手に動かし、そのワークフローが使える秘密情報を抜き出した（同）。
- **顧客のリポジトリには触れていないが、社内リポジトリに顧客の情報があった**。GitHubは、顧客のエンタープライズや組織、リポジトリのデータに攻撃者がアクセスした証拠はないとする。一方で、外部の調査会社の確認により、社内リポジトリに顧客から受け取った運用・管理上の情報（一部は氏名や業務用の連絡先）が含まれていたことが分かり、12月10日に該当する企業顧客へ直接通知した（同）。
- **GitHub Enterprise Server（GHES）の更新パッケージ署名鍵も、複製されたリポジトリに入っていた**。GitHubはこの鍵を5月に予定外で入れ替えている（同）。

### 影響を受ける範囲

- 通知を受けた企業顧客（社内リポジトリに顧客の情報があった組織）（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。
- GHESの管理者：署名鍵の入れ替えに伴い、インスタンス側のGPG公開鍵を入れ替えないと、今後のバージョンアップが検証で失敗する（[GitHub（2026年5月26日更新）](https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/)）。
- Nx Console v18.95.0を入れた開発者：その端末にあった認証情報はすべて漏れたものとして扱う必要がある（[Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem)）。

### 今すぐやること

- **GitHubから通知を受けた組織は、通知の指示に従う**。GitHubは、セキュリティ担当の連絡先に連絡がなければ、自組織に関する顧客情報は見つかっていないとしている（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。
- **GHESの管理者は、5月26日の手順でGPG公開鍵の入れ替えを済ませたか確認する**（[GitHub](https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/)）。
- **Nx Console v18.95.0が一度も入っていないことを確かめる**。入っていたら、Nxのアドバイザリに従い、その端末にあった認証情報をすべて入れ替える（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)、[Nx GHSA-c9j4-9m59-847w](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)）。

## 登場する組織・サービス

- **GitHub**：ソフトウェアの開発・共有・公開をまとめて行う開発者向けプラットフォーム（[GitHub](https://github.com/about)）。今回は、GitHub自身の社内リポジトリと社内の認証情報が狙われた。
- **GitHub Actions**：GitHub上で、テストや公開などの作業を自動で動かす仕組み。リポジトリや組織に登録した秘密情報をワークフローに渡せるため、今回の秘密情報の抜き出しに使われた（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。
- **Nx／Nx Console**：Nxは、複数のプロジェクトを1つのリポジトリで管理する「モノレポ」のビルドやテストを速くする開発ツール（[Nx](https://nx.dev/)）。Nx ConsoleはそのVS Code向け拡張で、5月18日に不正な版がVisual Studio MarketplaceとOpen VSXに公開された（[Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem)）。
- **TeamPCP**：オープンソースのソフトや開発者向け基盤へのサプライチェーン攻撃で知られる犯罪グループ。GitHubが5月に侵害を公表する前日、GitHubのソースコードと約4,000件の非公開リポジトリを持っていると犯罪フォーラムで主張し、売りに出した（[BleepingComputer](https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/)）。GitHub自身は攻撃者を特定していない（同）。

## 概要

- 今回の発表は、5月に公表した侵害の「調査完了の報告」で、根本原因、影響、再発防止策をまとめたもの。複製されたデータが大きく、外部の調査会社に全量を確認させたために時間がかかった、とGitHubは説明している（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。
- GitHubは5月23日の時点で封じ込めたとしており、今後新たな影響が見つかる見込みはないとしている（同）。
- Nx Console側の侵害は、さらに上流の「TanStack」のnpmパッケージ汚染から始まっていた。Nxの貢献者の開発環境が汚染されたパッケージを取り込み、5月11日にその人のGitHub CLIトークンが盗まれ、それを使って不正な拡張が公開された（[Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem)）。

> この記事では、GitHubとNxの公式の報告（いずれも筆者が原文を確認）を「事実」とします。TeamPCPの関与は同グループの主張と報道によるもので、GitHubは認めていません。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日時（日本時間） | 出来事 |
| --- | --- |
| 5月11日 | Nxの貢献者の開発環境で、TanStack経由の汚染パッケージがGitHub CLIトークンを盗む（[Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem)） |
| 5月18日 21:30 | 不正なNx Console v18.95.0がVisual Studio Marketplaceに公開される。Marketplace版は約18分、Open VSX版は約36分で取り下げ（[Nx GHSA-c9j4-9m59-847w](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)） |
| 5月19日 0:21ごろ | 自動更新された拡張が、GitHub社員のGitHub CLIトークンを盗む。数分のうちに内部リポジトリへワークフローが追加され、秘密情報を出力したあと実行記録が消される（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)） |
| 5月19日 1:45 | ワークフロー実行記録の削除と、リポジトリの一括ダウンロードの組み合わせを自動検知が捉える（同） |
| 5月19日 1:48〜2:47 | 内部の非公開リポジトリ3,566件がアーカイブとしてダウンロードされる。盗んだボットの認証情報での複製を含め、計約4,300件に（同） |
| 5月19日 4:57〜7:55 | ボットの認証情報で秘密情報の抜き出しを続ける。4:58に最初のトークンが失効される（同） |
| 5月20〜21日 | 漏れた社内自動化用のトークンやSlackボットのトークンで、社内APIとSlackから秘密情報を探す。仕掛けておいたおとりのトークンが警報を出す（同） |
| 5月21日 3:57〜12:13 | 危険度の高い認証情報の入れ替えのため、本番へのデプロイを約8時間止める（同） |
| 5月23日 | GHESの署名鍵の入れ替えを開始。封じ込めを確認（同） |
| 12月10日（米国時間） | 最終報告を公表し、該当する企業顧客に通知（同） |

## 技術的な問題点（根本原因）

### 事実

- **開発ツールは開発者と同じ権限で動く**。Nx Consoleの不正な版は、拡張の起動時に動き、端末にある認証情報を集めて外部に送った（[Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem)）。GitHub社員の端末では、拡張が自動で不正な版に更新された（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。
- **盗まれたのは、リポジトリに書き込めるCLIのトークン**。攻撃者はこれで内部リポジトリにワークフローを追加し、そのリポジトリと組織の秘密情報をログに出させ、実行記録を消した。そこで得たボットの認証情報で、さらに別のリポジトリへ広げた（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。
- **社内リポジトリに、守るべき物が混ざっていた**。GHESの更新パッケージに署名する秘密鍵、ロードバランサーやキャッシュの設定、顧客から受け取った運用・管理上の情報が入っていた（同）。
- **Slackアプリのトークンは「再インストール」では変わらない**。GitHubは、Slackアプリを無効にしたり設定画面で再インストールしたりしてもOAuthトークンは変わらず、入れ替えるにはワークスペースから完全にアンインストールして入れ直す必要があったと共有している（同）。
- **上流でも、防御の設定が黙って無視されていた**。Nx側の貢献者のプロジェクトは、公開から日の浅いパッケージを入れない設定をしていたが、使っていたpnpmが古くその設定項目を知らなかったため、警告もなく無視された。汚染された版は公開から77分しかたっていなかった（[Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem)）。

### 考察

- 1本の拡張から、①開発者のトークン、②CIの秘密情報、③ボットやSlackのトークン、と権限が連鎖した。どの段も「正規の認証情報で正規の機能を使う」動きで、侵入というより**権限の乗り継ぎ**に近い（考察）。
- CIの実行記録は消されたが、ワークフローに渡された秘密情報は監査ログに記録されており、どの秘密が漏れたかを正確に特定できた、とGitHubは書いている（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。**消せる記録と消せない記録を分けておく**ことが、調査の範囲を決めた（考察）。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[TanStackのnpmパッケージ汚染] --> B[Nx貢献者のGitHub CLIトークンを窃取<br/>5月11日]
    B --> C[不正なNx Console v18.95.0を<br/>マーケットプレイスに公開]
    C -->|自動更新| D[GitHub社員の端末<br/>GitHub CLIトークンを窃取]
    D --> E[内部リポジトリにワークフローを追加<br/>秘密情報を出力し実行記録を削除]
    E --> F[ボットの認証情報を取得<br/>11リポジトリに拡大]
    D --> G[内部リポジトリ約4,300件を複製<br/>GHES署名鍵・顧客の運用情報を含む]
    F --> H[社内APIとSlackで秘密情報を探索]
    H -.->|おとりのトークンが警報| I[検知・失効]
```

## なぜ防げなかったか・構造的要因の考察

- **拡張機能の自動更新は、確認なしで新しいコードを動かす仕組みでもある**：Marketplaceへの不正な版は、署名やマニフェストの確認、基本的なマルウェア検査を通っていた（[Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem)）。配布側の検査に頼るだけでは、正規の公開者の権限で出された不正な版は止められない（考察）。
- **開発者のCLIトークンの権限が広すぎた**：ローカルのCLIトークン1本で、ワークフローの追加から数千件のリポジトリの取得までできた（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。開発者の利便性と、トークンが盗まれたときの影響範囲がそのまま比例していた（考察）。
- **リポジトリは「コードだけの置き場」ではなかった**：署名鍵や顧客の情報までリポジトリに入っていたため、ソースコードの流出がそのまま鍵と顧客情報の流出になった。GitHubも社内リポジトリに置く情報の分類と見直しを広げるとしている（同）。
- **検知は約85分後で、全体の中では速かった**：それでも一括ダウンロードは検知とほぼ同時に始まり、1時間ほどで終わっている（同）。トークンの異常な使い方を見つけたら自動で失効させる仕組みを作る、というGitHubの対策はこの差を埋めるもの（考察）。

## 運用者向けの具体的な対策と検知ポイント

### GitHubが進めている対策（自組織にも当てはめられるもの）

- 社員の端末のVS Code拡張に許可リストを設け、自動更新を管理する（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。
- 新しい場所からの一括クローンなど、異常な動きをしたトークンを自動で失効させる（同）。
- GitHub Actionsの実行記録を、削除で消せないようにする（同）。
- 外部のActionsは、コミットのハッシュ（SHA）で固定する。GitHubは約1,950の社内リポジトリでこれを方針として強制している（同）。
- 社内のSlackアプリを信頼できるネットワークからしか使えないようにし、盗まれたボットのトークンをよそで使えなくする（同）。

### 開発組織として

- **開発ツールや拡張機能を、コードの依存関係と同じく供給網の一部として扱う**（[GitHub](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)）。
- **パッケージの「公開後の待機期間」の設定が、実際に使っているツールのバージョンで効いているか確かめる**。Nxは、pnpmを10.16以上に固定し、それ未満ならCIを失敗させる検査を足すよう勧めている（[Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem)）。
- **公開用のワークフローには承認を必須にする**。Nxは、公開用ワークフローにデプロイ保護ルールを付けて承認を必須にし、npmの公開はOIDCの信頼された公開に移したとしている（[Nx](https://nx.dev/blog/nx-console-v18-95-0-postmortem)）。
- 監査ログで、ワークフロー実行記録の削除、短時間の大量のアーカイブ取得、ふだん使われないボットのトークンの利用を見張る（考察。検知の組み合わせはGitHubの事例による）。
- 秘密鍵や顧客の情報をリポジトリに置かない。置かざるを得ないなら、置き場所を分けて権限を絞る（考察）。

## 参考リンク

- [GitHub：Update on the May 2026 GitHub security incident（2026年12月10日）](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)
- [GitHub：Investigation update: GitHub Enterprise Server signing key rotation](https://github.blog/security/investigating-unauthorized-access-to-githubs-internal-repositories/)
- [Nx：Postmortem: Nx Console v18.95.0 supply-chain compromise](https://nx.dev/blog/nx-console-v18-95-0-postmortem)
- [Nx：GHSA-c9j4-9m59-847w Compromised Nx Console version 18.95.0](https://github.com/nrwl/nx-console/security/advisories/GHSA-c9j4-9m59-847w)
- [BleepingComputer：GitHub says hackers breached 4,300 internal repos in May incident（2026年12月11日）](https://www.bleepingcomputer.com/news/security/github-says-hackers-breached-4-300-internal-repos-in-may-incident/)
- [The Hacker News：GitHub Confirms Enterprise Customer Data Exposure in Breach of About 4,300 Internal Repositories（2026年12月11日）](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)
