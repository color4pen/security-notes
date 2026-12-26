---
title: "W3C ― HTMLバリデータの脆弱性を突かれ内部システムに侵入された"
date: 2026-12-26
region: overseas
tags: [W3C, 不正アクセス, 脆弱性, RCE, 認証情報, パスワードハッシュ, 情報漏えい, Nu Html Checker, GHSA-h42g-x9f9-rgvr]
description: "2026年12月19〜20日、攻撃者がW3Cの公開HTMLバリデータを支えるNu Html Checkerの脆弱性（GHSA-h42g-x9f9-rgvr、CVSS 9.8、CVE番号なし）を使ってサーバー上でコマンドを実行し、見つけたSSH鍵やパスワードで約32時間にわたり内部システムへ移動した。アカウントのパスワードハッシュを保管するディレクトリーがコピーされ、職員や理事会のメールボックスも読まれた。W3Cは全アカウントのパスワードをリセットし、HTMLバリデータを含む検証サービスを停止している。"
---

# W3C ― HTMLバリデータの脆弱性を突かれ内部システムに侵入された

## 要点

### 影響バージョン

- **Nu Html Checker（vnu）**：Web サービスとして動作させる場合（`nu.validator.servlet.Main`、`vnu.war`、Docker イメージ）、**26.12.22 より前**のバージョンが影響を受ける。修正版は **26.12.22**。コマンドラインの checker（`vnu`、`java -jar vnu.jar`）は、それ単体では影響を受けない（[GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr)）。
- **コマンド実行の条件**：Java の拡張関数呼び出しを許す Saxon が必要で、`vnu.jar`、`vnu.war`、npm パッケージ `vnu-jar`、Docker イメージに同梱される Saxon 9.1 や、Saxon-PE／Saxon-EE が該当する。Maven アーティファクト `nu.validator:validator` と、その POM が指定する Saxon-HE の組み合わせでは呼び出しが拒否されるが、その場合もローカルファイルの読み取りは可能（同）。

### 今すぐやること

- 自分で checker を Web サービスとして運用している場合は、**26.12.22 以降へ更新**する（[GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr)）。
- すぐに更新できない場合は、信頼できない相手にサービスを公開しないか、手前のリバースプロキシで `schema` または `preset` パラメーターが空でなく、かつ presets ファイルの値と完全一致しないリクエストをすべて拒否する。checker のフォームは両パラメーターを `multipart/form-data` で送るため、クエリ文字列だけでなく POST 本文も対象にする（同）。
- 古いバージョンが外部から到達できる状態にあった場合は、サーバーが侵害された可能性を前提に調べる。アクセスログで presets ファイルにない `schema` や `preset` の値を探し（POST 本文は多くのアクセスログに残らない点に注意）、checker の実行ユーザーが読めたすべての認証情報をローテーションする（同）。
- W3C アカウントの利用者は、新しいパスワードを設定し、同じパスワードを使い回している他のサービスのパスワードも変更する（[W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)）。

## 登場する組織・サービス

- **W3C（World Wide Web Consortium）**：会員組織、常勤スタッフ、一般の参加者が協力して Web 標準を策定する、国際的な公益の非営利組織。Web の発明者である Tim Berners-Lee が1994年に設立した（[W3C About us](https://www.w3.org/about/)）。
- **Nu Html Checker（vnu）**：HTML、CSS、SVG の意図しない誤りを見つけるためのチェッカー。コマンドラインでの一括チェックのほか、`validator.w3.org/nu` のように自分でサービスとして配置して運用することもできる（[validator/validator README](https://github.com/validator/validator/blob/main/README.md)）。W3C の HTML バリデータを支えている（[W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)）。

## 概要

- 2026年12月19〜20日、攻撃者が W3C の公開 Web サービスである Nu Html Checker の脆弱性を使って、そのサービスをホストするサーバー上でコマンドを実行し、内部インフラの一部に不正アクセスした（[W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)）。
- 脆弱性は、リクエストで指定されたスキーマの URL をサービスが取得・コンパイルし、同梱の Saxon 9.1 が Schematron スキーマを XSLT として実行する際に Java のメソッド呼び出しを許していたことにある。ログイン不要で、CVSS 3.1 は 9.8（Critical）（[GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr)）。
- 攻撃者は W3C アカウントの認証情報を保管するディレクトリーをコピーした。W3C は全アカウントのパスワードをリセットし、HTML バリデータを停止、ほかの検証サービスも予防的に停止した（[W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)、[W3C Status](https://status.w3.org/)）。

## 何が起きたか（時系列）

| 日付 | 出来事 | 出典 |
| --- | --- | --- |
| 12-19 | 攻撃者が Nu Html Checker の脆弱性を使い、サービスをホストするサーバー上でコマンドを実行 | [W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/) |
| 12-19〜20 | その後の32時間で、見つけた SSH 鍵やシステムパスワードを使って他の内部システムへ移動 | 同 |
| 12-20 22:15 JST（13:15 UTC） | リクエストで指定された URL のスキーマを拒否する修正、Schematron サポートと Saxon の削除のコミット | [GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr) |
| 12-20 | W3C が作成していないアクセストークンについてのアラートから侵入を発見。影響を受けたサービスを停止し、盗まれた鍵やトークンを失効させ、攻撃者のアドレスをブロック | 同 |
| 12-21 01:40 JST（12-20 16:40 UTC） | これ以降、攻撃者の活動は確認されていない | 同 |
| 12-21 | W3C がインシデント報告をブログで公開 | 同 |
| 12-22 | メンテナーが GHSA-h42g-x9f9-rgvr を公開 | [GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr) |

## 技術的な問題点（根本原因）

**事実（メンテナーのアドバイザリによる）**

- **リクエストでスキーマを指定できた**：サービスの `schema` と `preset` リクエストパラメーターは任意のスキーマ URL（`data:` URL を含む）を受け付け、checker はそうして指定されたスキーマを取得してコンパイルしていた（[GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr)）。
- **Schematron と Saxon の拡張機能**：Schematron スキーマは XSLT にコンパイルされ、同梱の Saxon 9.1 で実行される。この Saxon ではリフレクションによる Java 拡張関数が有効だったため、スキーマ内の XPath 式から `java.lang.Runtime.exec()` を含む任意の Java メソッドを呼び出せた（同）。
- **ローカルファイルの読み取り**：スキーマ内の `unparsed-text()` の呼び出しでローカルファイルを読めた。Saxon が、checker の設定する URI リゾルバーを経由せずに解決するためである（同）。
- **修正内容**：26.12.22 では、サービスは起動時にあらかじめ読み込むスキーマ（presets ファイルと組み込みの checker）だけを使い、それ以外のスキーマ URL には「Only built-in schemas are supported.」を返す。同梱の jing から Schematron のサポート自体が取り除かれ、Saxon も同梱・依存関係から外された（同）。
- **分類**：CWE-73（ファイル名またはパスの外部制御）と CWE-94（コード生成の不適切な制御）。CVE 番号は付いていない（同）。

**事実（W3C の報告による）**

- 侵入後、攻撃者は途中で見つけた SSH 鍵やシステムパスワード（構成管理システムやバックアップシステムが使う認証情報を含む）を使い、多数のサーバー、構成管理システム、ソースコードリポジトリへの読み取りアクセスを得た（[W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)）。

## 攻撃・侵入経路

```mermaid
flowchart LR
  A[未認証の攻撃者] -->|schema / preset に<br/>細工したスキーマの URL を指定| B[Nu Html Checker<br/>Web サービス]
  B -->|スキーマを取得・コンパイル| C[Schematron を XSLT に変換し<br/>Saxon 9.1 で実行]
  C -->|XPath から Java メソッドを呼び出し| D[checker の実行ユーザーで<br/>コマンド実行・ファイル読み取り]
  D -->|見つけた SSH 鍵・<br/>システムパスワード| E[内部サーバー・構成管理・<br/>ソースコードリポジトリへ移動]
  E --> F[アカウントのパスワードハッシュ、<br/>メールボックスなどを閲覧・コピー]
```

**事実**：W3C は、攻撃者が読めたものはすべて漏えいしたものとして扱っている。対象には、ハッシュ化された W3C アカウントのパスワード、会員・参加者の記録を含む内部データベース、コピーまたは閲覧された複数の職員・理事会のメールボックス、会員限定や理事会向けのものを含む内部文書とサポートチケット、内部リポジトリのソースコードと構成、サーバー間の安全な通信に使う認証情報が含まれる。パスワードは平文では保存されていないが、ハッシュはオフラインで攻撃されうると W3C は記している（[W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)）。

**事実**：攻撃者は盗んだメールから支払い、銀行、暗号資産に関する語を検索しており、W3C はこれを金銭目的を示唆するものとみている。これまでのところ、この情報が悪用された証拠、攻撃者が W3C のシステムからメールを送った証拠はなく、W3C の仕様や公開文書が変更されていないことも確認されている（同）。

## なぜ防げなかったか・構造的要因の考察

- **入力を処理する機能が、コードを実行する仕組みにつながっていた**：スキーマを外部から指定できること自体は検証ツールの機能だが、その先で Schematron を XSLT に変換し、Java の拡張関数を許す XSLT プロセッサーで実行していた。利用者が与えたデータが、サーバー上で任意の処理を呼べる経路になっていた。
- **公開サービスと内部ネットワークの境界**：W3C 自身が、攻撃が広がった理由として「侵害された1つの公開サービスが内部ネットワークの広範囲に到達できたこと」と「一部の長く使われてきた認証情報が広いアクセス権を持っていたこと」を挙げている。外部からの入力を扱うサービスが、内部の認証情報や他のサーバーに届く位置にあったことが、単一サービスの侵害を組織全体の侵害へ広げた。
- **検知までの時間**：侵入の発見は、W3C が作成していないアクセストークンについてのアラートがきっかけだった。W3C は今後、異常な活動を数時間ではなく数分で捉えられるようアラートを追加するとしている。
- **同じソフトを自分で運用している組織への波及**：Nu Html Checker は自分でサービスとして配置できるため、W3C 以外にも同じ条件のサーバーがありうる。メンテナーは、公開インスタンスを運用していた場合にサーバーが侵害された可能性を前提に調べるよう求めている。

## 運用者向けの具体的な対策と検知ポイント

1. **更新と暫定策**（[GHSA-h42g-x9f9-rgvr](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr)）
   - Web サービスとして動かしている Nu Html Checker を 26.12.22 以降へ更新する。
   - 更新までの間は、公開を止めるか、リバースプロキシで `schema`／`preset` が presets ファイルの値と完全一致しないリクエストを拒否する。POST 本文も検査対象にする。
2. **侵害の確認**（同）
   - アクセスログで、presets ファイルにない `schema` や `preset` の値を探す。POST 本文は多くのアクセスログに残らないため、ログに痕跡がないことだけで安全とは判断しない。
   - checker の実行ユーザーが読めた認証情報をすべてローテーションする。
3. **配置の見直し**（同、[W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)）
   - checker は設計上任意の URL を取得するため、内部サービスに到達できない場所に置く。
   - W3C は、インターネットからのコンテンツを処理するサービスを他のインフラから分離すること、バックアップと構成管理システムの強化、秘密情報の専用シークレットマネージャーへの移行と管理者アクセスの強化、より早いアラートの追加を今後の対応として挙げている。長く使われてきた認証情報の棚卸しと権限の縮小は、同様の構成を持つ組織にも当てはまる（考察）。
4. **利用者側の注意**（[W3C](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)）
   - W3C を名乗る、銀行口座の変更や緊急の支払いを求める連絡は、以前から知っている信頼できる手段で確認する。実際の W3C でのやり取りを引用したフィッシングに注意する。W3C がメールでパスワードを尋ねることはない。

## 参考リンク

- [W3C — Security incident of 19–20 December 2026（2026年12月21日公開）](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)
- [GitHub Security Advisory — GHSA-h42g-x9f9-rgvr: Remote code execution in the checker service through request-supplied schemas（2026年12月22日）](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr)
- [W3C Status — System intrusion](https://status.w3.org/)
- [GitHub — validator/validator: The Nu Html Checker (vnu)](https://github.com/validator/validator)
- [The Hacker News — Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password Hashes（2026年12月22日）](https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html)
- [W3C — About us](https://www.w3.org/about/)
