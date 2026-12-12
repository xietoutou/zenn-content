---
title: "YouTube チャンネルの全動画を書き出し、伸びたテーマを pandas で探す"
emoji: "🎬"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "youtube", "apify"]
published: true
---

どのチャンネルにも、ほかより明らかに伸びた動画がいくつかあります。競合の研究や企画づくりで本当に知りたいのは「再生数がいちばん多い動画」ではなく、「そのチャンネルの普段の水準を上回った動画はどれで、何が共通しているか」です。

これに答えるには、投稿動画の一覧を丸ごと表にする必要があります。「動画」タブをスクロールしてタイトルをコピーする方法は 30 本なら何とかなりますが、600 本では無理です。YouTube Data API でも可能です（アップロード再生リストを `playlistItems.list` で取得し、`videos.list` で統計を取る）。ただ、そのためには Google Cloud のプロジェクトと API キーを用意し、ページングのコードを書いてからでないと、肝心の分析に入れません。

この記事では、チャンネルの投稿動画を新しい順に JSON / CSV / Excel で書き出す Apify の Actor を使い、数行の pandas で「伸びたテーマ」を探す手順を紹介します。

:::message
**開示:** 記事で使う Actor は筆者が自作・運営している有料ツールです（1,000 件あたり 1.00 ドル）。YouTube（Google）とは無関係の非公式ツールです。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。特に日付については「注意点」の内容が重要なので、あわせて読んでください。
:::

## 何ができるか

- **競合チャンネルの棚卸し:** 投稿動画をすべて表にして、タイトル・再生数・長さを一覧できる
- **伸びた動画の発見:** 前後の動画と比べて、そのチャンネルにとって「当たり」だった動画を抜き出す
- **テーマと長さの傾向:** どの話題、どの長さの動画が普段より伸びやすいかを集計する

1 本の動画につき 1 行で、主な項目は次のとおりです。

- `title`、`url`、`videoId`
- `viewCount`（数値）と `viewCountText`（元の表記。例: "1.6M views"）
- `durationSeconds` と `durationText`
- `publishedTimeText`（"2 weeks ago" など）と `publishedAtEstimated`（その表記から計算した日付）
- `isShort`、`isLive`、チャンネルの `channelName`、`channelHandle`、`channelId`

高評価数、コメント数、正確な投稿日時は含まれません。チャンネルの動画一覧に YouTube がそれらを表示していないためです（詳しくは後述）。

## Step 1: Apify Console で設定する

[YouTube Channel Videos Scraper](https://apify.com/pipiagent/youtube-channel-videos-scraper) を開いて **Try for free** を押します。入力項目は少なめです。

| 項目 | 内容 |
|---|---|
| `channelUrls` | チャンネル URL（`youtube.com/@handle`、`/channel/UC...`、`/c/name`、`/user/name`）、`@Fireship` のようなハンドル、またはチャンネル ID |
| `maxItems` | 実行全体の上限（既定 100）。課金されるのは保存した件数だけです |
| `maxItemsPerQuery` | チャンネルごとの上限。大きなチャンネル 1 つで上限を使い切らないようにします。動画は新しい順に取得されます |
| `includeShorts` | 既定はオフ。ショート動画を含めます（タイトルと再生数のみ） |
| `includeLive` | 既定はオフ。過去と配信中のライブを含めます |

API キー、ログイン、プロキシは不要です。全履歴が欲しいときは `maxItems` をチャンネルの動画数より大きくしておけば、動画がなくなった時点で止まります。

## Step 2: 実行してデータを見る

この記事では、Fireship の通常動画を新しいほうから 20 本取得しました。

```json
{
  "channelUrls": ["@Fireship"],
  "maxItems": 20
}
```

約 4 秒で 20 本が保存されました。2 本分を載せます（`thumbnailUrl` を省いた以外はそのままです。公開チャンネルなので伏せた箇所はありません）。

```json
[
  {
    "type": "video",
    "videoId": "wajoP_5Cpw8",
    "url": "https://www.youtube.com/watch?v=wajoP_5Cpw8",
    "title": "Every app on Earth is now open source... whether it likes it or not",
    "descriptionSnippet": null,
    "viewCount": 6600000,
    "viewCountText": "6.6M views",
    "liveViewers": null,
    "durationSeconds": 356,
    "durationText": "5:56",
    "publishedTimeText": "2 weeks ago",
    "publishedAtEstimated": "2026-10-13T21:24:58Z",
    "isLive": false,
    "isShort": false,
    "channelName": "Fireship",
    "channelId": "UCsBjURrPoezykLs9EqgamOA",
    "channelHandle": "@Fireship",
    "channelUrl": "https://www.youtube.com/channel/UCsBjURrPoezykLs9EqgamOA",
    "channelIsVerified": null,
    "scrapedAt": "2026-10-27T21:24:58Z",
    "channelTab": "videos"
  },
  {
    "type": "video",
    "videoId": "Y5rSSvXfL4g",
    "url": "https://www.youtube.com/watch?v=Y5rSSvXfL4g",
    "title": "5 open source tools that replaced my $320/mo AI stack...",
    "descriptionSnippet": null,
    "viewCount": 1200000,
    "viewCountText": "1.2M views",
    "liveViewers": null,
    "durationSeconds": 326,
    "durationText": "5:26",
    "publishedTimeText": "1 month ago",
    "publishedAtEstimated": "2026-09-27T21:24:58Z",
    "isLive": false,
    "isShort": false,
    "channelName": "Fireship",
    "channelId": "UCsBjURrPoezykLs9EqgamOA",
    "channelHandle": "@Fireship",
    "channelUrl": "https://www.youtube.com/channel/UCsBjURrPoezykLs9EqgamOA",
    "channelIsVerified": null,
    "scrapedAt": "2026-10-27T21:24:58Z",
    "channelTab": "videos"
  }
]
```

20 本だけでも見えてくることがあります。長さはすべて 4:59〜6:44 の間でした。再生数の中央値は約 175 万回で、上の 1 本目（660 万回）はその 4 倍近く伸びています。20 本中 12 本が直近 4 週間の投稿なので、ペースは週 3 本ほど。タイトルに OpenAI が出てくる動画が 6 本ありました。

同時に、いちばん大きな落とし穴も見えます。残りの 8 本はどれも "1 month ago" と表示されていて、8 本とも `publishedAtEstimated` が同じ 2026-09-27 になっていました。推定日付の精度は YouTube の表記の粗さそのままです。そのため、以下の分析では日付ではなく**投稿順**を使います。

## Step 3: Python と pandas で全履歴を分析する

公式クライアントと pandas を入れます。

```bash
pip install apify-client pandas
```

チャンネル全体（ここでは最大 2,000 本）を書き出します。

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/youtube-channel-videos-scraper").call(run_input={
    "channelUrls": ["@Fireship"],
    "maxItems": 2000,
})

items = list(client.dataset(run.default_dataset_id).iterate_items())
df = pd.DataFrame(items)
df.to_csv("fireship_uploads.csv", index=False)
```

古い動画ほど再生数を集める時間が長く、チャンネルの視聴者数も年によって増減するので、再生数をそのまま比べても意味がありません。代わりに、各動画をその前後の投稿と比べます。データは新しい順に並んでいるので、逆順にすれば投稿順になります。

```python
df = df[df["isLive"].ne(True)].iloc[::-1].reset_index(drop=True)
df["upload_no"] = df.index + 1

# 各動画の前後 21 本の再生数の中央値（端では本数が少なくなる）
df["neighbour_median"] = df["viewCount"].rolling(21, center=True, min_periods=5).median()
df["score"] = df["viewCount"] / df["neighbour_median"]  # 2.0 = その時期のチャンネルの普段の 2 倍

print(df.nlargest(15, "score")[["upload_no", "title", "viewCount", "score"]])
```

次にテーマごとに集計します。下のキーワードはこのチャンネル向けのものなので、上位 15 本を読んでから自分で書き換えてください。日本語のチャンネルなら、パターンも日本語で書けばそのまま使えます（`str.lower()` は英字だけに効き、日本語には影響しません）。

```python
topics = {
    "OpenAI": r"openai|chatgpt",
    "Google": r"google|gemini",
    "open source": r"open[- ]source|open[- ]weight",
    "drama": r"furious|quitting|off the rails|getting ugly",
}
title = df["title"].fillna("").str.lower()

rows = []
for name, pattern in topics.items():
    mask = title.str.contains(pattern)
    rows.append({"topic": name, "videos": int(mask.sum()), "median_score": df.loc[mask, "score"].median()})
print(pd.DataFrame(rows).sort_values("median_score", ascending=False))

# 長さは関係あるか
bins = [0, 300, 600, 1200, 3600, float("inf")]
print(df.groupby(pd.cut(df["durationSeconds"], bins), observed=True)["score"].agg(["count", "median"]))
```

投稿ペースを見るときは、カレンダー上の日付ではなく YouTube 自身の表記で数えます。"2 years ago" は 2〜3 年前のどこか、という意味です。

```python
print(df.iloc[::-1].groupby("publishedTimeText", sort=False).size().head(25))
```

## 料金

保存した件数ぶんだけの従量課金で、**1,000 本あたり 1.00 ドル**です。起動料や月額はありません。

- この記事の 20 本のテスト: 0.02 ドル
- 投稿が 600 本あるチャンネル: 0.60 ドル
- 競合 10 チャンネルの最新 200 本ずつ（2,000 行）: 2.00 ドル

実行オプションで 1 回あたりの上限金額を設定でき、そこに達すると Actor は停止します。Apify の無料枠（毎月 5 ドル分）でもかなり試せます。

## 注意点

- **日付は推定値です。** `publishedAtEstimated` は "1 month ago" や "3 years ago" といった表記から計算しているため、古い動画では数か月、"N years ago" なら最大 1 年ずれることがあります。正確な日付が必要なら、`url` の値を [YouTube Scraper](https://apify.com/pipiagent/youtube-scraper) の動画詳細モードに渡してください。
- **高評価数とコメント数はありません。** チャンネルの動画一覧に表示されないためです。こちらも同じ YouTube Scraper で動画ごとに追加できます。
- **再生数は YouTube の表示どおりに丸められています**（"1.6M" は 1,600,000）。比率を見る分には問題ありませんが、小さな差の比較には向きません。
- **ショート動画はタイトルと再生数のみです**（`includeShorts` をオンにした場合）。既定では除外されます。ショートの再生数は通常動画と比べられないので、この種の分析ではたいてい除外したほうが扱いやすいです。
- **メンバー限定・非公開の動画は一覧に出ません。** チャンネルが削除した動画も出ないので、取得できるのは現時点で公開されている履歴です。
- **`channelIsVerified` はテストした全動画で空でした。**

不具合や「この項目も欲しい」といった要望は、[Actor のページ](https://apify.com/pipiagent/youtube-channel-videos-scraper) の Issues タブからどうぞ。

