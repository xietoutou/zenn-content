---
title: "iPhone の HEIC 写真を Windows で JPG に一括変換する方法（Python／ノーコード）"
emoji: "📷"
type: "tech"
topics: ["python", "heic", "iphone", "windows", "pillow"]
published: true
---

> **開示:** 記事の後半（方法 4）で紹介する [Photo Shrinker](https://apps.microsoft.com/detail/9MZ2JT61N2GT?cid=zenn) は筆者が開発している Windows アプリです（基本機能は無料、Pro は買い切り 3.99 ドル）。アプリの画面は英語です。また、本記事は生成 AI の支援を受けて執筆しています。コードは実際に実行して確認しています。ほかの方法はアプリなしで使えます。

iPhone の写真を Windows PC にコピーすると、`IMG_1234.HEIC` というファイルがずらりと並びます。問題なく表示される PC もありますが、別の PC では「フォト」アプリから拡張機能のインストールを求められ、サムネイルも出ず、Web サイトのアップロードフォームは JPG か PNG しか受け付けないので弾かれてしまいます。

HEIC は iOS 11 以降の iPhone が標準で使っている形式です。JPG の約半分の容量で写真を保存できますが、その圧縮方式（HEVC）はすべての Windows PC に完全に組み込まれているわけではありません。ここでは、iPhone の設定を変える方法から、Python でフォルダごと変換する方法まで紹介します。

## 方法 1: iPhone 側で HEIC にしない

今後撮る写真については、iPhone の設定が 2 つ役立ちます。

- **「設定」>「カメラ」>「フォーマット」>「互換性優先」** にすると、新しく撮る写真が HEIC ではなく JPG で保存されます。ファイルサイズは大きくなり、すでに撮った写真は変わりません。
- **「設定」>「写真」>「MAC または PC に転送」>「自動」** にすると、USB ケーブルで PC にコピーするときに iPhone が JPG に変換してくれます。クラウドサービスやメッセージアプリ経由で送った写真には適用されません。

## 方法 2: コーデックを入れて Windows で表示する

Microsoft Store の 2 つの拡張機能、**HEIF 画像拡張機能**（HEIF Image Extensions、無料）と **HEVC ビデオ拡張機能**（HEVC Video Extensions、少額の買い切り。PC によってはプリインストール済み）を入れると、「フォト」アプリで HEIC を開けるようになります。エクスプローラーでもサムネイルが表示されます。

ただしこれは HEIC を「見られる」ようにするだけです。Web サイトや印刷サービス、同僚のソフトが JPG を要求する場合は解決しません。

## 方法 3: Python で一括変換する

`pillow-heif` パッケージは、Python の定番画像ライブラリ Pillow に HEIC 対応を追加します。デコーダーを同梱しているので、Windows のコーデックは不要です。

```
pip install pillow pillow-heif
```

次のスクリプトは、フォルダ内のすべての HEIC を JPG に変換します。撮影日時やカメラ情報を残し、写真の向きを正しく直し、共有前に位置情報（GPS）を削除することもできます。

```python
from pathlib import Path

from PIL import Image, ImageOps
from pillow_heif import register_heif_opener

register_heif_opener()               # Pillow で .heic / .heif を開けるようにする

SRC = Path(r"C:\Users\you\Pictures\iPhone")   # iPhone の写真が入ったフォルダ
DST = SRC / "jpg"
REMOVE_GPS = True

DST.mkdir(exist_ok=True)
for path in SRC.iterdir():
    if path.suffix.lower() not in (".heic", ".heif"):
        continue
    with Image.open(path) as im:
        exif = im.getexif()
        im = ImageOps.exif_transpose(im)      # 写真を正しい向きに回転する
        exif.pop(0x0112, None)                # ...なので回転タグはもう不要
        if REMOVE_GPS:
            exif.pop(0x8825, None)            # 0x8825 = GPS ブロック
        im.convert("RGB").save(DST / (path.stem + ".jpg"), "JPEG", quality=90, exif=exif.tobytes())
    print("converted", path.name)
```

回転タグ・GPS 位置・カメラ機種・撮影日時を含む HEIC ファイルでテストしました。出力された JPG は正しい向きになり、カメラ機種と撮影日時は残り、GPS ブロックは削除されていました。1,200 万画素の写真 9 枚の変換にかかった時間は約 7 秒です。

細かい処理が必要な理由は次のとおりです。

- **回転。** スマホは写真を横向きのまま保存し、「90° 回転して表示」というタグを付けることがよくあります。タグをコピーしたうえでピクセルも回転すると、ビューアーによっては二重に回転されます。このスクリプトはピクセルを 1 回だけ回転し、タグは削除します。
- **EXIF。** `exif=...` を指定しないと、Pillow は撮影日時のない JPG を書き出し、アルバムや写真アプリでの並び順が崩れます。
- **GPS。** iPhone の写真には、たいてい撮影した正確な場所が記録されています。自分のライブラリでは便利ですが、ネットに投稿したり知らない人に送ったりする場合はプライバシーのリスクになります。タグ 0x8825 は GPS セクション全体を指しているので、これを削除すれば緯度・経度・高度がまとめて消えます。
- **品質 90** なら、元の写真に近い精細さのファイルになります。容量を優先するなら 80〜85 にしてください。

## 方法 4: 変換アプリを使う

Python を入れたくない場合は、筆者がまさにこの用途のために作った [Photo Shrinker](https://apps.microsoft.com/detail/9MZ2JT61N2GT?cid=zenn) も使えます。

![Photo Shrinker converting a folder of HEIC photos](https://xietoutou.github.io/plainkit/photo-shrinker/img/screenshot1.jpg)

- HEIC 写真のフォルダをドロップし、JPG か PNG を選んで Convert をクリックするだけです。追加のコーデックは不要です。
- 写真は正しい向きに直され、元のファイルの日時が保持されるので並び順も崩れません。
- リサイズ（長辺 2048 ピクセルなど）と画質の設定も可能です。
- 共有前に、写真の情報をすべて残すか、すべて削除するかを選べます。
- 元のファイルは一切変更せず、JPG は「Converted」フォルダに出力されます。

無料版は一度に 20 枚まで変換できます。Pro では枚数制限がなくなり、最大ファイルサイズの指定（500 KB や 2 MB 未満を求めるアップロードフォーム向け）、WebP・AVIF での出力、撮影日時やカメラ情報を残したまま GPS 位置だけを削除する機能が追加されます。

## まとめ

| 状況 | おすすめ |
|---|---|
| これから撮る写真だけ JPG にしたい | 方法 1：「カメラ」>「フォーマット」>「互換性優先」 |
| PC で HEIC を見られれば十分 | 方法 2：Store の拡張機能 |
| 写真が大量にあり、Python が使える | 方法 3：スクリプト |
| 数クリックで済ませたい／サイズ制限がある | 方法 4：変換アプリ |

