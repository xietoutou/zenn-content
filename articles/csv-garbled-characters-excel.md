---
title: "CSV を Excel で開くと文字化けする原因と直し方（Shift-JIS／UTF-8 BOM）"
emoji: "🔤"
type: "tech"
topics: ["python", "excel", "csv", "文字化け", "文字コード"]
published: true
---

> **開示:** 記事の最後で紹介する [Big CSV Viewer & Splitter](https://apps.microsoft.com/detail/9NVC455GVG5H?cid=zenn) は筆者が開発している Windows アプリです（基本機能は無料、Pro は買い切り 4.99 ドル）。アプリの画面は英語です。また、本記事は生成 AI の支援を受けて執筆しています。コードは実際に実行して確認しています。それ以外の方法はすべて無料で、標準機能だけで使えます。

CSV を Excel で開いたら、こんな表示になっていませんか。

| 本来の文字 | Excel の表示 |
|---|---|
| 文字化け | 譁�蟄怜喧縺� |
| 東京 | 譚ｱ莠ｬ（日本語版）／ æ±äº¬（英語版） |
| café | cafÃ© |
| 发票 | 鍙戠エ |

あるいはその逆に、日本語版 Excel で保存された CSV や取引先から届いたファイルが、UTF-8 前提のツール（Python スクリプトやテキストエディターなど）で `��������` や `��Ʊ` のように表示されることもあります。

データは壊れていません。バイト列は正しく、プログラムが間違った **文字コード（エンコーディング）** で読んでいるだけです。どの文字コードで書かれ、どの文字コードだと思って読まれたのかがわかれば、数秒で直せます。

## Excel が読み間違える理由

CSV ファイルには「私は UTF-8 です」と宣言する欄がありません。ダブルクリックで開くと、Excel はファイルの先頭に **BOM**（UTF-8 であることを示す 3 バイトの見えないデータ `EF BB BF`）があるかを確認します。あれば UTF-8 として読みます。なければ、Windows の「ANSI」コードページだとみなします。

- **日本語版 Windows では Shift-JIS（コードページ 932、Python では `cp932`）**
- 英語版やほとんどのヨーロッパ言語版では Windows-1252
- 簡体字中国語版では GBK（コードページ 936）
- 繁体字中国語版では Big5（コードページ 950）

Web アプリ、データベース、Python スクリプトの多くは BOM **なし** の UTF-8 で書き出します。すると Excel はその UTF-8 のバイト列を cp932（あるいは Windows-1252 や GBK）として読み、日本語の 1 文字が 2〜3 文字のでたらめな文字に化けてしまいます。

逆方向も起こります。Excel で「名前を付けて保存」から普通の **CSV (コンマ区切り)** を選ぶと、Excel は保存した人の ANSI コードページで書き出します。日本語版 Windows で保存したファイルは Shift-JIS になり、英語版の PC や UTF-8 を前提とするツールでは `�` だらけになります。

## 化け方から原因を読み取る

化けた文字のパターンを見れば、何が起きたかがわかります。

| 表示 | 起きたこと |
|---|---|
| `譚ｱ莠ｬ`、`ﾃｩ`（半角カタカナが混ざる） | UTF-8 を Shift-JIS として読んだ |
| `Ã©`、`Ã¶`、`â€™` | UTF-8 を Windows-1252 として読んだ |
| `鍙戠エ`、`鏉变含`（妙だが実在する漢字） | UTF-8 を GBK として読んだ |
| `�`、`��` | 古い文字コード（Shift-JIS、GBK、Windows-1252）のファイルを UTF-8 として読んだ |

上の 3 つのケースでは、ファイルは UTF-8 なので、BOM を付けるか、正しい方法で開けば済みます。最後のケースでは、ファイルは古い文字コードで書かれているので、どの文字コードかを知る必要があります。たいていは書き出した人の言語で判断できます。日本の取引先なら Shift-JIS（cp932）である可能性が高いでしょう。

## 対処法 1: Excel で正しく開く（ファイルは変更しない）

1. 空白のブックで「データ」>「テキストまたは CSV から」を選び、ファイルを指定します。
2. プレビュー画面で「元のファイル」を **「65001 : Unicode (UTF-8)」** に設定します。古いソフトから書き出されたファイルなら、そのコードページ（日本語は 932、簡体字中国語は 936、繁体字中国語は 950、西欧言語は 1252）を選びます。
3. プレビューが正しく表示されていることを確認して「読み込み」をクリックします。

1 つのファイルを 1 回開くだけならこれで十分です。ただし毎週同じエクスポートが届く場合は面倒です。ダブルクリックで開くと、相変わらず文字化けするからです。

## 対処法 2: ファイルを BOM 付き UTF-8 に変換する（Python）

BOM 付き UTF-8 にすれば、どの言語版の Excel でもダブルクリックで正しく開け、UTF-8 を読むほかのツールでも問題なく使えます。次のスクリプトは、まずファイルが正しい UTF-8 かどうかを確認し、そうでなければ指定した古い文字コードで読みます。1 MB ずつストリーミングで処理するのでファイルサイズは問いません。また CSV の構造には手を触れないので、セル内のクォート・カンマ・改行もそのまま残ります。

```python
import codecs
import shutil


def is_utf8(path, chunk=1 << 20):
    """True if the whole file is valid UTF-8 (read in 1 MB blocks, so any size works)."""
    decoder = codecs.getincrementaldecoder("utf-8")()
    with open(path, "rb") as f:
        try:
            while block := f.read(chunk):
                decoder.decode(block)
            decoder.decode(b"", final=True)
            return True
        except UnicodeDecodeError:
            return False


def to_excel_utf8(src, dst, legacy="cp1252"):
    """Copy a CSV as UTF-8 with BOM. If it isn't UTF-8, read it as `legacy` (cp1252, gbk, cp932, big5...)."""
    encoding = "utf-8-sig" if is_utf8(src) else legacy  # utf-8-sig なら既存の BOM も取り除かれる
    with open(src, encoding=encoding, newline="") as fin, \
         open(dst, "w", encoding="utf-8-sig", newline="") as fout:
        shutil.copyfileobj(fin, fout, 1 << 20)
    return encoding


if __name__ == "__main__":
    print(to_excel_utf8("export.csv", "export_excel.csv", legacy="gbk"))
```

※ 日本語の CSV を変換する場合は、最後の行の `legacy="gbk"` を `legacy="cp932"` に変えてください。

セル内にクォートで囲まれたカンマと改行を含む小さなファイルを、UTF-8、BOM 付き UTF-8、GBK、Shift-JIS、Windows-1252 の 5 種類で用意してテストしました。どれも BOM がちょうど 1 つ付いた UTF-8 になり、テキストも同じ内容で出力されました。

`legacy` に指定する値は次のとおりです。

- 日本語: `cp932`。`shift_jis` より `cp932` を使ってください。日本語版 Windows では ① や ㈱ などの文字が追加されており、素の `shift_jis` ではデコードできないためです。
- 西欧言語: `cp1252`
- 簡体字中国語: `gbk`（珍しい文字があるなら `gb18030`）
- 繁体字中国語: `cp950` または `big5`

先に UTF-8 かどうかを確認するのが安全な理由: 古い文字コードのテキストが偶然「正しい UTF-8」になることはまずありません。つまり、ファイル全体が UTF-8 としてデコードできれば、それは本当に UTF-8 です。逆は成り立ちません。Windows-1252 はほぼどんなバイト列もエラーなしでデコードしてしまい、単に意味不明な文字列を出すだけです。スクリプトが古い文字コードを自動で推測できないのはそのためです。

**CSV を自分で書き出す場合** は、変換する必要はありません。Python なら `encoding="utf-8-sig"` を使います。pandas なら `df.to_csv("out.csv", index=False, encoding="utf-8-sig")` です。Excel なら「名前を付けて保存」で普通の CSV ではなく **「CSV UTF-8 (コンマ区切り)」** を選びます。

## 対処法 3: 文字コードを自動判別するビューアー

[Big CSV Viewer & Splitter](https://apps.microsoft.com/detail/9NVC455GVG5H?cid=zenn) は、ファイルを開くときに文字コード（UTF-8、GBK/GB18030、Big5、Shift-JIS、Windows-1252 など）を判別するので、最初から正しく表示されます。判別が難しいファイルは、一覧から文字コードを切り替えることもできます。ここまでは無料で、ファイルの実際の中身を確認したいとき、特に Excel では開けないほど大きなファイルのときに便利です。

![Big CSV Viewer with the encoding list](https://xietoutou.github.io/plainkit/big-csv-viewer/img/screenshot1.jpg)

Pro では、Excel で開けるサイズに分割しながら、別の文字コード（GBK から BOM 付き UTF-8 など）で書き出せます。

## まとめ

- `譚ｱ莠ｬ`、`Ã©`、`鍙戠エ` のような表示: ファイルは UTF-8 で、Excel には BOM が必要です。変換するか、「元のファイル」を 65001 にしてインポートします。
- `�` のような表示: ファイルは古い文字コードです。どの文字コードかを突き止め、その文字コードで読みます（日本語なら多くは cp932）。
- Excel ユーザー向けに CSV を書き出すなら、常に `utf-8-sig` を使いましょう。
