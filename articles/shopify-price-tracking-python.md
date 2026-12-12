---
title: "Shopify ストアの価格と在庫をサイズ・色ごとに追跡する（Python で差分抽出）"
emoji: "🛒"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "shopify", "apify"]
published: true
---

Shopify で物を売っていると、競合ストアには役に立つ市場データが並んでいます。いくらで売っているか、いつ値下げしたか、どのサイズがよく売り切れるか。ただ、それは商品ページの中にあります。ある靴の 14 サイズが在庫切れだと知るにはページを開いてサイズを 1 つずつクリックする必要があり、値上げに気づくには昨日の価格を覚えておく必要があります。

Shopify 公式の API はここでは使えません。Admin API も Storefront API も、ストアのオーナーが発行するアクセストークンが必要なので、自分が運営するストアにしか使えないからです。

もっと手軽な情報源があります。多くの Shopify ストアは商品カタログを `/products.json` で JSON として公開しています。ブラウザで `https://www.allbirds.com/products.json?limit=1` を開くと、商品 1 つとそのバリエーション（バリアント）がすべて表示されます。これを使うスクリプトを自作することもできますが、この記事ではページング、サイズや色ごとに 1 行への展開、ストアの通貨の付与、定期実行までを済ませてある Apify の Actor を使い、本題である「前回との比較」に集中します。

:::message
**開示:** 記事で使う Actor は筆者が自作・運営している有料ツールです（1,000 件あたり 0.50 ドル）。Shopify とは無関係の非公式ツールです。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **値動きを翌朝に把握する:** 今日と昨日の実行結果を比べ、価格または割引前価格（compare-at price）が変わったバリアントを一覧にする
- **サイズ別の売り切れと再入荷を追う:** バリアントごとに `isAvailable` があるので、競合がどのサイズや色から切らすかがわかる
- **新商品と廃番を見つける:** 2 回の実行の間で増えたバリアントは新入荷、消えたものは取り扱い終了の候補
- **セールを見張る:** 商品モードでは `maxDiscountPercent` に各商品の最大値引き率が入るので、コレクション全体のセールもすぐわかる

## Step 1: Apify Console で設定する

[Shopify Products Scraper](https://apify.com/pipiagent/shopify-products-scraper) を開いて **Try for free** を押します。価格追跡で使う項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| `storeUrls` | ストア（`allbirds.com`）、コレクション（`https://www.allbirds.com/collections/mens`）、または商品ページの URL。1 行に 1 つ |
| `outputMode` | `products`（既定）は 1 商品 1 行で `variants` リスト付き。`variants` はサイズや色ごとに 1 行で、表計算で扱うならこちら |
| `maxItems` | 実行全体の上限。定期的な追跡では空欄にして、毎回すべてのバリアントを取るのがおすすめ |
| `maxProductsPerStore` | ストアごとの上限。複数ストアを追うとき、大きなストア 1 つで上限を使い切らないようにします |
| `keywords` / `excludeKeywords` | 指定した語を含む商品だけ残す、または "gift card" のような商品を除外する |
| `availableOnly` / `onSaleOnly` | 在庫ありだけ、値下げ中だけに絞る。バリアントモードではサイズ・色ごとに判定 |
| `minPrice` / `maxPrice` | ストアの通貨での価格の範囲 |
| `publishedWithinDays` | 新着商品だけに絞る（日数） |
| `includeDescription` | 既定はオン。毎日の追跡では説明文は不要なのでオフにします |

ログイン、API キー、プロキシは不要です。絞り込みは課金の前に行われるので、条件に合った行の分だけ支払います。

価格はストアの基本通貨で返り、`currency` 列に通貨コードが入ります。円建てのストアとドル建てのストアをまとめて追うときは、この列で分けてから比較してください。

## Step 2: 実行してエクスポートする

**Start** を押し、実行が終わったら **Output** タブから JSON / CSV / Excel でエクスポートします。

この記事では、Allbirds のメンズコレクションをバリアントモード、`maxItems: 30` で実行しました。

```json
{
  "storeUrls": ["https://www.allbirds.com/collections/mens"],
  "outputMode": "variants",
  "maxItems": 30
}
```

約 5 秒で 30 行が保存されました。1 行の例です（短くするため画像リスト、タグ、説明文を省いています。値はそのままです）。

```json
{
  "storeName": "Allbirds",
  "storeUrl": "https://www.allbirds.com",
  "currency": "USD",
  "productId": 7199602016336,
  "handle": "mens-wool-cruiser",
  "title": "Men's Wool Cruiser - Natural Grey (Natural White Sole)",
  "vendor": "Allbirds",
  "productType": "Shoes",
  "url": "https://www.allbirds.com/products/mens-wool-cruiser",
  "publishedAt": "2026-09-25T22:55:10Z",
  "createdAt": "2025-07-23T20:05:56Z",
  "updatedAt": "2026-11-02T13:26:05Z",
  "variantId": 41243415609424,
  "variantTitle": "8",
  "sku": "A11723M080",
  "price": 105,
  "compareAtPrice": null,
  "isAvailable": true,
  "option1Name": "Size",
  "option1": "8",
  "option2Name": null,
  "option2": null,
  "weightGrams": 685,
  "isOnSale": false,
  "scrapedAt": "2026-11-02T13:26:05Z"
}
```

30 行でカバーできたのは 1 つの靴の 3 色分だけでした。1 色あたり最大 14 サイズあるためです。30 行すべてが 105 ドルで割引前価格はなし。ただし 30 行中 9 行は在庫切れでした。内訳は 2 色の 13.5・14・15 サイズ、Light Grey の 8・8.5 サイズ、Natural Black の 8 サイズです。コレクションページには商品として買えるかどうかしか出ないので、こうした細部はページを見ているだけでは気づけません。

項目について 2 点補足します。オプションの列名は常に固定（`option1Name` / `option1` から `option3` まで）なので、あるストアが "Size"、別のストアが "Shoe size" と呼んでいても、エクスポートした表の列がそろいます。また、変更の検出に `updatedAt` は使わないでください。今回の実行では全商品で取得時刻と同じ値でした。Allbirds は商品を頻繁に更新しているためです。2 回の実行を比べるほうが確実です。

## Step 3: 定期実行して Python で差分を取る

Apify Console で入力を**タスク**として保存し（Actor の入力ページにある **Save as a new task**）、そのタスクにスケジュールを追加します。たとえば毎朝 7 時です。実行ごとに個別のデータセットが残るので、履歴は自動的にたまっていきます。

クライアントと pandas を入れます。

```bash
pip install apify-client pandas
```

Python から 1 回だけ実行する場合はこうなります。

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/shopify-products-scraper").call(run_input={
    "storeUrls": ["https://www.allbirds.com/collections/mens"],
    "outputMode": "variants",
    "includeDescription": False,
})
df = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())

# 各商品の現在の在庫状況
stock = (df.groupby("title")
           .agg(variants=("variantId", "size"), in_stock=("isAvailable", "sum"), price=("price", "max"))
           .assign(stock_rate=lambda t: (t["in_stock"] / t["variants"]).round(2))
           .sort_values("stock_rate"))
print(stock.head(10))
```

スケジュールが 2 回動いたら、タスクの最新 2 回の実行を比べます。タスク ID は自分のものに置き換えてください（Console では `username~task-name` の形式で表示されます）。

```python
TASK = "your-username~allbirds-mens-daily"
COLS = ["variantId", "title", "variantTitle", "sku", "price", "compareAtPrice", "isAvailable", "url"]

runs = client.task(TASK).runs().list(status="SUCCEEDED", desc=True, limit=2).items
new_run, old_run = runs[0], runs[1]

def load(run):
    items = client.dataset(run.default_dataset_id).iterate_items()
    return pd.DataFrame(items)[COLS].set_index("variantId")

new, old = load(new_run), load(old_run)
both = old.merge(new, left_index=True, right_index=True, suffixes=("_old", "_new"))

price_changed = both[(both["price_old"] != both["price_new"])
                     | (both["compareAtPrice_old"].fillna(0) != both["compareAtPrice_new"].fillna(0))]
sold_out = both[both["isAvailable_old"].eq(True) & both["isAvailable_new"].eq(False)]
restocked = both[both["isAvailable_old"].eq(False) & both["isAvailable_new"].eq(True)]
added = new.loc[new.index.difference(old.index)]
removed = old.loc[old.index.difference(new.index)]

print(price_changed[["title_new", "variantTitle_new", "price_old", "price_new"]])
print(f"売り切れ {len(sold_out)} 件、再入荷 {len(restocked)} 件、"
      f"新規バリアント {len(added)} 件、消えたバリアント {len(removed)} 件")
```

バリアント ID は実行をまたいで変わらないので、結合キーに適しています。1 つのタスクで複数のストアを追う場合は、`COLS` に `storeName` を加えるとストアごとに変化をまとめられます。

## 料金

保存した件数ぶんだけの従量課金で、**1,000 件あたり 0.50 ドル**です。バリアントモードでは 1 バリアントが 1 件なので、14 サイズある靴は 14 件になります。起動料や月額はありません。

- この記事の 30 バリアントのテスト: 0.015 ドル
- 500 バリアントのコレクションを 1 回: 0.25 ドル
- 同じ 500 バリアントを 30 日間毎日（15,000 行）: 7.50 ドル

広く浅く監視するなら商品モードのほうが安く済みます。1 商品の行にすべてのバリアントがリストで入るためです。実行オプションで 1 回あたりの上限金額も設定でき、そこに達すると Actor は停止します。Apify の無料枠（毎月 5 ドル分）でもかなり試せます。

## 注意点

- **Shopify のストア専用です。** Actor は公開されている `/products.json` を読みます。ほかのプラットフォームのサイト、パスワード保護されたストア、独自のストアフロントでこの一覧を無効にしている一部のストアは、ログに記録したうえでスキップします。
- **在庫は「ある / なし」だけです。** Shopify の公開一覧からわかるのはバリアントが購入可能かどうかで、残り個数はわかりません。
- **価格はストアの基本通貨で、税抜きです。** 他国からの訪問者に表示される価格は含まれません。
- **公開中の商品だけです。** 下書きやオンラインストアで非表示の商品は見えません。
- **ストアの発見機能はありません。** どのストアを追うかは自分で決める必要があり、Actor が Shopify のストアを探してくれるわけではありません。

仕入れ値の相場も知りたいときは、卸売価格・数量別の価格帯・最小発注数を取得できる [Alibaba Search Scraper](https://apify.com/pipiagent/alibaba-search-scraper) や、似た商品の小売価格を販売数・評価付きで取得できる [AliExpress Search Scraper](https://apify.com/pipiagent/aliexpress-search-scraper) も使えます。

不具合や「この項目も欲しい」といった要望は、[Actor のページ](https://apify.com/pipiagent/shopify-products-scraper) の Issues タブからどうぞ。

