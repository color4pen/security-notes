---
title: "Adminer ― ログイン画面から認証前にコードを実行できる欠陥を修正"
date: 2026-12-27
region: vuln
tags: [Adminer, 注意喚起, RCE, 脆弱性, PoC, 管理画面]
description: "データベース管理ツールAdminerの6.3.3以前に、ログイン画面に到達できるだけでWebサーバー上のコードを実行できる脆弱性（GHSA-ppcf-545x-q33p、CVSS 3.1: 9.8）があり、2026年12月25日に6.3.4で修正された。実証コードも公開されている。公式Dockerイメージのlatestなどは12月27日に6.3.4へ更新されたが、arm/v6とriscv64向けのイメージは古いビルドのまま残っている。"
---

# Adminer ― ログイン画面から認証前にコードを実行できる欠陥を修正

## 要点

### 影響を受けるもの

- **Adminer 6.3.3以前**（GHSA-ppcf-545x-q33p）。同じ6.3.4で修正されたGHSA-g58q-jvwr-x3pgは **4.8.1〜6.3.3** が対象（[GHSA-ppcf-545x-q33p](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p)、[GHSA-g58q-jvwr-x3pg](https://github.com/vrana/adminer/security/advisories/GHSA-g58q-jvwr-x3pg)）。

### 今すぐやること

- Adminerを **6.3.4以降** に更新する。別名で置かれた古いコピーがないかも確認する。
- Dockerで動かしている場合は、イメージを取り直してコンテナを作り直す。arm/v6やriscv64では、`latest` を取り直しても古いビルドのままになる。

## 登場する組織・サービス

- **Adminer**：MySQL、MariaDB、PostgreSQL、SQLite、MS SQL、Oracleなどのデータベースを、Webブラウザーの画面から操作するためのデータベース管理ツール。1つのPHPファイルで動作し、公式のDockerイメージも配布されている（[Adminer公式サイト](https://www.adminer.org/en/)）。

## 何が起きているか

**事実（開発元のアドバイザリ）**

- 2026年12月25日、Adminerの開発元は、GitHub Security Advisoryで2件の脆弱性を公開し、同日公開の **6.3.4** で修正した（[Adminer v6.3.4 リリース](https://github.com/vrana/adminer/releases/tag/v6.3.4)）。
- **GHSA-ppcf-545x-q33p（Critical、CVSS 3.1: 9.8）**：アカウントを持たない訪問者が、ログイン画面を通じてWebサーバー上でコードを実行できる。分類はCWE-88（引数区切りの不適切な処理）とCWE-158（NUL文字の不適切な処理）。アドバイザリ公開時点でCVE番号は割り当てられていない（[GHSA-ppcf-545x-q33p](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p)）。
- 原因は処理の順序と文字列の扱いにある。Adminerはログインを確認する前に、訪問者が指定したデータベースサーバーへ接続する。PDO PostgreSQLドライバーは、`?db=` で渡されたデータベース名を引用符で囲むが、NULバイトを受け付けてしまう。PHPがNULバイトの位置で文字列を打ち切るため閉じ引用符が失われ、ユーザー名として入力された値がlibpqの接続オプションとして解釈される。そのオプションの一つがOpenSSLにファイルをライブラリとして読み込ませるもので、訪問者は同じリクエストでそのファイルを送る（同）。
- パスワードの確認は接続の後に行われるため、強いパスワードを設定していても防げない（同）。
- 攻撃が成立するには、`pdo_pgsql` があること、Webサーバーから攻撃者のホストへ外向きに接続できること、一時ディレクトリが `noexec` でマウントされていないこと、エンジン機能を持つOpenSSL（3.x）を使っていることが必要とされる（同）。
- 実行されるコードはWebサーバーのユーザー権限で動く。公式DockerイメージではそのユーザーがWebのルートディレクトリを所有しているため、攻撃者がAdminer自体を書き換えて、利用者が入力したデータベースのログイン情報を収集したり、同じネットワーク上のデータベースに到達したりできるとされている。実証は、公式Dockerイメージ（6.3.3、6.3.2、5.4.2、5.0.6）と、Debian 13上のApache mod_phpおよびnginx＋php-fpm（6.3.3）で示された（同）。
- アドバイザリには実証コード（PoC）が含まれている（同）。
- **GHSA-g58q-jvwr-x3pg（High）**：管理者がデータベースをエクスポートし、そのファイルをAdminerでインポートすると、テーブルの行に保存された文字列が、インポートした管理者のSQLとして実行されうる。攻撃には、あるデータベースでテーブル作成と行の挿入ができるアカウントが必要。MySQLとMariaDBが対象（[GHSA-g58q-jvwr-x3pg](https://github.com/vrana/adminer/security/advisories/GHSA-g58q-jvwr-x3pg)）。

**事実（公式Dockerイメージ）**

- 報道によれば、6.3.4の公開後もしばらく、公式Dockerイメージの `latest` タグは影響を受ける6.3.2を指していた（[The Hacker News](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html)）。
- 公式イメージを6.3.4へ更新する変更（[docker-library/official-images #23108](https://github.com/docker-library/official-images/pull/23108)）は、2026年12月26日23:07（UTC、日本時間12月27日8:07）にマージされた。
- 2026年12月27日にDocker Hubのタグ情報を確認したところ、`latest`、`6`、`standalone` のamd64、arm64、arm/v7などのイメージは、2026年12月27日2:48（UTC、日本時間11:48）にプッシュされた `6.3.4` と同じダイジェストになっていた。一方、同じ `latest` などの **arm/v6向けイメージは6.3.0、riscv64向けイメージは6.3.2と同じダイジェスト** のままだった（[Docker Hub: adminer](https://hub.docker.com/_/adminer/tags)）。

## 影響を受ける製品・バージョン

| 識別子 | 内容 | 影響を受けるバージョン | 修正版 |
| --- | --- | --- | --- |
| GHSA-ppcf-545x-q33p | ログイン画面からの認証前コード実行（PDO PostgreSQL、データベース名のNULバイト） | 6.3.3以前 | 6.3.4 |
| GHSA-g58q-jvwr-x3pg | ダンプのインポート時に行の文字列が管理者のSQLとして実行される（MySQL、MariaDB） | 4.8.1〜6.3.3 | 6.3.4 |

- MySQLしか使っていない環境でも、PHPに `pdo_pgsql` が入っていればGHSA-ppcf-545x-q33pの条件を満たしうる。公式の6.x系Dockerイメージは、いずれもこのドライバーを導入していると報じられている（[The Hacker News](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html)）。

## 修正版・回避策

### 修正版

- **Adminer 6.3.4**（2026年12月25日公開）。PDOの共通処理でDSNに含まれるNULを拒否する修正が入り、すべてのPDOドライバーに適用される（[GHSA-ppcf-545x-q33p](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p)、[Adminer公式サイト](https://www.adminer.org/en/)）。

### 回避策

- 開発元は、更新までの暫定策として、Adminerの前段にHTTP認証を置くこと、またはクエリ文字列に `%00` を含むリクエストを拒否することを挙げている（いずれも未検証と記載）。`login-ip` プラグインでは防げず、127.0.0.1だけを許可した状態でもコードが実行されたとしている（同）。
- GHSA-g58q-jvwr-x3pgについては、報告者が、バックアップをmysqldumpまたはmariadb-dumpで作成し、mysqlクライアントでリストアする方法を挙げている（[GHSA-g58q-jvwr-x3pg](https://github.com/vrana/adminer/security/advisories/GHSA-g58q-jvwr-x3pg)）。

## 今すぐやること

1. 稼働中のAdminerのバージョンを確認し、6.3.4以降へ更新する。ファイル名を変えて置いた古い `adminer.php` などが残っていないかも確認する。
2. Dockerを使っている場合は、イメージを取得し直してコンテナを作り直す。arm/v6やriscv64の環境では、取得したイメージに含まれるAdminerのバージョンを確認する。
3. すぐに更新できない場合は、Adminerをインターネットや信頼できないネットワークから到達できないようにし、前段のHTTP認証などでアクセスを制限する。
4. アクセスログに、`db=` に `%00` を含み、`username` に `sslkey` を含むリクエストがないか確認する（開発元が示した攻撃の痕跡）。
5. 外部から到達できる状態で影響を受けるバージョンを動かしていた場合は、Adminerのファイルが書き換えられていないかを確認し、入力された可能性のあるデータベースの認証情報の変更を検討する。

## 考察

- ログイン前の処理で外部入力を接続文字列に組み込んでいるため、認証の強さでは防げない。データベース管理ツールは強い権限の認証情報を扱うので、開発・運用の担当者だけが使う前提で内部に置いていても、到達できる範囲が想定より広いことがある。
- 修正版の公開から公式Dockerイメージの更新までに時間差があり、その間は `latest` を取得しても修正が入らなかった。また、更新後も一部アーキテクチャのイメージは古いまま残っている。タグ名ではなく、実際に動いているAdminerのバージョンを確認することが確実である。
- 実証コードがアドバイザリと同時に公開されているため、悪用の報告がなくても、公開されたAdminerは早く更新する必要がある。

## 参考リンク

- [GitHub Security Advisory: GHSA-ppcf-545x-q33p（2026-12-25）](https://github.com/vrana/adminer/security/advisories/GHSA-ppcf-545x-q33p)
- [GitHub Security Advisory: GHSA-g58q-jvwr-x3pg（2026-12-25）](https://github.com/vrana/adminer/security/advisories/GHSA-g58q-jvwr-x3pg)
- [Adminer v6.3.4 リリース](https://github.com/vrana/adminer/releases/tag/v6.3.4)
- [Adminer公式サイト](https://www.adminer.org/en/)
- [Docker Hub: adminer タグ一覧](https://hub.docker.com/_/adminer/tags)
- [docker-library/official-images #23108: Update to Adminer 6.3.4](https://github.com/docker-library/official-images/pull/23108)
- [The Hacker News: Adminer Fixes Critical Pre-Auth RCE Flaw, But Official Docker Image Still Ships Vulnerable Version（2026-12-25）](https://thehackernews.com/2026/12/adminer-fixes-critical-pre-auth-rce.html)
