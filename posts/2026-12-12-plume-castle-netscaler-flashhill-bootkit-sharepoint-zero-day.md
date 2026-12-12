---
title: "PLUME CASTLE ― NetScalerにブートキット、SharePointのゼロデイも悪用"
date: 2026-12-12
region: overseas
tags: [PLUME CASTLE, 標的型攻撃, APT, ゼロデイ, 悪用確認, 認証回避, ブートキット, メモリ常駐型マルウェア, Webシェル, NetScaler, SharePoint, CVE-2026-56164, 不正アクセス, 情報漏えい]
description: "Google（GTIGとMandiant）は12月11日、中国系とみられる諜報グループPLUME CASTLEが2025年7月〜2026年7月に北米と欧州の通信・航空宇宙などに長期間侵入していたと公表した。NetScalerのブートローダーを差し替えるブートキットFLASHHILLはファームウェア更新後も残り、SharePointでは7月に修正された認証回避CVE-2026-56164を5月からゼロデイとして悪用していた。"
---

# PLUME CASTLE ― NetScalerにブートキット、SharePointのゼロデイも悪用

## 要点

### 何が起きたか

- **パッチや再起動では追い出せない諜報活動**。Google Threat Intelligence Group（GTIG）とMandiantは、2025年7月から2026年7月にかけて、中国系とみられる諜報グループPLUME CASTLE（旧UNC6851）による数か月単位の侵入を複数調査したと公表した。標的は北米と欧州の通信、航空宇宙などの組織で、知的財産を含むデータが盗まれた（[GTIG（2026年12月11日）](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- **NetScalerでは、起動の仕組みそのものに潜んだ**。ブートキット「FLASHHILL」が`/flash/boot/loader`を置き換え、起動のたびにメモリ上のシステムへWebシェルやroot権限のシェルを仕込み直す。ファームウェアの更新時には、偽の`tar`（SMOKEHILL）がFLASHHILLを退避・復元するため、再起動、設定の初期化、パッチ、ファームウェア更新のいずれでも消えない（同）。
- **SharePointでは、ゼロデイで「入り直した」**。5月の更新で一度防がれたあと、攻撃者は認証回避の脆弱性CVE-2026-56164を、Microsoftが7月に修正する前の5月からゼロデイとして悪用し、パッチを当てたばかりのSharePointにメモリだけで動くマルウェアを戻した（同）。
- **Windows側ではディスクに痕跡をほとんど残さない**。30のプラグインを持つ.NETの攻撃基盤「COLDSTART」がIISやWinRMのプロセスのメモリ内だけで動き、ログの改ざんやAMSI・ETWの無効化まで行った（同）。

### 影響バージョン

- **SharePoint（CVE-2026-56164）**：GTIGは、次のビルド以降への更新を全ファームのノードで求めている。Subscription Edition：16.0.19725.20434、2019：16.0.10417.20175、2016：16.0.5561.1001（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- **NetScaler**：どの脆弱性で侵入されたかは明らかになっていない。GTIGは「NetScalerの脆弱性とみられるもの」とだけ書いている（同）。

### 今すぐやること

- **SharePointを上のビルド以降にする**（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- **NetScalerを、NetScaler ConsoleのIoC機能で調べ、加えて改ざんされうるファイルを直接確認する**。「侵害なし」の結果でも安全とは限らないとNetScaler自身が注意している（同）。
- **NetScalerの設定（`ns.conf`）に、特定のHTTPヘッダーで認証を素通りさせる規則がないか確認する**（`Sec-Fetch-VpnAuth`、`Sec-Fetch-Vpnmfa`）（同）。
- **侵害を疑うなら、再起動の前にメモリを保全し、機器は「掃除」ではなく作り直す**（同）。

## 登場する組織・サービス

- **PLUME CASTLE**：GTIGが追跡する、中国系とみられるサイバー諜報グループ（旧称UNC6851）。Microsoftが「Storm-2562」と呼ぶ活動と重なる（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- **Google Threat Intelligence Group（GTIG）／Mandiant**：Googleの脅威インテリジェンス部門と、侵害調査・対応を行うコンサルティング部門。今回、侵入の調査を行い、分析を公表した（同）。Mandiantはゼロデイの詳細をMicrosoftに提供した（同）。
- **NetScaler（旧Citrix ADC／Gateway）**：Webアプリや遠隔アクセスの入口に置き、通信の振り分けや認証を行う製品。ハードウェア、仮想マシン、コンテナなどの形で提供される（[NetScaler](https://www.netscaler.com/)）。今回、境界の足場として乗っ取られた。
- **Microsoft SharePoint Server**：組織内で文書を共有・公開するための、自社で設置する製品。今回、外部に公開されたサーバーが入口になった（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- **Citrix StoreFront**：Citrixの製品で、今回の環境ではNetScalerの奥に置かれ、IIS上で動いていた。NetScalerから社内のWindowsドメインへ入る中継点になった（同）。

## 概要

- 侵入の道は2つ。①外部公開のSharePointを直接攻撃する、②境界のNetScalerを乗っ取り、奥のStoreFront（IIS）を経て社内のWindowsドメインへ入る。どちらも最後は、ASP.NETの暗号鍵の窃取、WinRMを使ったファイルを残さない横展開、COLDSTARTのメモリ内での実行に行き着く（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- 攻撃元を隠すため、乗っ取ったVoIP／PBX機器、NAS、ルーターでできた中継網を使っていたとみられる（同）。
- 検知されたと感じると数週間活動を止め、その後戻ってくる。1件では、SharePointの更新作業中にPEATWIREが検知されると3週間止まり、そのあとCVE-2026-56164で入り直した（同）。
- GTIGは、ゼロデイと既知の脆弱性の両方を使っていることから、PLUME CASTLEが脆弱性の発見と攻撃コードの開発の力を持つか、外部から攻撃コードを継続的に入手できると中程度の確度で評価している（同）。

> この記事では、GTIG／Mandiantの公表（筆者が原文を確認）を「事実」とします。中国との関係はGTIGの評価です。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 時期 | 出来事 |
| --- | --- |
| 2025年5月・7月 | 分析されたFLASHHILLの2つの版がビルドされる（後の版はNetScalerの起動画面の表示を装い、ファイルの日時も偽装）（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)） |
| 2025年7月〜2026年7月 | GTIGとMandiantが複数の侵入を調査（同） |
| 2026年初め | 脆弱性とみられるものを突き、SharePointのメモリ内でCOLDSTARTを動かす（同） |
| 2026年5月 | MicrosoftがSharePointに型の許可リストを導入。攻撃者はCVE-2026-56164をゼロデイとして使い、COLDSTARTを戻す（同） |
| 2026年7月 | MicrosoftがCVE-2026-56164を修正（同） |
| 2026年12月11日 | GTIGが公表（同） |

## 技術的な問題点（根本原因）

### NetScaler：起動時にメモリ上で書き換える（事実）

- NetScalerは、起動のたびにカーネルに埋め込まれた圧縮イメージからルートファイルシステムをメモリ上に作り、再起動後に残るのは`/flash`と`/var`だけ。普通に`/netscaler`や`/etc`を書き換えても、再起動で消える（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- FLASHHILLは、残る側の`/flash/boot/loader`を置き換え、カーネルとルートファイルシステムがメモリに載った直後、カーネルに制御が移る直前に、メモリ上で5か所を書き換える。起動スクリプトの書き換え（暗号化したPHPのWebシェルの設置）、ApacheのPHP無効化の解除、PHPへのアクセス拒否の解除、`/usr/bin/tar`のSMOKEHILLへの置き換えなど（同）。
- SMOKEHILLは通常の`tar`として動きながら、ファームウェア更新の処理を見張り、更新の際にFLASHHILLを退避して戻す（同）。
- 加えて、Apacheの不正なモジュールWINDHILL（`mod_auth_main.so`）を入れ、アクセスログを抑えながらコマンド実行や中継を行った（同）。

### NetScaler：設定に「裏口の規則」を足す（事実）

- 管理権限を奪ったあと、`/nsconfig/ns.conf`にContent Switchingの規則と認証の規則を足した。特定のHTTPヘッダー（`Sec-Fetch-VpnAuth`、`Sec-Fetch-Vpnmfa`）に決まった値があれば、ログインとMFAを素通りして奥のStoreFrontに届く。ヘッダーのない普通の利用者には、いつものログイン画面が出る（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- この規則は通常の設定として保存されるため、冗長構成の相手機に自動で写り、設定の復元でも残る（同）。

### SharePoint・IIS：鍵を盗み、メモリだけで動く（事実）

- CVE-2026-56164の悪用は、`/_layouts/15/addgallery.aspx`と`ToolPane.aspx`の編集モードを組み合わせたもの（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- PEATWIRE（SharePoint）とFLOATWIRE（StoreFront）は、ASP.NETの暗号鍵（ValidationKey／DecryptionKey、自動生成の鍵）を盗んでHTTPの応答ヘッダーで返す小さな道具。鍵があれば、攻撃者は偽造したVIEWSTATEを送るだけで、いつでもメモリ上でコードを動かせる（同）。COLDSTART自体には持続化の仕組みがなく、この鍵で入れ直していた（同）。
- COLDSTARTは、IISの要求処理の一番前に自分の処理を差し込み、Windowsのdll名を付けた暗号化Cookieで命令を受ける。正規の部品に見える名前の動的アセンブリにまぎれて動く（同）。
- 横展開はWinRMとSMBで、`w3wp.exe`や`wsmprovhost.exe`を乗っ取って行い、普通のコマンドラインの警報を出さなかった。LSASSのメモリはこれらのプロセスから直接読み、ダンプファイルを書かなかった。SCCMのサービスアカウントやADCSの証明書の悪用でドメイン管理者まで上がった（同）。

### 考察

- 境界機器の「再起動すれば消える」「ファームウェアを入れ直せば消える」という前提が、FLASHHILLで崩れた。**残る領域（`/flash`）とアップデートの道具そのもの**を押さえれば、更新はむしろ再感染の機会になる（考察）。
- Windows側では、鍵（ASP.NETのMachineKey）を盗むことが持続化の代わりになっている。マルウェアを消しても、**鍵を変えない限り入り直せる**（考察）。

## 攻撃・侵入経路

```mermaid
flowchart TD
    O[乗っ取ったVoIP・NAS・ルーターの<br/>中継網] --> N[境界のNetScaler<br/>脆弱性とみられるもの]
    O --> S[外部公開のSharePoint<br/>CVE-2026-56164 ゼロデイ]
    N --> F[FLASHHILL<br/>/flash/boot/loaderを置換<br/>SMOKEHILLで更新後も残る]
    N --> P[ns.confに裏口の規則<br/>特定ヘッダーで認証とMFAを素通り]
    P --> SF[StoreFront（IIS）<br/>FLOATWIREで鍵を窃取]
    S --> PW[PEATWIREでMachineKeyを窃取]
    SF --> C[COLDSTART<br/>IIS・WinRMのメモリ内だけで動作]
    PW --> C
    C --> L[WinRM・SMBで横展開<br/>SCCM・Exchange・ドメインコントローラー]
    L --> X[知的財産などを持ち出し]
```

## なぜ防げなかったか・構造的要因の考察

- **境界機器はEDRの外にある**：GTIGは、FLASHHILLとSMOKEHILLがエンドポイントのセキュリティ製品から見えない層で動き、従来のEDRを避けると述べている（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。ブートローダーの段階の改ざんは、機器の通常の管理画面や点検ではまず見えない（考察）。
- **「信頼できる中継点」からの通信は疑われにくい**：裏口の規則を通った要求は、社内のファイアウォールやWindowsのログからは自社のNetScalerから来たように見えた（同）。境界機器を奪われると、その奥の監視が「内部の通信」として素通しする（考察）。
- **パッチは入口をふさぐが、すでに持っている鍵は無効にしない**：5月の対策で一度止まっても、攻撃者は別の欠陥で戻ってきた（同）。鍵の入れ替えや作り直しまでしないと、修正は追い出しにならない（考察）。
- **既定のログでは見えない**：IISの既定のログには独自のHTTPヘッダーが残らないため、鍵を盗む道具の通信は記録されない（同）。攻撃者はさらにIISのログから行を消していたが、閉じたログを後から編集したことでファイルシステムの日時が変わり、改ざんが見つかった（同）。

## 運用者向けの具体的な対策と検知ポイント

### SharePoint・IIS（GTIGの推奨）

- 外部公開のSharePointで匿名アクセスを止め、`/_layouts/15/`への匿名アクセスを業務上必要な場合以外は制限する（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- `UseLegacyTypeHandling`を無効にし、SafeControlsの方針を見直す（同）。
- `Global.asax`の改変と、Temporary ASP.NET Filesに置かれた見覚えのないコンパイル済みアセンブリ（`App_global.asax.*.dll`、`App_Web_signout.aspx.*.dll`など）を調べる（同）。
- PEATWIRE・FLOATWIREを疑う場合は、パッチと不正なアセンブリの除去のあと、全ノードでMachineKeyを**2回**入れ替える（同）。
- `/_layouts/15/AddGallery.aspx`と`ToolPane.aspx`への認証なしのPOSTをWAFで監視・遮断する。中継網を使うため国単位の遮断は効かない（同）。
- IISの拡張ログで、`request-id`や`SPRequestGuid`などの独自ヘッダーを記録する（同）。
- SharePointやStoreFrontの`w3wp.exe`から社内へのSMB（445）、WinRM（5985・5986）、RPC（135）の通信を止める（同）。
- AMSIの要求本文の検査をFullにする。アプリケーションプールの再起動やホストの再起動の前に、`w3wp.exe`と`wsmprovhost.exe`のメモリダンプを取る（同）。
- `w3wp.exe`・`wsmprovhost.exe`の不審な子プロセスや動的アセンブリ（`System.Xml.Xsl.CompiledQuery`、`EntityFrameworkDynamicProxies`）、Windowsアプリケーションログのイベント1316（ViewStateの検証失敗）、ADCSの不審な証明書発行を見張る（同）。

### NetScaler（GTIG・NetScalerの推奨）

- `ns.conf`、保存してあるバックアップ、冗長構成の同期ログに、独自ヘッダーで判定する`add cs policy`や`add authentication Policy`がないか調べる（[GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)）。
- 改ざんを調べるファイル：`/flash/boot/loader`、`/flash/nsconfig/.sigchk.disabled`、`/netscaler/nsstart.sh`、`/netscaler/nsstartpe.sh`、`/etc/httpd.conf`、`/var/python/bin/sh`、`/var/python/bin/pyrs`、`/var/netscaler/logon/LogonPoint/Logon.htm`、`/var/netscaler/gui/vpn/mtmedia.html`、見慣れないApacheモジュール（`mod_auth_main.so`、`authnx_module`）（同）。
- 侵害が疑われるときは、NetScalerの手順（CTX694799）に従って先に証拠を保全し、切り離して作り直す。仮想版（VPX）は仮想マシンとディスクを破棄して新しく作る。SDXは工場出荷時の状態に戻す。物理版（MPX）は、通常の初期化や更新ではブートローダーが確実に消えないため、NetScalerのサポートに相談する（同）。
- 侵害前と確認できた設定だけを戻し、`nsroot`、鍵暗号化鍵、TLSの証明書と秘密鍵、LDAP・RADIUS・ADのサービス用の認証情報をすべて入れ替える。冗長構成の同期は止め、相手機も個別に調べる（同）。

## 参考リンク

- [GTIG／Mandiant：From Edge Appliances to Fileless Windows Residency: PLUME CASTLE Deploys FLASHHILL Bootkit and COLDSTART Memory-Only Framework（2026年12月11日）](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework)
- [Microsoft：CVE-2026-56164](https://msrc.microsoft.com/update-guide/advisory/CVE-2026-56164)
- [NetScaler：CTX694799（侵害が疑われる場合の対応手順）](https://support.citrix.com/external/article/CTX694799/steps-to-take-if-netscaler-adc-is-suspec.html)
- [NetScaler](https://www.netscaler.com/)
- [The Hacker News：SharePoint 0-Day Exploited 2 Months Pre-Patch, NetScaler Hit With Firmware-Resistant Bootkit（2026年12月11日）](https://thehackernews.com/2026/12/sharepoint-0-day-exploited-2-months-pre.html)
