---
title: "OpenStreetMap でウェブサイト未登録の店を探し、Web 制作の営業リストを作る（Python + pandas）"
emoji: "📍"
type: "tech"
topics: ["python", "pandas", "openstreetmap", "gis", "apify"]
published: true
---

小さなお店のホームページを作る仕事をしていると、最初に考えることはいつも同じです。この街で、まだサイトを持っていないのはどこか。Google マップでは 1 件ずつしか見られません。有料のリードデータベースは毎月お金がかかるうえ、大都市以外では情報が薄めです。OpenStreetMap は無料で世界中をカバーしていて、多くの店や飲食店について電話番号、ウェブサイト、メールアドレス、営業時間を持っています。ただ、表計算ソフトで開ける形にはなっていません。

OpenStreetMap のデータは Overpass API で自分で取得することもできます。そのためには Overpass QL を書き、市の正しい境界を探し、クエリがタイムアウトしないよう広い範囲を分割し、混み合いがちな公開サーバーにも対処しなければなりません。電話番号が `phone`、`contact:phone`、`mobile` のどれに入っていてもおかしくない、ということも知っておく必要があります。

この記事では、そうした部分を引き受けて 1 か所 1 行で返す Apify の Actor を使います。そのあと短い pandas のスクリプトで、データが実際どれくらい埋まっているかを確かめ、営業候補のリストを作ります。数字はイギリスのブライトン・アンド・ホーヴ（Brighton and Hove）で、飲食店、美容室・サロン、職人・業者を対象に実際に実行した結果です。

:::message
**開示:** 記事で使う [OpenStreetMap POI Scraper](https://apify.com/pipiagent/openstreetmap-poi-scraper) は筆者が自作・運営している Apify 上の有料ツールです（1,000 か所あたり 1.00 ドル）。OpenStreetMap Foundation とは無関係の非公式ツールで、同財団の承認も受けていません。地図データは © OpenStreetMap contributors で ODbL ライセンスのもとで提供されており、公開する際は OpenStreetMap のクレジットを表記する必要があります。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **Web 制作の顧客を探す:** 電話番号や Instagram アカウントはあるのにウェブサイトがない店は、典型的な営業リストです
- **市場を把握する:** 出店の前に、ある地区のカフェ、歯科医院、ジムの数を数え、どこに集まっているかを見る
- **自分のツールに取り込む:** どの場所にも座標、住所、OpenStreetMap へのリンクがあるので、地図に載せたり、別のデータと結合したりできます

## Step 1: Apify Console で設定する

[OpenStreetMap POI Scraper](https://apify.com/pipiagent/openstreetmap-poi-scraper) を開いて **Try for free** を押します。主な入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **Places to search**（`locations`） | 市区町村、地区、地域、国の名前。例: `Kreuzberg, Berlin`、`Austin, Texas`、`Portugal`。その場所の公式な境界の内側を検索します |
| **Bounding box** / **Coordinates** + **Radius** | 地名の代わりに、矩形、または中心点と半径（メートル）で範囲を指定します |
| **Categories**（`categories`） | 30 種類以上の場所。例: `restaurant`、`cafe`、`hairdresser`、`dentist`、`craft`（配管工や電気工事などの職人・業者） |
| **Custom tag filters** | それ以外のものを OpenStreetMap のタグで指定します。例: `shop=bicycle` |
| **Filters** | 電話番号・ウェブサイト・メールがある場所だけ、ウェブサイトが**ない**場所だけ、名前がある場所だけ、名前に特定の文字列を含む場所だけ |
| **Max results**（`maxItems`） | 実行全体の上限。既定は 100 |

ログイン、API キー、プロキシは不要です。

日本の街を対象にするなら、たとえば次のように指定します（入力例です。この記事の実行結果はブライトン・アンド・ホーヴのもので、日本の地図データがどこまで埋まっているかは筆者は確かめていません）。

```json
{
  "locations": ["世田谷区"],
  "categories": ["hairdresser", "restaurant", "cafe"],
  "requireName": true,
  "maxItems": 1500
}
```

## Step 2: 実行して書き出す

この記事では、ブライトン・アンド・ホーヴの 3 つのカテゴリを、名前のない場所を除いて取得しました。

```json
{
  "locations": ["Brighton and Hove"],
  "categories": ["hairdresser", "restaurant", "craft"],
  "requireName": true,
  "maxItems": 1500
}
```

実行は約 1 分で、788 か所が保存されました。内訳は飲食店 368、美容室・サロン 360、職人・業者 60 です。1,000 か所あたり 1.00 ドルなので、約 0.79 ドルでした。**Start** を押して待ち、**Output** タブから JSON、CSV、Excel で書き出します。

1 行の例として、Prince Albert Street にある PizzaExpress を載せます（OpenStreetMap の生のタグがすべて入った `tags` 列は省いています。空の項目は表示していません）。

```json
{
  "osmId": 1115993939,
  "osmType": "node",
  "osmUrl": "https://www.openstreetmap.org/node/1115993939",
  "name": "PizzaExpress",
  "category": "Restaurant",
  "primaryTagKey": "amenity",
  "primaryTagValue": "restaurant",
  "street": "Prince Albert Street",
  "houseNumber": "22",
  "postcode": "BN1 1HF",
  "city": "Brighton",
  "fullAddress": "Prince Albert Street 22, BN1 1HF Brighton",
  "latitude": 50.8211172,
  "longitude": -0.1405319,
  "website": "https://www.pizzaexpress.com/brighton-prince-albert-street",
  "brand": "PizzaExpress",
  "cuisine": "pizza",
  "searchLocation": "Brighton and Hove",
  "scrapedAt": "2026-12-13T03:01:28Z"
}
```

788 行を見て気づいた点です。

- **「Hairdresser or beauty salon」は範囲が広いです。** 美容室・理容室が 217、ビューティーサロンが 101、タトゥースタジオが 30、マッサージ店が 12 入っていました。どれか 1 種類だけ欲しいなら `primaryTagValue` で絞ります。
- **「Craft and trades」も混在しています。** 多かったのは配管工（9）、窓の施工業者（5）、仕立て屋（5）、電気工事（5）で、ビール醸造所も 3 か所ありました。
- **住所が揃っているとは限りません。** 101 か所は郵便番号がなく、58 か所は通りの名前がありませんでした。座標はすべての場所にあります。点ではなく建物として登録されている 70 か所（`osmType: "way"`）も同じです。
- **city 列は自由記述です。** `Brighton` が 468 回、`Hove` が 162 回、`Brighton & Hove` が 14 回でした。地域ごとにまとめたいなら、郵便番号の地区で分けます。
- **チェーン店は簡単に除けます。** `brand` があるのは 57 か所で、たとえば PizzaExpress と Nando's がそれぞれ 4 か所でした。営業先にはなりません。

## Step 3: pandas で連絡先データの埋まり具合を確かめる

```bash
pip install apify-client pandas
```

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/openstreetmap-poi-scraper").call(run_input={
    "locations": ["Brighton and Hove"],
    "categories": ["hairdresser", "restaurant", "craft"],
    "requireName": True,
    "maxItems": 1500,
})
df = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())
df["category"] = df["category"].str.replace(r" \(.*", "", regex=True)  # 「(plumber, electrician...)」の部分を落とす

fields = ["phone", "website", "email", "openingHours", "instagram"]
coverage = df.groupby("category")[fields].count()
pct = (coverage.div(df.groupby("category").size(), axis=0) * 100).round(0).astype(int)
print(pct)
```

各項目が入っている場所の割合（%）です。

```text
                             phone  website  email  openingHours  instagram
category
Craft and trades                35       40      7            13          3
Hairdresser or beauty salon     18       23      1            14          4
Restaurant                      24       46      3            26         21
```

これがこの記事でいちばん大事な表です。OpenStreetMap 上でウェブサイトが登録されているサロンは 23% だけですが、これは 77% のサロンにサイトがないという意味ではありません。誰もそれを地図に追加していない、という意味です。OpenStreetMap はボランティアが編集しており、連絡先はいちばん入力されにくい部分です。飲食店はサロンより詳しく登録されていて、メールアドレスはほとんど入っていません。

ですから「OpenStreetMap にウェブサイトがない」は出発点であって、事実ではありません。Actor 自身の説明でも、**Only places WITHOUT a website** フィルタについて同じことを書いています。

## Step 4: 営業候補のリストを作る

使える候補は、データ上はウェブサイトがないものの、何らかの連絡手段（電話番号、メール、SNS アカウント）がある店です。チェーン店は除きます。

```python
no_site = df[df["website"].isna() & df["brand"].isna()]
leads = no_site[
    no_site["phone"].notna() | no_site["email"].notna()
    | no_site["instagram"].notna() | no_site["facebook"].notna()
].copy()
leads["area"] = leads["postcode"].str.split().str[0]

print(len(leads))
print(leads["category"].value_counts())
print(leads["area"].value_counts().head(5))
leads[["name", "category", "phone", "email", "instagram", "facebook",
       "fullAddress", "osmUrl"]].to_csv("brighton_leads.csv", index=False)
```

筆者の実行では、788 か所のうち 514 か所がデータ上ウェブサイトなしで、そのうち 80 か所に電話番号、メール、SNS アカウントのいずれかがありました（80 か所の中に `brand` のある店はなかったので、ここではチェーン店の除外で減ったものはありません）。

```text
Hairdresser or beauty salon    39
Restaurant                     34
Craft and trades                7
```

郵便番号の地区別では、BN1（ブライトン中心部）が 31、BN3（ホーヴ）が 20、BN2（ケンプタウンと東側）が 15、BN41（ポートスレード）が 4 で、10 か所は郵便番号がありませんでした。80 か所のうち 21 か所は電話番号がなく、Instagram か Facebook だけでした。Instagram のメッセージで予約を受けているサロンらしい形です。

なお、`area` 列の作り方（郵便番号をスペースで区切った最初の部分）はイギリスの郵便番号の形を前提にしています。日本の郵便番号のようにスペースを含まない形式では郵便番号全体がそのまま入るので、地域で分けたい場合は書き換えてください。

80 か所なら、午後いっぱいあれば手で確認できる量です。まず店名で検索してください。地図に載っていないだけで、サイトを持っている店もあるはずです。残るのは、営業時間と予約リンクのあるシンプルなサイトが本当に役に立つ店です。もっと数が欲しければ、`cafe`、`bakery`、`dentist` などのカテゴリや、隣の町を追加します。

## 注意点

- **網羅度は地元のマッパー次第です。** ヨーロッパの大都市は詳しく地図化されていますが、それ以外の地域の小さな町では、地図に載っている店が数軒だけということもあります。
- **データが古いことがあります。** 去年閉店した店がまだ地図に残っていることもあります。連絡する前に確認してください。
- **公開の Overpass サーバーは共用です。** Actor はリクエストを 1 つずつ送り、混んでいるサーバーからは別のサーバーに切り替えますが、非常に広い範囲（国全体で多数のカテゴリなど）は時間がかかることがあります。
- **営業先への連絡には配慮を。** 公開されている事業者の情報とはいえ、いきなりの連絡にはその国のルールがあります（たとえばイギリスや EU には営業メールに関するルールがあり、日本でも広告・宣伝メールは特定電子メール法の対象です）。地元のお店なら、まずは電話や訪問のほうがよいことも多いでしょう。

問題があったり、欲しい項目がなかったりした場合は、[Actor のページ](https://apify.com/pipiagent/openstreetmap-poi-scraper) の Issues タブからどうぞ。`tags` 列にはその場所の OpenStreetMap の生のタグがすべて入っているので、必要な情報がすでにそこにあるかもしれません。
