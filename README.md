# グルログが使っている Open Food Facts のデータ（日本の市販品）

 公開の場所（例：GitHub の公開リポジトリ）が決まったら、この README と `foods_off_japan.csv`（`supabase/seed/master/foods_off_japan.csv` のコピー）をいっしょに置く。

## このデータについて
Contains information from Open Food Facts (https://world.openfoodfacts.org/), which is made available here under the Open Database License (ODbL) 1.0 (https://opendatacommons.org/licenses/odbl/1-0/).
Individual contents of the database are available under the Database Contents License 1.0 (https://opendatacommons.org/licenses/dbcl/1-0/).

このファイルは、グルログ（食事の記録アプリ）が使っている、Open Food Facts の日本の商品データを取り出し、手を加えたものです。このデータは、ODbL 1.0 の条件で、だれでも自由に使えます（出典の表示と、同じ条件での公開が必要です）。

## 元のデータから変えたこと
1. 日本で売られている商品だけを取り出した。
2. 栄養成分が読み取れない商品、バーコードが数字8〜14桁でない商品、名前が2文字未満または61文字以上の商品を除いた。名前・ブランド・数字が同じ商品は1つにまとめた。
3. 使う項目だけにした：バーコード、名前、ブランド（先頭の1つ、30文字まで）、100gあたりの kcal・たんぱく質・脂質・炭水化物、1食分の量、内容量。
4. 名前の書き方を整えた（HTMLの記号を直す、など）。
5. 名前に日本語がなく、日本のバーコード（45・49始まり）の商品は、英語名を日本語にした（約2,700件）。対応表：`english_to_japanese_names.tsv`（英語名と日本語名）。日本語にできなかった商品と、海外の商品（日本語名なし）は除いた。

現在の件数：33,539件。
作り方：Open Food Facts の日本の商品の一括ファイル（JSONL）から、上の条件で取り出して整えた。

## 列
`barcode, name, brand, kcal, p, f, c, serving_g, package_g`（栄養成分は100gあたり。1食分・内容量は0なら不明）

## 注意
- 栄養成分は目安です。医療の目的には使わないでください（Open Food Facts の利用規約）。
- 食事記録アプリ「グルログ」が持つ他のデータ（利用者が登録した食品、数字の修正、成分表、コンビニ・外食のデータ）は、このファイルに混ぜていません。

## ライセンス
このデータは ODbL 1.0 です。使うときは、上の出典の表示を付け、加工したら同じ条件で公開してください。
