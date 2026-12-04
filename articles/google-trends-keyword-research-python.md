---
title: "Google トレンドを Python で集計してキーワード調査する（カテゴリ指定で結論が変わる）"
emoji: "📈"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "googletrends", "apify"]
published: true
---

キーワード調査でまず開くのが Google トレンドです。このテーマは伸びているのか、2 つの名前のどちらがよく検索されているのか、急に検索され始めた関連キーワードは何か。1 回だけ確かめるなら Web 画面で十分ですが、比較が十数パターン、国が複数、来月も同じ表を作り直したい、となると途端に面倒になります。

Web 画面にはグラフごとにダウンロードボタンがあるので、手作業なら「比較条件を設定して CSV をダウンロード」をグラフの数だけ繰り返し、最後にファイルを結合することになります。しかも各グラフは最高点が 100 になるように正規化されているため、別々にダウンロードした数値は同じ尺度ではありません。どのファイルがどの比較から来たのかを自分で管理する必要があります。かといって自前でスクリプトを書くと、今度は Google が自動アクセスに「too many requests」を返してくることが多い、という壁に当たります。

この記事では、Google トレンドのデータを取得する Apify の Actor を使い、検索語とデータ種別ごとに 1 行（要約の列とタイムライン全体を含む）で受け取って、pandas で比較する手順を紹介します。

:::message
**開示:** 記事で使う Actor は筆者が自作・運営している有料ツールです（1,000 件あたり 1.50 ドル。1 件はデータ点 1 つではなく、タイムライン 1 本または関連キーワード一覧 1 つ分です）。Google とは無関係の非公式ツールです。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **キーワードを同じ尺度で比べる:** 1 行に最大 5 語を並べると、Web 画面の「比較」と同じく共通の 0〜100 スケールになります
- **季節性と方向性を確認する:** 記事を書く前に、今年の関心が去年より高いかどうかを見る
- **ネタを探す:** 急上昇の関連キーワードから、最近検索され始めた話題を拾う
- **関心のある地域を見る:** 地域別の人気度で、国・州・都市・米国のメトロエリアごとの値を取得する

## Step 1: Apify Console で設定する

[Google Trends Scraper](https://apify.com/pipiagent/google-trends-scraper) を開いて **Try for free** を押します。主な入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| `searchTerms` | 1 行に 1 検索。カンマ区切りで最大 5 語を 1 行に入れると、同じ尺度で比較されます。Google トレンドの explore URL も使えます |
| `dataTypes` | `interestOverTime`（人気度の動向）、`interestByRegion`（地域別）、`relatedQueries`（関連キーワード）、`trendingNow`（急上昇）から選択。既定は人気度の動向と関連キーワード |
| `geos` | 空欄なら全世界。`US`、`GB`、`US-CA` のようなコードを指定。各行が地域の数だけ実行されます |
| `timeRange` | `pastHour` から `past5Years`、`all`（2004 年〜現在）、または `custom`（`startDate` と `endDate` を指定）。既定は `past12Months` |
| `category` | Google トレンドのカテゴリ ID。例: `5` コンピュータ・電子機器、`71` 食品・飲料。既定は `0`（すべて） |
| `property` | 検索の種類。`web`（既定）、`images`、`news`、`youtube`、`shopping` |
| `regionLevel` | 地域別の粒度。`auto`、`city`、`metro`（米国のみ） |
| `maxItems` | 最大件数（既定 1,000） |

急上昇（trending now）には専用のオプション（`trendingGeos`、`trendingHours`、`trendingCategories` など）があり、検索語は不要です。

日本の検索動向を見たい場合は `geos` に `JP` を指定します。以下は入力例です（この記事で後ほど示す実行結果は米国のものです）。

```json
{
  "searchTerms": ["notion, obsidian, evernote"],
  "dataTypes": ["interestOverTime", "relatedQueries"],
  "geos": ["JP"],
  "timeRange": "past5Years",
  "category": 5
}
```

## Step 2: 実行してエクスポートする

米国向けにノートアプリの記事を書く予定で、どのアプリから取り上げるか決めたい、という想定で試しました。1 回目は 3 つのアプリを 5 年分で比較しています。

```json
{
  "searchTerms": ["notion, obsidian, evernote"],
  "dataTypes": ["interestOverTime", "relatedQueries"],
  "geos": ["US"],
  "timeRange": "past5Years",
  "maxItems": 20
}
```

約 12 秒で 6 件（各語のタイムラインと関連キーワード一覧）が保存されました。平均値は notion が 47、obsidian が 48、evernote が 5 で、上の 2 つはほぼ互角です。ところが関連キーワードを見ると、この数字が当てにならないことがわかりました。「obsidian」の急上昇キーワードの上位はポケモンカードの拡張パック（「pokemon obsidian flames」「obsidian flames charizard」）で、人気キーワードにも「obsidian minecraft」や「obsidian crystal」が入っていました。「notion」のほうには「notion meaning」「notion definition」があります。どちらの単語も、アプリ以外の意味を持っているわけです。

そこで 2 回目は「コンピュータ・電子機器」カテゴリを指定しました。

```json
{
  "searchTerms": ["notion, obsidian, evernote"],
  "dataTypes": ["interestOverTime", "relatedQueries"],
  "geos": ["US"],
  "timeRange": "past5Years",
  "category": 5,
  "maxItems": 20
}
```

約 15 秒で 6 件。「obsidian」のタイムラインは次のとおりです（週次 262 点のうち、最初の 2 点と最後の 2 点だけ残しています）。

```json
{
  "type": "interestOverTime",
  "searchTerm": "obsidian",
  "comparedWith": ["notion", "evernote"],
  "geo": "US",
  "timeRange": "past5Years",
  "startDate": "2021-11-02",
  "endDate": "2026-11-02",
  "category": 5,
  "categoryName": "Computers & Electronics",
  "resolution": "WEEK",
  "averageInterest": 38,
  "peakInterest": 88,
  "peakDate": "2026-04-12T00:00:00Z",
  "latestInterest": 44,
  "latestDate": "2026-10-25T00:00:00Z",
  "firstInterest": 8,
  "dataPoints": 262,
  "timeline": [
    {"date": "2021-10-31T00:00:00Z", "value": 8, "isPartial": false},
    {"date": "2021-11-07T00:00:00Z", "value": 12, "isPartial": false},
    {"date": "2026-10-25T00:00:00Z", "value": 44, "isPartial": false},
    {"date": "2026-11-01T00:00:00Z", "value": 41, "isPartial": true}
  ],
  "url": "https://trends.google.com/trends/explore?date=today+5-y&geo=US&q=notion%2Cobsidian%2Cevernote&cat=5"
}
```

カテゴリを指定すると、平均値は notion 53、obsidian 38、evernote 16 に変わりました。「obsidian」の関連キーワード上位も「obsidian sync」「obsidian notes」「obsidian app」になっています。最後の週はまだ終わっていないので `isPartial: true` が付き、`latestInterest` はその週を飛ばした値です。

ただし、カテゴリ指定で雑音がすべて消えるわけではありません。2 回目でも「obsidian」の急上昇キーワードの 1 位は「obsidian flames」のままでした。一覧は目で確認してから使う必要があります。

## Step 3: Python と pandas で比較する

```bash
pip install apify-client pandas
```

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/google-trends-scraper").call(run_input={
    "searchTerms": ["notion, obsidian, evernote"],
    "dataTypes": ["interestOverTime", "relatedQueries"],
    "geos": ["US"],
    "timeRange": "past5Years",
    "category": 5,
})
items = list(client.dataset(run.default_dataset_id).iterate_items())

# 検索語ごとに 1 列、週次の値。未確定の最終週は除く
series = {}
for item in items:
    if item["type"] != "interestOverTime":
        continue
    timeline = pd.DataFrame(item["timeline"])
    timeline = timeline[~timeline["isPartial"]]
    series[item["searchTerm"]] = timeline.set_index(pd.to_datetime(timeline["date"]))["value"]
wide = pd.DataFrame(series)

print(wide.groupby(wide.index.year).mean().round(1))

# 直近 52 週とその前の 52 週の比較（%）
change = (wide.tail(52).mean() / wide.iloc[-104:-52].mean() - 1) * 100
print(change.round(1))

# 急上昇の関連キーワード。明らかに別の話題のものは除く
rising = pd.DataFrame([
    {"searchTerm": item["searchTerm"], **query}
    for item in items if item["type"] == "relatedQueries"
    for query in item["rising"]
])
noise = ["flames", "pokemon", "charizard"]
rising = rising[~rising["query"].str.contains("|".join(noise))]
print(rising.sort_values("growthPercent", ascending=False).head(12)[["searchTerm", "query", "growthText"]])
```

2 回目の実行データで年ごとの平均を出すと、次のようになりました（2021 年は 11 月と 12 月のみ）。

```text
      notion  obsidian  evernote
2021    19.3      10.4      14.8
2022    45.1      20.7      23.1
2023    57.1      31.5      20.1
2024    57.3      39.0      15.2
2025    61.3      46.3      11.0
2026    52.5      60.0       7.3
```

前年比は notion が -15.6%、obsidian が +27.4%、evernote が -33.8% でした。カテゴリを指定しない場合、同じ計算で notion は +13.0% になります。つまりカテゴリ指定の有無だけで notion の「伸びている / 落ちている」が逆転し、どのアプリの記事を先に書くかという結論まで変わります。絞り込み後の急上昇キーワードには「obsidian copilot」「obsidian kanban」「logseq vs obsidian」「amplenote」などがあり、そのまま記事ネタとして使えそうでした。

## 料金

保存した件数ぶんだけの従量課金で、**1,000 件あたり 1.50 ドル**です。1 つの検索語につきデータ種別ごとに 1 件で、週次 262 点の 5 年分タイムラインでも 1 件と数えます。起動料や月額はありません。

- この記事のテスト（各回 6 件）: 0.009 ドル
- 20 語 × 人気度の動向・地域別・関連キーワード（60 件）: 0.09 ドル
- 急上昇を 10 か国 × 50 件（500 件）: 0.75 ドル

データがない検索語は結果が出ず、課金もされません。実行オプションで 1 回あたりの上限金額も設定できます。Apify の無料枠（毎月 5 ドル分）でもかなり試せます。

## 注意点

大きめの調査を始める前に読んでおいてほしい点です。

- **Google はトレンドへのアクセスを強く制限しています。** Actor はリクエスト間隔の調整、リトライ、接続元の切り替えを行っており、今回の 2 回はどちらもリトライなしで通りました。ただ、混雑時には Google が数十分にわたってすべての接続元を拒否することがあり、その間に始めたキーワードの実行は失敗します。保存済みの分は残り、失敗した分は一覧で出力されます。非常に大きな実行は小分けにしてください。急上昇は別の Google サービスを使うため、影響を受けにくいです。
- **スペルミスや存在しない語はブロックに見えることがあります。** 意味のない語に対して Google が「too many requests」を返すことがあるので、まず綴りを確認してください。
- **値は相対値で、検索回数ではありません。** 同じ行に入れた語どうしだけが同じ尺度です。別の実行や別の行の値は直接比べられません。
- **Google はデータをサンプリングしています。** 同じ条件で 2 回実行しても数ポイントずれることがあります。
- **関連トピックは取得できません。** 自動アクセスに対して Google が空のリストを返すためです。関連キーワードはある程度の検索量が必要で、検索の少ない語では出ないことが多いです。
- **メトロエリアは米国のみ**で、都市単位のデータは空のことがよくあります。

急上昇キーワードについてどんな記事が出ているかを見たいときは [Google News Scraper](https://apify.com/pipiagent/google-news-scraper)、動画向けのキーワード調査には [YouTube Search Scraper](https://apify.com/pipiagent/youtube-search-scraper) も使えます。

不具合や「この項目も欲しい」といった要望は、[Actor のページ](https://apify.com/pipiagent/google-trends-scraper) の Issues タブからどうぞ。
