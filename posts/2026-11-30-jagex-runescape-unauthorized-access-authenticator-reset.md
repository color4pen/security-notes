---
title: "Jagex ― RuneScapeのシステムに不正アクセス、認証アプリの登録を全員分リセット"
date: 2026-11-30
region: overseas
tags: [Jagex, RuneScape, 不正アクセス, 個人情報漏えい, パスワードハッシュ, 認証情報, サービス停止]
description: "RuneScapeとOld School RuneScapeを運営する英Jagexは2026年11月28日、自社システムへの不正アクセスを検知し、ログインサーバーを止めた。メールアドレス、ハッシュ化されたパスワード、認証アプリ（2要素認証）のトークン情報が見られた可能性があるとして、全員の認証トークンをリセットし、パスワードの変更を呼びかけている。侵入経路と件数は公表されていない。"
---

# Jagex ― RuneScapeのシステムに不正アクセス、認証アプリの登録を全員分リセット

## 要点

### 影響を受けるもの

- **Jagexアカウントを持つRuneScape／Old School RuneScapeのプレイヤー**。Jagexは2026年11月28日（英国時間）、「本日、一部のシステムへの不正なアクセスを検知した」と発表した（[RuneScape News: November 28 Downtime](https://secure.runescape.com/m=news/november-28-downtime)）。
- 見られた可能性がある情報は、**メールアドレス**、**ハッシュ化されたパスワード**、**認証アプリ（Authenticator）のトークン情報**の3つ（同）。
- 初期の調査では、ゲーム内の情報、支払い情報、その他の機微な情報が漏れた形跡はないとしている（同）。
- 影響を受けた人数は公表されていない（11月30日時点）。Jagexは、RuneScapeがこれまでに3億以上のアカウントを迎えたと説明しているが（[Jagex: Who We Are](https://www.jagex.com/who-we-are)）、これは累計の数で、今回の影響範囲ではない。
- 後の追記でJagexは「メールアドレスが漏れた（exposed）」と書いている（[RuneScape News](https://secure.runescape.com/m=news/november-28-downtime)）。

### 今すぐやること

- **Jagexアカウントのパスワードを変える**。同じパスワードを他のサービスでも使っているなら、そちらも変える（[RuneScape News](https://secure.runescape.com/m=news/november-28-downtime)）。
- **認証アプリを登録し直す**。Jagexは全員の認証トークンをリセットしたため、Google Authenticatorなどのアプリで作ったコードは使えなくなっている。当面はJagexアカウントのメールアドレスに届くコードでログインし、その後ウェブサイトのアカウント設定から好みの2要素認証を設定し直す（同）。
- **Jagexアカウントに登録したメールのアカウントを先に固める**。ログインのコードがメールに届く状態が続くので、そのメールのパスワードと2要素認証を確認する（考察）。
- **Jagexを名乗るメールに注意する**。メールアドレスが漏れたため、届いたメールのリンクは開かず、公式サイトに自分でアクセスして操作する（Jagexも同じ注意を出している：同）。

## 登場する組織・サービス

- **Jagex**：英ケンブリッジに本拠を置くゲーム開発会社で、「RuneScapeの会社（Jagex: The RuneScape Company）」を名乗る。RuneScapeを2001年に公開し、2013年からOld School RuneScapeも運営している（[Jagex: Who We Are](https://www.jagex.com/who-we-are)）。今回、侵入を受けて発表した当事者。
- **RuneScape／Old School RuneScape**：Jagexが運営するオンラインRPG（MMORPG）。Old School RuneScapeは、プレイヤーの要望と投票で始まった旧版の世界（同）。
- **Jagexアカウント**：RuneScapeの古いログイン方式（Legacyアカウント）に代わる新しいアカウントの仕組み。標準でメールによる2要素認証が有効で、認証アプリなども選べる。Jagexは11月17日から、ゲームを遊ぶのにJagexアカウントへの移行を必須にした（[RuneScape News: Jagex Accounts Now Required](https://secure.runescape.com/m=news/jagex-accounts-now-required---heres-what-to-do)）。

## 概要

- 11月28日（土）、RuneScapeとOld School RuneScapeにログインできなくなった。Jagexは、不正アクセスを検知してすぐ、念のためログインサーバーを止めたと説明している（[RuneScape News](https://secure.runescape.com/m=news/november-28-downtime)）。
- Jagexは状況を封じ込めたとし、全員の認証トークンをリセットし、セキュリティ対策を強め、全面的な調査を始めた。ログインサーバーは同日中に再開した（同）。
- その後の追記では、ログインの仕組みは安定し、2要素認証のメールの遅れもおおむね解消したとしている。ただし、Yahoo・AOL・AIMなど一部のメール事業者は、Jagexから大量のメールが届いたため受信を絞っているという（同）。
- 侵入の経路、侵入されたシステム、侵入が始まった時期は公表されていない。犯行声明も確認されていない（11月30日時点。[The Verge](https://www.theverge.com/tech/1045947/runescape-breach)、[Polygon](https://www.polygon.com/runescape-hack-exposes/)）。

> この記事では、JagexがRuneScapeの公式ニュースに出した発表を「事実」としています。報道（The Verge、Polygon）は、Jagexの発表を補う範囲でだけ使います。筆者の推測や意見は「考察」として分けます。

## 何が起きたか（時系列）

| 日付（英国時間） | 出来事 |
| --- | --- |
| 11月17日 | Jagexが、ゲームを遊ぶのにJagexアカウントへの移行を必須にする（[RuneScape News](https://secure.runescape.com/m=news/jagex-accounts-now-required---heres-what-to-do)）。今回の侵入との関係は公表されていない |
| 11月28日（土） | 一部のシステムへの不正アクセスを検知。ログインサーバーを止め、全員の認証トークンをリセット。発表を出し、同日中にログインを再開（[RuneScape News](https://secure.runescape.com/m=news/november-28-downtime)） |
| 11月28〜29日 | 2要素認証のメールが一斉に送られて遅れる。Jagexはその後の追記で、遅れはおおむね解消したと説明（同） |
| 11月29日 | The Verge、Polygonなどが報道（[The Verge](https://www.theverge.com/tech/1045947/runescape-breach)、[Polygon](https://www.polygon.com/runescape-hack-exposes/)） |
| 今週中 | Jagexが、止まっていた時間の埋め合わせ（Make Good）の詳細を出す予定（[RuneScape News](https://secure.runescape.com/m=news/november-28-downtime)） |

## 技術的な問題点（根本原因）

### Jagexが説明していること（事実：[RuneScape News](https://secure.runescape.com/m=news/november-28-downtime)）

- 一部のシステムに不正なアクセスがあった。
- 見られた可能性があるのは、メールアドレス、ハッシュ化されたパスワード、認証アプリのトークン情報。
- パスワードはハッシュ化されていて、元のパスワードに戻すのは非常に難しいとしている。それでも念のため変更を勧めている。
- 対応として、ログインサーバーを止め、全員の認証トークンをリセットした。

### 分かっていないこと

- どうやって入られたか（脆弱性、従業員のアカウント、委託先など）。
- 侵入されたのが、ログインの仕組みそのものか、アカウント情報を持つデータベースか、別のシステムか。
- パスワードのハッシュの方式（ソルトの有無や、計算に時間のかかる方式か）。
- 「認証アプリのトークン情報」が具体的に何か。
- 何人分のデータが見られたか、実際に持ち出されたか。

### 考察

- **全員の認証アプリをリセットした意味**：認証アプリは、サービスと端末で同じ秘密の値（シード）を持ち、それと時刻からコードを作る仕組みが一般的。もし「トークン情報」がこのシードなら、持ち出した人は本人と同じコードを作れるので、2要素認証が意味をなさなくなる。全員の登録を消して作り直させたのは、この可能性を消すための対応と読める（「トークン情報」が何かをJagexは説明しておらず、推測）。
- **メールに負荷が集中した理由**：リセットの結果、全員のログインのコードがメールに切り替わった。その結果、短時間に大量のメールが送られ、一部のメール事業者が受信を絞った。2要素認証の「逃げ道」が1つ（メール）しかないと、こうした事態でまとめて詰まる。
- **パスワードとメールアドレスの組み合わせ**：ハッシュから元のパスワードを割り出すのは、方式によっては短いものや使い回されているものから順に可能になる。メールアドレスと割り出したパスワードの組は、他のサービスへの使い回し攻撃（リスト型攻撃）に使える。
- **アカウント移行との時期の近さ**：11月17日のJagexアカウント必須化から11日後の侵入だが、両者の関係を示す情報はない。移行で全員の情報が新しい仕組みに集まった時期と重なったことは、後の調査結果を見るときの視点になる（推測）。

## 攻撃・侵入経路

公表された情報から組み立てた流れ。①の入口は公表されていない。

```mermaid
flowchart TD
    A[攻撃者] -->|① 入口は非公表| B[Jagexの一部のシステム]
    B -->|② 見られた可能性| C[メールアドレス]
    B -->|② 見られた可能性| D[ハッシュ化されたパスワード]
    B -->|② 見られた可能性| E[認証アプリのトークン情報]
    F[Jagex] -->|③ 検知| G[ログインサーバーを停止]
    G --> H[全員の認証トークンをリセット<br/>ログインのコードはメールへ]
    H --> I[一斉送信でメールが遅延<br/>一部事業者が受信を制限]
    C -.悪用のおそれ.-> J[Jagexを名乗るフィッシング]
    D -.悪用のおそれ.-> K[他サービスへのパスワード使い回し攻撃]
```

## なぜ防げなかったか・構造的要因の考察

- **2要素認証の秘密の値もサーバーに置かれる**：認証アプリ方式の2要素認証では、サービス側も秘密の値を持つ必要がある。パスワードはハッシュにして元に戻せない形で保存できるが、認証アプリの秘密の値はコードの照合のたびに使うので、ハッシュにできない。サーバーが破られると、パスワードと2要素認証の両方がまとめて危うくなりうる（考察。Jagexの保存方式は非公表）。
- **長く続くゲームのアカウントは価値がある**：RuneScapeは2001年から続き、累計3億以上のアカウントがある（[Jagex: Who We Are](https://www.jagex.com/who-we-are)）。長年育てたキャラクターやゲーム内の資産はアカウントごと売買の対象になり、乗っ取りを狙う動機が強い（考察）。
- **検知してすぐ止めた判断**：Jagexは検知後すぐログインサーバーを止め、同じ日のうちに認証トークンのリセットまで済ませて再開した（[RuneScape News](https://secure.runescape.com/m=news/november-28-downtime)）。休日に全員をメール認証に戻す負担は大きいが、盗まれた可能性のある2要素認証をそのまま使わせない判断は、利用者を守る側に倒したものと評価できる（考察）。

## 運用者向けの具体的な対策と検知ポイント

### RuneScapeのプレイヤー

- パスワードを変え、使い回している他のサービスのパスワードも変える（[RuneScape News](https://secure.runescape.com/m=news/november-28-downtime)）。
- 認証アプリを使っていた人は、ログイン後にアカウント設定から登録し直す。古いアプリの登録は使えない（同）。
- コードが届かないときは、新しいコードを何度も頼まず、最後に届いたものを使い、迷惑メールのフォルダも確認する（考察）。
- ログインや2要素認証の設定で困ったときは、Jagexが用意したPlayer Supportの窓口を使う（同）。

### 2要素認証を提供するサービス（今回の教訓として。考察）

- **認証アプリの秘密の値を別に守る**：アカウントのデータベースとは別の場所（HSMや鍵管理サービス）で暗号化し、照合の処理だけが復号できるようにする。データベースだけを抜かれても、秘密の値は使えないようにする。
- **全員リセットの手順を用意しておく**：秘密の値が漏れたときに、全員の登録を消し、代わりの確認手段に切り替える手順と、メールの一斉送信の能力（送信元の評判、事業者ごとの送信量の制限）を事前に確かめておく。
- **パスキーなど、サーバーに秘密を置かない方式を選べるようにする**：公開鍵だけをサーバーに置く方式なら、サーバーが破られても2要素目の秘密は漏れない。
- **パスワードのハッシュは計算に時間のかかる方式で**：bcrypt、scrypt、Argon2などを使い、漏れても割り出しに時間がかかるようにする。

## 参考リンク

- [RuneScape News: November 28 Downtime（2026年11月28日、その後追記）](https://secure.runescape.com/m=news/november-28-downtime)
- [RuneScape News: Jagex Accounts Now Required - Here's What To Do（2026年11月17日）](https://secure.runescape.com/m=news/jagex-accounts-now-required---heres-what-to-do)
- [Jagex: Who We Are](https://www.jagex.com/who-we-are)
- [The Verge: RuneScape breached, dev says change your password ASAP（2026年11月29日）](https://www.theverge.com/tech/1045947/runescape-breach)
- [Polygon: RuneScape Hack Potentially Exposes Millions Of Player Account Emails](https://www.polygon.com/runescape-hack-exposes/)
