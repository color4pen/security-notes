---
title: "MOTT.ADB ― 公開されたADBを悪用するAndroidボットネットを確認"
date: 2026-12-27
region: overseas
tags: [MOTT.ADB, ボットネット, マルウェア, 不正アクセス, IoT, モバイル, 設定不備]
description: "CloudSEKは、攻撃者が管理するサーバーが公開状態になっていたことから、Android端末とAndroid TVボックスを狙うボットネット「MOTT.ADB」を確認した。攻撃者はインターネットに露出したTCP 5555番のADB（Android Debug Bridge）を探し、CPUの種類に合わせたボットを配置していた。被害端末の一覧には4,678件の記録があり、2,720の固有IPアドレスが83の国と地域に分布し、日本は193件で2番目に多かった。"
---

# MOTT.ADB ― 公開されたADBを悪用するAndroidボットネットを確認

## 要点

### 影響範囲

- **対象**：インターネットから TCP 5555 番の ADB に到達でき、ADB 認証が無効（`ro.adb.secure=0`）か、攻撃者の鍵がすでに許可されている Android 端末と Android TV ボックス。CloudSEK は、新しい Android の脆弱性の悪用ではなく、アクセスできるデバッグサービスの悪用を示す証拠だとしている（[CloudSEK](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)）。
- **規模**：攻撃者のサーバーにあった被害端末の一覧には4,678件の記録があり、固有の IP アドレスとポートの組は2,720件だった。観測されたポートはすべて5555番で、83の国と地域に分布し、米国（629）、日本（193）、ドイツ（159）の順に多かった（同）。
- **DDoS**：マルウェアには TCP と UDP による DDoS の機能があるが、調べたログではこの攻撃機能が実行された様子は確認されていない（同）。

### 今すぐやること

- デバッグ機能を使っていない場合は無効にし、特にワイヤレスデバッグやインターネット経由の ADB を止める。ルーターに不要なポート転送の設定がないか確認する（[Hackread](https://hackread.com/mott-adb-botnet-android-phones-tv-boxes/) が伝えた CloudSEK の推奨）。
- インターネットに面した端末で TCP 5555 番の ADB を無効にし、露出した可能性のある ADB の許可鍵を取り消すか入れ替え、`136.0.57.36:55650` への外向き通信を遮断する（[CloudSEK](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)）。
- `.b` や `.w` のプロセス、`/data/local/tmp/.b`、`/data/local/tmp/.w`、`/system/etc/install-recovery.sh`、`/system/etc/init.d/99kd` などの痕跡がある端末は隔離し、root 権限での永続化を取り除くために OS を入れ直す（同）。

## 登場する組織・サービス

- **CloudSEK**：インド発のサイバーセキュリティ企業で、デジタルリスクの監視（XVigil）や攻撃対象領域の監視（BeVigil）などの製品と脅威インテリジェンスを提供している（[CloudSEK: About Us](https://www.cloudsek.com/about-us)）。今回、攻撃者のサーバーが公開状態になっていたことからボットネットの運用を調べ、2026年12月22日に報告した。

## 概要

- CloudSEK の脅威インテリジェンスチームは、攻撃者が管理するサーバーが公開状態になっていたことから、Android 端末と Android TV ボックスを狙うボットネット運用を見つけ、「MOTT.ADB」として追跡した（[CloudSEK](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)）。
- 運用は、脆弱な端末の探索、不正なアクセス、マルウェアの設置、その後の悪用のための支配の維持を目的としていた。マルウェアには DDoS、感染拡大のための探索、競合するボットネットの排除の機能があった（同）。
- サーバーには、マルウェア、配布用スクリプト、運用手順、感染端末の記録が含まれていた（[Hackread](https://hackread.com/mott-adb-botnet-android-phones-tv-boxes/)）。

## 何が起きたか（時系列）

| 日付 | 内容 |
| --- | --- |
| 2026年12月22日 | CloudSEK が MOTT.ADB の技術報告を公開した（[CloudSEK](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)、[Hackread](https://hackread.com/mott-adb-botnet-android-phones-tv-boxes/)） |
| 2026年12月26日 | Hackread が、83の国と地域の Android 端末と TV ボックスを狙うボットネットとして報じた（[Hackread](https://hackread.com/mott-adb-botnet-android-phones-tv-boxes/)） |

感染がいつ始まったかは、確認した資料には書かれていない。

## 技術的な問題点（根本原因）

**事実（CloudSEK）**

- ADB は、Android 端末との通信、アプリのインストール、ソフトウェアの調査、コマンドの実行に使われる正規の開発者向けツールである。しかし、認証なしでインターネットに公開すると、権限のない利用者でも同じ操作を遠隔で行える（[Hackread](https://hackread.com/mott-adb-botnet-android-phones-tv-boxes/)）。
- 攻撃者側のツール `adbloader` は、運用者のマシンで動く Go 製の64ビット x86 プログラムで、感染端末上では動かない。露出した ADB を見つけてログインし、第2段階のボットを配置する。ADB の認証ハンドシェイクには、`auth.key` という RSA 秘密鍵を作成または読み込んで使う（[CloudSEK](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)）。
- アクセスには、ADB 認証が無効（`ro.adb.secure=0`）であるか、一致する鍵がすでに許可されていることが必要だった（同）。

**考察**

- 脆弱性ではなく、開発用の機能が外から使える状態になっていることが入口になっている。端末の設定や、ルーターのポート転送によって ADB がインターネットに出ている場合、ソフトウェアを更新しても入口は閉じない（考察）。

## 攻撃・侵入経路

```mermaid
flowchart TD
  A[masscan で TCP 5555 番が<br>開いている端末を探索] --> B[adbloader が ADB の<br>ハンドシェイクと端末情報の取得]
  B --> C{ADB 認証が無効、または<br>鍵が許可済みか}
  C -- いいえ --> X[アクセスできない]
  C -- はい --> D[CPU の ABI を調べ<br>対応する minibot を選択]
  D --> E[/data/local/tmp/.b へ転送し<br>実行権限を付けて起動]
  E --> F[監視役が30秒ごとに確認し<br>.b がなければ再起動]
  F --> G[root 権限がある端末では<br>起動時の永続化を追加]
  E --> H[C2 サーバーへ接続し<br>遠隔の指示を待つ]
```

**事実（CloudSEK）**

1. **探索の開始**：運用者の手順書には、探索と配布に使う VPS が記されていた。`start.sh` が `adbscan` という screen セッションで探索を始め、`stop.sh` がそれを止める（[CloudSEK](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)）。
2. **端末の発見**：`run.sh` と `scan.sh` が masscan で TCP 5555 番が露出した端末を探し、結果を `adbloader` に渡す。既定の設定は `0.0.0.0/0`、スキャン速度100,000、300〜800スレッドだった（同）。
3. **ADB へのアクセス**：x86-64 版と ARM64 版の `adbloader` が ADB のハンドシェイクを行い、端末情報を取得する（同）。
4. **配置と実行**：スクリプトが端末の CPU ABI を調べ、対応する `minibot_*` バイナリを選んで `/data/local/tmp/.b` へ転送する。実行権限を付け、古い `.b` プロセスを止めてから新しいものを起動する。手動で選んだ標的には、より大きなペイロードを直接送るか、分割して送るスクリプトもあった（同）。
5. **動作の維持**：監視役が30秒ごとに確認し、`.b` がなければ再起動する。root 権限のある端末には起動時に実行されるスクリプトが追加され、root 権限のない端末は監視役による復旧と再スキャンに頼る（同）。
6. **C2 への接続**：スクリプトの参照と埋め込まれた接続先から、`136.0.57.36:55650` が確認された。運用は、インターネット全体の自動探索と、手動で選んだ標的を組み合わせていた（同）。

- `minibot_*` は、ARM、ARM64、MIPS、x86 向けに作られた軽量で静的リンクされたインプラントで、実行パス `/data/local/tmp/.b` とボット識別子 `arm7#200` を共通して使う。CloudSEK のこの節では、インプラントが `136.0.57.36:25305` の C2 に接続し、独自のプロトコルで登録して遠隔の指示を待つと説明されている（同）。ポート番号は節によって異なるが、その理由は報告からは分からない。
- `adbloader` は、端末ごとの結果を `CONN_FAIL`、`SHELL_LOCKED`、`RUN_FAIL`、`PUSHED_ROOT`、`PUSHED_NOROOT`、`INFECTED` などのラベルで記録していた（同）。

## なぜ防げなかったか・構造的要因の考察

**考察**

- **開発用機能の露出**：ADB は開発や修理のための機能であり、利用者が普段意識しないまま有効になっていることがある。TV ボックスのように、メーカーや販売者が設定を変えた状態で出荷する機器では、利用者が ADB の公開に気づきにくい（考察。出荷時の設定については報告で確認していない）。
- **複数アーキテクチャへの対応**：ARM、ARM64、MIPS、x86 向けのボットが用意されており、スマートフォンだけでなく、さまざまな Android 機器を取り込める（[CloudSEK](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)）。
- **競合の排除**：マルウェアには競合するボットネットのプロセスを止める機能があり、運用者は感染端末の支配を保とうとしていた（[Hackread](https://hackread.com/mott-adb-botnet-android-phones-tv-boxes/)）。一度感染した端末が別のボットに奪われにくい構造になっている（考察）。
- **root 権限による永続化**：root 権限のある端末では再起動後も残る仕組みが追加されるため、再起動だけでは取り除けない（考察）。

## 運用者向けの具体的な対策と検知ポイント

**事実（CloudSEK）**

- インターネットに面した端末で TCP 5555 番の ADB を無効にし、露出した可能性のある ADB の許可鍵を取り消すか入れ替え、`136.0.57.36:55650` への外向き通信を遮断する。別の目印である 55722 も監視する（[CloudSEK](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)）。
- `.b` や `.w` のプロセス、`/data/local/tmp/.b`、`/data/local/tmp/.w`、`/system/etc/install-recovery.sh`、`/system/etc/init.d/99kd` がある端末を隔離し、再イメージする（同）。
- 端末とネットワークの記録で、報告されたファイルハッシュ、プロセス名、コマンド文字列、永続化の痕跡、C2 との通信を探す（同）。
- Android や IoT の機器を重要なシステムから分離し、不要な外向き通信を制限し、DDoS や不審なスキャンを監視する（同）。

**検知の手がかり**

- 通信先：`136.0.57.36`（C2 と HTTP によるペイロード配布）（同）
- ファイル：`adbloader`、`adbloader.arm64`、ARM 向けの Mirai に似た DDoS・スキャン・競合排除のインプラント、`minibot_*` 各版の SHA-256 が報告に掲載されている（同）

## 参考リンク

- [CloudSEK — MOTT.ADB Botnet: Inside a Multi-Architecture Android Botnet Leveraging Exposed ADB Services for Mass Device Compromise and DDoS Operations（2026年12月22日）](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)
- [Hackread — MOTT.ADB Botnet Targets Android Phones and TV Boxes in 83 Countries（2026年12月26日）](https://hackread.com/mott-adb-botnet-android-phones-tv-boxes/)
- [CloudSEK — About Us](https://www.cloudsek.com/about-us)
