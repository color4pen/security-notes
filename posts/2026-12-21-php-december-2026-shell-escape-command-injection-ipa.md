---
title: "PHP ― レガシー文字コードでのシェルエスケープ回避などでIPAが注意喚起"
date: 2026-12-21
region: vuln
tags: [PHP, 注意喚起, コマンドインジェクション, メモリ破壊, RCE]
description: The PHP Groupが2026年12月17日にPHP 8.2.37／8.3.38／8.4.29／8.5.14／8.6.1を公開し、IPAが12月18日に注意喚起を出した。Shift_JISやGBK等のレガシー文字コード環境でシェルエスケープを回避しコマンドインジェクションにつながるCritical欠陥（GHSA-8w5p-3fr7-83xp、CVSS 4.0 9.2）のほか、OPcache JITやApacheモジュールでのメモリ破壊など複数の脆弱性が修正された。
---

# PHP ― レガシー文字コードでのシェルエスケープ回避などでIPAが注意喚起

## 要点

### 影響を受けるもの

- **PHP 8.2.37未満**（8.2系）、**8.3.38未満**（8.3系）、**8.4.29未満**（8.4系）、**8.5.14未満**（8.5系）、**8.6.1未満**（8.6系）（[IPA 注意喚起](https://www.ipa.go.jp/security/security-alert/2026/alert20261218.html)）。
- **PHP 8.1系以前**は公式セキュリティサポート終了済みのため今回の修正版は提供されない（同）。

### 今すぐやること

- 利用中のPHP系統に応じて **8.2.37 / 8.3.38 / 8.4.29 / 8.5.14 / 8.6.1**（またはOSディストリビューション・ホスティング事業者が提供する修正パッケージ）へアップデートする（[IPA 注意喚起](https://www.ipa.go.jp/security/security-alert/2026/alert20261218.html)）。
- **PHP 8.2系**の公式セキュリティサポートは **2026年12月31日** で終了するため、今回の更新とあわせて8.3系以降への移行計画を立てる（同）。

## 登場する組織・サービス

- **PHP（The PHP Group）**：Web開発に広く使われているオープンソースの汎用スクリプト言語。Webアプリケーションの実行環境としてだけでなく、各種ソフトウェア製品やネットワーク機器の内部にも組み込まれている（[IPA 注意喚起](https://www.ipa.go.jp/security/security-alert/2026/alert20261218.html)、[PHP公式サイト](https://www.php.net/manual/en/intro-whatis.php)）。

## 何が起きているか

**事実（12月セキュリティリリースとIPA注意喚起）**

- 2026年12月17日（現地時間）、The PHP GroupはApacheモジュール（mod_php）、PHP-FPM、MySQLnd、OPcache、セッション処理、SOAP、シェルエスケープ処理などに関わる複数の脆弱性を修正したセキュリティリリース（PHP 8.2.37、8.3.38、8.4.29、8.5.14、8.6.1）を公開した（[IPA 注意喚起](https://www.ipa.go.jp/security/security-alert/2026/alert20261218.html)）。
- これを受け、独立行政法人情報処理推進機構（IPA）は12月18日に注意喚起を公開し、Webサイト運営者・開発者・システム管理者へ影響確認と修正版適用を呼びかけた（同）。

**事実（主なCritical評価の脆弱性）**

- **シェルエスケープ回避によるコマンドインジェクション（GHSA-8w5p-3fr7-83xp、CWE-78、Critical / CVSS 4.0 9.2）**：`php_escape_shell_cmd()` がロケール（`LC_CTYPE`）に基づくマルチバイト文字長判定を行う際、Shift_JIS・GBK・GB18030・Big5など後続バイトにASCII範囲を含む文字コード環境や、PHPとシェル（`/bin/sh` やWindowsのANSIコードページ932等）で文字コードが食い違う環境で、パイプ記号やバックスラッシュ等のメタ文字が適切にエスケープされない。リクエスト由来の入力を `mail()` の第5引数や `escapeshellcmd()` へ渡すアプリでは、未認証の攻撃者がPHPプロセス権限で任意のOSコマンドを実行できる。PHP 5.2.6以降に存在していたコードに起因する（[GitHub Advisory: GHSA-8w5p-3fr7-83xp](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)）。
- **Apacheモジュール（mod_php）でのメモリ破壊（GHSA-q3c8-9r63-7m6r、Critical）**：`apache2handler` SAPIにおいて、`virtual()` やSSI経由でインクルードしたPHPスクリプトが致命的エラーやクライアント接続切断で中断されたあとも親スクリプトの実行が継続し、共有変数やVMスタックが不整合な状態になる。メモリ破壊、プロセスメモリ漏えい、またはApacheワーカー権限での任意コード実行につながるおそれがある（PHP-FPMやPHP-CGIは対象外）（[GitHub Advisory: GHSA-q3c8-9r63-7m6r](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r)）。
- **OPcache JITコンパイル中のプロセス終了に伴うメモリ破壊（GHSA-72xx-jh52-448m、Critical）**：既定では無効のJITを有効にし、複数プロセスで単一のOPcache共有メモリを使う環境（PHP-FPMやApacheモジュール）で、コンパイル中のプロセスが途中終了すると私有メモリを指すダングリングポインタが共有メモリに残り、他プロセスのクラッシュやメモリ破壊（潜在的にRCE）を引き起こすおそれがある（[GitHub Advisory: GHSA-72xx-jh52-448m](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m)）。
- このほか、OPcache共有キャッシュの型混乱によるワーカークラッシュ（GHSA-846w-7xwm-8x7c）、MySQLndのパケット境界外読み取り（GHSA-588p-2r25-9crr）、SOAP WSDL処理のDoS（GHSA-2j6r-mvv5-p6pf、GHSA-m3cq-rxj5-32q9）なども同日に公開された（[php/php-src Security Advisories](https://github.com/php/php-src/security/advisories)）。

## 影響を受ける製品・バージョン

- PHP **8.2.37未満**（8.2系）
- PHP **8.3.38未満**（8.3系）
- PHP **8.4.29未満**（8.4系）
- PHP **8.5.14未満**（8.5系）
- PHP **8.6.1未満**（8.6系）
- ※すべての脆弱性が全系統・全構成に一律に該当するわけではなく、SAPI（mod_phpかPHP-FPMか）、JIT有効化、ロケール・文字コード設定などに依存する（[IPA 注意喚起](https://www.ipa.go.jp/security/security-alert/2026/alert20261218.html)）。
- ※PHP 8.1系以前は公式サポート終了済み。PHPを組み込んだ製品・機器やホスティングサービスについては提供元の案内を確認する必要がある（同）。

## 修正版・回避策

- **修正版**：PHP **8.2.37 / 8.3.38 / 8.4.29 / 8.5.14 / 8.6.1**（[IPA 注意喚起](https://www.ipa.go.jp/security/security-alert/2026/alert20261218.html)）。
- **シェルエスケープ回避（GHSA-8w5p-3fr7-83xp）の暫定回避策**：
  - PHPの `LC_CTYPE` と、`/bin/sh` が引き継ぐ環境変数（`LANG`、`LC_CTYPE`、`LC_ALL`）の双方を `C` または `UTF-8` ロケールに統一する（[GHSA-8w5p-3fr7-83xp](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)）。
  - リクエスト由来のデータを `mail()` の第5引数に渡さない。`mail.force_extra_parameters` を管理者固定値に設定すると当該入力経路を遮断できる（同）。
  - 日本語Windows（ANSIコードページ932等）などダブルバイトコードページ環境では、コマンドに渡す前にUTF-8として不正なリクエストデータを拒否する。可能な限りシェルを経由せず引数配列を受け取るプロセス実行APIへ切り替える（同）。

## 今すぐやること

1. 自社サーバー・コンテナ・ホスティング環境・組み込みアプライアンスで利用しているPHPのバージョン、SAPI（mod_php / PHP-FPM）、JIT設定、ロケール設定を確認する。
2. 修正版（8.2.37 / 8.3.38 / 8.4.29 / 8.5.14 / 8.6.1）またはディストリビューション提供の更新パッケージを適用する。
3. 特にShift_JISやWindowsコードページ932を扱う国内のレガシーWebシステムで `mail()` や `escapeshellcmd()` を使用していないか点検し、即時更新が難しい場合は `C` / `UTF-8` ロケール統一や `mail.force_extra_parameters` 設定などの暫定対策を講じる。
4. PHP 8.2系（2026年12月31日EOL）および8.1系以前を使っているシステムは、保守可能な系統への移行またはサービス構成の見直しを進める。

## 考察

- 今回のCritical欠陥のうちシェルエスケープ回避（GHSA-8w5p-3fr7-83xp）は、Shift_JISやWindowsの日本語コードページ（CP932）が直接の該当条件に含まれており、長期間稼働してきた国内の業務Webサイトやメールフォームにとって見過ごせない内容になっている。10月のPHP2Shell（CVE-2026-109618／109619）に続き短期間でCritical修正が重なったことで、年末の時期ながら国税庁をはじめ国内でも緊急停止を伴うパッチ対応が相次いでいる。
- PHP 8.2系の公式サポート終了が10日後の2026年12月31日に迫っている点も実務上の節目となる。サポート切れ系統に留まり続けると今回のようなCritical欠陥でも公式修正が得られなくなるため、場当たり的な暫定回避で済ませず、年明けを見据えたバージョン移行の優先度を上げるべきタイミングである。

## 参考リンク

- [IPA: PHPの脆弱性対策について（2026年12月）（2026-12-18）](https://www.ipa.go.jp/security/security-alert/2026/alert20261218.html)
- [GitHub Advisory (php/php-src): GHSA-8w5p-3fr7-83xp — Shell escaping bypass with legacy charsets](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)
- [GitHub Advisory (php/php-src): GHSA-q3c8-9r63-7m6r — PHP Apache module memory corruption](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r)
- [GitHub Advisory (php/php-src): GHSA-72xx-jh52-448m — JIT memory corruption](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m)
- [php/php-src Security Advisories](https://github.com/php/php-src/security/advisories)
- [PHP: What is PHP?](https://www.php.net/manual/en/intro-whatis.php)
