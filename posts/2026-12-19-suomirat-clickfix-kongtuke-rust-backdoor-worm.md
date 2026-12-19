---
title: "SUOMIRAT ― ClickFix経由で配布されるワーム機能付きRust製バックドア"
date: 2026-12-19
region: overseas
tags: [SUOMIRAT, 悪用確認, ClickFix, バックドア, マルウェア, Windows, KongTuke]
description: "Elastic Security Labsは、改ざんサイト上のTDS「KongTuke」とClickFixの偽手順で配布されるRust製バックドア「SUOMIRAT」（キャンペーンREF1732）を解析した。正規署名のEmbarcadero製バイナリでローダーDLLを読み込み、オペレーター指示によるSMBワーム拡散、永続化フレームワーク、さらにInterlockランサムウェア関連のNodeSnake/InterlockRATを狙うNode.js監視機能を備える。"
---

# SUOMIRAT ― ClickFix経由で配布されるワーム機能付きRust製バックドア

## 要点

### 何が起きたか

- **Elastic Security Labsは2026年12月18日、ClickFix型のソーシャルエンジニアリングで配布される新種のRust製バックドア「SUOMIRAT」（追跡名：REF1732）の詳細解析を公開した**（[Elastic Security Labs（2026年12月18日）](https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke)）。
- **改ざんされたWebサイトに埋め込まれたトラフィック配信システム（TDS）「KongTuke」がClickFixの偽手順を表示し、利用者にコマンドをコピー＆実行させることで感染が始まる**。2026年8月にUnit 42が初期版の指標を報告して以降、ワーム拡散モジュール、永続化管理フレームワーク、Node.js監視コンポーネントが追加され機能拡張している（同）。
- **SUOMIRATは正規署名のEmbarcadero製バイナリ（`vclreg.exe`）を悪用してローダーDLL（`vclx370.bpl`）を読み込み、内蔵のRust製エージェントをメモリ上へ手動マップする**。感染経路とC2通信の双方が重複するDGA（ドメイン生成アルゴリズム）を用いており、Elasticがシンクホールを運用した結果、米国（79%）・カナダ（14%）を中心に教育、政府、通信、一般ISPなど幅広い分野で感染が確認された（同）。
- **特徴的な機能として、オペレーター指示で社内SMB共有や既存スクリプトへ横展開するワームモジュールと、Interlockランサムウェア作戦に関連する `NodeSnake` / `InterlockRAT` の通信・動作を監視するNode.jsフック機能を備えている**（同）。

### 影響対象

- **対象環境**：WindowsクライアントおよびActive Directory参加環境。特に「ファイル名を指定して実行（Win+R）」やPowerShell／`cmd.exe` の実行が制限されておらず、社内SMB（TCP 445）共有への書き込み権限や管理共有（`C$`）アクセスが可能な端末（同）。

### 今すぐやること

- **`Win+R`（Windows Run）やブラウザからの不審な `cmd.exe` / `curl.exe` / `bitsadmin.exe` 連続実行をEDRで検知・ブロックする**（同）。
- **Mark-of-the-Web（MotW）削除、正規署名バイナリ `vclreg.exe -q` による不審DLL読み込み、`%LOCALAPPDATA%\Microsoft\Windows\Explorer\b0\thumbcache_idx.db` への書き込み、Startup配下の `ThemeCache.cmd` 生成を監視・ハンティングする**（同）。
- **Elasticが公開した365日分のDGA予測ドメインリストをDNSフィルタリングやプロキシ監視へ取り込む**（同）。

## 登場する組織・サービス

- **Elastic Security Labs**：検索・観測性・セキュリティ基盤を提供するElastic社の脅威リサーチ部門。脅威インテリジェンス分析や無償の検知ルール・ツールを公開している（[Elastic Security Labs](https://www.elastic.co/security-labs)）。
- **KongTuke**：改ざんされたWordPressサイトなどに埋め込まれるトラフィック配信システム（TDS）。コントローラー（`glegchner[.]com/ads.php` 等）から最新のJavaScriptローダーURLを取得し、訪問者へClickFixの偽プロンプトを表示する（[Elastic Security Labs](https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke)）。
- **Interlock / NodeSnake / InterlockRAT**：ランサムウェア作戦「Interlock」に関連するとされるマルウェア群。IBM X-Forceの分類では、NodeSnakeは主に追加ペイロードのダウンローダー、InterlockRATはリバースシェルやSOCKS5プロキシ機能を持つバックドアとされる（同）。

## 概要

ClickFix（偽のCAPTCHAやエラー修復を装い、利用者にコマンドをコピーしてWindowsの「ファイル名を指定して実行」等へ貼り付けさせる手口）は、ブラウザのサンドボックスやダウンロード保護を丸ごと迂回できる初期侵入手法として急速に定着している。

今回Elastic Security Labsが解析したSUOMIRATは、そのClickFixで送り込まれるRust製の2段階マルウェアであり、単なる情報窃取にとどまらず、社内SMB共有と既存スクリプトへのコード注入によるワーム拡散機能や、他マルウェア（NodeSnake / InterlockRAT関連）のNode.jsインプラントを横から監視する特異なモジュールを搭載している。

## 技術的な問題点（根本原因）

### 事実

- **ClickFixによるユーザー自身のコマンド実行とMotW回避**：KongTukeがブラウザフィンガープリント検証のうえクリップボードへ仕込むコマンドは、`cmd.exe` から `curl.exe` や `bitsadmin.exe` を呼び出して `/ue/c/<identifier>` からブートストラップスクリプトを取得する。続いて `curl.exe` で `vclx370.bpl`（SUOMIRATローダー）をダウンロードし、NTFS代替データストリーム（Mark-of-the-Web）を削除してSmartScreen等の警告を回避したうえで、正規署名のEmbarcadero製バイナリ `vclreg.exe -q vclx370.bpl` を最小化起動する（[Elastic Security Labs](https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke)）。
- **正規署名バイナリのDLL読み込み悪用とメモリ常駐**：`vclreg.exe` の `-q` オプションは一見COM登録のように見えるが、内部では `LoadLibraryW` / `GetProcAddress` で指定DLLの `DllRegisterServer` エクスポートを呼び出す。ローダーは同ディレクトリの設定ファイル `t`（`<campaign_token> <C2_host>`）または環境変数（`SUOMI_H` / `SUOMI_K`）、いずれも無効ならDGAからC2先を決定し、内蔵するRust製エージェントを復号・展開してメモリへ手動マップする（同）。
- **オペレーター起動型のSMBワームと既存スクリプト汚染**：C2から `worm` タスクを受けると、`GetAdaptersInfo` と `GetIpNetTable`（ARPキャッシュ）から同一サブネットの近隣ホスト一覧を作り、最大13台並列でTCP 445（SMB）を走査する。応答したホストに対し `NetShareEnum` で共有を列挙し（`IPC$` や `ADMIN$` 等は除外）、Active Directory環境では `DsEnumerateDomainTrustsW` やLDAPでドメイン構成も収集する。書き込み可能な `C$` 共有があれば各ユーザーの `AppData\Roaming\Microsoft\Windows\Themes\` に `vclreg.exe` と `vclx370.dat` を配置してStartupフォルダへ `ThemeCache.cmd` を作成し、さらに共有上の約1MB未満の既存スクリプト（`.bat` / `.cmd` / `.ps1` / `.vbs` / `.vbe` / `.js` / `.jse`）へ `vclimg370` マーカー付きの起動ブロックを注入する（同）。
- **NodeSnake / InterlockRATを狙うNode.js監視モジュール**：`node.exe` プロセスと `GetExtendedTcpTable` の接続先を常時監視し、ハードコードされた6つのIPアドレスへの通信、または特定ホスト名（`AUS1-WHSE-012`）に一致すると監視モードを起動する。`%LOCALAPPDATA%\node` 等から難読化プレフィックス（`a0_0x`）や `websocket` / `encryptdata` / `socks5` を含む `.js` 等のスクリプトを探して先頭にフックを注入し、子プロセス・ファイル・ネットワーク通信や `Buffer` 内容をJSONL形式で `%LOCALAPPDATA%\Microsoft\Windows\Explorer\b0\thumbcache_idx.db` へ記録・暗号化してC2へ送信する（同）。

### 考察

- ワーム機能が自動発火ではなく「オペレーター指示型」である点は重要である。一般消費者ISPまで含む無差別なClickFix配布で広く足場を確保しつつ、企業ネットワークやAD環境に入れた場合だけ `worm` タスクや `bof`（COFF/Beacon Object File実行）を投入する、イニシャルアクセスブローカー（IAB）型の運用に適合した設計といえる。
- 他マルウェア（NodeSnake / InterlockRAT系）のインプラントをピンポイントで監視する機能は、同一アクター陣営内でのデバッグ・動作監視、あるいは別グループの既感染端末・通信を横取りする意図のいずれかが考えられるが、現時点の公開情報だけでは断定できない。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[改ざんWebサイトを閲覧<br/>KongTuke TDSがClickFix偽手順を表示] --> B[利用者がコマンドをコピー＆実行<br/>cmd / curl / bitsadminでスクリプト取得]
    B --> C[vclx370.bplを取得しMotW削除<br/>正規署名vclreg.exe -qでDLLロード]
    C --> D[Rust製SUOMIRATエージェントを<br/>メモリ上へ手動マップ・DGA対応C2接続]
    D --> E[オペレーター指示でwormタスク起動<br/>ARP/AD列挙・TCP 445走査]
    E --> F[C$配下へThemeCache.cmd配置<br/>共有上の既存bat/ps1/jsへ起動コード注入]
    D --> G[node.exe監視モジュール<br/>特定IP通信・難読化JSへフック注入しログ窃取]
```

## なぜ防げなかったか・構造的要因の考察

- **「利用者の意図的操作」に偽装するClickFixの構造的強さ**：ClickFixはソフトウェアの脆弱性ではなく「OS標準の実行UI（Win+R）と正規コマンド（`curl.exe` / `bitsadmin.exe`）」を利用者自身に操作させるため、ブラウザのダウンロード警告やメールゲートウェイの添付検査を素通りする。
- **正規署名バイナリ＋メモリマップによる静的検知の回避**：署名済みの `vclreg.exe` をランチャーとして使い、本体Rustエージェントをディスクへ展開せずメモリへ手動マップし、さらに睡眠難読化（Ekko/Foliage類似）まで組み合わせることで、従来型AVのファイルスキャンを難しくしている。
- **共有フォルダの既存スクリプト汚染による封じ込め困難化**：横展開先で新規ファイルを作るだけでなく、社内で日常運用されている `.bat` や `.ps1` に数行の起動ブロックを紛れ込ませる手法は、インシデント対応で1台を初期化しても共有スクリプト経由で再感染するリスクを高める。

## 運用者向けの具体的な対策と検知ポイント

### 予防・ハードニング

- **不要な「ファイル名を指定して実行（Win+R）」や `curl.exe` / `bitsadmin.exe` の一般ユーザー利用を制限する**。グループポリシーやAppLocker / WDACで、業務上不要なスクリプトインタープリタ・ダウンロードツールの実行経路を絞る。
- **社内SMB（TCP 445）のセグメンテーションと共有書き込み権限の最小化**：クライアント端末間のSMB直接通信をホストファイアウォールで原則禁止し、共有フォルダ上のスクリプト配置領域に対する一般ユーザーの書き込み権限を剥奪する。
- **DNSフィルタリングへのDGA予測リスト適用**：Elasticが公開した365日分のDGA予測ドメインリストをDNSログ監視・ブロック対象に追加する（[Elastic Security Labs](https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke)）。

### 検知・ハンティングのポイント

- **初期侵入（ClickFix）**：`explorer.exe`（Win+R）配下からの `cmd.exe` / `powershell.exe` / `mshta.exe` 起動、および `curl.exe` の `-K` オプションや `bitsadmin /transfer` による `%PUBLIC%` / `%TEMP%` / `%APPDATA%\Microsoft\Windows\Themes` へのスクリプト保存（同）。
- **ローダー・永続化**：`vclreg.exe -q` の実行、`vclx370.bpl` / `vclx370.dat` / `vclimg370-host.exe` / `.vclimg370.tmp` の生成、Startupフォルダの `ThemeCache.cmd`、共有スクリプト内の `vclimg370` / `vclimg370-end` マーカー（同）。
- **Node.js監視モジュール**：`%LOCALAPPDATA%\Microsoft\Windows\Explorer\b0\thumbcache_idx.db` の作成、および `node.exe` からElastic報告の6つのハードコードIPへの通信（同）。

## 参考リンク

- [Elastic Security Labs ― SUOMIRAT: Meet the Rust backdoor distributed via KongTuke with worm capabilities（2026年12月18日）](https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke)
- [Elastic Security Labs 公式ページ](https://www.elastic.co/security-labs)
