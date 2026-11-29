---
title: "Q-Dir・DesktopOK ― 公式サイトの配布物がRAT入りに差し替えられた"
date: 2026-11-29
region: overseas
tags: [Q-Dir, DesktopOK, SoftwareOK, サプライチェーン, アップデート改ざん, マルウェア, Windows, 注意喚起]
description: "AhnLabのASECは、SoftwareOKの公式サイトで配られたQ-Dir 12.83〜12.85とDesktopOK 12.82・12.85の一部のインストーラーが改ざんされ、本物のアプリを動かしながらPythonのRAT（遠隔操作マルウェア）を入れるようになっていたと報告した。直接のダウンロードだけでなく、入れてあるアプリの更新機能でも感染した記録があり、差し替えの方法と期間は分かっていない。"
---

# Q-Dir・DesktopOK ― 公式サイトの配布物がRAT入りに差し替えられた

## 要点

### 影響を受けるもの

- **SoftwareOKの公式サイトから配られたQ-DirとDesktopOKのインストーラーの一部**。AhnLabのASECは2026年11月26日、公式の配布ページから落としたファイルと、入れてあるアプリの更新の両方で悪意あるファイルが作られていたと報告した（[ASEC](https://asec.ahnlab.com/en/96827/)）。
- 差し替えが確認された版（同）：
  - **Q-Dir** 12.83.0.0、12.84.0.0、12.85.0.0
  - **DesktopOK** 12.82.0.0、12.85.0.0
- 上の版のファイルがすべて悪意あるものだったわけではない。ASECは正規と悪意あるファイルのSHA-256を版ごとに公開している（同）。逆に、上の版でなくても、配布されていた期間にインストールや更新をした人は感染の恐れがあるとしている（同）。
- どうやって正規のファイルが差し替えられたのか、いつからいつまで配られていたのかは特定されていない（同）。開発者は11月28日（米国時間）時点でBleepingComputerの問い合わせに答えていない（[BleepingComputer](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)）。

### 今すぐやること

- **最近Q-Dir・DesktopOKを入れた、または更新した端末を調べる**。アンインストールして入れ直すだけでは、すでに入ったRATは消えない（[ASEC](https://asec.ahnlab.com/en/96827/)）。
- 次の痕跡を探す（同）：
  - タスクスケジューラの `\UPnp\MicrosoftEdge_dcntel`
  - `C:\ProgramData\Microsoft\DeviceSync\b2` または `C:\ProgramData\DeviceSync\b2` にある `py39\pythonw.exe` と `py39\agent\py_client_dsv2.py`
  - `C:\Users\Public\` に置かれたQ-Dir・DesktopOKの実行ファイル
  - `mail.c1a2[.]top` への通信、`8.210.69[.]51:9876` への通信
- 見つかったら端末をネットワークから外し、追加のマルウェアの実行やデータの持ち出しがないかを調べる（同）。RATは画面やファイルにアクセスできるので、その端末で使っていたパスワードやトークンも作り直す対象になる（作り直しの提案は考察）。
- 入れ直すときは、落としたファイルのSHA-256が配布ページに載っている値と一致するかを確かめてから実行する（同）。

## 登場する組織・サービス

- **SoftwareOK**：Q-Dir、DesktopOK、WinScan2PDFなど、Windows向けの無料ツールを配っているサイト（[ASEC](https://asec.ahnlab.com/en/96827/)）。開発者はNenad Hrg氏で、今回は公式の配布経路そのものが悪用された（同、[BleepingComputer](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)）。
- **Q-Dir**：画面を最大4つに分けてフォルダーを並べて見られる、Windows向けのファイルマネージャー（[SoftwareOK](https://www.softwareok.com/?seite=Freeware/Q-Dir)）。
- **DesktopOK**：デスクトップのアイコンの並びを保存・復元するツール。モニターの切り替えや解像度の変更でアイコンが崩れたときに使う（[BleepingComputer](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)）。BleepingComputerは、どちらも一般向けの定番ではないが、IT担当者や管理者に使われていると書いている（同）。
- **AhnLab／ASEC**：AhnLabは韓国のセキュリティ企業で、ASEC（AhnLab SEcurity intelligence Center）はその脅威分析組織（[ASEC](https://asec.ahnlab.com/en/96827/)、[AhnLab](https://www.ahnlab.com/en)）。今回の改ざんを確認して報告した。

## 概要

- ASECの分析時点で、公式サイトから落とした一部のインストーラーのSHA-256が、配布ページに載っている値と一致しなかった（[ASEC](https://asec.ahnlab.com/en/96827/)）。
- 改ざんされたインストーラーは、中に本物のQ-Dir・DesktopOKを持っていて、それを動かして利用者を安心させる一方、外部のサーバーからPython製のRATを落として入れる（同）。
- 中に入っていた本物の実行ファイルは配布ページのハッシュと一致し、開発者Nenad Hrg氏の有効なデジタル署名も付いていた（同）。BleepingComputerは、改ざん版は正規の開発者に発行された証明書で署名されていたと書いている（[BleepingComputer](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)）。外側のインストーラー自体が署名されていたかは、ASECの文章からははっきり読み取れない。
- BleepingComputerによると、ASECの確認のきっかけは約2週間前からの利用者の苦情だった（同）。

> この記事では、ASECの分析レポートとSoftwareOKのサイトで確認できる内容を「事実」としています。開発者からの説明はまだなく、差し替えの方法や期間は分かっていません。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日付 | 出来事 |
| --- | --- |
| 10月24日〜11月21日 | SoftwareOKの更新履歴によると、Q-Dirは12.82（10/24）、12.83（11/4）、12.84（11/13）、12.85（11/21）が公開された。DesktopOKは12.82（10/28）、12.84（11/15）、12.85（11/19）（[SoftwareOK: Q-Dir](https://www.softwareok.com/?seite=Freeware/Q-Dir)、[SoftwareOK: DesktopOK](https://www.softwareok.com/?seite=Freeware/DesktopOK)） |
| 時期不明 | 一部の版のインストーラーが悪意あるものに差し替えられる（[ASEC](https://asec.ahnlab.com/en/96827/)。期間は特定されていない） |
| 11月中旬ごろ | 利用者の苦情が出始める（[BleepingComputer](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)の「2週間前から」という記述による） |
| 11月26日 | ASECが分析レポートを公開（[ASEC](https://asec.ahnlab.com/en/96827/)） |
| 11月28日（米国時間） | BleepingComputerが報道。開発者は問い合わせに未回答（[BleepingComputer](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)） |

## 技術的な問題点（根本原因）

### ASECの分析で分かっていること（事実：[ASEC](https://asec.ahnlab.com/en/96827/)）

- インストーラーを実行すると、中に入っている本物のプログラムを `C:\Users\Public\` に書き出して起動する。画面ではQ-Dir・DesktopOKがふつうに動く。
- 同時に `mail.c1a2[.]top` から2つのファイルを落とす：正規の7-Zipの展開ツール `7zr.exe` と、Pythonの実行環境とRATをまとめた `dsv2_py39_agent.7z`。Pythonの実行環境ごと持ち込むので、端末にPythonが入っていなくても動く。
- RATは `C:\ProgramData\Microsoft\DeviceSync\b2`（だめなら `C:\ProgramData\DeviceSync\b2`）に置かれ、タスクスケジューラに `\UPnp\MicrosoftEdge_dcntel` を登録して、`pythonw.exe` で `py_client_dsv2.py` を動かし続ける。
- C2は `8.210.69[.]51:9876`。できること：シェルコマンドの実行、Pythonコードの実行、ファイルの送受信、画面の撮影、OSとシステム情報の収集。
- 動いているプロセスを、中に持っている1,206個のプロセス名の一覧と照らし合わせ、どのセキュリティ製品が入っているかをC2に送る。一覧にはAhnLab V3などの韓国製品と、CrowdStrike Falcon、SentinelOne、Trend Microなど海外製品が入っている。
- Pythonコードのコメントとセキュリティ製品の一覧に中国語が使われていた。ASECは、開発者や攻撃者が中国語の環境と関係している可能性を示している（帰属の断定ではない）。

### SoftwareOKのサイトに書かれていること（事実）

- Q-Dirの更新履歴では、12.84（11/13）と12.85（11/21）の理由がどちらも「Windowsのウイルス誤検知に対応するための更新」とされている。12.84には「実際にはウイルスはなかったが、セキュリティ上の理由で行った」とある（[SoftwareOK: Q-Dir](https://www.softwareok.com/?seite=Freeware/Q-Dir)）。
- 12.82（10/24）では、EVのコード署名証明書と、Q-Dir.exeの中のSHAハッシュを取り入れたとある（同）。

### 分かっていないこと

- 正規のファイルがどうやって差し替えられたか（Webサーバーへの侵入、開発者の端末やアカウント、配布の仕組みなど）。ASECも特定できていない（[ASEC](https://asec.ahnlab.com/en/96827/)）。
- 更新機能がどこからファイルを取ってくるのか、更新時に署名やハッシュを確かめているのか。
- 悪意あるファイルが配られていた期間と、ダウンロードされた数。

### 考察

- 「誤検知」とされた検知が、実は改ざんされたファイルへの正しい検知だった可能性はある。ただし、時期が重なっているだけで、つながりを示す情報はない。開発者の説明を待つ必要がある。
- 配布ページのハッシュとファイルの中身が食い違っていたことから、少なくとも分析の時点では、配布ファイルだけが差し替えられ、ページの表示は元のままだった。ハッシュを確かめる利用者なら気づけた形で、ページのハッシュを確かめることには意味があった。一方で、攻撃者がページも書き換えられる立場なら、同じサーバーに置かれたハッシュは決め手にならない。
- 本物の署名付きプログラムを中に入れて動かす作りは、署名を見ても、起動した見た目でも、異常に気づきにくい。外側のインストーラーに署名がなかったのなら、検知の手がかりは「外側の署名」になる。

## 攻撃・侵入経路

ASECのレポートから組み立てた流れ。①の方法は分かっていない。

```mermaid
flowchart TD
    A[攻撃者] -->|① 方法は不明| B[SoftwareOKの配布ファイル<br/>Q-Dir・DesktopOKのインストーラー]
    B --> C[公式ページからのダウンロード]
    B --> D[入れてあるアプリの更新機能]
    C --> E[改ざん版インストーラーを実行]
    D --> E
    E --> F[本物のQ-Dir・DesktopOKを<br/>C:\Users\Public に置いて起動]
    E -->|mail.c1a2.top| G[7zr.exe と<br/>Python環境入りRATを取得]
    G --> H[ProgramData の DeviceSync\b2 に展開<br/>タスク UPnp\MicrosoftEdge_dcntel で常駐]
    H -->|8.210.69.51:9876| I[C2: コマンド・Python実行<br/>ファイル送受信・画面撮影]
    H --> J[入っているセキュリティ製品を<br/>1,206個の名前と照合してC2へ]
```

## なぜ防げなかったか・構造的要因の考察

- **公式サイトと更新機能は信頼される**：利用者は「公式から落とした」「アプリが自分で更新した」ことを安全の根拠にしがちで、ASECもこの信頼が悪用されたと書いている（[ASEC](https://asec.ahnlab.com/en/96827/)）。個人が作る無料ツールは、配布サーバーやビルド環境の守りが企業ほど厚くないことが多く、狙われると影響が利用者全員に及ぶ（考察）。
- **管理者の端末に入る**：Q-DirやDesktopOKはIT担当者や管理者に使われている（[BleepingComputer](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)）。管理者の端末で画面撮影やファイル送受信ができれば、社内の別のシステムへの足がかりになりうる。RATがまずセキュリティ製品を調べるのは、次に何をするかを決めるためとASECは見ている（[ASEC](https://asec.ahnlab.com/en/96827/)）。
- **同じ型の事件が続いている**：本物のプログラムと一緒にPythonの常駐プログラムを入れる作りは、検索広告から配られた[改ざん版RVTools](/security-notes/notes/2026-11-03-trojanized-rvtools-malvertising-unc2465-devicesync/)にも見られた。こちらは偽サイトだったが、今回は本物の配布経路だった点が違う。名前（DeviceSync）が似ているが、両者のつながりを示す情報はない。公式の更新経路が乗っ取られた例としては、[cPGuard](/security-notes/notes/2026-11-04-cpguard-update-channel-hijack-backdoor-shadow-collection/)や[NIKKEのPCランチャー](/security-notes/notes/2026-11-05-nikke-pc-launcher-cdn-scripts-tampered-k2f-agent/)がある（考察）。

## 運用者向けの具体的な対策と検知ポイント

### Q-Dir・DesktopOKの利用者・管理者

- ASECの表のハッシュと、手元のインストーラーや更新で落ちたファイルを照らし合わせる（[ASEC](https://asec.ahnlab.com/en/96827/)）。
- EDRや資産管理ツールで、`C:\ProgramData\**\DeviceSync\b2\py39\pythonw.exe` の実行、`\UPnp\` 配下のスケジュールタスク、`C:\Users\Public\` からのQ-Dir・DesktopOKの起動、`mail.c1a2[.]top`・`8.210.69[.]51` への通信を探す（同。検知ルールの形にしたのは考察）。
- 感染が見つかった端末は隔離し、ふだんその端末から使っていた管理用の認証情報を作り直す（考察）。

### 組織として（考察）

- **フリーソフトの入手経路を決める**：社内で使ってよいフリーソフトを決め、検証済みのファイルを社内の配布場所から入れる。個々の端末でアプリが勝手に更新する機能は、管理者の端末では止めることも考える。
- **「誤検知」で片付けない**：セキュリティ製品がよく使うツールに反応したとき、配布元が「誤検知」と言っていても、ハッシュや署名者、通信先を自分で確かめる。
- **配布する側は来歴を残す**：ビルドから配布まで署名とハッシュの確認を通し、配布ページの値と実際のファイルが一致するかを定期的に確かめる（ASECが配布者向けに挙げている対策：[ASEC](https://asec.ahnlab.com/en/96827/)）。

## 参考リンク

- [ASEC: Software Supply Chain Attack via the Official SoftwareOK Website: Tampering with Q-Dir and DesktopOK Installation Files（2026年11月26日）](https://asec.ahnlab.com/en/96827/)
- [BleepingComputer: Q-Dir and DesktopOK Windows utilities compromised to push Python RAT（2026年11月28日）](https://www.bleepingcomputer.com/news/security/q-dir-and-desktopok-windows-utilities-compromised-to-push-python-rat/)
- [The Hacker News: Hackers Trojanize Official Q-Dir and DesktopOK Downloads to Deliver Remote Access Malware](https://thehackernews.com/2026/11/hackers-trojanize-official-q-dir-and.html)
- [SoftwareOK: Q-Dir](https://www.softwareok.com/?seite=Freeware/Q-Dir)
- [SoftwareOK: DesktopOK](https://www.softwareok.com/?seite=Freeware/DesktopOK)
- [AhnLab](https://www.ahnlab.com/en)
