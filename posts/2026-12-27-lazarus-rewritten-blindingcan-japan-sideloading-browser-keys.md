---
title: "Lazarus ― 書き換えたバックドアBLINDINGCANを日本の端末で確認"
date: 2026-12-27
region: overseas
tags: [Lazarus, BLINDINGCAN, マルウェア, バックドア, 標的型攻撃, APT, 情報窃取, 不正アクセス]
description: "Gen Threat Labsは、2026年11月に日本の端末で観測したLazarusの侵入を解析し、サービスとして常駐するローダーが読み込む新型のBLINDINGCAN、署名済みMicrosoft実行ファイルを使った3つのDLLサイドローディングの足場、キーロガー、ChromeとEdgeのApp-Bound Encryptionの鍵を取り出すツールを報告した。コードは一から書き直され、X25519の鍵交換、ChaCha20、libcurl、間接システムコールが使われている一方、操作者が使うコマンドと出力形式は以前の版と同じだった。"
---

# Lazarus ― 書き換えたバックドアBLINDINGCANを日本の端末で確認

## 要点

### 影響範囲

- **観測された端末**：Gen Threat Labs は、2026年11月に日本の端末1台で Lazarus の侵入を観測し、サービス内で動くローダー（ステージャー）、それが読み込むバックドア、バックドアが配置したローダー・プラグイン・ツールを捕捉した。新しいローダーを基にした検知により、同じローダー群が日本の別の端末（2026年12月中旬）とフィリピンの端末（2026年9月2日）でも見つかった（[Gen Digital](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)）。
- **分かっていないこと**：最初の侵入経路と、サービスによる永続化が最初に設定された経緯は、最も早い観測より前のことで分かっていない（同）。

### 今すぐやること

- Gen の報告に載っているファイルのハッシュ（SHA-256）、通信先 `coolinfo[.]online` と `directormanage[.]site`、後述のファイルパスやサービス名を手がかりに、端末とネットワークの記録を確認する（[Gen Digital](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)）。
- 侵害が疑われる場合は、ブラウザに保存された認証情報や Cookie が取り出された可能性を考え、パスワードの変更やセッションの無効化を検討する（考察）。

## 登場する組織・サービス

- **Gen Digital（Gen）／Gen Threat Labs**：Gen Digital は Norton、Avast、LifeLock などの個人向けブランドを持つセキュリティ企業。Gen Threat Labs は同社の研究チームで、新しい脅威や詐欺を分析している（[Gen Digital](https://newsroom.gendigital.com/2026-08-03-Gen-Launches-the-Fearless-Planet-Index)）。今回の侵入を観測し、解析を公開した。
- **Lazarus**：北朝鮮との関連が指摘される攻撃グループで、Hidden Cobra とも呼ばれる。BLINDINGCAN は、少なくとも2020年初めから同グループの「Operation Dream Job」キャンペーンに関連して使われてきた遠隔操作型のバックドアで、2020年8月に米国の CISA が初めて公開文書で取り上げた（[The Hacker News](https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html)）。

## 概要

- Gen Threat Labs は2026年12月23日、日本の端末で観測した Lazarus の侵入について、ほぼ全体の攻撃チェーンを解析した報告を公開した（[Gen Digital](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)）。
- 最終的なペイロードは新しい世代の BLINDINGCAN で、コマンドと応答の形式は以前の版を保っているが、コードは一から書き直されている（同）。
- バックドアは、署名済みの Microsoft 実行ファイルを使ったサイドローディングの足場を3つ作り、キーロガーとクリップボード記録のプラグイン、ブラウザの暗号鍵を取り出すツール、公開されている情報窃取ツール ChromElevator を配置した（同）。

## 何が起きたか（時系列）

時刻は UTC。ファイルの作成時刻はテレメトリによる（[Gen Digital](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)）。

| 日付（2026年） | 内容 |
| --- | --- |
| 8月19日 | `coolinfo.online` が登録された |
| 8月27日 | `directormanage.site` が登録された |
| 9月2日 | フィリピンの端末で、`%APPDATA%\ngroks\` にプロキシ DLL `WTSAPI32.dll` が書き込まれた。このツール群の最も早い目撃例 |
| 11月9日 | 主な端末での最も早い痕跡。`%LOCALAPPDATA%\DnsCache\` に `BdeUISrv.exe` |
| 11月11日 | `svchost.exe -k netsvcs -p -s WmdmPmSp` 内のステージャーがバックドアをサービスプロセスにマップ。最初のキーロガーが書き込まれた |
| 11月12日 | バックドアが `OpenAI` の足場（`wkspbroker.exe` と `wininet.dll`）と `DnsCache` のローダーを書き込み、`DnsCache\AppVShNotify.exe` 内で ChromElevator が動作した。同じ日の別のメモリ取得では、スリープ間隔が30分から60分に変えられていた |
| 11月13日 | バックドアが古い版のキーロガーを書き込んだ |
| 11月16日 | バックドアが App-Bound 鍵を取り出すツール（`1.exe`、`1.dll`）と3つ目のキーロガーを書き込んだ |
| 11月18日 | バックドアが `LINE\` に AES 方式のローダーを使う3つ目の足場を書き込んだ |
| 11月23日 | PowerShell が端末上でウィンドウを列挙する補助プログラムをコンパイルした |
| 12月13〜14日 | 日本の2台目の端末に、プロキシローダー `sspicli.dll` と `wininet.dll` が書き込まれた |
| 12月23日 | Gen Digital が解析を公開 |

## 技術的な問題点（仕組み）

**事実（Gen Digital）**

- **サービス内のステージャー**：最初に観測された悪意あるコードは `svchost.exe -k netsvcs -p -s WmdmPmSp` の中で動いていた。`WmdmPmSp` は `netsvcs` サービスグループに載っているが、通常その名前のサービスは登録されておらず、バックドアの永続化コマンドが選ぶ種類の名前だと Gen は説明している。ステージャーはバックドアの縮小版で、C2 との接続を保ち、操作者の指示でバックドア本体を読み込む。C2 への報告では自身を `Loader`、バックドアを `Core` と名乗る（[Gen Digital](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)）。
- **コードページファイルに偽装した設定**：ステージャーは `C:\Windows\System32` に、Windows のコードページ表のような名前のファイル（`C_27098.NLS`〜`C_27102.NLS`）を置き、本体設定、スリープ解除時刻、永続化に使うサービス名などを保存していた。本体設定は ChaCha20 で暗号化されていた（同）。
- **lsass から離れる動き**：バックドアが LSA のセキュリティパッケージとしてインストールされると、起動時に `lsass.exe` がその DLL を読み込む。ステージャーは `lsass.exe` 内で動いていると C2 へ接続せず、`winmgmt` サービスが動くまで待ってから、WMI のサービスホストに DLL を読み込ませる。これにより、起動時の読み込みは LSA 経由で行いながら、通信はサービスホストから出る（同）。
- **新しい BLINDINGCAN**：2025年10月に Gen が解析した BLINDINGCAN とはコードを共有せず、RSA や HC-256 など旧版に特徴的な要素もない。一方で、ファイル転送やタイムスタンプの改変からプロセス一覧、スリープ、設定管理までのコマンド、ドライブ・ディレクトリ一覧の出力形式、登録されていない `netsvcs` 名でのサービス永続化、最大10個の C2 と16文字のキャンペーン識別子を持つ設定は共通している。出力形式は操作者側のサーバーツールが解析するものであり、全面的な書き直しでも同一に保たれていることから、Gen は同じツール群で使うために作られた新しい世代の BLINDINGCAN だと評価している（同）。

| | BLINDINGCAN（2025年10月） | 新しい世代 |
| --- | --- | --- |
| 鍵交換 | RSA-2048 | X25519 |
| セッションの暗号化 | AES-128-CBC | ChaCha20 |
| 文字列の保護 | HC-256、RC4 | Base64 に対する RC4 |
| 圧縮 | zlib（miniz） | LZMA |
| 通信 | WinINet | libcurl |
| リクエスト形式 | ランダムな名前のフォームパラメーター | ランダムな2文字のキーを持つ JSON |
| 設定の保存 | レジストリ値または埋め込みブロック | `C_27098.NLS` ファイル |
| ネイティブ API の呼び出し | 直接の API 呼び出し | 間接システムコール |

- **追加された機能**：新しい世代には、組み込みの管理ツール、親プロセスの偽装、ハンドル操作、LSA による永続化、プラグイン用のスロットが加わった（同）。
- **通信**：ステージャーは `/main.php` へ HTTPS POST を送り、証明書のエラーを無視する。`Content-Type` は `application/x-www-form-urlencoded` だが、本文はリクエストごとに作り直されるランダムな2文字のキーを持つ JSON である。設定された C2 が10回試しても応答しない場合、直接接続ではなくシステムのプロキシ設定を使って再試行する（同）。
- **スリープ中の起床**：スリープ中、ステージャーは30秒ごとにドライブの追加や新しいユーザーセッションの開始を確認し、あれば早く起きる。理由は次のシステム報告のステータスコードに入り、USB ドライブの接続やログオンに操作者が反応できるようになっている（同）。

## 攻撃・侵入経路

```mermaid
flowchart TD
  A[初期侵入<br>経路は不明] --> B[svchost.exe のサービス WmdmPmSp として<br>ステージャーが常駐]
  B --> C[C2 と X25519 で鍵交換し<br>コマンド 0x1C でバックドアを受信]
  C --> D[新型 BLINDINGCAN を<br>サービスプロセス内にメモリ上で読み込み]
  D --> E[サイドローディングの足場を3つ作成<br>OpenAI / DnsCache / LINE]
  E --> F[DnsCache の足場で<br>ChromElevator が動作したとみられる]
  D --> G[キーロガー・クリップボード<br>プラグインを3版配置]
  D --> H[1.exe と 1.dll で<br>ブラウザの App-Bound 鍵を取得]
  D --> I[PowerShell でウィンドウ列挙の<br>補助プログラムをコンパイル]
```

**事実（Gen Digital）**

- **バックドアの配送**：ステージャーのコマンド `0x1C` は、モジュールをダウンロードしてメモリに読み込む。モジュールは LZMA で圧縮された PE で、ステージャーは展開し、末尾の32バイトのチェックサムを確認してから、リロケーション、インポート、TLS コールバックに対応したリフレクティブロードで読み込む（[Gen Digital](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)）。
- **サイドローディングの足場**：1週間の間に、サービス内のバックドアが3つの足場をディスクに書いた。いずれも、`%LOCALAPPDATA%` の下に正規ソフトの名前を付けたフォルダーへ署名済みの Microsoft 実行ファイルをコピーし、その実行ファイルがインポートするシステム DLL の悪意ある複製を同じ場所に置く形だった。アプリケーションのフォルダーにある DLL は `System32` のものより先に読み込まれるため、実行ファイルを起動すると悪意ある DLL が読み込まれる。各 DLL はすべてのエクスポートを `System32` の正規ライブラリへ転送するので、ホストは通常どおり動き、ローダーは別スレッドで動く（同）。

| フォルダー | ホストの実行ファイル | 悪意ある DLL | ペイロードの暗号 |
| --- | --- | --- | --- |
| `%LOCALAPPDATA%\OpenAI\` | `wkspbroker.exe` | `wininet.dll` | ChaCha20 |
| `%LOCALAPPDATA%\DnsCache\` | `AppVShNotify.exe` | `sspicli.dll` | ChaCha20 |
| `%LOCALAPPDATA%\LINE\` | `AppVShNotify.exe` | `sspicli.dll` | AES-256-CBC |

- **ローダーが実行したもの**：暗号化されたペイロードファイルは回収されていない。バックドアが `DnsCache\sspicli.dll` を書いてから5分後、サービスホストから起動された `DnsCache\AppVShNotify.exe` のメモリに ChromElevator が見つかり、`chrome.exe` へ注入用コンポーネントを書き込んでいるところだった。Gen は、ChromElevator が `DnsCache` の足場のペイロードだった可能性が高いとしている。`OpenAI` と `LINE` のホストについては同様の記録がなく、ペイロードは不明である。`LINE` の足場は6日後に別の作りのローダーで作られており、別のものを運んでいた可能性を示唆する（同）。
- **キーロガー**：バックドアは `%LOCALAPPDATA%\Intel\npu.dll` として2版、`%LOCALAPPDATA%\Intel\NPU\mscoree.dll` として1版のキーロガーを書いた。非表示のウィンドウを作り、`RIDEV_INPUTSINK` を付けて生のキーボード入力を登録するため、前面になくてもキー入力を受け取る。Ctrl+C が入力されると0.5秒待ってクリップボードのテキストを保存する。ログは `0xE3` で XOR され、Windows のサムネイルキャッシュに似た名前の `ThumbCaches.db`（キー入力と IP アドレス）と `ClipCaches.db`（クリップボード）に書かれる。古い版は文字列が平文だったが、新しい2版はバックドアと同じ文字列暗号化と間接システムコールの表を持っており、侵入中にプラグインが開発されていたことを示している（同）。
- **App-Bound Encryption の鍵**：Chrome と Edge は、Cookie と保存パスワードを保護する鍵を App-Bound Encryption で暗号化しており、復号できるのはブラウザの elevation service だけで、要求がブラウザ自身から来たかを確認する。11月16日に `OpenAI` フォルダーへ書かれた `1.exe` は、対象のブラウザを必要なら起動し、メインのブラウザプロセスに `1.dll` を読み込ませる。`1.dll` はブラウザ内で `Local State` から `app_bound_encrypted_key` を読み、COM 経由で elevation service の復号を呼び出し、結果を `%TEMP%\abk_chrome.txt` または `%TEMP%\abk_edge.txt` に書く。取り出した鍵により、ブラウザの外で Cookie や保存パスワードを復号できる（同）。
- **ChromElevator**：`DnsCache` の足場で動いていたのは ChromElevator v0.20.0 で、`@xaitax` が公開しているツールである。捕捉された版は Chrome、Chrome Beta、Edge、Brave、Avast Secure Browser に対応し、Cookie、パスワード、決済カード、IBAN、トークンを収集する。操作者は11月12日にこの公開ツールを使い、4日後に App-Bound 鍵だけを取り出す独自の `1.exe`／`1.dll` を配置した（同）。

## なぜ防げなかったか・構造的要因の考察

**考察**

- **操作面を変えずに内部を入れ替える**：Gen は、操作者が扱うコマンドと出力は同じまま、暗号、通信、設定の保存、検知回避が置き換えられたことを、グループがツールを維持する方法を示すものだとしている（[Gen Digital](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)）。コードの一致や旧版に固有の暗号方式に頼る検知は、こうした書き直しで効かなくなる一方、出力形式や永続化の選び方のような振る舞いの共通点は残りやすい（考察）。
- **正規の名前と署名済みプロセスの利用**：設定ファイルはコードページ表、ログはサムネイルキャッシュ、足場のフォルダーは `OpenAI`、`DnsCache`、`LINE` という名前で、ペイロードは署名済みの Microsoft 実行ファイルの中で動く。ファイル名や署名の有無だけでは判断しにくい（考察）。
- **ブラウザの保護をブラウザ自身の中から満たす**：App-Bound Encryption は要求元がブラウザであることを確認するが、ブラウザのプロセスにコードを読み込ませれば、その確認を満たした状態で鍵を取り出せる。端末上で高い権限やコード実行を得た攻撃者に対しては、保存データの暗号化だけでは守れない（考察）。
- **初期侵入が不明**：最初の侵入経路が分かっていないため、入口の対策をこの報告だけから特定することはできない（考察）。

## 運用者向けの具体的な対策と検知ポイント

**事実（Gen Digital）** として報告された痕跡を、確認の手がかりとして整理する。

- **サービス**：通常は登録されていない `netsvcs` グループの名前（今回は `WmdmPmSp`）で動くサービスと、その中で動く不審なコード（[Gen Digital](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)）。
- **ファイル**：`C:\Windows\System32\C_27098.NLS`〜`C_27102.NLS`、`%LOCALAPPDATA%\OpenAI\`・`DnsCache\`・`LINE\` にある署名済み実行ファイルと `wininet.dll`・`sspicli.dll`、`%LOCALAPPDATA%\Intel\npu.dll`、`%LOCALAPPDATA%\Intel\NPU\mscoree.dll`、`ThumbCaches.db`、`ClipCaches.db`、`C:\ProgramData\IconCaches.ini`、`%TEMP%\abk_*.txt`（同）。
- **別の端末**：日本の2台目では `%LOCALAPPDATA%\Programs\Cache\` と `%LOCALAPPDATA%\VirtualStore\Cache\`、フィリピンの端末では `%APPDATA%\ngroks\` にローダーがあった。2台目のローダーは主な端末の ChaCha20 ローダーと同一だが、ペイロードを `dotnet.dll` ではなく `eutil.inf` から読む（同）。
- **通信**：`hxxps://coolinfo[.]online/main[.]php`、`hxxps://directormanage[.]site/main[.]php`（同）。
- **ハッシュ**：Gen の報告の「Indicators of Compromise」に、各ローダー、ステージャー、バックドア、プラグイン、ツールの SHA-256 が掲載されている（同）。

**考察**

- 署名済みの実行ファイルが、普段とは違うフォルダーから同じ名前のシステム DLL を読み込んでいないかを確認する。
- `lsass.exe` が起動時に読み込む LSA パッケージの一覧と、WMI のサービスホストへの DLL 読み込みを確認する。
- ブラウザの elevation service が、通常とは異なる状況で呼ばれていないか、`%TEMP%` に `abk_` で始まるファイルがないかを確認する。

## 参考リンク

- [Gen Digital — An almost complete Lazarus attack chain: new Sideloading, rewritten BLINDINGCAN, & Plugins（2026年12月23日）](https://www.gendigital.com/blog/insights/research/lazarus-blindingcan-attack-chain)
- [The Hacker News — Lazarus Deploys Rewritten BLINDINGCAN With Tools to Decrypt Chrome and Edge Passwords（2026年12月25日）](https://thehackernews.com/2026/12/lazarus-deploys-rewritten-blindingcan.html)
- [Security Affairs — Lazarus Rewrites BLINDINGCAN Backdoor After Intrusion in Japan（2026年12月26日）](https://securityaffairs.com/206492/cyber-warfare-2/lazarus-rewrites-blindingcan-backdoor-after-intrusion-in-japan.html)
