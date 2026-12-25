---
title: "Python（Pillow）で写真に一括で透かしを入れる方法と、EXIF サムネイルから元画像が漏れる落とし穴"
emoji: "🖼️"
type: "tech"
topics: ["python", "pillow", "exif", "画像処理", "プライバシー"]
published: true
---

> **開示:** 記事の最後で紹介する [Watermark Stamper](https://apps.microsoft.com/detail/9PD23WNR76KL?cid=zenn) は筆者が開発している Windows アプリです（基本機能は無料、Pro は買い切り 2.99 ドル）。アプリの画面は英語です。また、本記事は生成 AI の支援を受けて執筆しています。コードは実際に実行して確認しています。以下のスクリプトに必要なのは Pillow だけです。

写真をネットに投稿したり、フリマ・EC サイトで商品を売ったり、クライアントに確認用の写真を送ったりするなら、写真に自分の名前を入れておきたいものです。とはいえ、画像編集ソフトで 1 枚ずつ入れるのはすぐに嫌になります。この記事では、フォルダ内の写真にまとめて透かし（ウォーターマーク）を入れる短い Python スクリプトを紹介します。あわせて、多くの透かしチュートリアルが見落としている点も取り上げます。ファイルの中に、透かしの **入っていない** 小さなコピーが残ってしまうことがあるのです。

## 隠れたサムネイルの問題

多くのカメラや一部のスマホは、JPEG の EXIF データの中に小さなプレビュー画像（通常 160×120 ピクセル）を埋め込んでいます。ファイルブラウザーや写真ツールは、写真本体をデコードする代わりにこのプレビューを表示することがあります。

よくある Pillow の透かしスクリプトは次のようなものです。

```python
im = Image.open("photo.jpg")
# ... 透かしを描画する ...
im.save("out.jpg", exif=im.info["exif"])   # 「撮影日時が消えないように EXIF を残す」
```

`im.info["exif"]` は **生の EXIF ブロックを 1 バイトも変えずにコピーしたもの** で、埋め込みサムネイルも含まれています。つまり出力ファイルは、本体の画像には透かしが入っているのに、メタデータの中には元の写真の手つかずのプレビューが残っている状態になります。透かしを入れる前に写真をトリミングしていた場合、プレビューには切り取ったはずの部分まで写っていることがあります。実際に、トリミングした写真からこの方法でトリミング前の元画像が流出したことがあります。

1.7 KB の EXIF サムネイルを持つテスト用 JPEG を使い、Pillow 13 で確認しました。

| EXIF の保存方法 | 出力にサムネイルが残るか | 撮影日時が残るか |
|---|---|---|
| `exif=im.info["exif"]`（生のコピー） | **残る（1,754 バイト）** | 残る |
| `exif=im.getexif()` | 残らない | 残る |
| `exif=` 引数なし | 残らない | 残らない |

`im.getexif()` は主要な EXIF タグ（日時、カメラ、レンズ）を返しますが、サムネイルのセクションは含みません。使うべきなのはこちらです。手元のファイルは `exiftool -ThumbnailImage -b photo.jpg > thumb.jpg` で確認できます。空でないファイルが書き出されたら、中にプレビューが入っています。

## スクリプト

```python
from pathlib import Path

from PIL import Image, ImageDraw, ImageFont, ImageOps

SRC = Path(r"C:\Users\you\Pictures\to-post")   # 透かしを入れる写真
DST = SRC / "watermarked"
TEXT = "© Your Name 2026"
FONT = r"C:\Windows\Fonts\segoeuib.ttf"    # Segoe UI Bold。どの .ttf でもよい

DST.mkdir(exist_ok=True)
for path in SRC.iterdir():
    if path.suffix.lower() not in (".jpg", ".jpeg", ".png"):
        continue
    with Image.open(path) as im:
        exif = im.getexif()                    # 日時やカメラ情報など。ただし埋め込みサムネイルは含まない
        im = ImageOps.exif_transpose(im).convert("RGBA")   # 正しい向きにして「右下」を本当の右下にする
        exif.pop(0x0112, None)                 # 回転は適用済み
        exif.pop(0x8825, None)                 # GPS 位置情報も削除する

        size = max(16, im.width // 25)         # 文字の高さは写真の幅の約 4%
        font = ImageFont.truetype(FONT, size)
        layer = Image.new("RGBA", im.size, (0, 0, 0, 0))
        draw = ImageDraw.Draw(layer)
        left, top, right, bottom = draw.textbbox((0, 0), TEXT, font=font)
        x = im.width - (right - left) - size   # 文字の高さ 1 つ分の余白
        y = im.height - (bottom - top) - size
        draw.text((x - left, y - top), TEXT, font=font, fill=(255, 255, 255, 160),
                  stroke_width=max(1, size // 20), stroke_fill=(0, 0, 0, 100))
        out = Image.alpha_composite(im, layer)

        if path.suffix.lower() == ".png":
            out.save(DST / path.name, exif=exif)
        else:
            out.convert("RGB").save(DST / path.name, quality=92, exif=exif)
    print("watermarked", path.name)
```

各部分の役割は次のとおりです。

- **`exif_transpose`**: スマホの写真は、横向きのまま「90° 回転」タグ付きで保存されていることがよくあります。この行がないと、縦長の写真では「右下」に入れたはずの透かしが側面に来てしまいます。スクリプトはピクセルを回転してタグを削除するので、ビューアーで二重に回転されることもありません。
- **幅に対する相対サイズ**: 固定のフォントサイズだと、小さな画像では巨大に、2,400 万画素の写真では見えないほど小さくなります。`width // 25` にすれば、どの写真でも同じ比率になります。
- **透明なレイヤーを分ける**: RGBA のレイヤーに描いてから合成することで、160/255 の不透明度が効きます。RGB 画像に半透明の文字を直接描くと、アルファ値は無視されます。
- **白い文字に細い暗色の縁取り** を付けると、明るい空でも暗い影の部分でも読みやすくなります。
- **GPS の削除**: どうせ写真を公開するなら、正確な撮影場所は含めたくないはずです。

通常の JPEG、90° 回転タグ付きの JPEG、PNG で実行しました。回転タグ付きの写真は正しい向きで出力されて右下に透かしが入り、JPEG はすべて撮影日時が残り、サムネイルが残ったファイルは 1 つもありませんでした。

## コードを書かない方法

[Watermark Stamper](https://apps.microsoft.com/detail/9PD23WNR76KL?cid=zenn) は、スクリプトなしで同じことができ、保存前に結果を確認できるように筆者が作ったアプリです。

![Watermark Stamper with a live preview](https://xietoutou.github.io/plainkit/watermark-stamper/img/screenshot1.jpg)

- 自分の写真でライブプレビューできます。透かしは好きな位置にドラッグするか 9 か所から選べ、縦長と横長が混ざっていても、すべての写真で同じ相対位置に入ります。
- 日本語・中国語・韓国語を含むインストール済みの任意のフォントを使え、色・サイズ・不透明度・回転・影や縁取りを設定できます。
- JPG、PNG、HEIC（iPhone）、WebP、AVIF、TIFF、BMP を読み込めます。
- カメラ情報と日時は残しつつ、隠れたプレビュー画像（EXIF サムネイルや Photoshop などの編集ソフトが埋め込むもの）を削除するので、元画像が漏れることはありません。
- 元のファイルは上書きせず、コピーを「Watermarked」フォルダに保存します。

無料版では一度に 10 枚まで文字の透かしを入れられ、アプリ独自のロゴなどが追加されることもありません。Pro では、ロゴ（透過 PNG）の追加、切り取られにくいように写真全体に透かしを繰り返し並べる機能、自動テキスト（ファイル名・日付・連番）、WebP での出力、枚数無制限の一括処理が追加されます。

## まとめ

- 透かしは透明な RGBA レイヤーに、写真に対する相対サイズで描く。
- 先に `exif_transpose` を実行する。そうしないと、縦長のスマホ写真で透かしの位置がおかしくなる。
- 保存は `im.info["exif"]` **ではなく** `exif=im.getexif()` で行う。そうしないと、元の写真がサムネイルとしてファイル内に残る。
