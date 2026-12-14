---
title: "StormBamboo ― ネパール洪水を装うメールでチベット関係者を狙う"
date: 2026-12-14
region: overseas
tags: [StormBamboo, 標的型攻撃, フィッシング, マルウェア, 不正アクセス, Windows, Sliver, HEADACHE]
description: "Volexityは12月10日、中国の攻撃グループStormBambooが8月のネパール・チベット洪水の1週間後、乗っ取ったネパール・バグマティ州政府のメールアカウントから「死者・行方不明者の確認」を求めるメールを200以上の宛先に送ったと公表した。リンク先は乗っ取られたインドの医療機関のサイトで、二重の圧縮ファイルの中のローダーHEADACHEがオープンソースのSliverをメモリ上で動かす。3月以降、インドの政府・通信事業者や台湾の病院のアカウント、偽のLantern VPNサイト、チベット系ニュースサイトの改ざんも使っていた。"
---

# StormBamboo ― ネパール洪水を装うメールでチベット関係者を狙う

## 要点

### 何が起きたか

- **災害そのものを口実にした標的型メール**。2026年8月26日のネパール・チベット洪水の1週間後、StormBambooはチベット関係の組織に「チベット人の死者・行方不明者の確認に協力してほしい」という緊急メールを送った（[Volexity（2026年12月10日）](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- **送信元は、洪水の被災地であるバグマティ州政府の本物のメールアカウント**。StormBambooが乗っ取ったもので、宛先は200以上。主にチベットとネパールの組織だが、国際機関なども含む（同）。
- **リンク先も乗っ取られた正規サイト**。インドの全インド医科大学ライプル校（AIIMS Raipur）のサブドメインに置かれた圧縮ファイルから、ローダー「HEADACHE」を経てオープンソースのC2「Sliver」がメモリ上で動く（同）。
- **一度奪った信頼できる資産を、長く何度も使う**。インドの政府機関・通信事業者、台湾の病院、ネパールの州機関、チベット系ニュースサイトのアカウントやサーバーが、3月以降の複数の作戦で使われた（同）。

### 対象

- チベットの政治・支援団体、ネパールの組織などを中心に、中国政府が「五毒」とみなす人々や組織（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- 実行されるマルウェアはWindows向け。今回の記事で扱う感染経路はすべてWindowsを前提にしている（同）。
- 実際に何組織が感染したかは公表されていない。Volexityは、乗っ取られたと記事で挙げた各組織に、直接または各国のCERT経由で通知したとしている（同）。

### 今すぐやること

- **Volexityが公開したIoCとYARAルールでメールと端末を照合する**（[volexity/threat-intel](https://github.com/volexity/threat-intel/tree/main/2026/2026-12-10%20StormBamboo)）。
- **外部からのメールのリンク先が `.tar.gz` / `.zip` / `.rar` で、中に実行ファイルやLNKがあるものを止めるか隔離する**。正規の官公庁や医療機関のドメインからでも例外にしない（考察。手口は[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- **緊急の協力依頼や履歴書、請求書は、別の連絡手段で送り主に確かめてから開く**（考察）。
- **VPNなどのソフトは公式の配布元からだけ入手する**。StormBambooは偽のLantern VPNサイトでWindows版だけを不正なものに差し替えていた（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。

## 登場する組織・サービス

- **StormBamboo**：Volexityが追跡する中国の攻撃グループ（旧称StormCloud）。10年以上活動し、中国政府が「五毒」とみなし国境を越えた弾圧の対象としている人々や組織を一貫して狙う。ISPを乗っ取って利用者のソフト更新を悪用した例や、WindowsとmacOSで動くバックドアGIMMICKを使った例がある（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。他社がEvasive Pandaなどと呼ぶ集団と重なるとされる（[The Hacker News](https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html)）。
- **Volexity**：米ワシントンD.C.に拠点を置くセキュリティ企業。メモリフォレンジック（メモリ解析ツールVolatilityの開発者を含む）、インシデント対応、脅威インテリジェンスを手がける（[Volexity](https://www.volexity.com/company/about-us/)）。今回の調査と公表を行った。
- **Sliver**：組織が許可を得て行う攻撃演習（レッドチーム）向けのオープンソースのC2フレームワーク。Windows、macOS、Linuxで動き、HTTPS、DNS、WireGuardなどで通信する（[BishopFox/sliver](https://github.com/BishopFox/sliver)）。StormBambooがSliverを使うのをVolexityが確認したのは2026年が初めて（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- **HEADACHE**：Sliverを取ってきてメモリ上で動かすローダー。2023年にRoxWrapperの名前で報告されたもの（[Trend Micro](https://www.trendmicro.com/en_us/research/23/e/attack-on-security-titans-earth-longzhi-returns-with-new-tricks.html)）と同じで、Volexityは複数の中国系グループが共有する道具とみている（中程度の確度）（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- **Lantern**：速度、プライバシー、検閲回避のためのオープンソースのVPN。Android、iOS、Windows、macOS、Linux向けに無料で配布されている（[getlantern/lantern](https://github.com/getlantern/lantern)）。今回はStormBambooが偽サイトで名前を使った。

## 概要

- StormBambooは2026年3月〜5月にもHEADACHEとSliverを使った標的型メールの作戦を5つ行っており、9月には洪水被害を口実にした（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- メールの送信元にも、マルウェアの置き場所にも、乗っ取った正規の組織の資産を使った。並行して、偽のVPN配布サイトとチベット系ニュースサイトの改ざんで、VSHELLとNIMPLANTという別のマルウェアも配っていた（同）。
- Volexityは、StormBambooは単純な道具でも標的への深い理解と信頼できる乗っ取り資産で成功率を高めていると評価している（同）。

> この記事では、Volexityの調査報告と公開IoC、各ソフトの公式説明（いずれも筆者が原文を確認）を「事実」とします。The Hacker Newsの報道に基づく記述はその旨を明記します。Volexityの評価は確度を添えて書き、筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 時期（2026年） | 出来事 |
| --- | --- |
| 2025年12月 | Volexityが、後にチベット系ニュースサイト改ざんで使われるドメインをStormBambooの基盤と特定。訪問者の情報をWebRTC（STUN）で集めるスクリプトが置かれていた（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)） |
| 3月26日〜4月1日 | インドのIT企業Echelon Edgeの乗っ取ったアドレスから、8通のメールを500以上の宛先へ。主な対象はチベットの政治・支援団体（同） |
| 4月2日 | ダライ・ラマ法王事務所を装うProton Mailのアカウントから送信（同） |
| 5月6日〜19日 | 乗っ取ったインド政府の基盤でマルウェアを配り、続いて台湾の政府系（台北市立病院）のアドレスから大量に送信（同） |
| 6月 | 偽のLantern VPNサイトでVSHELLを配布しているのをVolexityが確認（同） |
| 7月 | チベット系ニュースサイトの改ざんをVolexityが確認。VSHELLとNIMPLANTを配布（同） |
| 7月24日〜9月2日 | インドの通信事業者のアカウントや、ダライ・ラマ法王事務所を装うWebメールから送信（同） |
| 8月26日 | ネパール・チベット洪水（同） |
| 9月2日ごろ | バグマティ州政府のアカウントから、死者・行方不明者の確認を求めるメールを200以上の宛先へ（同） |
| 12月10日 | Volexityが公表し、IoCとYARAルールを公開（同、[volexity/threat-intel](https://github.com/volexity/threat-intel/tree/main/2026/2026-12-10%20StormBamboo)） |

## 技術的な問題点（根本原因）

### 洪水メールの感染の流れ（事実）

- メールのリンク先は `hr.aiimsraipur.edu[.]in` に置かれた `Information on the deceased.tar.gz`（「死者に関する情報」）。このドメインは少なくとも3月27日から別の作戦でも使われていた（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- `.tar.gz` の中にZIPがあり、その中身がHEADACHE本体。Volexityは、Windowsのエクスプローラーで展開するとインターネットから来たことを示す印（Mark of the Web）が外れ、Microsoft Defender SmartScreenの警告が出なくなるため、この二重の形にしたとみている（同）。
- HEADACHEは、DonutでシェルコードにしたSliverを `blog.tibetanmonasteries[.]com` から取ってきてメモリ上で動かす。SliverのC2も同じドメインのHTTPSである。このドメインは8月上旬から使われていた（同）。
- 別の回では、台北市立病院の職員を装った履歴書のWord文書が添付された。文書内のOLEオブジェクトをクリックすると、ZIPが取り出されてHEADACHEが書き込まれ、実行される（同）。

### 偽VPNサイトとニュースサイト改ざん（事実）

- 偽のLanternサイト（`lantern.it[.]com`）は、Windows以外の選択肢では本物のGitHubから配布するが、Windowsを選ぶと不正な圧縮ファイルが落ちてくる。本物のLanternのインストーラーとBitdefender GravityZoneのエージェントを一緒に動かしつつ、VSHELLのステージャーを実行し、`HKCU\Software\Microsoft\Windows\CurrentVersion\Run\MgsRegRoot` で自動起動を設定する（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- 改ざんされたチベット系ニュースサイトは、外部のドメインから訪問者の情報を集めるスクリプトを読み込み、`video.zip` と `Dilemma.rar` を落とさせた。どちらも正規の署名付きプログラム（名前を変えたMicrosoftのプログラム、NVIDIAのプログラム）に偽のDLLを読み込ませる「DLLサイドローディング」で、VSHELLとRust版NIMPLANTを動かす。チベット語の名前のLNKファイルが起点になっている（同）。サイトがどう改ざんされたかはVolexityも確認できていない（同）。

### 考察

- 技術的に高度な部分は少ない。Sliver、Donut、VSHELL、NIMPLANTはいずれも公開・市販の道具で、成功率を上げているのは「誰から、何の話題で届くか」の作り込みである。Volexityも同じ趣旨の評価をしている（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- Sliverのような正規の演習用ツールを使うと、検知されても「演習かもしれない」と判断が遅れたり、ツールから攻撃者を特定しにくくなったりする。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[StormBamboo] -->|事前に乗っ取り| B[バグマティ州政府の<br/>メールアカウント]
    A -->|事前に乗っ取り| C[AIIMS Raipurの<br/>Webサーバー]
    B -->|洪水の死者確認を求める<br/>メール 200以上の宛先| D[チベット・ネパールの組織など]
    D -->|リンクを開く| C
    C --> E[tar.gz → ZIP → HEADACHE<br/>展開でMark of the Webが外れる]
    E -->|Donutシェルコードを取得| F[blog.tibetanmonasteries.com]
    F --> G[Sliverをメモリ上で実行<br/>同じドメインがC2]
    A -.->|別経路| H[偽Lantern VPNサイト<br/>チベット系ニュースサイト改ざん]
    H -.-> I[DLLサイドローディングで<br/>VSHELL / NIMPLANT]
```

## なぜ防げなかったか・構造的要因の考察

- **送信元が「本物」だと、送信者の検証は役に立たない**：メールは乗っ取られた本物の州政府や企業、病院のアカウントから送られた（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。SPF、DKIM、DMARCのような送信ドメイン認証は通り、受信者が「知っている組織から来た」と判断するのも自然である（考察）。
- **評判のよいドメインはブロックされにくい**：Volexityは、本物の組織のアカウントやドメインは成功率を確実に上げるため、StormBambooは一度手にすると長期間、複数の作戦で使い回すと高い確度で評価している（同）。今回もAIIMS Raipurのドメインは3月から使われていた（同）。
- **乗っ取られた側の対策が、標的側の防御に直結している**：インドの官公庁や通信事業者、台湾の病院のアカウント管理の弱さが、チベット関係者への攻撃の土台になった（考察）。
- **市民社会の組織は、専任のセキュリティ担当を置きにくい**：標的となるチベット・ネパールの支援団体などは、企業ほどのメール対策や端末監視を持たないことが多いと考えられる（考察）。
- **人道上の緊急依頼は、確認より先に動く気持ちを強く引き出す**：災害直後の安否確認という話題は、受け取った側が断りにくく、急いで開きやすい（考察）。

## 運用者向けの具体的な対策と検知ポイント

### Volexityの推奨

- 添付ファイルをYARAで検査できるメール監視を入れる（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- 公開されたIoCとYARAルールを使う（[volexity/threat-intel](https://github.com/volexity/threat-intel/tree/main/2026/2026-12-10%20StormBamboo)）。

### 検知ポイント（記事中の事実から）

- 通信先：`blog.tibetanmonasteries[.]com`、`file.tibetanmonasteries[.]com`、`cdn.cloudshare[.]sbs`、`lantern.it[.]com`、`tibet-library[.]shop`（[Volexity](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)）。
- メールの本文やリンクに、乗っ取られた正規サイト上の `.tar.gz` / `.zip`（例：`Information%20on%20the%20deceased.tar.gz`、`Billing Information.zip`、`Application Form.zip`、`Reimbursement%20Plan.zip`）（同）。
- 送信元：`itdalailama@proton[.]me`、`dalailamasoffice@proton[.]me`、`dalailamait@proton[.]me` など（同）。
- 自動起動の登録 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\MgsRegRoot`（同）。
- ユーザーが書き込める場所にある正規署名付きのプログラム（名前を変えたMicrosoft製プログラム、NVIDIA製プログラム）が、同じフォルダの `mpclient.dll` や `libcef.dll` を読み込む動き（同）。

### 考察

- 外部から来た圧縮ファイルの中の実行ファイル、LNK、スクリプトは、メールゲートウェイやプロキシで止めるか、別環境で開く運用にする。Mark of the Webが外れる経路があることを前提に、展開後のファイルにも実行制限（WDAC/AppLockerや攻撃面の縮小ルール）をかける。
- 官公庁や取引先のドメインを「信頼済み」として検査を緩めない。乗っ取られたアカウントからのメールは、文面の不自然さではなく、添付やリンク先の中身で見つけるしかない。
- 支援団体などは、緊急の依頼に応じる前に、電話や既知の連絡先で相手に確認する手順を決めておく。
- 自組織のアカウントやWebサイトが乗っ取られて「踏み台」にされていないかも点検する。乗っ取られた側は、自分の被害に気づかないまま他者への攻撃に使われ続けることがある。

## 参考リンク

- [Volexity：StormBamboo Exploits a Disaster in Nepal for Targeted Spear Phishing（2026年12月10日）](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)
- [Volexity：IoCとYARAルール（GitHub）](https://github.com/volexity/threat-intel/tree/main/2026/2026-12-10%20StormBamboo)
- [The Hacker News：China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phishing Campaign Targeting Over 200（2026年12月13日）](https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html)
- [Volexity：About Us](https://www.volexity.com/company/about-us/)
- [BishopFox/sliver](https://github.com/BishopFox/sliver)
- [getlantern/lantern](https://github.com/getlantern/lantern)
