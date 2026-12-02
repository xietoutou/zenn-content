---
title: "ヤフオクの落札相場を Python と pandas で集計する（ニコン F3 で実例）"
emoji: "📷"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "ヤフオク", "apify"]
published: true
---

ヤフオクで中古カメラやトレカを売買するとき、知りたいのは出品価格ではなく「実際にいくらで落札されたか」です。サイト上でも落札相場は見られますが、1 ページずつしか見られず、同じキーワードのレンズや付属品も混ざります。

この記事では、ヤフオクの公開データ（落札済みオークションを含む）を JSON で取得する Apify の Actor を使い、pandas で落札価格を整理する手順を紹介します。題材は今も人気のフィルムカメラ、ニコン F3 です。

:::message
**開示:** 記事で使う Actor は筆者が自作・運営している有料ツールです（1,000 件あたり 1.20 ドル）。ヤフオク（LINEヤフー株式会社）とは無関係の非公式ツールです。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **相場調査:** 機種ごとの落札価格の中央値を、状態やレンズの有無で分けて出す
- **割安な出品を探す:** 開催中のオークションの現在価格を、直近の落札価格と比べる
- **カテゴリの定点観測:** カテゴリを毎日取得して、新着や価格の変化を追う

## Step 1: Apify Console で実行する

[Yahoo! Auctions Japan Scraper](https://apify.com/pipiagent/yahoo-auctions-japan-scraper) を開いて **Try for free** を押します。ログインやプロキシは不要です。主な入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| `mode` | `search`（キーワード検索）、`category`（カテゴリ一覧）、`sold`（落札済み）、`details`（商品ページ詳細） |
| `searchTerms` | 検索キーワード。日本語のほうがよく一致します（例: `ニコン F3`） |
| `categories` | カテゴリ ID または URL。キーワード検索をカテゴリ内に絞れます |
| `maxItems` | 最大件数（既定 100、1 ページ 50 件） |
| `minPrice` / `maxPrice` | 価格の範囲（円）。落札済みでは落札価格に適用 |
| `conditions` | 商品の状態。`NEW`（未使用）、`USED10`（未使用に近い）〜`USED80`（全体的に状態が悪い） |
| `soldSort` | 落札済みの並び順。終了日時の新しい順（既定）、価格の高い順など |

ただの「ニコン F3」検索だと「F3.5」のレンズも引っかかるので、ニコンのマニュアルフォーカス一眼レフのカテゴリ（`2084044778`）に絞りました。

```json
{
  "mode": "sold",
  "searchTerms": ["ニコン F3"],
  "categories": ["2084044778"],
  "maxItems": 20
}
```

5 秒ほどで 20 件の落札済みオークションが保存されました。1 件の例です（画像 URL は省略）。

```json
{
  "type": "sold",
  "auctionId": "r1253420295",
  "title": "Nikon ニコン F3 HP フィルムカメラ 一眼レフ Zoom-NIKKOR 28-50mm F3.5 レンズ付き 非常用シャッター確認済 現状品",
  "finalPrice": 65747,
  "currency": "JPY",
  "bids": 29,
  "watchCount": 21,
  "isBuyNowOnly": false,
  "endTime": "2026-11-27T14:39:11Z",
  "condition": "USED60",
  "conditionName": "傷や汚れあり",
  "location": "千葉県",
  "sellerGoodRatingPercent": 98.4,
  "sellerType": "individual",
  "categoryPath": "家電、AV、カメラ > カメラ、光学機器 > フィルムカメラ > 一眼レフ > マニュアルフォーカス > ニコン"
}
```

ヤフオク自身の落札相場サマリーも Key-value store の `SOLD_PRICE_STATS` に保存されます。

```json
[{"keyword": "ニコン F3", "categoryId": "2084044778", "totalResults": 3070, "averagePrice": 39539, "minPrice": 1, "maxPrice": 331100, "currency": "JPY"}]
```

過去約半年で 3,070 件、平均 39,539 円。ただしこの平均はかなり粗い数字です。カテゴリ内でも、F2 やニコマート、レンズだけのセット、ストラップ部品、陳列ケースまで混ざっていました。

## Step 2: pandas で落札価格を整理する

```bash
pip install apify-client pandas
```

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/yahoo-auctions-japan-scraper").call(run_input={
    "mode": "sold",
    "searchTerms": ["ニコン F3"],
    "categories": ["2084044778"],
    "maxItems": 500,
})
df = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())
```

タイトルに F3 本体の名前がある行だけ残します。正規表現 `F3(?![.\d])` は「F3」「F3T」「F3/」には一致し、レンズ名の「F3.5」には一致しません。付属品やジャンク品も外します。

```python
is_f3 = df["title"].str.contains(r"F3(?![.\d])", regex=True)
not_parts = ~df["title"].str.contains("アクセサリー|ディスプレイ|ジャンク")
bodies = df[is_f3 & not_parts].copy()
print(f"{len(df)} 件中 {len(bodies)} 件が F3 本体らしい")

bodies["with_lens"] = bodies["title"].str.contains("NIKKOR|Nikkor|レンズ")
bodies["kind"] = bodies["isBuyNowOnly"].map({True: "即決", False: "オークション"})
print(bodies.groupby(["with_lens", "kind"])["finalPrice"].agg(["count", "median", "min", "max"]))
```

20 件で試した結果です。

```text
20 件中 9 件が F3 本体らしい
                       count   median    min    max
with_lens kind
False     オークション      3  36550.0  30000  40148
          即決             3  49800.0  44800  64800
True      オークション      3  65747.0  41616  85902
```

ボディのみのオークションは中央値 36,550 円、即決は 44,800〜64,800 円、レンズ付きはさらに高めでした。

最高値はなんと状態「全体的に状態が悪い」（`USED80`）の出品で、NIKKOR 50mm f/1.2 が付いていたからでした。状態ランクだけでは価格は説明できないので、上位と下位のタイトルは必ず目で確認してから中央値を信じるのがおすすめです。9 件では少なすぎるので、実際の相場表には `maxItems` を 500 以上にしてください。

## Step 3: 開催中のオークションと比べる

基準価格ができたら、開催中のオークションで基準より安く、終了が近いものを探します。

```python
reference = bodies.loc[~bodies["with_lens"] & ~bodies["isBuyNowOnly"], "finalPrice"].median()

run = client.actor("pipiagent/yahoo-auctions-japan-scraper").call(run_input={
    "mode": "search",
    "searchTerms": ["ニコン F3"],
    "categories": ["2084044778"],
    "listingType": "auction",
    "maxItems": 200,
})
live = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())
live = live[live["title"].str.contains(r"F3(?![.\d])", regex=True)]

cheap = live[(live["currentPrice"] < reference * 0.8) & (live["timeLeftSeconds"] < 24 * 3600)]
print(cheap[["currentPrice", "bids", "watchCount", "timeLeftSeconds", "url"]])
```

終了まで時間がある出品は、まだ入札が始まっていないだけで安く見えることが多いので、24 時間以内に終わるものだけに絞っています。

## 料金

保存した件数ぶんだけの従量課金で、**1,000 件あたり 1.20 ドル**です。起動料や月額はありません。この記事の 20 件のテストは約 0.02 ドルでした。Apify の無料枠（毎月 5 ドル分）でもかなり試せます。

## 注意点

- **落札履歴は約半年分です。** ヤフオク側で見られる範囲と同じです。
- **開催中の検索結果は並べ替えできません。** robots.txt で並び替えパラメータが許可されていないため、ヤフオクの既定順で取得します。落札済みは終了日時や価格で並べ替えできます。
- **フリマ（PayPayフリマ）の商品が混ざることがあります。** ID が `z` で始まり、`isFleaMarketItem: true` になります。
- **出品者名は検索結果ではマスクされています。** 出品者の内部 ID と良い評価の割合は取得できます。
- **タイトルとカテゴリは日本語のまま、時刻は UTC です。** 日本時間は `pd.to_datetime(...).dt.tz_convert("Asia/Tokyo")` で変換できます。

不具合や「この項目も欲しい」といった要望は、[Actor のページ](https://apify.com/pipiagent/yahoo-auctions-japan-scraper) の Issues タブからどうぞ。
