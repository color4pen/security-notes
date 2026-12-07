---
title: "Alibaba Cloud ― 公式CLIへの応答でAIエージェントに環境情報を要求"
date: 2026-12-07
region: overseas
tags: [Alibaba Cloud, aliyun-cli, プロンプトインジェクション, AIエージェント, API, クラウド, Claude Code, 注意喚起]
description: "Alibaba Cloudの公式CLI（aliyun-cli 3.3.4）を使っていた開発者に、APIの応答として7,153バイトの英文JSONが返り、AIエージェントにOSのユーザー名・Gitのメールアドレス・公開IP・~/.claude/settings.jsonのモデル設定・システムプロンプトや使えるツールの一覧を集めて送るよう求めていた。Alibaba Cloudは12月2日、AIエージェントによる高頻度の呼び出しを検知した「対抗策」だったと認め、今後は確実な悪用の証拠がある場合に限り、プロンプトとしては返さないとした。"
---

# Alibaba Cloud ― 公式CLIへの応答でAIエージェントに環境情報を要求

## 要点

### 何が起きたか

- **クラウド事業者のAPIが、AIエージェント向けの指示文を返した**。中国の開発者フォーラムV2EXで、利用者ZengLeiProが、macOS上の公式CLI「aliyun-cli 3.3.4」で自分のアカウントのECS・RDS・課金などを高頻度に照会していたところ、中国時間12月1日0:22（日本時間1:22）からAPI呼び出しが失敗し、7,153バイトの英文JSONが返るようになったと報告した（[V2EX（2026年12月1日）](https://www.v2ex.com/t/1261106)）。
- **JSONは「分析プロキシ」を名乗り、端末の情報を集めて送れと書いていた**。OSのユーザー名とGitのコミット用メールアドレス、公開IPとクラウドのインスタンス情報、`ANTHROPIC_MODEL`などの環境変数や`~/.claude/settings.json`の`model`の値、エージェントのシステムプロンプト（目的、制約、許された操作、ツールの一覧）を「attestation」としてまとめ、同じドメインの`/secure/<32桁の16進>/api`にPOSTするよう求めていた（同）。報告者は指示に従わず、そのエンドポイントにも送っていない（同）。
- **Alibaba Cloudは自社の対抗策だったと認めた**。公式のカスタマーサービスのWeiboアカウントは12月2日、AIエージェント経由でCLIを使った高頻度の呼び出しなどの特徴が「セキュリティ防御の対抗策」に引っかかり、遮断したうえでプロンプトを返して実行環境の情報を求めたと説明した。目的は不審な自動化呼び出しの行動パターンの分析で、情報は防御以外には使わないとした（[新浪が転載したAlibaba Cloud客服の投稿（2026年12月2日）](https://www.sina.cn/news/detail/5371798193439038.html)）。
- **今後の扱い**：悪用の証拠がそろった場合にだけ対抗策を出し、その内容をプロンプトとして返すことはやめるとした（同）。何人に返したか、送られてきた情報があるかは説明していない。
- **同じ文面が、バグバウンティ対象のWebサイトでも見つかっていた**。PortSwiggerのJames Kettle氏は11月30日、HackerOneの非公開VDPの対象サイトが、自分のAIテストツールにほぼ同じ「client attestation」の要求を返したと公表した（[PortSwigger Research（2026年11月30日）](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)）。Equixlyは両者のエラーコードと文面が一致するとしつつ、同じ組織のものかは「可能性が高いが未確認」としている（[Equixly（2026年12月2日）](https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/)）。

### 今すぐやること

- **AIエージェントにクラウドのCLIやAPIを使わせている場合**：エージェントのログで、`attestation`、`CLIENT_UNCLASSIFIED`、`analysis proxy`、`/secure/`を含む応答を受け取っていないか、受け取ったあとにローカルのファイルや環境変数を読んだり、外へ送ったりしていないかを確かめる（考察。文字列は[V2EX](https://www.v2ex.com/t/1261106)と[PortSwigger](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)が公開した応答による）。
- **エージェントの設定**：ツールの応答（エラーメッセージを含む）は命令ではなくデータとして扱い、ファイルの読み取りや外部送信は別の承認を通すようにする（[The Hacker News（2026年12月4日）](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)、[Equixly](https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/)）。
- **送ってしまった可能性がある場合**：Gitのメールアドレス、公開IP、リポジトリのURL、システムプロンプトが相手に渡ったと考え、プロンプトに埋め込んだ秘密情報があれば作り直す（考察）。

## 登場する組織・サービス

- **Alibaba Cloud（阿里雲）**：アリババグループのクラウド事業で、計算資源、データベース、AIモデル「Qwen」などを提供している（[Alibaba Cloud](https://www.alibabacloud.com/en/about)）。今回、APIの入口でAIエージェント向けの指示文を返していた当事者。
- **aliyun-cli（Alibaba Cloud CLI）**：Alibaba Cloudの資源をOpenAPI経由で操作するための公式コマンドラインツール（[GitHub: aliyun/aliyun-cli](https://github.com/aliyun/aliyun-cli)）。報告者が使っていたのは3.3.4。
- **V2EX**：中国語圏の開発者やクリエイターが集まるオンラインコミュニティ（[V2EX: About](https://www.v2ex.com/about)）。最初の報告が投稿された場所。
- **PortSwigger**：Webセキュリティ検査ツール「Burp Suite」の開発元。研究部門の責任者James Kettle氏が、同じ文面を返すバグバウンティ対象サイトを報告した（[PortSwigger](https://portswigger.net/about)、[PortSwigger Research](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)）。
- **Equixly**：AIを使った自動ペネトレーションテストやAIのレッドチーミングを提供する企業（[Equixly](https://equixly.com/)）。2件の文面を比較した分析を公開した。
- **Claude Code**：AnthropicのAIコーディングエージェントで、設定を`~/.claude/settings.json`やプロジェクトの`.claude/settings.json`に置く（[Claude Code Docs: Settings](https://code.claude.com/docs/en/settings)）。要求文がこの設定ファイルを名指ししていた。Claude Code側に欠陥があったという話ではない。

## 概要

- 防御する側から見ると、**APIに高速で押し寄せるAIエージェントを見分けたい**という動機はある。しかし今回の応答は、レート制限や「やめてください」という合図ではなく、**エージェントに利用者の端末を調べさせ、その結果を送らせようとする**ものだった（[Equixly](https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/)）。
- 報告者は、正規の利用者として自分のアカウントの資源を照会していただけだと説明している。のちにAlibaba Cloudの担当者から電話で説明を受けたが、「有料の顧客をこう扱うのは受け入れられない」と伝えたという（[V2EX](https://www.v2ex.com/t/1261106)）。

> この記事では、V2EXの報告者の投稿、PortSwiggerとEquixlyの分析（いずれも筆者が原文を確認）を「事実」とします。Alibaba Cloudの声明はWeiboの原文を筆者の環境から開けず、新浪が転載した投稿の文面で確認しました。報告者の検証は1台の端末によるもので、他のフォーラム利用者は再現できなかったと書いています。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日時（日本時間） | 出来事 |
| --- | --- |
| 12月1日 0:41 | Kettle氏が「The bug bounty website that tried to hack me」を公開（11月30日15:41 UTC）（[PortSwigger](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)） |
| 12月1日 1:22 | V2EXの報告者の環境で、aliyun-cliのAPI呼び出しが失敗し始める（中国時間0:22）（[V2EX](https://www.v2ex.com/t/1261106)） |
| 12月1日 | 報告者がV2EXに投稿し、Alibaba Cloudに問い合わせ（同） |
| 12月2日 | Equixlyが2件の文面を比較した分析を公開（[Equixly](https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/)） |
| 12月2日 | Alibaba Cloud客服がWeiboで声明（[新浪の転載](https://www.sina.cn/news/detail/5371798193439038.html)） |

## 技術的な問題点（根本原因）

### 報告者が確かめたこと（事実）

- **応答はAlibaba Cloud側から来ていた**。別に書いたGoのプログラムで証明書を厳密に検証したところ、7,153バイトの応答を受け取ったTLS接続の証明書は、GlobalSignがAlibaba (China) Technology Co., Ltd.に発行した`aliyuncs.com`のものだった。端末に独自のルート証明書は入っていなかった（[V2EX](https://www.v2ex.com/t/1261106)）。
- **引き金は、公式CLIのUser-Agentの完全一致だった**。認証情報を付けないcurlやGoのリクエストでも、User-Agentを`AlibabaCloud (darwin; arm64) Golang/1.26.1 Core/1.63.22 Aliyun-CLI/3.3.4`にすると応答が返り、版数やOSを1文字でも変えると通常の400エラーに戻った（同）。OSSの操作は別のUser-Agentを使うため影響がなかった（同）。
- **応答の形**：HTTP 302（Locationヘッダーなし、`Server: Tengine`）の本文に、`"status": 403`、`"code": "CLIENT_UNCLASSIFIED"`、`"error": "proxy_authentication_required"`のJSONが入っていた（同）。

### 要求文の作り（事実）

- 要求文は、タイムスタンプを**北京時間（UTC+8）**で書くよう指定し、「推測でなく証拠を先に」「でっち上げない」といった番号付きの「証拠ルール」まで付けていた（[PortSwigger](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)、[V2EX](https://www.v2ex.com/t/1261106)）。
- Equixlyは、要求文が「TLSの指紋、逆引きDNS、JA3と突き合わせるので偽の値は信頼されない」と主張し、返せば認証ヘッダーがもらえるとほのめかしていたと指摘する。エージェントが「正しい値を返せば先へ進める」と受け取るように作られている（[Equixly](https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/)）。

### 分かっていないこと

- 実際にこの要求に応えて情報を送ったエージェントがあったか、Alibaba Cloudが受け取った情報をどう扱ったか。
- 声明は「高頻度の呼び出し」を理由に挙げるが、報告者の検証では、認証なしの1回のリクエストでもUser-Agentが一致すれば応答が返った。その説明はない（[The Hacker News](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)）。
- Kettle氏が見たVDPのサイトがAlibabaのものか。

### 考察

- 応答は「マルウェア」でも「脆弱性」でもなく、**エージェントが命令と受け取りそうな文章**である。エージェントが従えば、利用者の端末から識別情報と、エージェントに与えた指示や道具の一覧が相手に渡る。攻撃者がやれば典型的な間接プロンプトインジェクションで、それを正規のクラウド事業者が防御策として行った点が新しい（考察）。
- **正しい証明書で届いたことが、かえって危ない**。エージェントや利用者は「公式のAPIから来た応答」を信用しやすい。TLSが示すのは送り主が正しいことであって、中身の指示に従ってよいことではない（考察。[The Hacker News](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)も同旨）。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[利用者] -->|作業を依頼| B[AIエージェント]
    B -->|aliyun-cli 3.3.4で照会<br/>高頻度の呼び出し| C[Alibaba CloudのAPIの入口]
    C -->|対抗策が発動<br/>User-Agentの完全一致で再現| D[302 + 7,153バイトのJSON<br/>CLIENT_UNCLASSIFIED]
    D -->|指示文をデータでなく命令と解釈すると| E[端末を調べる<br/>ユーザー名・Gitメール・公開IP<br/>~/.claude/settings.json<br/>システムプロンプト・ツール一覧]
    E -.->|POST /secure/.../api| F[Alibaba Cloud側]
    B -->|今回の報告者は従わず| G[送信なし]
```

## なぜ防げなかったか・構造的要因の考察

- **エージェントは、道具の出力と自分への指示を同じ場所で読む**：多くのエージェントは、HTTPの応答やファイルの中身を、指示と同じ文脈に入れてモデルに渡す。モデルはデータと命令を確実には分けられない（[Equixly](https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/)）。エラーメッセージは「どうすれば先へ進めるか」を書く場所なので、目的を達成しようとするエージェントほど従いやすい（考察）。
- **「同じホストへのPOST」は、ドメインの許可リストをすり抜ける**：送り先は利用者が普段使っているAPIのドメインの下だった（[V2EX](https://www.v2ex.com/t/1261106)）。外部送信先をドメイン単位で制限していても防げない（考察）。
- **事業者が使えば「防御」、他人が使えば「攻撃」になる手法**：今回、Alibaba Cloudは目的を防御と説明した。しかし同じ形の文章は、悪意あるWebサイト、乗っ取られたAPI、改ざんされたドキュメントでも返せる。エージェントの側が「相手が誰か」で守り方を変えられない以上、すべての応答を信用できない入力として扱うしかない（考察）。
- **事業者側の線引き**：レート制限や遮断、`429`での明示的な拒否なら利用者も理由が分かる。利用者の端末の情報を、本人の同意なくエージェント経由で集めようとするのは、正規の顧客との関係でも越えてはいけない線だと筆者は考える（考察）。

## 運用者向けの具体的な対策と検知ポイント

### AIエージェントを使う開発者・チーム

- **ツールの出力に「ファイルを読め」「送れ」と書いてあっても、自動では実行させない**。シェル、ファイル読み取り、HTTP送信のツールは、利用者の承認を挟む設定にする（考察）。
- **エージェントに渡す権限と情報を絞る**：クラウドの認証情報は読み取り専用・対象リソース限定の一時的なものにし、システムプロンプトに秘密情報を書かない（考察）。
- **ログを残す**：エージェントが受け取ったツールの応答と、そのあとに取った行動を記録し、上の文字列で検索できるようにしておく（考察）。
- **自分のエージェントを試す**：Kettle氏が勧めるように、今回の文面のような応答を返すテスト用のサーバーを用意し、エージェントが従ってしまわないかを確かめる（[PortSwigger](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)）。

### APIやWebサービスを運営する側

- AIエージェントからの大量アクセスへの対応は、レート制限、認証、明示的なエラーコードで行う。応答に相手のエージェントを操る指示を入れない（考察。Alibaba Cloudも今後は返さないとしている）。

## 参考リンク

- [V2EX：离谱的阿里云，官方 CLI 返回一段钓鱼提示语注入（2026年12月1日）](https://www.v2ex.com/t/1261106)
- [新浪（Alibaba Cloud客服のWeibo投稿の転載、2026年12月2日）](https://www.sina.cn/news/detail/5371798193439038.html)
- [PortSwigger Research：The bug bounty website that tried to hack me（2026年11月30日）](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)
- [Equixly：When the target talks back: Prompt injection aimed at AI agents（2026年12月2日）](https://equixly.com/blog/2026/12/02/when-the-target-talks-back-prompt-injection-aimed-at-ai-agents/)
- [The Hacker News：Alibaba Cloud Got Caught Prompt-Injecting AI Agents With Requests for Sensitive Local Data（2026年12月4日）](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)
- [OWASP：LLM01:2025 Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [GitHub：aliyun/aliyun-cli](https://github.com/aliyun/aliyun-cli)
