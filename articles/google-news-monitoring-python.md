---
title: "Google ニュースの記事を毎日 CSV に追記して、自社・競合の報道を記録する"
emoji: "📰"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "googlenews", "apify"]
published: true
---

広報やマーケティング、IR の仕事をしていると、「今週うちについて書かれた記事を一覧にして」と頼まれることがあります。数千の媒体を集約している Google ニュースを見るのが手っ取り早いのですが、Google ニュースが返してくれるのは読むためのページで、表ではありません。見出し、媒体名、日付、リンクを手でコピーするのは 1 週間なら何とかなっても、毎日、しかも競合 5 社分となると続きません。

Google ニュースには公式の API がありません。代わりに検索ごとの RSS フィードがあり、新しい見出しをフィードリーダーで読むだけならこれで十分です。ただ表にしようとすると問題が 3 つあります。1 つのフィードで返るのは最大 100 件程度、リンクが媒体ではなく `news.google.com` を指している、そしてパース・重複除去・保存のコードは結局自分で書くことになる、という点です。

この記事では、そのあたりを肩代わりして JSON / CSV / Excel で書き出せる Apify の Actor を使い、毎日の報道モニタリング用シートを pandas で作る短いスクリプトを紹介します。

:::message
**開示:** 記事で使う [Google News Scraper](https://apify.com/pipiagent/google-news-scraper) は筆者が自作・運営している Apify 上の有料ツールです（結果 1,000 件あたり 1.50 ドル）。Google とは無関係の非公式ツールです。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何に使えるか

- **毎日の掲載ログ。** 自社ブランドを毎朝「過去 24 時間」で検索し、新しい記事を 1 つのシートに追記していけば、そのまま報道の記録になります。
- **競合との露出比較。** 複数のブランド名を 1 回の実行で検索できます。`searchQuery` 列にどのブランドの検索で出た記事かが入るので、ブランド別・週別の記事数は pandas 1 行で出せます。
- **過去の出来事の報道を集める。** 日付範囲を指定すると 1 日ずつ検索するので、新製品発表、リコール、決算などについて 100 件を大きく超える記事を集められます。
- **他のツールへの入力。** 媒体側の本当のリンクを、本文抽出ツールや要約、感情分析モデルに渡せます。

## Apify Console での手順

1. [Actor のページ](https://apify.com/pipiagent/google-news-scraper) を開き、**Try for free** を押します（Apify アカウントが必要）。
2. モニタリングに必要な項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **What to scrape**（`mode`） | キーワード検索は `search`。ほかに `topStories`、`topic`（World、Business、Technology など）、`location`（都市のローカルニュース）があります。 |
| **Search keywords**（`searchQueries`） | 1 行に 1 検索。Google の演算子 `"完全一致"`、`OR`、`-除外語`、`intitle:語` が使えます。 |
| **Max results**（`maxItems`） | 実行全体の上限。既定は 100。 |
| **Time range**（`timeRange`） | `any`、`1h`、`1d`、`7d`、`30d`、`1y`。 |
| **Date from** / **Date to**（`dateFrom`、`dateTo`） | `2026-08-01` から `2026-08-31` のような日付範囲。指定すると週単位・日単位に分けて検索し、100 件の上限を超えて集めます。 |
| **Only these publishers**（`sites`） | `reuters.com` のように特定の媒体の記事だけ残します。 |
| **Language** / **Country**（`language`、`country`） | Google ニュースのエディション。既定は `en` と `US`。 |
| **Get the real article links**（`resolveUrls`） | 媒体側の URL を `articleUrl` として追加します。記事ごとに 1 リクエスト増えるので既定はオフ。 |

3. **Start** を押し、終わったら **Output** タブから JSON、CSV、Excel で書き出します。

Google アカウント、API キー、プロキシはいりません。

この記事では、1 つのブランドを過去 1 週間で検索し、本当のリンクの取得をオンにしました（米国英語版のエディションです）。

```json
{
  "mode": "search",
  "searchQueries": ["Duolingo"],
  "timeRange": "7d",
  "maxItems": 20,
  "resolveUrls": true
}
```

約 22 秒で 20 件が保存され、媒体のリンクは 20 件すべて取得できました。

日本語版の Google ニュースで調べたい場合は、`language` を `ja`、`country` を `JP` にします。たとえば次のような入力です（入力例で、この設定での実行結果は本記事には載せていません）。

```json
{
  "mode": "search",
  "searchQueries": ["Duolingo"],
  "timeRange": "7d",
  "language": "ja",
  "country": "JP",
  "maxItems": 20,
  "resolveUrls": true
}
```

## 出力の例

2 件載せます。`articleId` 欄と、1 件目の長い `googleNewsUrl` は削除し、それ以外の値はそのままです。

```json
[
  {
    "title": "Duolingo slapped with class-action lawsuit alleging AI efforts, relentless ads hurt user growth",
    "publisher": "New York Post",
    "publisherUrl": "https://nypost.com",
    "publishedAt": "2026-10-27T16:04:00Z",
    "articleUrl": "https://nypost.com/2026/10/27/business/duolingo-slapped-with-class-action-lawsuit-alleging-ai-efforts-relentless-ads-hurt-user-growth/",
    "description": "Duolingo slapped with class-action lawsuit alleging AI efforts, relentless ads hurt user growth New York Post",
    "relatedArticles": [],
    "searchQuery": "Duolingo",
    "topic": null,
    "location": null,
    "language": "en",
    "country": "US",
    "scrapedAt": "2026-11-02T13:26:06Z"
  },
  {
    "title": "Is Duolingo down for you? Here's what's going on (Update: Back)",
    "publisher": "Android Authority",
    "publisherUrl": "https://www.androidauthority.com",
    "publishedAt": "2026-10-27T21:37:00Z",
    "googleNewsUrl": "https://news.google.com/rss/articles/CBMiaEFVX3lxTE55bG42bUlDM0xjQmx6MVFfYjFwT2dETkJWclBLY01RRV9MY2FoTEdLcHBScXJ4T1VJRTBRSXFTWXRHQnAxdEU5cDdMMzctVWluY2JSQ3N5OUthc0xuS0M4VGRpWFN0NFBp?oc=5",
    "articleUrl": "https://www.androidauthority.com/duolingo-outage-3728718/",
    "description": "Is Duolingo down for you? Here's what's going on (Update: Back) Android Authority",
    "relatedArticles": [],
    "searchQuery": "Duolingo",
    "topic": null,
    "location": null,
    "language": "en",
    "country": "US",
    "scrapedAt": "2026-11-02T13:26:06Z"
  }
]
```

20 件だけでも表にする意味がわかります。20 件中 4 件は、集団訴訟の提起を受けて株主を募る法律事務所のプレスリリースで、さらに 3 件はニュース記事ではなく株価や株価予想のページでした。その間に、アプリの障害、New York Post の訴訟記事、Duolingo のキャンペーンを取り上げたマーケティング系の記事が混ざっています。また、結果は日付順ではありません。フィードは Google の順位付けで並んでいるので、`publishedAt` で自分で並べ替えてください。

`description` は要約ではない点にも注意してください。Google ニュースがここに入れるのは見出しと媒体名だけです。

## Python で毎日のモニタリングシートを作る

公式クライアントと pandas を入れ、Apify Console の設定画面から API トークンを取得します。

```bash
pip install apify-client pandas
```

次のスクリプトは過去 24 時間を検索し、見出しにキーワードルールでタグを付け、新しい記事だけを 1 つの CSV に追記します。cron など好きなスケジューラで 1 日 1 回実行してください。

```python
import os
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/google-news-scraper").call(run_input={
    "mode": "search",
    "searchQueries": ["Duolingo"],
    "timeRange": "1d",
    "maxItems": 100,
    "resolveUrls": True,
})
df = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())
if df.empty:
    raise SystemExit("過去 24 時間の記事はありません。")
df["publishedAt"] = pd.to_datetime(df["publishedAt"])
df["link"] = df["articleUrl"].fillna(df["googleNewsUrl"])

# 見出しに対する単純なキーワードタグ。自社ブランドに合わせて調整する
TAGS = {
    "legal": r"lawsuit|class action|securities|investors",
    "stock": r"\bstock\b|\bshares\b|earnings|\bDUOL\b|forecast",
    "product": r"\bapp\b|outage|\bdown\b|feature|launch",
}
for tag, pattern in TAGS.items():
    df[tag] = df["title"].str.contains(pattern, case=False, regex=True)

MASTER = "duolingo_news.csv"
cols = ["publishedAt", "publisher", "title", "link", "searchQuery", *TAGS]

if os.path.exists(MASTER):
    old = pd.read_csv(MASTER)
    new_rows = df[~df["link"].isin(old["link"])]
    pd.concat([old, new_rows[cols]]).to_csv(MASTER, index=False)
else:
    new_rows = df
    df[cols].to_csv(MASTER, index=False)

print(f"新着 {len(new_rows)} 件")
for _, r in new_rows.sort_values("publishedAt", ascending=False).iterrows():
    print(r["publishedAt"].strftime("%Y-%m-%d %H:%M"), r["publisher"], "-", r["title"])
```

重複判定のキーには、見出しではなく上のように媒体のリンクを使います。媒体は公開後に見出しを修正することがあるからです。

日本語版のエディションで回す場合、`\b` は日本語の単語の区切りでは機能しないので、タグの正規表現は `r"訴訟|提訴"`、`r"株価|決算|業績"`、`r"障害|新機能|発表"` のように日本語の語句を並べる形に書き換えてください（いずれも例です）。

数週間分たまったら、週次のまとめは数行です。

```python
log = pd.read_csv(MASTER, parse_dates=["publishedAt"])
print(log["publisher"].value_counts().head(10))
print(log.set_index("publishedAt").resample("W")[list(TAGS)].sum())
```

競合との露出比較をしたいなら、`searchQueries` に複数のブランドを入れ、タグの代わりに `searchQuery` でグループ化します。Google スプレッドシートで見たい場合は、CSV をアップロードするか、`gspread` などのライブラリで DataFrame を書き込んでください。

## 料金

保存した記事 1 件ごとの従量課金で、**結果 1,000 件あたり 1.50 ドル**です。起動料や月額はありません。本当のリンクの取得をオンにしても料金は変わりません。

- 上の 20 件のテスト: 0.03 ドル
- 毎日 100 件返るブランド検索を 30 日間: 4.50 ドル
- 狭いテーマの 1 か月分の報道: README に載っている「quantum computing」の 2026 年 8 月分のテストでは 1,216 件で、1.82 ドル

Apify の無料枠（毎月 5 ドル分）の範囲でもかなり試せます。実行オプションで 1 回あたりの上限金額も設定でき、その金額に達すると Actor は停止します。

## 注意点

- **1 検索あたり約 100 件。** Google 側の上限です。日付範囲を指定しない場合は、Google が上位に並べた約 100 件になります。日付範囲を指定すればもっと取れますが、1 日ごとにも約 100 件の上限があるので、記事数の非常に多いキーワードでは、記事の多い日に取りこぼしが出ます。上限に達した日は実行ログに出ます。
- **要約や本文はありません。** フィードにあるのは見出し、媒体、日付、リンクです。本文が必要なら、本当のリンクを別の本文抽出ツールに渡してください。
- **本当のリンクの取得は遅くなります。** 記事ごとに 1 リクエスト増えるため、100 件で 60〜70 秒ほどかかります。Google にリクエストを断られた場合も、記事は `articleUrl` が空の状態で保存されます。
- **古い記事は日付だけで時刻がありません。** 数週間より前の記事では、Google は日付しか返しません。
- **結果はエディションによって変わります。** 同じキーワードでも、言語と国の設定が違えば返る記事が変わります。
- **トップニュース、トピック、地域には履歴がありません。** その時点で Google ニュースに出ているものを返すだけなので、記録したいなら定期実行してください。

報道量だけでなく関心そのものが高まっているかを見たいなら、関心度の推移、地域別、関連キーワードを書き出せる [Google Trends Scraper](https://apify.com/pipiagent/google-trends-scraper) もあります。ニュースレターについては、Substack の投稿を本文付きで集める [Substack Scraper](https://apify.com/pipiagent/substack-scraper) があります。記事のとおりに動かない点があれば、Actor ページの Issues タブからどうぞ。
