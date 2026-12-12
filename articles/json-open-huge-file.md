---
title: "1GB 超えの巨大 JSON ファイルをフリーズせずに開く方法と CSV への変換（Python ijson）"
emoji: "🗂️"
type: "tech"
topics: ["python", "json", "csv", "ijson", "windows"]
published: true
---

> **開示:** 記事の最後で紹介する [Big JSON Viewer](https://apps.microsoft.com/detail/9N4VW2T8C2S4?cid=zenn) は筆者が開発している Windows アプリです（基本機能は無料、Pro は買い切り 4.99 ドル）。アプリの画面は英語です。また、本記事は生成 AI の支援を受けて執筆しています。コードは実際に実行して確認しています。Python の部分はアプリなしで使えます。

`export.json` というファイルを渡されたとします。サイズは 1.8 GB。コードエディターはくるくる回るアイコンを表示したあと、タイトルバーに「応答なし」と出ます。ブラウザーのタブはクラッシュし、メモ帳もお手上げです。中身を確認したかっただけ、あるいはスプレッドシートに取り込みたかっただけなのに。

原因は、ほとんどのツールが表示前にドキュメント **全体** をメモリに読み込み、すべてのオブジェクトのツリーを構築することにあります。JSON はパースするとファイルサイズの数倍のメモリを使うのが普通なので、2 GB のファイルなら 10 GB を大きく超える RAM が必要になることもあります。`jq '.[0]' big.json` でさえ、jq はデフォルトでフィルターを実行する前に入力全体をパースするため、まずファイル全体を読み込みます。

解決策は、ファイルを **ストリーミング** で処理すること、つまり少しずつ読み込んで必要な部分だけを保持することです。この記事では Python での方法と、コードを書かない方法を紹介します。

## ijson でストリーミングする

[ijson](https://pypi.org/project/ijson/) は Python 用のストリーミング JSON パーサーです。ファイルを小さなチャンクごとに読み、値を 1 つずつ返すので、ファイルがどれだけ大きくてもメモリ使用量は一定です。Windows では高速な C バックエンド付きでインストールされます。

```
pip install ijson
```

大きな JSON エクスポートの多くは、レコードの巨大な配列 `[{...}, {...}, ...]` になっています。ijson では、プレフィックス `"item"` が「トップレベル配列の各要素」を意味します。

### 最初のレコードをのぞく

```python
import ijson

with open("export.json", "rb") as f:
    first = next(ijson.items(f, "item", use_float=True))
print(first)
```

最初の要素を読んだ時点で読み込みを止めるので、数 GB のファイルでも一瞬で返ってきます。`use_float=True` を付けると、`Decimal` オブジェクトではなく通常の float で値を受け取れます。

配列がオブジェクトの中にネストしている場合、たとえば `{"data": {"orders": [...]}}` なら、プレフィックスは `"data.orders.item"` になります。

### ネストしたフィールドを列にして CSV に変換する

実際のエクスポートではレコードがネストしており（`customer.address.city` など）、すべてのレコードがすべてのフィールドを持っているとは限りません。次のスクリプトは、ネストしたオブジェクトをドット区切りの列名に展開し、リストは JSON テキストのまま 1 つのセルに入れます。ファイルは 2 回読みます。1 回目でどこかに登場するすべての列を集め、2 回目で行を書き出します。どちらもファイルをメモリに読み込みません。

```python
import csv
import json

import ijson  # pip install ijson


def flatten(obj, prefix=""):
    """{"customer": {"address": {"city": "Paris"}}} -> {"customer.address.city": "Paris"}"""
    row = {}
    for key, value in obj.items():
        name = prefix + key
        if isinstance(value, dict):
            row.update(flatten(value, name + "."))
        elif isinstance(value, list):
            row[name] = json.dumps(value, ensure_ascii=False)  # リストは JSON テキストのまま残す
        else:
            row[name] = value
    return row


def items(path):
    """Yield the objects of a top-level JSON array one at a time, without loading the file."""
    with open(path, "rb") as f:
        yield from ijson.items(f, "item", use_float=True)


def json_to_csv(src, dst):
    # 1 回目: 登場するすべての列名を、最初に現れた順に集める。
    columns = {}
    for obj in items(src):
        columns.update(dict.fromkeys(flatten(obj)))
    # 2 回目: 行を書き出す。
    with open(dst, "w", newline="", encoding="utf-8-sig") as out:
        writer = csv.DictWriter(out, fieldnames=list(columns))
        writer.writeheader()
        for obj in items(src):
            writer.writerow(flatten(obj))
    return len(columns)


if __name__ == "__main__":
    print(json_to_csv("export.json", "export.csv"), "columns")
```

ネストした注文レコード 1,000,000 件を含む 200 MB のテストファイルでは、2 回の読み込み合わせて 21 秒で完了し、出力は `customer.address.city` のような列付きで Excel で開けました。1 件のレコードにしか出てこないフィールド（`coupon`）にもちゃんと列が作られ、ほかの行では空欄になっていました。

知っておきたいポイントです。

- **`utf-8-sig`** で BOM を書き込んでいるので、Excel でも英語以外の文字（é、東京）が正しく表示されます。
- **True/False** は Python の `True`/`False` として出力されます。次に使うツールが `1`/`0` を好む場合は `flatten` 内で変換してください。
- **1,048,576 件を超えるレコード** は Excel の 1 シートに収まりません。CSV を分割するか、直接開かずに Power Query で読み込んでください。
- **JSON Lines**（`.jsonl`、`.ndjson`、1 行に 1 オブジェクト）ならもっと簡単です。ijson は使わず、`for line in f: obj = json.loads(line)` で処理できます。
- **壊れたファイル:** ijson は JSON が不正になった箇所に到達した時点でエラーを出します。よくある原因はダウンロードの途中切れです。

## 巨大ファイル向けのビューアーで開く

ファイルの中を「見て回りたい」場合（オブジェクトを展開する、値を検索する、配列の要素数を確認するなど）、スクリプトでは手間がかかります。筆者はそのために [Big JSON Viewer](https://apps.microsoft.com/detail/9N4VW2T8C2S4?cid=zenn) を作りました。

![Big JSON Viewer showing a large file as a tree](https://xietoutou.github.io/plainkit/big-json-viewer/img/screenshot1.jpg)

- ファイルをメモリマップし、開いた部分だけをインデックス化するので、2.4 GB のテストファイルは約 11 秒、200 MB のファイルは約 3 秒で開きました。
- ファイルはツリー表示されます。数百万要素の配列は 1,000 件ずつグループ化されます。
- ファイル全体のキーと値を検索でき、ヒットした箇所までツリーを展開してジャンプします。
- 任意の値や、`$.orders[354].customer.email` のようなパスをコピーできます。
- ファイルが壊れている場合は、壊れている行と列を表示します。
- JSON Lines / NDJSON や GeoJSON も開けます。ファイルを変更することはありません。

ここまではすべて無料です。Pro では、配列の CSV エクスポート（上のスクリプトと同様にネストしたフィールドが列になります）、任意の部分を整形済み／圧縮（minify）JSON として保存する機能、JSON と JSON Lines の相互変換が追加されます。

## 早見表

| やりたいこと | ツール |
|---|---|
| 巨大な配列の最初のレコードを見る | `next(ijson.items(f, "item"))` |
| オブジェクトの配列を CSV に変換する | 上の 2 パス方式のスクリプト |
| JSON Lines を処理する | 単純な `for line in f` ループ |
| 閲覧・検索・壊れている箇所の特定 | 巨大ファイル向けビューアー |
