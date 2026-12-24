---
title: "Hostelworld のホステル料金と評価を Python で書き出し、距離・エリア別に比べる（リスボンで実例）"
emoji: "🏨"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "apify", "旅行"]
published: true
---

ヨーロッパや東南アジアを安く旅するなら、ドミトリーのあるホステルは有力な選択肢です。旅行の計画を立てるときも、旅行ブログや街のガイド記事を書くときも、ホステルについて知りたいことはだいたい同じです。この街のドミトリーは 1 泊いくらくらいか。中心部に泊まると高くつくのか。評価が高いのは、レビュー 3 件ではなく何千件もの裏付けがあるホステルか。到着の何日前までなら無料でキャンセルできるのか。

Hostelworld の都市ページを見れば、その大半はわかります。ただし、物件カードを 1 枚ずつ見ていく形です。大きな都市だと 50〜100 件の物件が数ページにわたって並び、項目別の評価、郵便番号、チェックイン時刻、キャンセル規定は各物件のページにあります。30 軒を比べようとすると、タブを 30 個開いて数字を表計算ソフトに写すことになります。

この記事では、こうした公開ページを読み取って 1 物件 1 行で返す Apify の Actor を使います。そのあと短い pandas のスクリプトで、中心部からの距離別、エリア別に料金と評価を比べます。数字はリスボンで実際に実行した結果です。

:::message
**開示:** 記事で使う [Hostelworld Scraper](https://apify.com/pipiagent/hostelworld-scraper) は筆者が自作・運営している Apify 上の有料ツールです（結果 1,000 件あたり 1.50 ドル）。Hostelworld とは無関係の非公式ツールで、同社の承認や提携もありません。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **格安旅行の計画:** その街のドミトリーと個室の「最安値（from 価格）」の相場と、安さとしっかりした評価を両立しているホステルがわかります
- **旅行記事のネタ:** 「リスボンで 15 ユーロ以下、評価の高いホステル」はフィルタ 1 つで出せます。項目別の評価（安全性、立地、スタッフ、雰囲気、清潔さ、コスパ、設備）を使えば、「雰囲気が最高」よりも具体的なことが書けます
- **エリアの比較:** 中心部からの距離、郵便番号、座標を使って、街のどのあたりにあるかでホステルをグループ分けできます
- **周りの宿の観察:** ホステルやゲストハウスの運営者なら、同じ都市を毎週実行して、周りの宿の料金と評価の動きを追えます

## Step 1: Apify Console で設定する

[Hostelworld Scraper](https://apify.com/pipiagent/hostelworld-scraper) を開いて **Try for free** を押します。入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **Cities**（`cities`） | 都市名か Hostelworld の都市ページのリンク。例: `Berlin`、`Lisbon`、`Hoi An, Vietnam`。同じ名前の都市が複数の国にあるときは国名も付けます |
| **Countries**（`countries`） | 任意。その国で Hostelworld に物件があるすべての都市を対象にします。例: `Portugal` |
| **Max results**（`maxItems`） | 実行全体の上限。既定は 100 |
| **Max results per city**（`maxItemsPerCity`） | 任意。たとえば 10 にすると、各都市の物件を都市ページの表示順に最初の 10 件ずつ取ります |
| **Property types**（`propertyTypes`） | 任意。`HOSTEL`、`HOTEL`、`GUESTHOUSE`、`APARTMENT`、`CAMPSITE`。空なら都市ページに載っているものすべて |
| **Include property details**（`includeDetails`） | 各物件のページも開いて、住所全体、郵便番号、説明文、設備、チェックイン・チェックアウト時刻、キャンセル規定、ハウスルール、支払い方法を追加します。料金は同じで、実行は遅くなります |

ログインもプロキシも不要です。

## Step 2: 実行して書き出す

**Start** を押し、実行が終わったら **Output** タブを開いて JSON、CSV、Excel で書き出します。

この記事では、リスボンの最初の 30 件を詳細付きで取得しました。

```json
{
  "cities": ["Lisbon"],
  "maxItems": 30,
  "includeDetails": true
}
```

ログによると、Hostelworld はリスボンに 3 ページで 79 件の物件を載せていました。Actor は都市ページの表示順に最初の 30 件を保存し、30 件ともたまたまホステルでした。詳細ありで実行時間は約 100 秒、物件ページ 1 件あたりおよそ 3 秒です。詳細なしなら、README によると 50 件の都市で約 10 秒です。

1 行目、つまり Hostelworld のリスボンでの 1 番目の物件を載せます（長いテキスト項目、写真、一部のリストは短くしています。値は変えていません）。

```json
{
  "id": 36649,
  "name": "Yes! Lisbon Hostel",
  "propertyType": "HOSTEL",
  "url": "https://www.hostelworld.com/hostels/p/36649/yes-lisbon-hostel/",
  "city": "Lisbon",
  "country": "Portugal",
  "address": "Rua de Sao Juliao 148",
  "rating": 9.68,
  "reviewCount": 15279,
  "priceFrom": 20,
  "currency": "EUR",
  "dormPriceFrom": 20,
  "privatePriceFrom": 32,
  "distanceFromCentreKm": 0.53,
  "latitude": 38.7091373,
  "longitude": -9.1377152,
  "ratingSecurity": 9.81,
  "ratingLocation": 9.84,
  "ratingStaff": 9.8,
  "ratingAtmosphere": 9.61,
  "ratingCleanliness": 9.68,
  "ratingValueForMoney": 9.5,
  "ratingFacilities": 9.58,
  "badges": ["Free WiFi"],
  "hoscarAwards": ["2026 HOSCARCONTINENTWINNER Europe place 10"],
  "positionOnCityPage": 1,
  "postalCode": "1100-527",
  "facilities": ["Free City Maps", "Free WiFi", "Luggage Storage", "24 Hour Reception", "Bar", "..."],
  "checkInFrom": "15:00",
  "checkInUntil": "00:00",
  "checkOutUntil": "12:00",
  "freeCancellation": true,
  "freeCancellationDaysBefore": 3,
  "policies": ["Taxes not included"],
  "ageRestriction": false,
  "curfew": false,
  "lowestPricePerNight": 20,
  "lowestPriceCurrency": "EUR",
  "detailsScraped": true,
  "scrapedAt": "2026-12-09T02:51:42Z"
}
```

30 行を見て気づいた点です。

- **料金は日付なしの「from 価格」で、単位はユーロです。** 都市ページに出ているドミトリーのベッドと個室の最安値で、自分が泊まる日の料金ではありません。30 行中 7 行では個室のほうがドミトリーより安くなっていました（Yeah Lisbon Hostel: ドミトリー 24.70 から、個室 13.78 から）。金額を記事などに載せる前に、物件ページで確かめてください。
- **ドミトリー料金がない物件もあります。** Lisbon Poets Inn と Outsite Lisbon - Cais do Sodré の 2 軒はドミトリーのベッドを販売しておらず、`dormPriceFrom` は空（`null`）、`priceFrom` は個室の料金でした。筆者の最初のテスト実行では `null` ではなく 0 になっていましたが、今の Actor は `null` を返します。下のフィルタでは、最小値や中央値を取る前にどちらの形も除いています。
- **宿泊税はほぼどこでも別料金です。** 30 軒中 29 軒の policies に "Taxes not included" がありました。Yes! Lisbon Hostel の説明文によると、シティタックスは 1 人 1 泊 4 ユーロです。
- **レビューが少ないと満点が出ます。** LISBON GAMBORI はレビュー 2 件で評価 10.00、Outsite はレビュー 1 件で 9.42 でした。`reviewCount` で絞ってください。
- **郵便番号はホステル側が入力したものです。** ほとんどは `1100-527` の形ですが、`1150 293` や `1170-132 Lisboa` もありました。最初の 4 桁はそろっています。
- **都市ページの上位は大手です。** 表示順 1〜10 位のレビュー数の中央値は 6,358 件、11〜30 位は 781 件でした。

## Step 3: pandas でエリアを比べる

```bash
pip install apify-client pandas
```

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/hostelworld-scraper").call(run_input={
    "cities": ["Lisbon"],
    "maxItems": 30,
    "includeDetails": True,
})
df = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())

# ドミトリー料金なし -> NaN（以前の実行では 0 になっていたので、両方とも除く）
df["dorm"] = df["dormPriceFrom"].where(df["dormPriceFrom"] > 0)
df["private"] = df["privatePriceFrom"].where(df["privatePriceFrom"] > 0)
df["area"] = df["postalCode"].str.extract(r"^(\d{4})", expand=False)
df["distance"] = pd.cut(
    df["distanceFromCentreKm"], [0, 0.5, 1, 2, 10],
    labels=["under 0.5 km", "0.5-1 km", "1-2 km", "over 2 km"],
)

by_distance = df.groupby("distance", observed=True).agg(
    hostels=("id", "count"),
    median_dorm=("dorm", "median"),
    median_private=("private", "median"),
    median_rating=("rating", "median"),
    reviews=("reviewCount", "sum"),
)
print(by_distance.round(2))
```

筆者の実行結果です。

```text
              hostels  median_dorm  median_private  median_rating  reviews
distance
under 0.5 km       10        17.57           25.08           9.36    57097
0.5-1 km            6        14.40           31.75           9.42    28880
1-2 km             11        16.76           17.25           9.00    21275
over 2 km           3        15.20           20.00           8.92      696
```

30 軒全体では、ドミトリーの from 価格の中央値が 15.88 ユーロ（10.00〜27.11）、個室は 20.66 ユーロ、評価の中央値は 9.31 でした。中心部に近くても、ドミトリーはあまり高くなりません。距離とドミトリー料金の相関は 0.03 で、ほぼ無関係です。距離がより効いていたのは評価のほうで（相関 -0.27）、1 km 以内のホステルの評価の中央値は 9.36 と 9.42、それより遠いと 9.00 と 8.92 でした。レビューの大半（57,097 件）は、中心から 500 m 以内の 10 軒に集まっています。

Hostelworld は地区名を返さないので、郵便番号の先頭 4 桁を簡易的な代わりにします。

```python
by_area = (
    df.groupby("area")
    .agg(hostels=("id", "count"), median_dorm=("dorm", "median"),
         median_rating=("rating", "median"), median_km=("distanceFromCentreKm", "median"))
    .sort_values("hostels", ascending=False)
)
print(by_area.round(2))
```

```text
      hostels  median_dorm  median_rating  median_km
area
1100        9        19.14           9.36       0.31
1150        7        15.58           9.00       1.35
1200        6        14.40           9.30       0.94
1050        3        15.00           8.92       2.15
1170        2        18.86           9.49       1.27
1250        2        22.32           9.41       0.96
1300        1        15.20           9.46       3.62
```

1100 は中心点の周りのダウンタウンで（The Central House Lisbon Baixa もこの 9 軒の 1 つです）、ある程度軒数のあるグループの中では、ドミトリーの中央値が 19.14 ユーロといちばん高くなりました。Outsite Lisbon - Cais do Sodré を含む 1200 は中心から約 0.9 km で、ドミトリーの中央値は 14.40 ユーロ、評価の中央値はほぼ同じです。2〜3 軒しかない小さなエリアからはあまり多くは言えないので、ヒント程度に考えてください。本当の地区の境界が必要なら、座標を地図に載せます。

最後に、節約旅行向けの候補リストです。レビュー 1,000 件以上で評価 9.3 以上、ドミトリーの安い順に並べます。

```python
picks = (
    df[(df["reviewCount"] >= 1000) & (df["rating"] >= 9.3)]
    .sort_values("dorm")
    [["name", "rating", "reviewCount", "dorm", "distanceFromCentreKm", "area"]]
)
print(picks.to_string(index=False))
```

```text
                             name  rating  reviewCount  dorm  distanceFromCentreKm area
               We Hate F Tourists    9.38         1613 10.00                  0.95 1150
              We Love F. Tourists    9.36         5686 11.00                  0.18 1100
       Inn Possible Lisbon Hostel    9.36         2468 14.00                  0.31 1100
                  Lost Inn Lisbon    9.42         7350 14.40                  0.76 1200
            Lisboa Central Hostel    9.46         7035 15.58                  1.46 1150
             Lisbon Lounge Hostel    9.70         6089 16.00                  0.43 1100
               Yes! Lisbon Hostel    9.68        15279 20.00                  0.53 1100
             Living Lounge Hostel    9.52         7760 20.01                  0.30 1100
               Home Lisbon Hostel    9.72        14178 20.95                  0.44 1100
Goodmorning Solo Traveller Hostel    9.86         7303 23.95                  0.28 1250
```

30 軒中 18 軒がレビュー 1,000 件以上で、そのうち 10 軒は評価も 9.3 以上でした。その中の 2 軒は 12 ユーロ未満からで、うち 1 軒の We Love F. Tourists は中心から 0.18 km です。その 2 倍ほど払えば、最上位の評価の宿に泊まれます。Goodmorning Solo Traveller Hostel（9.86、朝食付き）が 23.95 ユーロ、Home Lisbon Hostel（9.72）が 20.95 ユーロです。

詳細の列を使えば、宿選びで実際に気になる点にも答えられます。

```python
print(df["freeCancellationDaysBefore"].value_counts())
print(df["checkOutUntil"].value_counts())
print(df[["ratingSecurity", "ratingLocation", "ratingStaff", "ratingAtmosphere",
          "ratingCleanliness", "ratingValueForMoney", "ratingFacilities"]].median())
```

リスボンでは、30 軒中 20 軒が到着の 3 日前まで無料キャンセルでき、いちばん厳しいのは 15 日前（Ambiente Hostel）でした。チェックインは 22 軒が 15:00 から、チェックアウトは 11:00（16 軒）か 12:00（12 軒）です。年齢制限があるのは 7 軒で、門限のあるところはありませんでした。項目別の評価では、中央値がいちばん高いのが安全性（9.72）、いちばん低いのが設備（9.00）で、雰囲気（9.04）がそのすぐ上です。

旅行サイトで使うなら、扱っている都市すべてを同じ入力で毎週スケジュール実行し、`id` と `scrapedAt` を残しておけば、料金と評価の推移を追えます。

## 料金

保存した結果 1 件ごとの課金で、**1,000 件あたり 1.50 ドル**です。1 件は 1 物件です。起動料金や月額料金はなく、**Include property details** をオンにしても料金は変わりません。

- 筆者のリスボンでのテスト（30 件）: 0.045 ドル
- 大きな都市 1 つの全物件（リスボンなら 79 件）: 約 0.12 ドル
- 20 都市の上位 10 件ずつ: 200 件で 0.30 ドル

実行オプションで 1 回あたりの上限金額を設定でき、その金額に達すると Actor は停止します。

## 注意点

README に書かれていることと、今回の実行で見たことです。

- **都市ページに載っているものだけです。** Hostelworld が表示するのは今予約できる物件です。空きのない物件は結果に入りません。
- **日付ごとの料金はありません。** 料金は日付なし、宿泊税抜きの from 価格です。部屋タイプや特定の日の空室状況は取得しません。
- **レビュー本文はありません。** 取れるのは評価、項目別の評価、レビュー数で、レビューの文章は含まれません。
- **地区名はありません。** 郵便番号、距離、座標を使ってください。
- **ページをまたぐと順番がずれることがあります。** 一覧の並び順は Hostelworld 側が決めるので、都市全体を取ったとき、サイトに表示されている総数より 1 件少なくなることがたまにあります。
- **詳細を付けると遅くなります。** 今回の実行では 1 物件あたり約 3 秒でした。詳細なしなら、都市全体でも秒単位で終わります。
- **よくある都市名には国名が必要です。** 「Carolina」はプエルトリコにもブラジルにもあるので、「Carolina, Brazil」と書きます。どの都市が使われたかは実行ログに出ます。

## 関連ツール

旅行の日程中に同じ街で何が開かれているかを見たいなら、[AllEvents Scraper](https://apify.com/pipiagent/allevents-scraper) で公開イベント情報を日時、会場、チケット料金付きで書き出せます。ホステル周辺のカフェやスーパーなどを地図に載せたいなら、[OpenStreetMap POI Scraper](https://apify.com/pipiagent/openstreetmap-poi-scraper) で都市や地区の場所を OpenStreetMap から書き出せます。

入力フォームとほかの例は [Hostelworld Scraper のストアページ](https://apify.com/pipiagent/hostelworld-scraper) にあります。記事のとおりに動かないことがあれば、そこの Issues タブから知らせてください。確認します。
