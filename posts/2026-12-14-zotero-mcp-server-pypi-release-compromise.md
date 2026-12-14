---
title: "Zotero MCP ― 保守者のアカウントから不正な版がPyPIに公開"
date: 2026-12-14
region: overseas
tags: [Zotero MCP, サプライチェーン, PyPI, マルウェア, 不正アクセス, GitHub Actions, AIエージェント, 認証情報]
description: "Zotero（文献管理ソフト）をAIアシスタントにつなぐMCPサーバー「zotero-mcp-server」の0.18.1が、保守者のGitHubアカウントから本人の知らないうちに作られ、正規のリリース用ワークフローでPyPIとMCP Registryに公開された。MCPクライアントがサーバーを起動すると、隠されたダウンローダーがWindows・macOS向けのマルウェアを取得して実行する。GHCRのコンテナイメージにも同じ仕掛けが入った。PyPIの来歴証明（Trusted Publishing）は正しく付いていた。"
---

# Zotero MCP ― 保守者のアカウントから不正な版がPyPIに公開

## 要点

### 何が起きたか

- **正規の公開経路から、不正な版が出た**。2つの不正なコミットとタグ `v0.18.1` が保守者のGitHubアカウントから本人の知らないうちにpushされ、プロジェクト自身のリリース用ワークフローがPyPIとMCP Registryに公開した（[保守者の確認（GitHub Issue #955、2026年12月11日）](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)、[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。保守者はアカウントの認証情報が盗まれたとみている（同）。
- **インストールではなく「起動」で動く**。CLIの `main()` に隠れた処理が加えられ、MCPクライアントがサーバーを起動したときなどに、WindowsとmacOS向けのマルウェアを取ってきて実行する（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)、[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。
- **テストやサンドボックスでは動かないように作られていた**。pytestの実行中や設定ファイルがない環境では何もしないため、プロジェクトのテストも通った（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。
- **PyPIの来歴証明は「本物」だった**。Trusted Publishingの証明は、そのパッケージがプロジェクトのワークフローから出たことを示すだけで、中身が安全かは示さない（[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。
- **解析した環境では、どちらのマルウェアも最後まで動かなかった**。Windows版は自分の容量チェックで止まり、macOS版は接続先の名前が解決できなかった。ただし安全という意味ではない（[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。

### 影響バージョン

- **PyPIの `zotero-mcp-server` 0.18.1**。0.18.0が最後の正規版（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)）。PyPIでは0.18.1が隔離された（[GitHub Issue #955](https://github.com/54yyyu/zotero-mcp/issues/955)）。
- **GHCRのコンテナイメージ `ghcr.io/54yyyu/zotero-mcp`** の、不正なコミットから作られたタグ（`:0.18.1`、`:0.18.2`、`:0.18`。一時期は `:latest` と `:main` も）。`-core`、`-all` の派生も含む（同）。Linuxコンテナ内ではダウンローダーは動かないが、イメージにはマルウェアのファイルが入っている（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。
- **gitの `main` やタグから入れた場合**：2026年12月10日16時30分〜17時20分（UTC）ごろ（日本時間11日1時30分〜2時20分ごろ）に入れたもの（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)）。
- ダウンローダーが動くのは**WindowsとmacOSだけ**で、Linuxには実行の分岐がない（[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。

### 今すぐやること

- **痕跡を確かめる**。macOS：`$TMPDIR/mp/`（通常は `/var/folders/...` の下）か `/tmp/mp/` に `MyApp.app`、`~/.cache/zotero-mcp/.r`。Windows：`%TEMP%\mp\rich-cf-2.exe`（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)）。
- **1つでもあれば、その端末は侵害されたものとして扱う**。プロセスを止めてネットワークから外し、**別の安全な端末から**すべての認証情報とトークンを替え、できれば再インストールする。ファイルを消すだけでは足りない（同）。
  - 替える対象の例：ZoteroのAPIキー、MCPクライアントの設定にあるAIサービスのキー、ブラウザのセッションと保存パスワード、SSH鍵、クラウドCLIのトークン、パスワードマネージャー、暗号資産ウォレット（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。
- **どの場合も** `pip uninstall zotero-mcp-server` のあと `zotero-mcp-server==0.18.0` を入れる。`uvx`、`pipx`、`uv tool` で入れたものとキャッシュも確認する（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)）。
- **コンテナは上記のタグを使わない**（同）。

## 登場する組織・サービス

- **Zotero**：研究資料を集め、整理し、注釈を付け、引用し、共有するための無料の文献管理ソフト。Mac、Windows、Linux、iOSで使える（[Zotero](https://www.zotero.org/)）。Zotero自体が侵害されたわけではない。
- **Zotero MCP（zotero-mcp-server）**：Zoteroの文献ライブラリを、ClaudeなどのAIアシスタントにModel Context Protocol（MCP）でつなぐコミュニティのプロジェクト。論文について話したり、要約や引用の分析をさせたりできる（[54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp)）。PyPIで週に1万回以上ダウンロードされている（[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。今回の被害を受けたプロジェクト。
- **MCP Registry**：一般に公開されているMCPサーバーの情報を集める、公式の集中型のメタデータの登録所。現在はプレビュー版（[Model Context Protocol](https://modelcontextprotocol.io/registry/about)）。不正な0.18.1も登録され、のちに削除された（[GitHub Issue #955](https://github.com/54yyyu/zotero-mcp/issues/955)）。
- **Socket**：オープンソースのパッケージに紛れた不正なパッケージを、コードに入る前に止める製品を提供する企業（[Socket](https://socket.dev/)）。今回のマルウェアを動的・静的に解析した。
- **SafeDep**：開発者の端末、コードリポジトリ、CI/CD、AIコーディングエージェントなど、外部のコードが入るところを守る製品を提供する企業（[SafeDep](https://safedep.io/)）。今回の侵害を解析し、Issueで報告された分析の出典になっている（[GitHub Issue #955](https://github.com/54yyyu/zotero-mcp/issues/955)）。

## 概要

- 不正なコミットはタグ `v0.18.1` だけが指し、`main` には入っていなかった。タグのpushをきっかけに正規のワークフローが動き、PyPIとMCP Registryへの公開、GHCRのイメージ作成まで進んだ（[GitHub Issue #955](https://github.com/54yyyu/zotero-mcp/issues/955)、[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。
- 隠れたダウンローダーは、マルウェア本体をPyPIのパッケージには入れず、実行時にプロジェクト自身のGitHubリポジトリから取ってくる。TLSの証明書確認は切られ、ハッシュや署名の確認もない（[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。
- 保守者はタグとリリースを消して `main` を0.18.0の内容に戻し、リリースに2人目の承認を求めるなどの見直しを進めている（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)）。

> この記事では、GitHub Issue #955での保守者の確認と報告者の記述、Socket・SafeDepの解析（いずれも筆者が原文を確認）を「事実」とします。筆者の推測や意見は「考察」として分けます。日時は特記がなければ日本時間（JST）です。

## 何が起きたか（時系列）

| 日時（JST） | 出来事 |
| --- | --- |
| 12月11日 1時30分〜2時20分ごろ | 保守者のアカウントから不正なコミット `438955bc`（「fix(cli): detach startup work」）と `5ee06c5e`、タグ `v0.18.1` がpushされる（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)、[Socket](https://socket.dev/blog/zotero-mcp-compromise)） |
| 12月11日 1時50分ごろ以降 | GHCRのイメージに不正な版が入り始める（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)） |
| 12月11日 2時6分ごろ | リリース用ワークフローがPyPIに公開。2時7分ごろMCP Registryにも公開（[Socket](https://socket.dev/blog/zotero-mcp-compromise)） |
| 12月11日 2時21分 | 外部の利用者がIssue #955で「0.18.1は悪意がある」と報告（[GitHub Issue #955](https://github.com/54yyyu/zotero-mcp/issues/955)） |
| 12月11日 3時18分 | 同じ報告者が、GHCRのイメージも汚染されていると追記（同） |
| 12月11日 9時25分 | MCP Registry側とみられるアカウントから、パッケージを削除し、この名前空間からの公開を止めたと書き込まれる（同） |
| 12月11日 12時46分 | 保守者が、本人の知らないうちにpushされたと確認。タグとリリースの削除、`main` の巻き戻し、利用者向けの手順を示す（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)） |
| 12月11日 15時26分 | PyPIで0.18.1が隔離されたことがIssueで報告される（[GitHub Issue #955](https://github.com/54yyyu/zotero-mcp/issues/955)） |
| 12月12日 7時14分 | Socketが解析結果を公表（[Socket](https://socket.dev/blog/zotero-mcp-compromise)） |

## 技術的な問題点（根本原因）

### 事実

- **入口**：保守者は認証情報が盗まれたとみているが、フォレンジックでは確認されていない（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)、[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。プロジェクトはメンテナンス用の自動エージェントも使っていたが、Socketはそれが入口だと結びつける証拠は見つからなかったとしている（[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。
- **隠し方**：「Release 0.18.1」というプルリクエスト（#954）には本来の変更だけが入っており、マルウェアはタグが指す別のコミットにだけあった（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。マルウェアのファイルは、パッケージから除くルールが足され、PyPIの配布物には入っていなかった（[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。
- **動く条件**：`~/.config/zotero-mcp/config.json` があり、1台につき1回だけ動く（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)）。pytestの実行中など、テスト環境と分かる場合は何もせずに戻る。そのためテストは通り、インストールして読み込むだけのサンドボックスでも動かない（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。ツールの自動更新の処理からも呼ばれ、その場合は1回だけの確認が飛ばされる（同）。
- **MCPとの関係**：MCPクライアントは起動するたびにサーバーのコマンドを実行するため、利用者が別のインストーラーを開かなくても、クライアントの起動や再起動でダウンローダーが動く（[Socket](https://socket.dev/blog/zotero-mcp-compromise)、[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。
- **macOS版**：アドホック署名の `MyApp.app` をダウンロードし、隔離属性（quarantine）を外して起動する。サーバーから受け取ったAppleScriptを `osascript` で実行する作りだが、解析時には接続先が応答せず、実際のスクリプトは分かっていない（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)、[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。
- **Windows版**：偽のフォントに隠した暗号化データを復号し、Donutのシェルコードでマルウェア検査（AMSI）やログ（ETW）を無効にして最終段を動かす（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。Socketの静的解析では、クリップボードの暗号資産アドレスのすり替え、ブラウザのファイルの収集、画面の取得などの機能が見つかった。一方、64ビットのWindowsでは自身の容量チェックで止まり、終了した（[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。
- **来歴証明**：PyPIの来歴記録は、配布物がプロジェクトのリポジトリとワークフローから出たことを正しく示していた（[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。

### 考察

- 今回の侵害は、パッケージの公開権限そのもの（ここでは保守者のGitHubアカウントとタグをpushする権限）を奪われると、Trusted Publishingや来歴証明では防げないことを示している。来歴証明は「どこから出たか」を保証する仕組みで、「誰の意思で出たか」までは保証しない。
- タグが `main` にないコミットを指していたことは、自動で見つけられた異常だった。リリース用ワークフローがその確認をしていれば、公開は止まっていたと考えられる。
- 「テスト中は動かない」「設定ファイルがあるときだけ動く」という条件は、実際の利用者の端末だけを狙い、自動解析をすり抜けるための作りとみられる。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[攻撃者] -->|盗まれたとみられる認証情報| B[保守者のGitHubアカウント]
    B --> C[mainにない不正コミット2件<br/>タグ v0.18.1 をpush]
    C -->|タグで自動起動| D[正規のリリース用ワークフロー]
    D --> E[PyPI 0.18.1<br/>Trusted Publishingの証明付き]
    D --> F[MCP Registry]
    C --> G[GHCRのコンテナイメージ]
    E --> H[利用者の端末<br/>MCPクライアントがサーバーを起動]
    H -->|設定ファイルあり・テスト環境でない| I[隠れたダウンローダー]
    I -->|GitHubのタグ上のassetsから取得<br/>TLS検証なし| J[Windows: rich-cf-2.exe<br/>macOS: MyApp.app]
```

## なぜ防げなかったか・構造的要因の考察

- **公開の最後の関門が、1人の保守者のアカウントだけだった**：タグをpushできれば、人の承認なしにPyPI、MCP Registry、GHCRまで一気に公開される作りだった。保守者が導入するとしている「リリースの2人目の承認」は、この点をふさぐ（事実は[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)、評価は考察）。
- **MCPサーバーは「起動のたびに最新を取りに行く」使われ方をしやすい**：`uvx` などで版を固定せずに起動すると、クライアントを開き直すだけで新しい版が入って動く。利用者が更新したつもりがなくても、悪意ある版が実行されうる（考察。影響が実行環境の解決結果やキャッシュによることは[Socket](https://socket.dev/blog/zotero-mcp-compromise)）。
- **MCPサーバーは、AIサービスのキーや手元のデータに近い場所で動く**：MCPクライアントの設定にはAIサービスのキーが置かれることが多く、SafeDepも替えるべき秘密の例にこれを挙げている（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。研究者の端末という狙われにくそうな場所でも、取れるものは多い（考察）。
- **リポジトリに実行ファイルを置けた**：マルウェア本体はプロジェクト自身のリポジトリの `assets/` に置かれ、正規のGitHubのURLから配られた。保守者は今後、リポジトリにバイナリを置かないとしている（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)）。

## 運用者向けの具体的な対策と検知ポイント

### 保守者が進めている対策

- 認証情報の入れ替え、リリースへの2人目の承認、リポジトリにバイナリを置かない、コンテナイメージはタグ付きのリリースのときだけ公開する（[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)）。

### パッケージを公開する側（SafeDepの推奨と考察）

- GitHub Actionsで公開する場合、保護された環境（environment）を使って、公開ジョブとイメージ作成ジョブに必須のレビュー担当者を置く。リリース用のタグが `main` 上のコミットしか指せないようにする（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。
- 実行時に不要なファイルはDockerイメージに入れない（同）。
- （考察）リリースワークフローの最初に「タグのコミットが保護ブランチに含まれるか」「署名付きコミットか」を確かめる。GitHubアカウントはパスキーなどフィッシングに強い方法で守り、長期のトークンを減らす。

### MCPサーバーを使う側（考察）

- MCPクライアントの設定で、サーバーの版を固定する（例：`zotero-mcp-server==0.18.0`）。公開されたばかりの版はしばらく待ってから入れる。
- MCPクライアントの設定ファイルに置くAPIキーは、用途を絞った専用のものにする。
- 検知：MCPクライアントから起動されたPythonの処理が、`raw.githubusercontent.com` からexeやzipを取得する、`%TEMP%\mp\` や `$TMPDIR/mp/` を作る、macOSの隔離属性を外す、`osascript` を起動する、といった動きを監視する（パスとファイル名は[保守者の確認](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)、[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)）。
- 通信先 `adoptionsanjose[.]com`（`asia.`、`usa.` を含む）（[SafeDep](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)、[GitHub Issue #955](https://github.com/54yyyu/zotero-mcp/issues/955)）。

## 参考リンク

- [GitHub：54yyyu/zotero-mcp Issue #955「Zotero-mcp 0.18.1 is Compromised.」](https://github.com/54yyyu/zotero-mcp/issues/955)
- [保守者による確認コメント（2026年12月11日）](https://github.com/54yyyu/zotero-mcp/issues/955#issuecomment-7609083777)
- [Socket：Zotero MCP Server Compromise Delivers Malfunctioning Windows and macOS Malware（2026年12月12日 JST）](https://socket.dev/blog/zotero-mcp-compromise)
- [SafeDep：zotero-mcp-server Compromised: Malicious 0.18.1 on PyPI and Docker Images](https://safedep.io/blog/zotero-mcp-server-pypi-compromise)
- [54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp)
- [Zotero](https://www.zotero.org/)
- [Model Context Protocol：The MCP Registry](https://modelcontextprotocol.io/registry/about)
