---
title: "Google 広告透明性センターで競合の出稿を調べ、CSV と pandas で比較する"
emoji: "📢"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "googleads", "apify"]
published: true
---

Google 広告にお金をかける前に、競合がすでに何を出しているかを知っておくと役に立ちます。検索広告なのか YouTube なのか、両方なのか。何か月も出し続けている広告はどれか。今月新しく始めたものは何か。Google の広告透明性センター（Ads Transparency Center）を使えば、広告アカウントがなくても誰でも無料で調べられます。

ただ、このサイトは 1 広告主ずつ見る作りです。表示されるのはサムネイルの一覧で、配信期間、国、表示回数のレンジは各広告の個別ページにあります。競合 2 社を比べようとすると、何十もの広告を開いて数字を手で写すことになります。スクリプトで取ろうとしても楽ではありません。サイト内部のリクエストが返すのは、項目名の代わりに番号が振られた入れ子のデータで、しかも Google はクラウドサーバーからのリクエストをよく拒否します。

この記事では、1 広告 1 行で、こうした詳細を普通の列として返す Apify の Actor を使い、競合 2 社を pandas で比べる手順を紹介します。

:::message
**開示:** 記事で使う [Google Ads Transparency Scraper](https://apify.com/pipiagent/google-ads-transparency-scraper) は筆者が自作・運営している Apify 上の有料ツールです（結果 1,000 件あたり 1.00 ドル）。Google とは無関係の非公式ツールで、読み取るのは広告透明性センターが誰にでも公開している情報だけです。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何に使えるか

- **競合の広告の構成を見る。** テキスト・画像・動画の比率、配信先のプラットフォーム、そして Google が公開している範囲で国別の表示回数。
- **長く続いている広告を見つける。** 半年出し続けている広告は、おそらく成果に満足している広告です。
- **新しいキャンペーンに気づく。** `firstShown` で絞れば今週・今月始まったものがわかります。定期実行にも向いています。

## Apify Console での手順

1. [Actor のページ](https://apify.com/pipiagent/google-ads-transparency-scraper) を開き、**Try for free** を押します（Apify アカウントが必要）。
2. 主な入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **Advertisers, domains or ad URLs**（`queries`） | 1 行に 1 つ。ドメイン（`nike.com`）、広告主名（`Nike`）、広告主 ID（`AR...`）、または adstransparency.google.com からコピーした URL。 |
| **What to scrape**（`mode`） | `ads`（既定。1 広告 1 件）か `advertisers`（広告主名と ID を探す）。 |
| **Shown in country**（`region`） | `anywhere`（既定）か、`US`、`DE`、`GB`、`JP` などの国コード。 |
| **Ad format**（`adFormat`）、**Shown on**（`platform`） | 形式は `all`、`text`、`image`、`video`。プラットフォームは `all`、`search`、`youtube`、`maps`、`play`、`shopping`。 |
| **Shown from / until**（`dateFrom`、`dateTo`） | この期間に表示された広告だけを対象にします。 |
| **Include reach by country and platform**（`includeDetails`） | 国、国別・プラットフォーム別の表示回数レンジ、法人名を追加します。広告ごとに 1 リクエスト増えるので遅くなります。 |
| **Include text ad copy**（`includeAdText`） | Google がテキストとして保存しているテキスト広告について、見出し、表示 URL、説明文を追加します。 |
| **Max results**（`maxItems`）と **Max results per search**（`maxItemsPerQuery`） | 既定は 1 回 100 件。後者は 1 行ごとの上限です。 |
| **Advertisers per name**（`advertisersPerName`） | 名前で検索したとき、一致する広告主アカウントをいくつ含めるか。既定は 1。 |

3. **Start** を押し、終わったら **Output** タブから JSON、CSV、Excel で書き出します。

Google アカウントや API キーはいりません。

例として、ドイツで語学学習アプリの広告を出す計画があり、Babbel と Duolingo がドイツで何を出しているか見たい、という場面を考えます。最初の実行では、名前で検索すると何が一致するかを確認しました。

```json
{
  "mode": "advertisers",
  "queries": ["babbel"],
  "maxItems": 10
}
```

約 2 秒で 9 つの広告主が返ってきました。そのうち 2 つが「Babbel GmbH」で、一方は広告 7,000〜8,000 件、もう一方は 19 件。残りは名前に「Babbel」を含む別のアカウントで、ドイツ、オランダ、ベルギー、アンドラのものでした。ふつうはドメインで指定するほうがよいのはこのためです。ドメインなら 1 つの広告主アカウントに縛られません。

2 回目の実行では、両社のドメインについて 11 月 1 日以降にドイツで表示された広告を、表示回数と広告文付きで 1 社 25 件ずつ取得しました。

```json
{
  "queries": ["babbel.com", "duolingo.com"],
  "region": "DE",
  "dateFrom": "2026-11-01",
  "includeDetails": true,
  "includeAdText": true,
  "maxItemsPerQuery": 25,
  "maxItems": 50
}
```

所要時間は約 47 秒で、ほとんどは広告ごとの追加リクエストの分です。保存されたのは 50 件。ログによると Duolingo の該当広告は約 46 件だったので、25 件はその半分ほどです。広告は最近表示されたものから順に返ってきました。

日本で出ている広告を見たいなら、`region` を `JP` にします（入力例で、この設定での実行結果は本記事には載せていません）。後述のとおり、表示回数のレンジが公開されているのは主に EU なので、日本向けの広告では表示回数のデータが付かないことが多いはずです（筆者は日本向けでは未検証です）。

```json
{
  "queries": ["duolingo.com"],
  "region": "JP",
  "dateFrom": "2026-11-01",
  "includeAdText": true,
  "maxItems": 50
}
```

## 出力の例

Babbel の広告を 1 件載せます。いくつかの項目を削除し、地域リストは 7 か国のうち 2 か国だけ残しています。

```json
{
  "type": "ad",
  "advertiserName": "Babbel GmbH",
  "advertiserId": "AR17052795464081997825",
  "creativeId": "CR03348478420903264257",
  "format": "text",
  "targetDomain": "babbel.com",
  "firstShown": "2026-04-21T15:54:52Z",
  "lastShown": "2026-11-25T01:56:10Z",
  "imageUrl": "https://tpc.googlesyndication.com/archive/simgad/334174119632490270",
  "adUrl": "https://adstransparency.google.com/advertiser/AR17052795464081997825/creative/CR03348478420903264257?region=DE",
  "impressionsMin": 150000,
  "impressionsMax": 175000,
  "platforms": [
    {"platform": "Google Shopping", "impressionsMin": 0, "impressionsMax": 1000},
    {"platform": "Google Search", "impressionsMin": 150000, "impressionsMax": 175000},
    {"platform": "YouTube", "impressionsMin": 0, "impressionsMax": 1000}
  ],
  "regionCount": 7,
  "regions": [
    {"region": "AT", "regionName": "Austria", "impressionsMin": 10000, "impressionsMax": 15000,
     "firstShown": "2026-04-21", "lastShown": "2026-11-24"},
    {"region": "DE", "regionName": "Germany", "impressionsMin": 125000, "impressionsMax": 150000,
     "firstShown": "2026-04-21", "lastShown": "2026-11-24"}
  ],
  "variationCount": 2,
  "headline": null,
  "displayUrl": null,
  "description": null
}
```

このテキスト広告は 4 月から出ていて、配信はほぼ検索、ドイツでの表示回数は 125,000〜150,000 回です。見出しが空なのは、Google がこの広告をスクリーンショットとしてしか保存していないためで、`imageUrl` がその画像を指しています。各地域にもそれぞれプラットフォームのリストがありますが、ここでは削っています。

Duolingo のテキスト広告のうち 2 件は、広告文がテキストで取れました。どちらも 11 月に始まったもので、別の製品である Duolingo English Test の広告です。

```json
{
  "firstShown": "2026-11-04T19:17:56Z",
  "headline": "One-hour Test - English Test, Anytime Anywhere",
  "displayUrl": "englishtest.duolingo.com/",
  "description": "Take unlimited free practice tests, plus full-length tests that mirror the real exam. Take the Duolingo English..."
}
```

## Python で比較する

公式クライアントと pandas を入れ、Apify Console の設定画面から API トークンを取得します。

```bash
pip install apify-client pandas
```

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/google-ads-transparency-scraper").call(run_input={
    "queries": ["babbel.com", "duolingo.com"],
    "region": "DE",
    "dateFrom": "2026-11-01",
    "includeDetails": True,
    "includeAdText": True,
    "maxItemsPerQuery": 25,
})
ads = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())

for col in ["firstShown", "lastShown"]:
    ads[col] = pd.to_datetime(ads[col]).dt.tz_localize(None)
ads["daysRunning"] = (ads["lastShown"] - ads["firstShown"]).dt.days

def germany_max(regions):
    for region in regions or []:
        if region["region"] == "DE":
            return region["impressionsMax"] or 0
    return 0

ads["deImpressionsMax"] = ads["regions"].apply(germany_max)

print(pd.crosstab(ads["advertiserName"], ads["format"]))
print(ads.groupby("advertiserName").agg(
    ads=("creativeId", "count"),
    newThisMonth=("firstShown", lambda s: (s >= "2026-11-01").sum()),
    medianDaysRunning=("daysRunning", "median"),
    withGermanReach=("deImpressionsMax", lambda s: (s > 0).sum()),
    medianCountries=("regionCount", "median"),
    withAdCopy=("headline", lambda s: s.notna().sum()),
))

# いま出ている広告は、いつ始まったものか
month = ads["firstShown"].dt.strftime("%Y-%m")
print(ads.groupby(["advertiserName", month]).size().unstack(0).fillna(0).astype(int))
```

筆者の実行では、最初の 2 つの表は次のようになりました。

```
format          image  text  video
advertiserName
Babbel GmbH         1    24      0
Duolingo Inc        7    11      7

                ads  newThisMonth  medianDaysRunning  withGermanReach  medianCountries  withAdCopy
advertiserName
Babbel GmbH      25             1              159.0               24              6.0           0
Duolingo Inc     25             4               59.0                4             11.0           2
```

開始月の表は、2026 年分だけ残すと次のとおりです。

```
advertiserName  Babbel GmbH  Duolingo Inc
firstShown
2026-03                   1             0
2026-04                   3             0
2026-05                   3             2
2026-06                   4             0
2026-07                  10             0
2026-08                   0             3
2026-09                   0            12
2026-10                   0             4
2026-11                   1             4
```

2 社のやり方はかなり違います。Babbel の最近の広告はほぼすべてテキスト広告で、配信日数の中央値は 159 日、配信国は 6 か国ほどです。7 月に始まった 10 件のうち 9 件は 7 月 13〜14 日の開始で、1 つのキャンペーンの立ち上げに見えます。2021 年 10 月から出続けている広告も 1 件ありました。Duolingo は新しめで中央値 59 日、テキスト・画像・動画に分かれ、1 件あたり約 11 か国で表示されています。12 件は 9 月下旬、9 月 25〜28 日に始まっています。

`withGermanReach` 列からは、Google が何を公開しているかがわかります。Babbel は 25 件中 24 件にドイツの表示回数レンジがありましたが、Duolingo は 4 件だけで、画像広告と動画広告には 1 件もありませんでした。つまり表示回数で比べられるのは一部の広告であって、アカウント全体ではありません。

新しいキャンペーンを追うなら、週 1 回の定期実行にして、`firstShown` が新しい行だけ残すようにします。

## 料金

保存した結果 1 件ごとの従量課金で、**結果 1,000 件あたり 1.00 ドル**です。広告 1 件、広告主 1 件がそれぞれ 1 件です。起動料や月額はなく、国別の表示回数や広告文を付けても追加料金はかかりません。

- 上のテスト: 広告主 9 件（0.009 ドル）と、詳細付きの広告 50 件（0.05 ドル）
- 競合 10 社 × 100 件: 1,000 件で 1.00 ドル
- 競合 5 社 × 50 件を毎週チェック: 週 0.25 ドル

Apify の無料枠（毎月 5 ドル分）の範囲でもかなり試せます。実行オプションで 1 回あたりの上限金額も設定でき、その金額に達すると Actor は停止します。

## 注意点

- **テキスト広告の多くはスクリーンショットしかありません。** 筆者の実行では、テキスト広告 35 件のうち見出しと説明文がテキストで取れたのは 2 件でした。残りは `imageUrl` の画像なので、目で見ることはできても検索はできません。
- **画像広告・動画広告の一部には直接の画像がありません。** HTML5 広告や動画広告です。`previewUrl` を使うか、`adUrl` を開いて確認してください。
- **表示回数はレンジで、一部の広告・国にしかありません。** 主に EU です。それ以外の国では 0 か、表示回数のデータなしになります。
- **法人名は空のことが多いです。** `advertiserLegalName` が入っていたのは 50 件中 11 件でした。
- **名前検索では最も近い広告主が選ばれます。** 大手ブランドは複数のアカウントを使っています。ドメインで指定するか、**Advertisers per name** を増やすか、先に Advertisers モードで ID を調べてください。
- **Google にリクエストを断られることがあります。** 筆者はテストをプロキシなしで実行しましたが、直後にもう 1 回すぐ実行したところ HTTP 429 で拒否されました。そのため Apify のデータセンタープロキシが既定でオンになっています。オンのままにしてください。

競合が広告を出している商品がどれくらい検索されているかを見たいなら、関心度の推移と関連キーワードを書き出せる [Google Trends Scraper](https://apify.com/pipiagent/google-trends-scraper) もあります。競合がアプリの広告も出しているなら、[Google Play Reviews Scraper](https://apify.com/pipiagent/google-play-reviews-scraper) でそのアプリのユーザーの声を書き出せます。記事のとおりに動かない点があれば、Actor ページの Issues タブからどうぞ。
