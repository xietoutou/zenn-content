---
title: "ズレた字幕（SRT）のタイミングを Python で直す方法：シフト・伸縮・フレームレート変換"
emoji: "🎬"
type: "tech"
topics: ["python", "字幕", "srt", "動画"]
published: true
---

> **開示:** 記事の最後で紹介する [Subtitle Fixer](https://apps.microsoft.com/detail/9PKSGM99F27X?cid=zenn) は筆者が開発している Windows アプリです（基本機能は無料、Pro は買い切り 2.99 ドル）。アプリの画面は英語です。また、本記事は生成 AI の支援を受けて執筆しています。コードは実際に実行して確認しています。以下の Python は 3 つのケースすべてに対応しており、追加のものは何も必要ありません。

映画の字幕ファイルを見つけたのに、タイミングがズレている。すべてのセリフが 2 秒遅れて出るのかもしれませんし、最初のシーンは合っているのに終盤では 1 分も遅れているのかもしれません。VLC など多くのプレーヤーでは再生中に字幕の遅延を調整できますが、ファイル自体は間違ったままなので、テレビやスマホ、Plex で見るとまたズレてしまいます。

SRT ファイルはただのテキストです。番号、時間の範囲、テキスト、空行が並んでいます。

```
12
00:03:08,480 --> 00:03:11,405
It's just the wind.
```

つまりタイミングを直すとは、この数字を書き換えることです。タイミングの問題は 3 種類しかなく、どれも簡単な式で表せます。

## 3 つの問題

| 症状 | 原因 | 式 |
|---|---|---|
| すべてのセリフが同じだけ早い／遅い | 冒頭のイントロ・ロゴ・カットが違う | `new = old + offset` |
| 最初は合っているのに終盤でズレる（またはその逆） | フレームレートが違う、または途中にカットがある | `new = old × scale + offset` |
| 約 4% ずつ、どんどんズレていく | 23.976 fps 用の字幕を 25 fps の動画で再生している（またはその逆） | `new = old × 23.976 / 25` |

2 行目が一般形です。1 行目は同じ式で `scale = 1` の場合、3 行目は `offset = 0` の場合にあたります。

## スクリプト

追加パッケージは不要です。書き換えるのは `-->` を含む行だけなので、テキストも番号も、Windows の改行コードまでそのまま残ります。

```python
import re

TIME = re.compile(r"(\d+):(\d{2}):(\d{2})[,.](\d{3})")


def to_ms(h, m, s, ms):
    return ((int(h) * 60 + int(m)) * 60 + int(s)) * 1000 + int(ms)


def fmt(ms):
    ms = max(0, round(ms))                      # 00:00:00,000 より前にはしない
    h, ms = divmod(ms, 3_600_000)
    m, ms = divmod(ms, 60_000)
    s, ms = divmod(ms, 1_000)
    return f"{h:02}:{m:02}:{s:02},{ms:03}"


def retime(src, dst, change, encoding="utf-8-sig"):
    """Apply change(milliseconds) -> milliseconds to every timestamp on the '-->' lines."""
    with open(src, encoding=encoding, newline="") as f:
        lines = f.read().splitlines(keepends=True)
    for i, line in enumerate(lines):
        if "-->" in line:
            lines[i] = TIME.sub(lambda t: fmt(change(to_ms(*t.groups()))), line)
    with open(dst, "w", encoding="utf-8", newline="") as f:
        f.writelines(lines)


def two_point(old1, new1, old2, new2):
    """A straight line through two (old, new) pairs: fixes an offset and a drift at the same time."""
    scale = (new2 - new1) / (old2 - old1)
    return lambda t: new1 + (t - old1) * scale
```

### 1. すべてが同じだけ遅れている

最初のセリフを見て、実際に話される時刻と字幕が出る時刻をメモします。字幕が 2.5 秒遅れているなら次のようにします。

```python
retime("movie.srt", "movie.shifted.srt", lambda t: t - 2500)
```

### 2. 最初は合っているのに終盤でズレる: 2 点同期

冒頭付近のセリフと終盤付近のセリフを 1 つずつ選びます。それぞれについて、ファイル上の時刻と、動画の中で実際に話される時刻（プレーヤーを一時停止して時計を読む）をメモします。この 2 組で直線が決まります。

```python
retime("movie.srt", "movie.synced.srt",
       two_point(to_ms(0, 1, 2, 0),    to_ms(0, 1, 0, 500),    # 最初のセリフ: ファイル 1:02.000、実際 1:00.500
                 to_ms(1, 35, 5, 200), to_ms(1, 31, 10, 0)))   # 最後のセリフ: ファイル 1:35:05.200、実際 1:31:10.000
```

間にあるセリフはすべて比例配分で移動します。「だんだんズレる」字幕のほとんどはこれ一発で直り、原因がわからないときにまず試すべき方法です。

### 3. フレームレートが違う

ヨーロッパ（PAL）向けのリリースは 25 fps のことが多い一方、映画やほとんどの Web 配信版は 23.976 fps です。25 fps の動画は約 4% 速く再生されるので、23.976 fps 用の字幕は 1 分ごとにどんどん遅れていきます。

```python
retime("movie.srt", "movie.25fps.srt", lambda t: t * 23.976 / 25)   # 逆の場合: t * 25 / 23.976
```

Windows の改行コードの SRT テストファイルで 3 つのケースすべてを確認しました。2 点同期では、最初と最後のセリフがぴったり目標の時刻に移動しました。改行コードとテキストは変わっていませんでした。

注意点が 2 つあります。

- **0 秒より前になるセリフ。** 最初の字幕よりも前へずらすと、そのセリフは `00:00:00,000` に丸められます。「字幕制作：〜」のようなクレジットなど不要なものなら削除してください。
- **文字コード。** ファイルが `�` や妙な文字で表示されるなら、UTF-8 ではありません。古い日本語・中国語・キリル文字・西欧言語の字幕は、Shift-JIS、GBK、Big5、Windows-1251、Windows-1252 であることが多いです。読み込み時に `encoding="gbk"` のように指定してください。スクリプトは常に UTF-8 で書き出すので、最近のプレーヤーやテレビならどれでも読めます。

## コードを書かない方法

[Subtitle Fixer](https://apps.microsoft.com/detail/9PKSGM99F27X?cid=zenn) は、スクリプトを触りたくない人向けに筆者が作ったアプリです。

![Subtitle Fixer shifting an SRT file](https://xietoutou.github.io/plainkit/subtitle-fixer/img/screenshot1.jpg)

- 全セリフを前後にずらせるほか、CM 明けや別編集版など、指定したセリフ以降だけをずらすこともできます。
- 古い文字コード（GBK/GB18030、Big5、Shift-JIS、韓国語、キリル文字、タイ語など）による文字化けを判別し、きれいな UTF-8 で保存します。
- `[RAIN ON WINDOW]` のような聴覚障害者向けの注釈、話者名、書式タグを削除できます。
- SRT、WebVTT、ASS、YouTube SBV を相互変換でき、各セリフのテキストや時刻を直接編集できます。

ここまでは無料です。Pro では、2 点同期（問題 2 の式を、一覧から 2 つのセリフを選んで適用）、フレームレート変換、2 言語を 1 つのバイリンガル字幕に結合する機能、フォルダ単位の一括処理、重なったセリフの修正が追加されます。

## まとめ

- どこでも同じだけ遅れている: 一定のミリ秒を足すか引く。
- だんだんズレる: 冒頭付近と終盤付近のセリフ 1 つずつで 2 点同期。
- 約 4% ずつズレが大きくなる: フレームレート変換（23.976 と 25）。
