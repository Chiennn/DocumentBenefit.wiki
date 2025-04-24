= 審査情報
:revdate: 2024/11/22
:revnumber: 1.1
:version-label: Ver.
:toc: left
:toc-title: 目次
:toclevels: 4
:sectnums:
:sectnumlevels: 4
:figure-caption: 図
:table-caption: 表
:source-highlighter: highlight.js
:icons: font

== 概要
=== 説明
ReD Shieldの不正審査実行時の審査結果および審査対象顧客の情報を表示する画面である。

=== 権限
==== 表示可能スタッフ権限
<<../../権限.adoc#権限レベル一覧, 権限レベル4>>

=== ルーティング
[options="header, autowidth"]
|====
|項目|パス|メソッド
|初期表示|redShieldContractReview|GET
|====

=== 対象ファイル
[options="header, autowidth"]
|====
|No|ファイル
|{counter:filenum}|app/Http/Controllers/Crm2/RedShieldContractReviewController.php
|{counter:filenum}|resources/views/crm2/red_shield_contract_review/index.blade.php
|====

== DB定義
=== CRUD図
[options="header, autowidth"]
|====
|No|物理名|論理名|C|R|U|D
|{counter:tablenum}|bjcrm.red_shield_contract_review|審査情報||○||
|====


=== 関連テーブル

.bjcrm.red_shield_contract_review
[%collapsible]
====
include::../../DB定義書/bjcrm/red_shield_contract_review.adoc[]
====


== 審査情報画面
=== 画面タイトル
BJ CRMシステム:審査情報

=== パンくずリスト
[options="header, autowidth"]
|====
|要素|リンク有無|リンク先
|HOME|○|crm/Home
|審査情報|○|crm2/RedShieldContractReview/index
|====

=== 画面レイアウト
.審査情報画面
image::pic/審査情報.drawio.png[]

=== 画面項目

==== 表示項目

===== 検索欄
[options="header, autowidth"]
|====
|No|項目名|属性|最大値|必須|許容値|プレースホルダー|タイトル|備考
|{counter:trow}|審査結果|チェックボックス|-|-|-|-|-|複数選択可能
|{counter:trow}|検索日時（開始）|日付|10|-|^[0-9]{4}-[0-9]{2}-[0-9]{2}$|-|-|デフォルト：表示日の30日前
|{counter:trow}|検索日時（終了）|日付|10|-|^[0-9]{4}-[0-9]{2}-[0-9]{2}$|-|-|-
|{counter:trow}|オーダーID|テキスト|16|-|-|-|-|-
|{counter:trow}|フリー検索|テキスト|50|-|-|-|-|顧客ID,契約ID,顧客名,連絡先,会員IDを検索可能
|{counter:trow}|代理店|テキスト|50|-|-|-|-|-
|{counter:trow}|スタッフ|テキスト|50|-|-|-|-|-
|{counter:trow}|検索|ボタン|-|-|-|-|-|-
|{counter:trow}|クリア|ボタン|-|-|-|-|-|-
|{counter:trow}|CSVダウンロード|ボタン|-|-|-|-|-|-
|====

===== 結果欄
[options="header, autowidth"]
|====
|No|項目名|属性|最大値|必須|許容値|プレースホルダー|タイトル|備考
|{counter:trow}|ページネーション|リンク|-|-|-|-|-|LaravelのPaginationの機能で表示する
|{counter:trow}|レコード件数|リンク|-|-|-|-|-|LaravelのPaginationの機能で表示する +
・1画面あたりの表示数 => 100
|{counter:trow}|ソートリンク|リンク|-|-|-|-|-|LaravelのPaginationの機能で表示する +
・デフォルト => 申込日 降順, オーダーID 降順, 顧客ID 降順
|{counter:trow}|結果|-|-|-|-|-|-|<<_検索, 検索>>の結果を表示する +
審査結果に応じてアイコンを表示する
|{counter:trow}|申込日|-|-|-|-|-|-|<<_検索, 検索>>の結果を表示する
|{counter:trow}|オーダーID(GMO)|-|-|-|-|-|-|<<_検索, 検索>>の結果を表示する +
1行に収まるなら改行不要
|{counter:trow}|Transaction ID(ReD)|-|-|-|-|-|-|<<_検索, 検索>>の結果を表示する +
1行に収まるなら改行不要
|{counter:trow}|顧客ID|-|-|-|-|-|-|<<_検索, 検索>>の結果を表示する
|{counter:trow}|顧客名|-|-|-|-|-|-|<<_検索, 検索>>の結果を表示する
|{counter:trow}|代理店|-|-|-|-|-|-|<<_検索, 検索>>の結果を表示する
|{counter:trow}|スタッフ|-|-|-|-|-|-|<<_検索, 検索>>の結果を表示する
|====

==== 動作項目
[options="header, autowidth"]
|====
|No|項目名|トリガー|内容|備考
|{counter:mrow}|<<_初期表示, 初期表示>>|初期表示|画面表示に必要な情報の取得および設定を行う|-
|{counter:mrow}|検索日時（開始）|フォーカス|カレンダーより日付を選択する|挙動は既存の顧客登録画面に準ずる
|{counter:mrow}|検索日時（終了）|フォーカス|カレンダーより日付を選択する|挙動は既存の顧客登録画面に準ずる
|{counter:mrow}|<<_検索, 検索>>|ボタン押下|指定した条件に該当する承認申請情報を検索する|-
|{counter:mrow}|<<_クリア, クリア>>|ボタン押下|検索条件をクリアする|-
|{counter:mrow}|<<anchor_csv_download, CSVダウンロード>>|ボタン押下|検索結果をCSVファイルでダウンロードする|-
|{counter:mrow}|ページネーション|ボタン押下|指定したページング位置へ遷移する|-
|{counter:mrow}|<<_ソートリンク,ソートリンク>>|ボタン押下|押下した項目でソートを行う|-
|{counter:mrow}|顧客ID|ボタン押下|押下で対象顧客の顧客詳細画面へ遷移 +
(顧客ステータスが32(新規)もしくは59(IVR新規登録直後)の場合、顧客登録画面)|-
|====



=== 処理フロー
==== 初期表示
. <<_検索, 検索>>を行う

==== 検索
. <<_検索欄, 検索欄>> No.1~7の値をリクエスト値として取得
. 取得したリクエスト値に対して<<_バリデーション, バリデーション>>チェックを実施
.. バリデーションエラーの場合 +
エラー内容に応じたエラーメッセージをエラーフィールドに表示する。

. 取得したリクエスト値を使用し、下記SQLと同一条件のクエリビルダで審査情報を抽出
+
.審査情報抽出SQL
[%collapsible]
====
[source, sql]
----
SELECT
  *
FROM
  red_shield_contract_review
WHERE
  {検索条件}
ORDER BY
  {ソート条件} {ソート順}
----
====

. 抽出した結果を<<_結果欄, 結果欄>>に出力

.. 1件も取得できなかった場合 +
   <<_結果欄, 結果欄>>を非表示とし、代わりに下記内容でエラーメッセージを出力。
+
[options="header, autowidth"]
|====
|メッセージ内容|種別
|検索結果がございません。|-
|====

==== クリア
. 検索欄に設定した値をクリアする目的で、同画面へリダイレクトする

:table: red_shield_contract_review
[[anchor_csv_download]]
=== CSVダウンロード
. <<_検索, 検索>>の結果をCSVファイル形式でダウンロードさせる。
.. 検索結果が存在しない場合、 +
   処理を終了し、下記内容でエラーメッセージを出力。
+
[options="header, autowidth"]
|====
|メッセージ内容|種別
|対象データが存在しません。|alert
|====
+
.ファイルフォーマット
[cols="h,d" options="autowidth"]
|====
|ファイル名|ReD_Shield審査結果一覧_YYYYMMDD.csv +
※YYYYMMDDはCSVダウンロードボタンを押下した当日の日付
|文字コード|UTF-8(BOM有)
|改行コード|CRLF
|====
+
.CSVレコード
[options="header, autowidth"]
|====
|No|項目|内容|備考
|{counter:csvdlnum1}|オーダーID|{table}.order_id|-
|{counter:csvdlnum1}|トランザクションID|{table}.transaction_id|-
|{counter:csvdlnum1}|審査結果|{table}.status|-
|{counter:csvdlnum1}|申込日|{table}.apply_date|-
|{counter:csvdlnum1}|顧客ID|{table}.unite_customer_id|-
|{counter:csvdlnum1}|顧客名|{table}.customer_name|-
|{counter:csvdlnum1}|顧客名(カナ)|{table}.customer_kana|-
|{counter:csvdlnum1}|代理店ID|{table}.agency_id|-
|{counter:csvdlnum1}|代理店名|{table}.agency_name|-
|{counter:csvdlnum1}|スタッフID|{table}.staff_id|-
|{counter:csvdlnum1}|スタッフ名|{table}.staff_name|-
|====

==== ソートリンク
. 下記表の通り押下回数に応じてソート順を切り替えて表示する +
表示方法はリクエストパラメータを設定した同画面へのリダイレクトとする
+
[options="header, autowidth"]
|====
|項目|押下回数|順序|備考
.2+|申込日,ID|奇数回|ASC|
|偶数回|DESC|
.2+|オーダーID|奇数回|ASC|
|偶数回|DESC|
.2+|顧客ID|奇数回|ASC|
|偶数回|DESC|
|====
+


== 共通処理
=== バリデーション
==== メッセージパターン
[options="header, autowidth"]
|====
|条件|メッセージ
|条件不正|【{項目タイトル}】{項目名}は{条件}で入力してください。
|最大文字数超過|【{項目タイトル}】{項目名}は{最大文字数}以内で入力してください。
|====

==== バリデーション項目
[options="header, autowidth"]
|====
|項目|条件
|検索日時(開始)|画面項目参照
|検索日時(終了)|画面項目参照
|オーダーID|画面項目参照
|フリー検索|画面項目参照
|代理店|画面項目参照
|スタッフ|画面項目参照
|====

==== メッセージ一覧
[options="header, autowidth"]
|====
|メッセージ|レベル|出力
|検索結果がございません。|-|画面
|【検索日時】開始日は指定のフォーマットで入力してください。|error|画面
|【検索日時】終了日は指定のフォーマットで入力してください。|error|画面
|【オーダーID】は30文字以内で入力してください。|error|画面
|【フリー検索】は50文字以内で入力してください。|error|画面
|【代理店】は50文字以内で入力してください。|error|画面
|【スタッフ】は50文字以内で入力してください。|error|画面
|====

---
[%hardbreaks]
バージョン： {revnumber}
最終更新日： {revdate}
