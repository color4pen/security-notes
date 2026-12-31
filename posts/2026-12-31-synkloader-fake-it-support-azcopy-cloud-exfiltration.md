---
title: "SynkLoader ― ITサポートを装う攻撃で情報窃取"
date: 2026-12-31
region: overseas
tags: [SynkLoader, 不正アクセス, 情報漏えい, なりすまし, バックドア, リモートサポート, クラウド, Windows]
description: "Unit 42は、外部チャットや音声通話でITサポートを装い、SynkLoaderの亜種をインストールさせる攻撃を報告した。ある組織では、正規のデータ転送ツールAzCopyで約80分間に約43.8GBのデータがAzureストレージへ送信された。"
---

# SynkLoader ― ITサポートを装う攻撃で情報窃取

## 要点

### 影響範囲

- 特定の脆弱性を突く攻撃ではなく、Windows端末の利用者をだます攻撃。Unit 42は2026年11月20日から12月10日にかけてこの活動を追跡し、1組織で3件の侵入を確認した。別の2組織でも、同じ攻撃基盤への接続や名前解決があった（[Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)）。

### 今すぐやること

- `%LOCALAPPDATA%` 配下のランダムな9文字のフォルダーから、`pythonw.exe` や `python.exe` が `nn.py` や `start.py` を実行していないか確認する（[Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)）。
- ダウンロードフォルダーから実行されるAzCopyによる、多数の種類のファイルの再帰的なコピーを調べる（同）。
- 通信を遮断する場合は、公表された個別のホスト名だけを対象にする。正規の共有クラウドのドメインやIPアドレス全体は遮断しない（同）。

## 登場する組織・サービス

- **SynkLoader**：複数の追加機能を読み込むマルウェアとして、2026年8月に報告された。今回の報告では、Windows端末で動作する亜種が確認された（[Expel](https://expel.com/blog/synkloader-when-you-throw-in-everything-but-the-kitchen-sink/)、[Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)）。
- **Unit 42**：Palo Alto Networksの脅威研究、インシデント対応、コンサルティングを行う組織。今回の攻撃キャンペーンを報告した（[Palo Alto Networks](https://www.paloaltonetworks.com/unit42)）。
- **AzCopy**：Microsoftが提供する、ストレージアカウントとの間やストレージアカウント間でデータをコピーするためのコマンドラインツール。攻撃者はこれをデータ持ち出しに使った（[Microsoft Learn](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10)、[Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)）。

## 概要

- 攻撃者は外部チャットと音声通話でITヘルプデスクの担当者を装い、被害者にリモートサポートツール、マルウェア、シェルコマンドを実行させた（[Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)）。
- Unit 42が確認した侵入では、2種類の方法でSynkLoaderが導入された。2件の侵入では、同じ内容のコマンドでデータをクラウドへ送信していた（同）。
- 2026年11月27日の侵入では、約80分間で約43.8GBがアップロードされた（同）。

## 何が起きたか（時系列）

| 日付 | 出来事 | 出典 |
| --- | --- | --- |
| 2026年8月20日 | Expelが、Microsoft TeamsでITヘルプデスクを装って配布されたSynkLoaderを初めて報告 | [Expel](https://expel.com/blog/synkloader-when-you-throw-in-everything-but-the-kitchen-sink/) |
| 11月20日 | 今回のキャンペーンで、バッチファイルを使う侵入が発生 | [Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt) |
| 11月27日 | AzCopyによる大量のデータ送信が発生 | 同 |
| 12月7日〜9日 | MSIを使う経路に関連する配布・指令サーバーの名前を観測 | 同 |
| 12月10日 | 「FactAuth」と称するMSIを使う侵入と、AzCopyによる送信が発生 | 同 |
| 12月29日 | Unit 42が調査結果を公開 | 同 |

## 技術的な問題点（根本原因）

**事実（Unit 42）**

- 攻撃者は偽のITサポートとして利用者を誘導し、ツールやコマンドを実行させた。Unit 42の報告は、侵入に使われたソフトウェアの脆弱性を挙げていない（[Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)）。
- どちらの導入方法でも、利用者ごとのフォルダーにポータブル版のPythonを展開し、`pythonw.exe` でバックドア `nn.py` を実行する。Azure系のクラウド基盤が、マルウェアの配布、指令通信、データの送信先に使われた（同）。

**考察**

- 利用者自身に実行させる攻撃は、公開サーバーへのパッチ適用だけでは防げない。また、正規のPython実行ファイル、正規の転送ツール、広く使われるクラウドサービスを組み合わせると、個々のプロセスや通信先の評判だけでは悪意を判断しにくい。

## 攻撃・侵入経路

**事実（Unit 42）**

- バッチファイルの経路：シェルコマンドがクラウドストレージから `DefenderUpdate.bat` を `C:\Users\Public\Downloads\` に取得する。スクリプトはPythonと、`pythonnet`、`pywin32`、`pywinpty`、`websockets`、`web3` を導入し、バックドアを起動する。その後、攻撃者はランダムな7文字の名前のスケジュールタスクを追加し、隠れたシェルでディレクトリを調べた（[Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)）。
- MSIの経路：リモートサポートツールを使った後、`msiexec.exe` が `wmbupd.msi`（FactAuth）をインストールする。インストーラーは `start.py` を実行してPython環境を展開し、バックドアを起動する（同）。
- MSIの経路では、クラウド上の指令サーバーに加え、Ethereumの公開テストネットワークSepoliaのサービスにも問い合わせる。この通信先自体は正規のサービスである（同、[BleepingComputer](https://www.bleepingcomputer.com/news/security/fake-it-support-hackers-moved-44-gb-of-data-to-the-cloud-in-80-minutes/)）。
- データ送信では、AzCopyにコンテナー単位のアクセストークンを渡し、2019年1月1日以降の28種類の拡張子のファイルを再帰的にコピーした。対象にはメールデータ、Office文書、PDF、データベースやバックアップ、会計ファイル、図面、画像などが含まれる（[Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)）。

```mermaid
flowchart TD
  A[外部チャット・音声通話でITサポートを装う] --> B[リモートサポートツールやコマンドの実行]
  B --> C[バッチファイルの取得]
  B --> D[FactAuthを装うMSIの導入]
  C --> E[利用者フォルダーにPythonを展開]
  D --> E
  E --> F[SynkLoaderを起動]
  F --> G[公開テストネットワークへ問い合わせ：MSIの経路]
  B --> H[AzCopyでAzureストレージへ送信]
```

上の図はUnit 42の報告をもとに経路を整理したもの。11月27日の侵入でどの導入方法が使われたかは、同報告では明記されていない。

## なぜ防げなかったか（構造的要因の考察）

**考察**

- チャットと音声通話を組み合わせると、相手が本当に社内の担当者かどうかを利用者が判断しにくくなる。サポート対応そのものがリモート操作やコマンド実行を伴うため、攻撃者の指示も通常業務に見えやすい。
- メール、文書、会計データ、データベースのバックアップを一度の送信でまとめて選べる環境では、1台の端末から読める範囲がそのまま流出範囲になる。約80分という短時間で大量に送信されているため、日次のログ確認だけでは送信完了前に気づけないおそれがある。
- Unit 42の今回の報告は、攻撃者を特定の組織に帰属させていない。8月に報告されたSynkLoaderと手法が共通していても、同一の攻撃者だとは断定できない。

## 対策と検知

**事実（Unit 42の検知ポイント）**

- `%LOCALAPPDATA%` 配下の9文字のフォルダーから実行されるPythonを確認する。ファイル名は `DefenderUpdate.bat`、`wmbupd.msi`、`start.py`、`nn.py`、`ML.txt` が公表されている（[Unit 42](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)）。
- 一般の業務端末で、`web3`、`pywinpty`、`pywin32`、`pythonnet` がpipでインストールされていないか確認する（同）。
- UpgradeCode `{BD8D1EDE-0B01-44A4-83F7-00382729959B}`、またはカスタムアクション `LaunchGUP` を持つMSIのインストールを調べる（同）。
- ダウンロードフォルダーから実行されるAzCopyと、多数の拡張子を指定した再帰的なコピーを検知する。業務端末のPythonから公開ブロックチェーンのテストネットワークへの通信も確認する（同）。

**考察**

- ITサポートを名乗る連絡を受けたときは、自社で定めた窓口に折り返して確認する手順を周知する。外部組織からのチャットを業務上必要な範囲に制限し、利用を認めるリモートサポートツールを決めて、それ以外の実行を制限する。
- リモートサポートの開始直後にインストーラーやスクリプトが動いた場合や、通常は使わない端末から短時間に大量のアップロードがあった場合に通知する。該当する端末では、ネットワークから隔離し、追加されたスケジュールタスクを調べ、アクセス可能だったファイルと認証情報を確認する。
- ファイルの保存場所を部門ごとに分け、利用者の端末から読み取れる共有フォルダーを必要最小限にすることで、侵入された場合の持ち出し量を減らせる。

## 参考リンク

- [Unit 42 — Fake IT Support Campaign Delivers SynkLoader Variants and Cloud Exfiltration for 28 File Extensions（2026年12月29日）](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-29-Fake-IT-Support-Campaign-Delivers-SynkLoader-Variants-and-28-Extension-Cloud-Exfiltration.txt)
- [BleepingComputer — Fake IT support hackers moved 44 GB of data to the cloud in 80 minutes（2026年12月30日）](https://www.bleepingcomputer.com/news/security/fake-it-support-hackers-moved-44-gb-of-data-to-the-cloud-in-80-minutes/)
- [Expel — SynkLoader: when you throw in everything but the kitchen sink（2026年8月20日）](https://expel.com/blog/synkloader-when-you-throw-in-everything-but-the-kitchen-sink/)
- [Microsoft Learn — Get started with AzCopy](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azcopy-v10)
