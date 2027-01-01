---
title: "YouTube ショートをジャンル単位で書き出し、再生数・高評価・投稿日を pandas で分析する（API クォータなし）"
emoji: "📱"
type: "tech"
topics: ["python", "pandas", "youtube", "スクレイピング", "apify"]
published: true
---

ショート動画を作っている人、企業の SNS を担当している人、ショート動画の動向を調べている人は、いずれ次のような表がほしくなります。あるジャンルのショートを全部並べて、再生数、高評価数、コメント数、長さ、投稿日、チャンネルを 1 本 1 行で見られる表です。これがあれば、どんな作りが実際に伸びているのか、どのチャンネルが繰り返しヒットを出しているのか、どれくらいの速さで流行が入れ替わるのかが見えてきます。

ところが、この表を公式の YouTube Data API で作るのは意外と大変です。既定のクォータは 1 日 10,000 ユニットで、`search.list` は 1 回 100 ユニットかかります。つまり検索できるのは 1 日 100 回ほどで、そこから統計を取るための `videos.list` の分も差し引かれます。しかも API にはショートだけを検索する条件がありません。いちばん近いのは `videoDuration=short` ですが、これは「4 分未満」という意味なので、普通の動画も混ざって返ってきます。

この記事では別のやり方として、YouTube アプリと同じようにショートを検索して、結果を JSON / CSV / Excel で書き出す Apify の Actor を使います。後半では pandas で集計する例も紹介します。

:::message
**開示:** 記事で使う [YouTube Shorts Scraper](https://apify.com/pipiagent/youtube-shorts-scraper) は筆者が自作・運営している Apify 上の有料ツールです（結果 1,000 件あたり 1.00 ドル）。YouTube（Google）とは無関係の非公式ツールです。できないことは末尾の「注意点」にまとめています。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **ジャンルで伸びている型を見つける:** 「meal prep（作り置き）」や「budget travel（節約旅行）」のショートを数百本集めて再生数順に並べ、上位 30 本のタイトルを読むだけでも、冒頭のフック、動画の長さ、「1 週間分」と「1 時間で」のような切り口の傾向がすぐに見えてきます
- **競合チャンネルのショートを追う:** チャンネルのハンドルを渡すと、そのチャンネルのショートが新しい順に、丸めていない正確な数値付きで返ってきます。毎週スケジュール実行すれば履歴が残ります
- **分析用のデータセットを作る:** 長さ別のエンゲージメント率、投稿週ごとの再生数の中央値、上位の動画によく付いているハッシュタグなどを集計できます

## Step 1: Apify Console で設定する

[YouTube Shorts Scraper](https://apify.com/pipiagent/youtube-shorts-scraper) を開いて **Try for free** を押します。入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **Search keywords**（`searchQueries`） | 検索キーワード。複数指定できます。例: `meal prep` |
| **Channels**（`channelUrls`） | チャンネルの URL か、`@NicksKitchen` のようなハンドル。そのチャンネルのショートを新しい順に取得します |
| **Max results**（`maxItems`） | 実行全体の上限。課金は保存された結果の分だけです |
| **Max results per keyword or channel**（`maxItemsPerQuery`） | 1 つのキーワードやチャンネルで実行全体の上限を使い切らないようにします |
| **Add full details**（`shortsDetails`） | 既定でオン。ショートを 1 本ずつ開いて、正確な再生数、高評価数、コメント数、投稿日、チャンネル、説明文、ハッシュタグを追加します |
| **Sort by**（`sortBy`） | `relevance`（関連度順）か `date`（新しい順）。キーワード検索のときだけ効きます |
| **Uploaded**（`uploadDate`） | `any`、`hour`、`today`、`week`、`month`、`year`。キーワード検索のときだけ効きます |

キーワードとチャンネルは、どちらか一方でも両方でも指定できます。YouTube の API キー、ログイン、プロキシの設定は不要です。

## Step 2: 実行して書き出す

**Start** を押し、実行が終わったら **Output** タブを開いて JSON、CSV、Excel で書き出します。

この記事では、キーワード `meal prep` 1 つを `maxItems: 20`、詳細ありで実行しました。約 30 秒で 20 本が保存されました。そのうち 2 本を載せます（一部の項目を省いています。残した値は変えていません）。

```json
[
  {
    "videoId": "s8wAVav48NE",
    "url": "https://www.youtube.com/shorts/s8wAVav48NE",
    "title": "🍗 Meal Prep on a Budget! 💰",
    "viewCount": 14544,
    "likeCount": 937,
    "commentCount": 17,
    "durationSeconds": 91,
    "publishedAt": "2026-10-27T15:27:52Z",
    "hashtags": ["#SummersHomemadeMeals", "#MealPrepIdeas", "#HealthyOnABudget"],
    "channelName": "Summers_homemade_meals",
    "channelHandle": "@summers_homemade_meals",
    "channelSubscriberCount": 536000,
    "searchQuery": "meal prep",
    "scrapedAt": "2026-10-27T21:20:56Z"
  },
  {
    "videoId": "TRlli6WOsFA",
    "url": "https://www.youtube.com/shorts/TRlli6WOsFA",
    "title": "How I Meal Prep for the Whole Week (in just 1 hour) 👨🏻‍🍳🍲",
    "viewCount": 735662,
    "likeCount": 15548,
    "commentCount": 282,
    "durationSeconds": 137,
    "publishedAt": "2026-08-27T16:20:09Z",
    "hashtags": ["#mealprepping", "#whatieatinaday", "#whatieat"],
    "channelName": "Zack Venios",
    "channelHandle": "@ZackVenios",
    "channelSubscriberCount": 6390,
    "searchQuery": "meal prep",
    "scrapedAt": "2026-10-27T21:20:56Z"
  }
]
```

この小さなサンプルの中にも面白いものがあります。2 本目は登録者約 6,400 人のチャンネルなのに、再生数は約 73.6 万回です。登録者 53.6 万人のチャンネルの 1 本目（約 1.5 万回）を大きく上回っています。こういう「チャンネルの規模に見合わない伸び方」を数百行の中から拾い出せるのが、表にしておく利点です。

項目についていくつか補足します。

- `hashtags` は、YouTube がタイトルの上に表示しているハッシュタグです。たいてい 3 つまでで、全文は `description` に入っています
- どの行にも `searchQuery` があり、どのキーワードで見つかったショートなのかがわかります

## Step 3: Python から実行して集計する

```bash
pip install apify-client pandas
```

関連する 3 つのキーワードでショートを集め、重複を除いてから集計します。

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run_input = {
    "searchQueries": ["meal prep", "meal prep for the week", "high protein meal prep"],
    "maxItemsPerQuery": 120,
    "maxItems": 400,
    "shortsDetails": True,
    "sortBy": "relevance",
    "uploadDate": "any",
}

run = client.actor("pipiagent/youtube-shorts-scraper").call(run_input=run_input)
items = list(client.dataset(run.default_dataset_id).iterate_items())

df = pd.DataFrame(items)
# 同じショートが複数のキーワードで見つかることがあるので、分析用に 1 本だけ残す
df = df.drop_duplicates(subset="videoId")
df["publishedAt"] = pd.to_datetime(df["publishedAt"])
df["likeRate"] = df["likeCount"] / df["viewCount"]

# 再生数の上位 10 本
print(df.nlargest(10, "viewCount")[["title", "channelHandle", "viewCount", "durationSeconds"]])

# 投稿週ごとの再生数の中央値（uploadDate="month" で検索したときに便利）
weekly = df.set_index("publishedAt").resample("W")["viewCount"].median()
print(weekly.tail(8))
```

競合チャンネルを追う場合は、キーワードの代わりに `"channelUrls": ["@SomeChannel"]` を指定し、`maxItemsPerQuery` を見たい直近の本数に合わせます。

## 料金

保存した結果ごとの課金で、**1,000 件あたり 1.00 ドル**です。起動料金や月額料金はありません。詳細ありにしても料金は変わりません。

- 筆者のテスト（20 本）: 0.02 ドル
- キーワード 3 つで各 120 本ほど（約 360 行）: 約 0.36 ドル
- 1 チャンネルのショート 500 本: 0.50 ドル

実行オプションで 1 回あたりの上限金額を設定でき、そこに達すると Actor は停止します。

## 注意点

いずれも YouTube のショートの出し方から来る制限なので、計画を立てる前に知っておくと安心です。

- **1 キーワードあたり 100〜140 本ほどです。** YouTube のショート検索がそこで止まります。並び順や投稿日の条件を変えても、増えるのは数本だけです。サンプルを増やしたいときは、上の Python の例のように関連キーワードを複数使ってください
- **再生数順の並べ替えはありません。** ショートを再生数順で検索すると YouTube は何も返さないので、Actor では関連度順と新しい順だけにしています。書き出した表を `viewCount` で並べ替えてください
- **投稿日で絞ると件数が大きく減ります。** 「今週」にすると、キーワードによっては十数本しか返らず、0 本のこともあります
- **詳細ありは時間がかかります。** ショートを 1 本ずつ開くため、100 本で約 2 分かかります。詳細なしなら約 10 秒ですが、取れるのはタイトルと丸められた再生数（「40M」など）だけで、高評価数、投稿日、チャンネルは入りません
- **チャンネルのショートは新しい順のみです。** YouTube がほかの並び順を用意していません
- **キーワード間の重複はそのまま残ります。** 上の例のように `videoId` で重複を除いてください

## 関連ツール

ショートではなく通常の長尺動画がほしい場合は、[YouTube Search Scraper](https://apify.com/pipiagent/youtube-search-scraper) でキーワード検索ができます。投稿日の絞り込みと再生数順の並べ替えにも対応しています。[YouTube Channel Videos Scraper](https://apify.com/pipiagent/youtube-channel-videos-scraper) はチャンネルの投稿動画をすべて書き出し、ショートやライブ配信も含められます。

入力フォームとほかの例は [YouTube Shorts Scraper のストアページ](https://apify.com/pipiagent/youtube-shorts-scraper) にあります。記事のとおりに動かないことがあれば、そこの Issues タブから知らせてください。確認します。
