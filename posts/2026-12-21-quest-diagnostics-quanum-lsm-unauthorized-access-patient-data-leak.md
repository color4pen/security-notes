---
title: "Quest Diagnostics ― 検査管理システムへの不正アクセスで患者情報漏えい"
date: 2026-12-21
region: overseas
tags: [Quest Diagnostics, 不正アクセス, 個人情報漏えい, 要配慮個人情報, Quanum LSM]
description: "米国の臨床検査大手Quest Diagnosticsは、2026年10月に医療機関向け検査管理システム「Quanum Lab Services Manager（LSM）」が不正アクセスを受け、約245万人分の氏名・連絡先・社会保障番号（SSN）・検査内容や診断コード・健康保険情報にアクセスされたと12月18日のSEC Form 8-Kおよび公式通知で公表した。"
---

# Quest Diagnostics ― 検査管理システムへの不正アクセスで患者情報漏えい

## 要点

### 被害の概要

- **対象システム**：医療機関などの顧客が臨床検査の発注や結果の受領・照会に利用するオンラインシステム **Quanum Lab Services Manager（LSM）**（[Quest Diagnostics公式通知（2026年12月18日）](https://www.questdiagnostics.com/links/quanum-notice)）。
- **被害規模と期間**：不正アクセスは **2026年10月12日〜10月21日** の間に発生し、約 **245万人** の患者情報にアクセスされたことが調査で確定した（12月18日付の米国証券取引委員会〈SEC〉向けForm 8-Kおよび公式通知）（[Quest Diagnostics公式通知](https://www.questdiagnostics.com/links/quanum-notice)、[SEC Form 8-K要約（Stock Titan）](https://www.stocktitan.net/sec-filings/DGX/8-k-quest-diagnostics-inc-reports-material-event-72964dabd288.html)、[BleepingComputer（2026年12月18日）](https://www.bleepingcomputer.com/news/security/quest-diagnostics-breach-exposes-health-data-of-245-million-patients/)）。
- **影響を受けた情報**：個人により異なるが、氏名・連絡先・性別・生年月日などの基本情報、**社会保障番号（SSN）**、発注された検査内容・検査結果・診断コード、健康保険プラン名およびグループ／会員識別番号が含まれる可能性がある。クレジットカードや銀行口座などの金融情報、運転免許証番号は含まれていない（[Quest Diagnostics公式通知](https://www.questdiagnostics.com/links/quanum-notice)）。

### 関係者・運用者が確認すべきこと

- **影響対象者（米国居住者等）**：Quest Diagnosticsは郵送での個別通知とあわせて、Krollによる無償の本人確認・信用情報監視サービスを提供している。対象通知が届いた場合は登録案内を確認し、金融機関の明細や信用報告書・医療保険明細に不審な動きがないか監視する（[Quest Diagnostics公式通知](https://www.questdiagnostics.com/links/quanum-notice)）。
- **Quanum LSMを利用する医療機関側**：Quest Diagnosticsは10月23日までに遮断・修復とユーザーパスワードのリセットを実施済みとしている。連携アカウントやパスワードの使い回しがないか、また不審な検査照会履歴がないかを併せて確認しておく。

## 登場する組織・サービス

- **Quest Diagnostics**：米国を拠点とする大手臨床検査・診断情報サービス企業。毎年、米国の成人3人に1人、および米国内の医師・病院の半数に対して診断検査サービスを提供している（[About us | Quest Diagnostics](https://www.questdiagnostics.com/our-company/about-us)）。今回の被害当事者。
- **Quanum Lab Services Manager（LSM）**：Quest Diagnosticsが医療機関などの顧客向けに提供している検査管理システム。検査の発注、検査結果の受領および照会に利用されており、今回不正アクセスの標的となった（[Quest Diagnostics公式通知](https://www.questdiagnostics.com/links/quanum-notice)）。
- **Kroll**：企業向けにリスク評価・財務アドバイザリー・インシデント対応支援などを提供するグローバル企業（[About Kroll](https://www.kroll.com/en/about-us)）。本件では影響を受けた個人向けの無償アイデンティティ監視（信用監視・不正相談・復旧支援）の提供委託先となっている（[Quest Diagnostics公式通知](https://www.questdiagnostics.com/links/quanum-notice)）。

## 根本原因と悪用状況

### 事実

- **検知から復旧までの経過**：2026年10月21日にQuest DiagnosticsがQuanum LSMへの不正アクセスを検知し、インシデント対応手順を発動。不正アクセスを遮断したうえで、10月23日までにシステムの修復と安全な復旧、およびユーザーパスワードのリセットを完了した（[Quest Diagnostics公式通知](https://www.questdiagnostics.com/links/quanum-notice)）。
- **侵入期間と規模の確定**：外部フォレンジック企業の調査および連邦法執行機関への通報を経て、不正な第三者が10月12日〜10月21日の間にQuanum LSM上の患者情報へアクセス可能だったと特定された。12月18日提出のSEC Form 8-Kで、通知対象が約245万人に上ることが明らかになった（同、[BleepingComputer](https://www.bleepingcomputer.com/news/security/quest-diagnostics-breach-exposes-health-data-of-245-million-patients/)）。
- **侵入の具体的な技術原因**：公表時点の公式通知およびForm 8-K要約では、脆弱性悪用か認証情報の悪用かといった侵入の技術的詳細（初期侵入ベクター）は開示されていない。
- **二次悪用の有無と事業影響**：同社は、個人情報が不正な第三者の手元に残っていることや、実際に悪用・売却・公開またはその試みがあったことを示す証拠は確認していないとしている。また、事業運営への重大な支障はなく、財務・業績への重大な影響も現時点では見込んでいないと報告している（[Quest Diagnostics公式通知](https://www.questdiagnostics.com/links/quanum-notice)、[SEC Form 8-K要約](https://www.stocktitan.net/sec-filings/DGX/8-k-quest-diagnostics-inc-reports-material-event-72964dabd288.html)）。

### 考察

- 10月12日の侵入開始から10月21日の検知まで9日間の滞留期間があった点と、復旧対応に「ユーザーパスワードのリセット」が含まれている点は、外部公開ポータルにおけるアカウント認証やセッション管理・アクセス制御の異常検知が鍵になることを示唆している（ただし、Quest Diagnosticsは初期侵入の原因を認証情報悪用と断定・公表しているわけではない）。
- 検査結果・診断コードといった要配慮個人情報（PHI）と社会保障番号（SSN）が同一の検査発注・照会システムに集約されていたため、1システムの侵害が約245万人規模の大型漏えいへ直結した。

## 侵入経路

公式通知で確認できる事実（侵入期間・対象システム・確認された影響）に基づき、事案の流れを整理すると以下の通りである（初期侵入の具体的手法は非公表）。

```mermaid
flowchart LR
  A[不正な第三者] -->|詳細非公表の経路<br/>2026年10月12日〜21日| B[Quanum Lab Services Manager<br/>医療機関向け検査管理システム]
  B --> C[約245万人分の患者情報へアクセス<br/>氏名・SSN・検査結果・診断コード・保険情報]
  C -->|10月21日検知| D[遮断・修復・パスワードリセット<br/>10月23日復旧完了]
```

## 構造的要因の考察

- **B2B医療ポータルが抱える「多対多」のデータ集約リスク**：Quanum LSMのように多数の医療機関が共同で利用する検査発注・結果照会ポータルは、単一の医療機関の電子カルテよりもはるかに広い範囲の患者データ（全国規模の検査履歴と識別子）を横断的に保持しやすい。利便性の高いハブ基盤ほど、侵入された際の被害人数が数百万単位へ跳ね上がる構造にある。
- **医療データ漏えいの長期的リスク**：クレジットカード番号と異なり、社会保障番号（SSN）や診断コード・生年月日は後から変更できない。同社は現時点で公開や売却の証拠はないとしているが、医療保険の不正請求や標的型フィッシングに長期的に悪用されるリスクが残るため、事後の監視と通知が重要になる。

## 対策と検知

1. **外部公開ポータルの認証強化と異常照会検知**
   - 医療機関向けB2Bポータルでは多要素認証（MFA）を必須化し、通常業務のパターンから逸脱した大量の患者レコード照会・一括ダウンロードをリアルタイムに検知・遮断する仕組みを入れる。
2. **データアクセス権限の最小化と保持期間の制限**
   - 検査発注・結果照会システム上で、過去の検査結果やSSNなど高機微属性をどの期間・どの権限で閲覧可能にするかを見直し、テナント（医療機関）間の分離境界を厳格に保つ。
3. **影響対象者・利用機関での継続監視**
   - 通知を受けた個人はKrollの監視サービスを活用し、見覚えのない医療費請求・保険利用・信用照会がないか継続確認する。

## 参考リンク

- [Quest Diagnostics: Notice of Quanum LSM Data Breach（2026年12月18日）](https://www.questdiagnostics.com/links/quanum-notice)
- [Stock Titan: Quest Diagnostics Inc. Form 8-K Filing Summary（2026年12月18日）](https://www.stocktitan.net/sec-filings/DGX/8-k-quest-diagnostics-inc-reports-material-event-72964dabd288.html)
- [BleepingComputer: Quest Diagnostics breach exposes health data of 2.45 million patients（2026年12月18日）](https://www.bleepingcomputer.com/news/security/quest-diagnostics-breach-exposes-health-data-of-245-million-patients/)
- [About us | Quest Diagnostics](https://www.questdiagnostics.com/our-company/about-us)
- [About Kroll](https://www.kroll.com/en/about-us)
