---
title: "Excel で開けない巨大 CSV を開く・分割する方法（1,048,576 行の壁）"
emoji: "📊"
type: "tech"
topics: ["python", "excel", "csv", "windows", "powerquery"]
published: true
---

> **開示:** 記事の後半（方法 4）で紹介する [Big CSV Viewer & Splitter](https://apps.microsoft.com/detail/9NVC455GVG5H?cid=zenn) は筆者が開発している Windows アプリです（基本機能は無料、Pro は買い切り 4.99 ドル）。アプリの画面は英語です。また、本記事は生成 AI の支援を受けて執筆しています。コードは実際に実行して確認しています。方法 1〜3 はアプリなしで使えます。

CSV のエクスポートファイルをダブルクリックしたら、Excel に「ファイルが完全に読み込まれませんでした」（File not loaded completely）という警告が出た。あるいは Excel がしばらく固まったあと、1,048,576 行目で終わるシートが開いた。そんな経験はないでしょうか。それより下の行はシートに表示されず、そのまま元のファイルに上書き保存すると、データは完全に失われます。

この数字は動かせない上限です。Excel のワークシートは、PC のメモリがいくらあっても 1,048,576 行（2^20）までしか持てません。データベースのエクスポート、1 年分の Web アクセスログ、EC サイトの注文履歴などは、この行数を簡単に超えてしまいます。

この記事では、インストール不要の方法から数行の Python まで、4 つの対処法を紹介します。

## まず: 元のファイルに上書き保存しない

Excel が途中までしか読み込めなかった場合は、保存せずに閉じてください。Excel は保存するまでファイルを変更しないので、ディスク上には全データが残っています。

## 方法 1: Excel のデータモデルに読み込む（Power Query）

Excel はシートに 1,048,576 行を超えるデータを表示できませんが、データモデルに読み込めば、それ以上の行数でも分析できます。

1. 「データ」>「データの取得」>「ファイルから」>「テキストまたは CSV から」を選び、ファイルを指定します。
2. プレビュー画面で「読み込み」の横の矢印をクリックし、「読み込み先...」を選びます。
3. 「接続の作成のみ」を選び、「このデータをデータモデルに追加する」にチェックを入れます。
4. データモデルからピボットテーブルを挿入し、いつも通り集計します。

ファイル全体の合計・件数・平均を出したいときに便利です。一方、個々の行を「見たい」「編集したい」場合には向きません。行がシート上に現れないためです。

## 方法 2: PowerShell で中身をのぞく

列の構成や先頭の数件だけ確認できれば十分なこともあります。PowerShell なら、残りを読み込まずに先頭の行だけを表示できます。

```powershell
Get-Content .\orders.csv -TotalCount 20
```

メモ帳でもそこそこ大きなファイルは開けますが、数百 MB になると動作が重くなり、数 GB のファイル内を検索するのはかなりつらいです。

## 方法 3: Python で CSV を分割する（行を壊さずに）

よくあるアドバイスは「N 行ごとにファイルを分割する」というものです。しかしこの方法は、セルの中に改行が含まれていると破綻します。住所、商品説明、コメント欄などではよくあることです。次のようなクォートで囲まれたセルは、CSV としては **1** 行ですが、ファイル上は **2** 行です。

```
1042,"Deliver to back door
ring twice",59.90
```

この 2 行の間で切ってしまうと、どちらのファイルも壊れます。後述のテストファイルでは、2,500,001 行のデータに対して `wc -l` は 2,500,026 行と数えました。つまり行単位で分割すると 25 件のレコードが壊れていたことになります。

Python 標準の `csv` モジュールはクォートを正しく解釈するので、本当の「行」の単位で分割できます。追加パッケージは不要です。

```python
import csv

csv.field_size_limit(2**31 - 1)  # 非常に長いセルも許可する（デフォルトの上限は 128 KB）
ROWS_PER_FILE = 1_000_000        # Excel の上限はヘッダーを含めて 1,048,576 行


def split_csv(path, rows_per_file=ROWS_PER_FILE, encoding="utf-8-sig"):
    """Split a CSV into numbered parts, each with the header row. Returns the number of parts."""
    stem = path.rsplit(".", 1)[0]
    with open(path, newline="", encoding=encoding) as src:
        reader = csv.reader(src)
        header = next(reader)
        part, out, writer = 0, None, None
        for i, row in enumerate(reader):
            if i % rows_per_file == 0:          # 新しいファイルを開始するタイミング
                if out:
                    out.close()
                part += 1
                out = open(f"{stem}_part{part}.csv", "w", newline="", encoding="utf-8-sig")
                writer = csv.writer(out)
                writer.writerow(header)
            writer.writerow(row)
        if out:
            out.close()
    return part


if __name__ == "__main__":
    print(split_csv("orders.csv"), "files written")
```

250 万行（44 MB）のテストファイルで実行したところ、約 2.4 秒で 1,000,000 + 1,000,000 + 500,000 行の 3 ファイルが出力され、改行を含むセルも壊れずに残りました。

補足です。

- **`newline=""`** は入力・出力の両方に必須です。これがないと、Windows ではセル内の改行が崩れます。
- **出力は BOM 付き UTF-8**（`utf-8-sig`）で保存しています。これにより、ダブルクリックで開いたときに Excel がアクセント付き文字や中国語・日本語を正しく表示します。BOM がないと Excel は古い Windows の文字コードだと推測し、文字化けします。
- **元ファイルが UTF-8 でない場合**（Windows-1252、GBK、Shift-JIS で書き出された古いデータなど）は、読み込み時の `encoding` 引数を変更してください。たとえば `encoding="cp1252"`、日本語（Shift-JIS）の古いデータなら `encoding="cp932"` です。`UnicodeDecodeError` が出たら、指定した文字コードが間違っているサインです。
- 値は文字列のままコピーされるので、ID や郵便番号の先頭のゼロも消えません（pandas を使う場合は `dtype=str` を指定すると同じ結果になります）。

## 方法 4: 巨大ファイル向けのビューアーで開く

コードを書きたくない場合や、集計ではなくデータをスクロールしたり検索したりしたい場合は、専用のビューアーのほうが早いです。筆者はこの用途のために [Big CSV Viewer & Splitter](https://apps.microsoft.com/detail/9NVC455GVG5H?cid=zenn) を作りました。

![Big CSV Viewer showing a 2.4-million-row file](https://xietoutou.github.io/plainkit/big-csv-viewer/img/screenshot1.jpg)

- ファイル全体をメモリに読み込まず、ディスクから直接読むので、数 GB のファイルも数秒で開きます。
- 区切り文字（カンマ、セミコロン、タブ、パイプ）と文字コード（GBK、Big5、Shift-JIS を含む）を自動判別します。
- 全行を対象に検索でき、任意の行番号へジャンプできます。
- **Split file...** で、行数またはファイル数を指定して CSV を分割できます。各ファイルにヘッダーが付き、改行を含むセルも上の Python スクリプトと同じように正しく扱います。

ここまでは無料版で使えます（1 回の分割で出力できるのは 3 ファイルまで）。Pro では出力ファイル数が無制限になり、列の値ごとの分割（国・顧客・月ごとに 1 ファイルなど）や、分割と同時の文字コード変換（Excel 向けに BOM 付き UTF-8 にするなど）が使えます。

## どれを使えばいい？

| やりたいこと | 方法 |
|---|---|
| 全行を対象に合計・件数・ピボットテーブル | 方法 1：Excel のデータモデル |
| 列と数行だけ確認したい | 方法 2：PowerShell |
| Excel で開けるサイズに分割したい（Python OK） | 方法 3：スクリプト |
| コードなしでスクロール・検索・分割したい | 方法 4：ビューアー |

最後にひとつ。CSV は Excel で開けるのに、文字が `Ã©` や `�` のように表示される場合、原因はサイズではなく文字コードです。これについては別の記事で扱います。
