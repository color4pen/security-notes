---
title: "ShadowWraith ― 送られたC#をメモリ上でコンパイルして実行するバックドア"
date: 2026-12-13
region: overseas
tags: [ShadowWraith, Secret Blizzard, Turla, Storm-2453, バックドア, 標的型攻撃, Windows, FrostyStash]
description: "Microsoftは12月11日、ロシアのSecret Blizzard（Turla）の下位集団とみるStorm-2453が使う.NET製バックドア「ShadowWraith」を解析・公表した。攻撃者が送るC#のソースを感染端末のメモリ上でコンパイルして実行し、通信はメッセージごとに使い捨てのAES鍵とRSA、署名、XORの多層で守る。あわせて、GoogleがSTOCKSTAYと呼ぶ3プロセス構成の「FrostyStash」と、.NETのGUIDメタデータを鍵にする難読化「FrostyMorph」も分析した。侵入経路や被害組織数は示されていない。"
---

# ShadowWraith ― 送られたC#をメモリ上でコンパイルして実行するバックドア

## 要点

### 何が起きたか

- **Microsoftが、ロシアの国家系攻撃者Secret Blizzardの.NET製ツールを解析して公表した**。中心はバックドア「ShadowWraith」で、ほかに多コンポーネント型の「FrostyStash」（別名STOCKSTAY）と、独自の難読化ツール「FrostyMorph」（別名K1MORPHER）を扱っている（[Microsoft（2026年12月11日）](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。
- **ShadowWraithは、攻撃者が送ったC#（.NET）のソースコードを、感染端末のメモリ上でコンパイルして実行する**。1回だけ実行するか、モジュールとしてメモリに残して使い回すかを選べる（同）。動作が実行ファイルに固定されず、感染後に決まる（[The Hacker News](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)）。
- **通信の守りが厚い**。送信のたびに新しい32バイトのAES鍵で暗号化し、その鍵をRSAで包み、署名を付け、さらにXORで難読化してHTTPSのPOSTで送る（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。
- **使っているのはStorm-2453**。Microsoftは、Secret Blizzardの下位集団と中程度の確度で評価しており、主にアジアと中東のネットワークを狙う（同）。

### 対象

- Windows（64ビットの.NET実行ファイル）（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。
- 特定の脆弱性の話ではない。解析は侵入後に使われる道具が中心で、**いつから使われているか、どう端末に届くか、何組織が被害を受けたかは示されていない**（[The Hacker News](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)）。

### 今すぐやること

- **公表されたハッシュ値と検出名で、自組織の端末を調べる**（IoCは本記事の末尾。[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。
- **EDRのブロックモード、改ざん防止（tamper protection）、クラウド保護を有効にする**（同）。
- 外務、防衛、政府機関やその取引先は、とくに優先して確認する（考察。Secret Blizzardの主な標的は[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)による）。

## 登場する組織・サービス

- **Microsoft Threat Intelligence**：Microsoftの脅威分析チーム。今回、ShadowWraith、FrostyStash、FrostyMorphを解析し、検出名と対策を公表した。FrostyMorphの難読化を解除するツールもGitHubで公開している（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。
- **Secret Blizzard（Turla）**：ロシアの国家系の攻撃グループ。米CISAは、ロシア連邦保安庁（FSB）の第16センターによるものとしている。他社はTurla、VENOMOUS BEAR、Snakeなどと呼ぶ。主な標的は外務省、大使館、政府機関、国防省、防衛関連企業で、文書、PDF、メールを集めて持ち出す（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。
- **Storm-2453**：MicrosoftがShadowWraithの使い手として追う集団。Secret Blizzardの下位集団と中程度の確度で評価され、主にアジアと中東を狙う。ウクライナも積極的に狙っている（同）。
- **Google Threat Intelligence Group（GTIG）**：2026年6月にFrostyStashを「STOCKSTAY」として初めて公表した。Turlaが少なくとも2022年12月から開発・使用し、ウクライナの政府・軍やイタリアの外交政策に関わる組織に使ったとしている（[Google Cloud](https://cloud.google.com/blog/topics/threat-intelligence/stockstay-turla-intelligence-gathering)）。

## 概要

- Microsoftは、Secret Blizzardが長期間のアクセスと情報収集のために、モジュール構造、多層の通信、独自の難読化を備えた.NET製の諜報用フレームワークを多用していると説明する。同社は2026年5月に、同じグループのP2P型ボットネット「Kazuar」も解析している（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。
- FrostyStashはSecret BlizzardのKazuarを使う下位集団が使い、主に欧州、アジア、南米を狙う。ShadowWraithのStorm-2453と同じく、ウクライナも狙っている（同）。
- 解析したShadowWraithは1つの検体（SHA-256 c215f5a8…）が中心（同）。

> この記事では、Microsoftの解析とGTIGの公表（いずれも筆者が原文を確認）を「事実」とします。The Hacker Newsの報道に基づく記述はその旨を明記します。筆者の推測や意見は「考察」として分けます。

## 技術的な問題点（根本原因）

### ShadowWraithの仕組み（事実）

すべて[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)による。

- **その場でコンパイルして実行**：攻撃者から届いたC#のソースを、メモリ上で動的にコンパイルして実行する。「1回だけ実行」と「モジュールとして常駐」の2通りがあり、常駐させる場合は参照リストを解析して別のクラスとしてコンパイルし、後で再利用する。
- **できること**：C#コードの実行、ポーリング間隔の変更、識別子の返却、設定の読み書き、一時データの消去、C2への登録、実行の停止、自身と痕跡の削除、メモリ上のモジュールの一覧・読み込み・削除、C2の接続先の追加・削除。
- **設定**：所定のパスにあるXMLの設定ファイルを読むか、埋め込みの暗号化設定を使う。解析時点では埋め込み設定の使用しか確認されていないが、攻撃の後の段階や最初の侵入時にファイルを読ませる可能性があるとMicrosoftはみている。埋め込み設定はハードコードされた鍵とソルトを使ったAESで復号される。シンボルは難読化されて削られている。
- **1つの設定に複数のC2**：公開された設定例には、WordPressのプラグインのディレクトリ（`wp-content/plugins/advanced-custom-fields-pro/`）配下を指す`.jp`ドメインのURLが入っていた。
- **4層の通信保護**：
  1. 平文を `[内部コード];[フラグ];[設定データ]` の形に整える。
  2. 汎用の暗号化層（観測された設定ではRSA_AES）。メッセージごとに新しい32バイトのAES鍵で暗号化し、AES鍵を設定内のRSA公開鍵で包む。暗号文のSHA1ハッシュに、端末で生成した秘密鍵で署名する。
  3. C2ごとの伝送層（観測された設定ではXOR方式）。ランダムな51バイトを生成し、それを伝送鍵とXORしたものと、ペイロードをそのランダム値とXORしたものをつなげる。
  4. エンコードしてHTTPSのPOSTで送る。
- **最初の登録**：初回はハードコードされたビルド識別子を先頭に付け、設定と新たに作った公開鍵を送る。以後はサーバーがこの公開鍵で端末向けの通信を暗号化できる。

### FrostyStash（STOCKSTAY）とFrostyMorph（事実）

- **3つのプロセスで役割を分ける**：中継役（bridge）、ネットワーク、システムの3つのコンポーネントで構成され、いずれも隠しウィンドウのWinFormsアプリとして動く。bridgeは設定を読み、SQLiteのデータベース（Market／News／Tradeの3テーブル）で状態を持ち、ネットワーク側がC2とのWebSocket通信を、システム側が端末上の操作を担う（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。
- **プロセス間はWindowsメッセージでやり取り**：各コンポーネントが特定のタイトルのウィンドウを作り、相手のウィンドウをタイトルで探してCOPYDATASTRUCTでJSONを渡す（同）。
- **システム側の機能**：端末情報の収集、ファイルの検索、ZIPへの圧縮とBase64化、ファイルの書き込み・削除、画面の撮影、プロセスの起動と出力の取得（同）。
- **偽装**：GTIGによれば、STOCKSTAYはもともと株価表示ツールに偽装しており、2025年にはPDFビューアーや電卓に偽装した亜種も見つかっている（[Google Cloud](https://cloud.google.com/blog/topics/threat-intelligence/stockstay-turla-intelligence-gathering)）。
- **FrostyMorphの鍵の置き場所**：よく使うデータ型を難読化して実行時に戻す。復号の鍵を、.NETアセンブリに埋め込まれたGUIDのメタデータから作り、乱数生成にSquirrel3を使う。GUIDは通常プログラムのロジックから参照されないため、鍵が通常のコードの外に置かれる（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。

### 考察

- 機能を「後から送るソース」に任せる設計では、検体を手に入れても、実際に何をされたかは通信の中身次第になる。通信は使い捨て鍵とRSAで守られているため、ネットワークを記録していても後から復号するのは難しい。調査では、端末側でのコンパイルの痕跡（.NETのコンパイラ関連の動き）やプロセスの振る舞いに頼る比重が大きくなる。
- C2の例が、WordPressのプラグインのディレクトリを指す日本のドメインだった点は、日本のWebサイトが中継点として使われうることを示している。正規サイトが乗っ取られたものかどうかはMicrosoftは書いておらず、確かなことは言えない。

## 攻撃・侵入経路

侵入経路は公表されていないため、図は侵入後の動きのみ。

```mermaid
flowchart TD
    A[Storm-2453<br/>（Secret Blizzardの下位集団と評価）] -.->|侵入経路は非公表| B[Windows端末で<br/>ShadowWraith実行]
    B --> C[埋め込み設定をAESで復号<br/>複数のC2を保持]
    C --> D[登録要求：設定と公開鍵を送信]
    D --> E[使い捨てAES鍵＋RSA＋署名<br/>→XOR→HTTPS POST]
    E --> F[C2からC#ソースを受信]
    F --> G[メモリ上でコンパイル]
    G --> H[1回だけ実行]
    G --> I[モジュールとして常駐・再利用]
```

## なぜ防げなかったか・構造的要因の考察

- **ファイルに機能が書かれていない**：中核の機能が後から送られるソースとメモリ上のコンパイルで決まるため、ファイルの静的な解析で能力を見積もりにくい（考察。動作が感染後に決まる点は[The Hacker News](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)）。
- **解析を遅らせる作りが重ねられている**：シンボルの難読化、埋め込み設定の暗号化、FrostyMorphのように鍵をメタデータに隠す手法、複数プロセスに機能を分ける構成は、いずれも解析者の手間を増やす。Microsoftは、多コンポーネント構成について、全体を理解するには複数のコンポーネントがそろっている必要があると指摘している（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）。
- **長く使われ、少しずつ変わる**：GTIGは、STOCKSTAYが少なくとも2022年12月から継続的に開発されてきたとしている（[Google Cloud](https://cloud.google.com/blog/topics/threat-intelligence/stockstay-turla-intelligence-gathering)）。ハッシュ値だけに頼る検知は、亜種が出るたびに後手に回る（考察）。

## 運用者向けの具体的な対策と検知ポイント

### Microsoftの推奨

すべて[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)による。

- Microsoft Defender for Endpointで改ざん防止を有効にし、EDRをブロックモードで動かす。調査と修復を完全自動モードにする。
- クラウド保護とリアルタイム保護を有効にする。Defender for Office 365のSafe LinksとSafe Attachmentsを有効にする。
- ファイアウォールで外部への送信方向のRDP接続を制限する。
- 攻撃面の縮小（ASR）ルールのうち、難読化されたスクリプトの実行のブロック、メールからの実行可能コンテンツのブロック、PsExec・WMI由来のプロセス作成のブロック、普及度・経過日数・信頼リストの条件を満たさない実行ファイルのブロックを適用する。
- 検出名：`Backdoor:Win64/ShadowWraith.A!dha`、`Backdoor:MSIL/ShadowWraith.B!dha`、`HackTool:MSIL/FrostyStash.*`、`HackTool:MSIL/FrostyMorph.A!dha`、Defender for Endpointの「Secret Blizzard actor activity detected」。
- FrostyMorphの難読化解除ツールが [microsoft/MIRAGE](https://github.com/microsoft/MIRAGE/tree/main/projects/FrostyMorph/FrostyMorphDeobfuscator) で公開されている。

### IoC（SHA-256）

| 値 | 内容 |
| --- | --- |
| `c215f5a83d31fcf0e4c09866676c553a934c0885aed6914c41cbce9b56bc7f16` | ShadowWraith |
| `5e83b384a2f3d824611152e9dc7e7537b8f97908a9e86920ad83ecffa8687b71` | ShadowWraith |
| `2af7b513c05e76d7da5f75bb0a223c894a706c99ef2c2ddfe4eae542f95a08e0` | FrostyStash bridge |
| `dfd5cb91d06b9649d4cab500343af80ad1144a9e46641cc406f43dd169003c22` | FrostyStash network |
| `e1d16fb635060d23e889b0617d77f0cf06d00cc19b43a2c8b5ac53ac027ac722` | FrostyStash system |

（[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)）

### 考察

- 業務で.NETのコンパイルを行わない端末で、一般的なアプリのプロセスがコンパイラ関連の処理を行っていないかを見る。
- タイトルだけを持つ隠しウィンドウ同士がWM_COPYDATAでやり取りする、見慣れないWinFormsアプリが複数同時に常駐している、といった振る舞いはFrostyStashの特徴と合う。EDRのプロセスツリーで確認する。
- 自社のWordPressサイトの `wp-content/plugins/` 配下に、プラグイン本来のものではないPHPファイルが置かれていないかを確認する。自社サイトが他組織への攻撃の中継に使われることもありうる。

## 参考リンク

- [Microsoft：ShadowWraith & FrostyMorph: Reverse engineering Secret Blizzard's .NET arsenal（2026年12月11日）](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)
- [Google Cloud（GTIG）：STOCKSTAY Another Day: The Latest Addition to Turla's Intelligence Gathering Apparatus](https://cloud.google.com/blog/topics/threat-intelligence/stockstay-turla-intelligence-gathering)
- [The Hacker News：Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in Memory（2026年12月12日）](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)
- [GitHub：microsoft/MIRAGE FrostyMorphDeobfuscator](https://github.com/microsoft/MIRAGE/tree/main/projects/FrostyMorph/FrostyMorphDeobfuscator)
