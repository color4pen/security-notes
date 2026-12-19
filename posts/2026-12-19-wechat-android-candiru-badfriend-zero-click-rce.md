---
title: "WeChat ― Android版へのゼロクリック攻撃「BADFRIEND」を解析"
date: 2026-12-19
region: overseas
tags: [WeChat, 悪用確認, ゼロクリック, RCE, SQLインジェクション, パストラバーサル, スパイウェア, スマホアプリ, Candiru]
description: "The Citizen Labは、イスラエルのスパイウェア企業CandiruがAndroid版WeChat向けに開発したゼロクリックRCE攻撃チェーン「BADFRIEND」を公表した。サーバー側2件とアプリ側4件（SQLCipher含む）の計6件の論理的・構文的なバグのみを連鎖させ、細工した友達申請の受信からアプリ起動だけで任意APKを実行できた。Tencentは2026年10月にサーバー側対策とWeChat 8.0.80系での修正を完了した。"
---

# WeChat ― Android版へのゼロクリック攻撃「BADFRIEND」を解析

## 要点

### 何が起きたか

- **The Citizen Labは2026年12月17日、イスラエルの商用スパイウェア企業Candiruが開発したAndroid版WeChat向けのゼロクリックRCE攻撃チェーン「BADFRIEND」の解析報告を公開した**（[The Citizen Lab（2026年12月17日）](https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/)）。
- **メモリ破壊を一切使わず、サーバー側2件＋クライアント側4件（計6件）の論理・構文バグだけを連鎖させていた**。被害者が友達申請を承認したりリンクを開いたりする必要はなく、WeChatアプリを起動またはフォアグラウンドへ切り替えるだけで、WeChatアプリ権限での任意コード実行（APK読み込み）に至った（同）。
- **Citizen Labは2026年9月下旬、Candiru運用とみられるイスラエル国内IPの8001番ポート上で公開状態だった操作パネルとログを発見した**。ログにはイスラエル、フィンランド、中国、イエメンの電話番号に対する攻撃実行記録が残っていたが、Citizen Labは顧客の本番監視ではなく開発・テスト・デモ用のサーバーだった可能性が高いと評価している（同）。
- **Citizen Labが2026年10月1日にTencentへ報告したところ、遅くとも10月10日までにサーバー側での緩和策が入り、クライアント側の完全な修正はWeChat 8.0.80系で提供された**（同）。

### 影響バージョン

- **影響を確認したバージョン**：Citizen Labは公式サイト配布のAndroid版WeChat `8.0.79` およびGoogle Play配布の `8.0.77` で攻撃チェーン全体の成立（任意APKの実行）を実証した（同）。
- **修正済みバージョン**：サーバー側対策（2026年10月10日までに展開済み）およびAndroid版WeChat `8.0.80` 系以降（同）。

### 今すぐやること

- **Android版WeChat／Weixin（微信）を最新の `8.0.80` 系以降へ更新する**（同）。
- **高リスク対象（報道関係者、活動家、研究者、要人など）は、メッセージングアプリの自動更新を有効化し、不審な友達申請や端末挙動がないか確認する**。

## 登場する組織・サービス

- **WeChat / Weixin（微信）（Tencent）**：中国のIT大手Tencentが開発・運営する相互運用型のスーパーアプリ。メッセージ、通話、決済、ゲーム、サードパーティ製ミニアプリなどを備え、月間アクティブユーザー数はWeChat・Weixin合算で14億人を超える（[The Citizen Lab](https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/)、[The Record（2026年12月17日）](https://therecord.media/spyware-maker-candiru-developed-zero-click-exploit-targeting-wechat)）。
- **Candiru**：テルアビブを拠点に政府機関向けの商用スパイウェアを提供するイスラエル企業。2021年に米国政府の制裁対象に指定されている（[The Record](https://therecord.media/spyware-maker-candiru-developed-zero-click-exploit-targeting-wechat)）。
- **The Citizen Lab**：カナダ・トロント大学Munk School of Global Affairs & Public Policyに所属する研究機関。デジタル空間における民主主義・人権・国際安全保障への脅威や商用スパイウェアを調査している（[The Citizen Lab About](https://citizenlab.ca/about/)）。
- **SQLCipher**：SQLiteデータベースを暗号化するサードパーティ製ライブラリ。WeChatのローカルデータベース `EnMicroMsg.db` で利用されており、`sqlcipher_export` 関数にSQLインジェクションが存在した（[The Citizen Lab](https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/)）。

## 概要

商用スパイウェアによるゼロクリック攻撃というと、画像パーサやブラウザエンジンの複雑なメモリ破壊（UAFやヒープオーバーフロー）を想起しがちだが、BADFRIENDは6件の素朴な論理・構文バグだけでゼロクリックRCEを成立させた点で異色である。

攻撃者はアバターURLの登録、友達申請の送信、ローカルDBへの二段SQLインジェクション、パストラバーサル、ハッシュ検証の回避、そして独自WebView基盤「XWeb」の動的ロードという6段階をつなぎ、Google Play版を含むAndroid版WeChat上で任意のAPKを実行させた。

## 技術的な問題点（根本原因）

### 事実

Citizen Labの解析で確認された6つのバグは次の通りである（[The Citizen Lab](https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/)）。

1. **サーバー側のURL検証不備（SERVER-BUG-1）**：アバター画像の2段階アップロードAPI（`/cgi-bin/micromsg-bin/uploadhdheadimg`）で、本来CDNが返すURLの代わりに引用符を含む任意URLを送信してもエスケープされず受理された。
2. **サーバー側のXML属性インジェクション（SERVER-BUG-2）**：友達申請を送る際、WeChatサーバーが細工されたアバターURLをエスケープせずXMLの `bigheadimgurl` / `smallheadimgurl` 属性へ文字列連結した。Android側の `KXmlParser`（`XmlPullParser`）は重複属性を許容して後勝ちで採用するため、攻撃者が後から注入した `fromusername` 属性が正規の値を上書きした。
3. **友達申請処理でのSQLインジェクション（CLIENT-BUG-1）**：受信端末が偽装された `fromusername` の値をそのまま `EnMicroMsg.db` の `img_flag` テーブルへの `SELECT` 文に組み込んだ。
4. **SQLCipherの `sqlcipher_export` における第2のSQLインジェクション（CLIENT-BUG-2）**：攻撃者は `SELECT` 内から `sqlcipher_export` 関数を呼び出した。同関数は第2引数 `sourceDb` を `sqlite3_mprintf` の `%s` で無エスケープ連結し、結果を `sqlcipher_execExecSql`（返却行の第1列をSQLとして再実行する仕組み）へ渡していたため、`SELECT` 文脈から `WepkgVersion` と `WepkgPreloadFiles` テーブルへの `INSERT OR REPLACE` 実行へ昇格できた。
5. **WePkgダウンローダーのパストラバーサル（CLIENT-BUG-3）**：ゲームセンター向けWebリソースを取得するWePkgダウンローダーが `MicroMsg/<account>/game/wepkg/<pkgId>/<version>/preload_files/<md5>` の各要素を検証せず保存先パスを組み立てていた。攻撃者は `version` に `../../../../../app_xweb_data/xweb_9999999/apk` 等、`md5` に `../base.apk` 等を書き込み、`shared_prefs/XWALKINFOS.xml` や `app_xweb_data/xweb_9999999/apk/base.apk` へ任意ファイルを配置させた。
6. **ダウンロード失敗時のハッシュ検証スキップ（CLIENT-BUG-4）**：`md5` 列をファイル名指定に流用すると本来のMD5照合に失敗するはずだが、Android側がダウンロード失敗を返した場合にWeChatがハッシュ検証を省略してファイルを残す論理バグがあった。攻撃サーバーは実ファイルより大きいHTTP `Content-Length` を返すことで「データ自体は転送完了させつつ失敗扱い」を意図的に引き起こした。

その後、被害者がWeChatを起動またはフォアグラウンド化すると（ミニアプリ利用履歴フラグが立っているアカウントの場合）、独自WebView実装「XWeb」の最新版として偽装登録された `base.apk` が `dalvik.system.DexClassLoader` で読み込まれ、任意コードが実行された。Google Play版はストア規約上XWebの自動ダウンロード機能自体は持たないものの、`DexClassLoader` で読み込むコードが残っていたため同様に脆弱だった（同）。

### 考察

- 単体では「XML属性が上書きできる」「SELECTにインジェクションできる」「ダウンロード失敗時にファイルが残る」といった中〜低規模の不具合に見えるが、`sqlcipher_export` の再実行挙動とWePkgのパストラバーサル、さらにXWebの動的APKロードという既存機構を組み合わせることで、ゼロクリックRCEへ昇華させている。
- Androidの `DexClassLoader` は親アプリと同一証明書による署名を強制しないため、アプリのデータコンテナ内に任意APKと設定XMLを書き込めた時点でコード実行が成立してしまう点が、攻撃成立の最終的な押し手になっている。

## 攻撃・侵入経路

```mermaid
flowchart TD
    A[Step 1: 攻撃者が引用符入りURLを<br/>アバター画像URLとして登録<br/>SERVER-BUG-1] --> B[Step 2: 被害者へ友達申請を送信<br/>XML属性インジェクションで<br/>fromusernameを上書き<br/>SERVER-BUG-2]
    B --> C[Step 3: 被害者端末でSQLi発火<br/>sqlcipher_export経由の二段SQLiで<br/>WePkg関連テーブルへINSERT<br/>CLIENT-BUG-1 / 2]
    C --> D[Step 4-5: アプリ起動・切替時に<br/>WePkgダウンローダーが動作<br/>パストラバーサル＋偽Content-Lengthで<br/>ハッシュ検証を回避しbase.apk等を配置<br/>CLIENT-BUG-3 / 4]
    D --> E[Step 6: XWeb更新版として<br/>DexClassLoaderがbase.apkを読み込み<br/>WeChat権限で任意コード実行]
```

## なぜ防げなかったか・構造的要因の考察

- **スーパーアプリの巨大な攻撃面と多層パーサの不整合**：メッセージ、ミニアプリ、ゲームセンター用ダウンローダー、独自WebView（XWeb）といった複数機能が同一アプリ・同一データコンテナ内に同居し、サーバーの文字列連結XML・Androidの重複属性後勝ちパーサ・暗号化SQLiteライブラリという異なる層の前提のズレが連鎖した。
- **「規約上使わないはずのコード」の残存**：Google Play版では外部からのXWeb自動更新が無効化されていたにもかかわらず、ローカル配置済みのXWebを読み込む `DexClassLoader` 処理が残っていたことで、Playストア経由の配布物でも攻撃が成立した。配信チャネルごとに機能を無効化する際は、到達不能に見えるローダー処理自体を除去・検証しないと防御の穴になる。
- **メモリ安全化だけではゼロクリック攻撃を防げない**：OSやアプリのメモリ安全化（Rust化や緩和策強化）が進むなか、今回のようにメモリ破壊を一切使わず論理バグだけで成立するゼロクリックチェーンは今後も増える可能性が高い。

## 運用者向けの具体的な対策と検知ポイント

### 利用者・組織向けの対策

- **Android版WeChat／Weixinを `8.0.80` 系以降へ即時更新する**（[The Citizen Lab](https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/)）。
- **業務端末やMDM管理端末では、スーパーアプリを含むメッセージングアプリのバージョン管理と自動更新を徹底する**。

### アプリ開発者向けの教訓（考察）

- **動的コードロードの署名検証と最小化**：`DexClassLoader` 等で外部・更新APKを読み込む場合は、読み込み直前に親アプリと同等の署名検証とハッシュ検証を強制し、不要な配信版ではローダー自体をビルドから除外する。
- **エラーパスでのフェイルセーフ徹底**：ダウンロードや検証が異常終了したファイルは必ず削除し、後続処理から参照されない一時領域に隔離する。
- **外部由来データのパラメータ化とパーサの厳格化**：サーバー側のXML生成で文字列連結を禁止し、クライアント側のローカルSQLiteクエリも全面的にバインド変数化する。

## 参考リンク

- [The Citizen Lab ― BADFRIEND: A Look at Candiru’s In-the-Wild Zero-Click Exploit Against Android WeChat Users（2026年12月17日）](https://citizenlab.ca/research/candirus-zero-click-exploit-against-android-wechat-users/)
- [The Citizen Lab ― Who We Are](https://citizenlab.ca/about/)
- [The Record ― Spyware maker Candiru developed zero-click exploit targeting WeChat users, researchers say（2026年12月17日）](https://therecord.media/spyware-maker-candiru-developed-zero-click-exploit-targeting-wechat)
