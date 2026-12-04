# utsushi-samples

Utsushi（IIIF 画像の上で TEI/XML を翻刻するエディタ、https://tei-editor.ldas.jp/）のサンプルデータです。1 つのリポジトリに、編集モードごとのフォルダを置いています。

```
ocr/       OCR エディタ               ページ画像ごとの TEI（4 ファイル、91 行）
books/     OCR エディタ＋書誌の一覧    1 冊 1 ファイルの TEI（3 冊、各 3 ページ）
genetic/   異文（生成）エディタ        ページをまとめた本、層ごとの記号（2 冊、5 ページ）
LICENSE
```

Utsushi は、開いたファイルのフォルダからリポジトリの最上位へ向かって `.tei-editor.json` を探し、最初に見つかったものでエディタを決めます。どこにも無ければ OCR エディタです。そのため `ocr/` には設定ファイルが無く、`books/` と `genetic/` にはそれぞれ置いてあります。

## Utsushi で開く

- サインインせずに試す（読み取り専用、保存されません）: https://tei-editor.ldas.jp/ja/github?owner=nakamura196&repo=utsushi-samples
- GitHub でサインインして開く: https://tei-editor.ldas.jp/ja/github でこのリポジトリを選びます（自分のコピーなら保存もできます）。

## テンプレートとして使う

GitHub の **Use this template** で、履歴を引き継がない自分用のコピーを作れます。コピーをサインインして Utsushi で開き、編集・保存してください。3 つのモードがすべて入るので、要らないフォルダは消してください。

## ocr/: OCR エディタ

TEI ファイルを選ぶと、ページ画像と行が並び、1 行ずつ本文を直せます。各行（`lb`）は `corresp` で `facsimile` の zone を指し、zone の座標は IIIF キャンバスの原寸ピクセルです。

## books/: OCR エディタの書誌一覧

`books/.tei-editor.json`:

```json
{"mode":"ocr","books":{"layout":"file-per-book","dir":"docs"}}
```

1 冊が 1 つの TEI ファイルで、`books/docs/` にあります。設定ファイルの中のパスは、そのファイルを置いたフォルダからの相対です（`dir` は `books/docs` を指します）。一覧は全ファイルを開かずに、小さな索引 `books/books-index.json` を読みます。本の状態は各ファイルの `revisionDesc/@status`（`todo`・`in-progress`・`done`、無ければ未設定）で、誰がいつ変えたかは `change[@type="status"]` に残ります。

エディタの外で本のファイルを変えたら、Utsushi のリポジトリの `apps/editor` で `pnpm books-index <checkout> --folder books` を走らせて索引を作り直し、コミットしてください（`--check` で最新かどうかだけを確かめられます）。

## genetic/: 異文（生成）エディタ

`genetic/.tei-editor.json`:

```json
{"mode":"genetic","profile":"ge-v1"}
```

ページを層（書かれた段階）に分け、各層に記号（画像上の領域とその文字）を置きます。`genetic/` の下で `book.json` を持つフォルダが 1 冊の本で、`book.json` にページの順番を書きます。各ページには状態があります。状態を付けていないページは、記号があれば「作業中」、無ければ「未着手」と表示されます（ここのページはどれも記号があります）。エディタが同じ形で書き戻せるページだけを編集できる決まりで、ここのページはそれを確かめてあります。

各ページは「Main text」と「Short lines」の 2 層と、いくつかの注を持ちます。記号は NDL古典籍OCR の行です。**層の分け方は機械的**で（ページの行の高さの中央値の 60% より低い行を「Short lines」へ）、構造を見せるためだけのものです。書かれた段階についての判断ではありません。

`books/` と `genetic/` の状態の記録には、仮のアカウント `utsushi-sample` を使っています。

## 画像の出典と条件

画像は国立国会図書館デジタルコレクションから IIIF で読み込みます（このリポジトリには画像を含みません）。出典・PID・条件は英語版 README.md の「Image sources and terms」に記載しています（各資料の NDL ページで「インターネット公開（保護期間満了）」、IIIF マニフェストで PDM と確認、2026-12-04）。

## ライセンス

翻刻と TEI は CC BY 4.0（`LICENSE`）。画像は国立国会図書館の条件に従います。本文は NDL古典籍OCR-Lite の出力を修正せずに使っており、誤認識を含みます（□ のみの検出は削除）。
