---
title: "App Store のレビューを国別に集め、リリース後の評価を Python で比べる（API キー不要）"
emoji: "📱"
type: "tech"
topics: ["python", "pandas", "ios", "スクレイピング", "apify"]
published: true
---

iOS アプリをリリースしたあと、App Store に表示される星の平均は国ごとに 1 つだけです。しかも何年分もの古い評価を含んでいるので、なかなか動きません。本当に知りたいのはもっと具体的なことです。ドイツのユーザーだけ急に不満が増えていないか。新しいバージョンで新しい不満が出てきたのか、それとも昔からある不満がいろいろな言語で書かれているだけなのか。

Apple はこれを簡単には調べさせてくれません。App Store Connect とその API でレビューを見られるのは、自分のアプリだけです。他社のアプリについてはストアのページしかなく、そこに出るのは 1 つの国のレビュー数件です。

この記事では、App Store の複数の国のレビューを 1 つの表に集め、国別、アプリのバージョン別に比べる手順を紹介します。

:::message
**開示:** 記事で使う [App Store Reviews Scraper](https://apify.com/pipiagent/app-store-reviews-scraper) は筆者が自作・運営している Apify 上の有料ツールです（レビュー 1,000 件あたり 0.25 ドル）。Apple とは無関係の非公式ツールです。できること、できないことはなるべくはっきり書くようにしています。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## iOS では国が重要な理由

Apple はレビューを国ごとに保存しています。ドイツのストアで書かれたレビューはドイツのストアに出て、米国のストアには出ません。さらに Apple が公開するのは、アプリ、国、並び順の組み合わせごとに最大 500 件です。ここから 2 つのことが言えます。

- 米国のストアだけを読んでいると、英語以外のフィードバックの大半を見逃します。
- あるアプリの最近のレビューを 500 件より多く集めたいなら、さらに古いページをたどるのではなく、国を増やすことになります。

Actor が保存するレビューにはすべて `country` 項目が付いているので、そのまま国別に集計できます。

## Step 1: Apify Console で設定する

1. [Actor のページ](https://apify.com/pipiagent/app-store-reviews-scraper) を開いて **Try for free** を押します（Apify アカウントが必要です）。
2. **What to scrape** は **Reviews of apps** のままにします。
3. **Apps** に App Store のリンクかアプリ ID を貼ります。ID はリンクの末尾の数字で、`https://apps.apple.com/us/app/spotify-music-and-podcasts/id324684580` なら `324684580` です。
4. **Countries** に `us`、`gb`、`de`、`jp` のような 2 文字の国コードを入れます。`all` と書けばすべての国を順に回ります。
5. **Max results** を設定します。国ごとに件数をそろえたいときは **Max reviews per app and country** も設定しておくと、米国だけで上限を使い切ることがありません。
6. **Sort reviews by** を選びます。*Newest*（新しい順、リリース後の監視向き）、*Most helpful*（参考になった順）、または *Both* です。*Both* は 2 つのリストを合わせるので、1 か国あたり最大 1,000 件になります。
7. **Start** を押します。実行が終わったら **Output** タブを開き、JSON、CSV、Excel で書き出します。

Apple アカウント、API キー、プロキシは不要です。

この記事では、Spotify の最新レビューを 4 か国から 5 件ずつ取得しました。

```json
{
  "mode": "reviews",
  "appIds": ["324684580"],
  "countries": ["us", "gb", "de", "jp"],
  "maxItemsPerCountry": 5,
  "maxItems": 20,
  "sort": "mostRecent"
}
```

約 6 秒で終わり、1 か国 5 件ずつ、計 20 件が保存されました。

## Step 2: 出力を見る

20 件のうち 2 件、ドイツと日本のレビューを載せます。ユーザー名とレビュー投稿者のプロフィールへのリンクだけ伏せ、ほかはそのままです。

```json
[
  {
    "type": "review",
    "reviewId": "14713458923",
    "appId": "324684580",
    "appName": "Spotify: Music and Podcasts",
    "country": "de",
    "userName": "(redacted)",
    "userUrl": "(redacted)",
    "rating": 1,
    "title": "Werbung trotz Premium",
    "text": "Bei Podcasts kommt Werbung, obwohl ich das Premiumabo habe. Pro Podcast sind es 1-2 Blöcke mit jeweils 3-5 seperaten Werbeanzeigen. Regelmäßig erschrecke ich mich beim Podcast hören weil plötzlich eine extrem laute KI Stimme Werbung durch die Lautsprecher brüllt. Ab und zu kommt es vor dass wenn man versucht die Werbung zu überspringen, der Podcast von vorne beginnt. Dann spult man nach vorne und versucht die Stelle zu finden wo man aufgehört hat und dann kommt an genau dieser Stelle erneut ein Werbeblock, weil spotify entweder dreist oder zu dumm ist um zu erkennen, dass ich den Werbeblock bereits gehört habe und mich innerhalb dieser Minute erneut mit Werbung bombardiert.\nUnfassbar dreist und nervenaufreibend.\nKein Wunder dass bei so einem Verhalten die Piraterie wieder steigt. Spotify ist es selbst schuld",
    "appVersion": "9.1.94",
    "voteCount": 0,
    "voteSum": 0,
    "postedAt": "2026-10-26T12:33:04Z",
    "sortedBy": "mostRecent",
    "url": "https://apps.apple.com/de/app/id324684580?see-all=reviews",
    "scrapedAt": "2026-10-27T21:24:45Z"
  },
  {
    "type": "review",
    "reviewId": "14713709598",
    "appId": "324684580",
    "appName": "Spotify: Music and Podcasts",
    "country": "jp",
    "userName": "(redacted)",
    "userUrl": "(redacted)",
    "rating": 1,
    "title": "広告が多い",
    "text": "広告が多い",
    "appVersion": "9.1.94",
    "voteCount": 0,
    "voteSum": 0,
    "postedAt": "2026-10-26T13:45:56Z",
    "sortedBy": "mostRecent",
    "url": "https://apps.apple.com/jp/app/id324684580?see-all=reviews",
    "scrapedAt": "2026-10-27T21:24:46Z"
  }
]
```

ドイツのレビューは、Premium を契約しているのにポッドキャストで広告が流れるという不満です。日本のレビューは本文も含めて「広告が多い」だけです。同じ小さなサンプルの中で、米国のレビューには "Hella ads but good tho"（広告はめちゃくちゃ多いけど、いいアプリ）、英国のレビューには広告が "extremely repetitive"（同じものばかり繰り返される）とありました。4 か国、4 つの言語で、テーマは 1 つです。複数の国から集める意味はここにあります。英語のキーワード検索だけだったら、ドイツと日本のレビューは拾えませんでした。

1 か国 5 件では平均評価を比べるにはまったく足りないので、これは出力形式の例として見てください。20 件はすべてバージョン 9.1.94 で、米国の 5 件は 15 分以内に続けて書かれていました。これほど大きなアプリだと、1 か国の最新 500 件でもごく短い期間しかカバーしないことがあります。また、実行した時点でフィードの最新レビューは約 31 時間前のものだったので、直近数時間のレビューは出てこないと考えてください。

`voteCount` と `voteSum`（「参考になった」から「参考にならなかった」を引いた数）は新しいレビューでは 0 から始まるので、意味を持つのは主に *Most helpful* で並べたときです。

## Step 3: Python で国別・バージョン別に比べる

公式クライアントと pandas を入れ（`pip install apify-client pandas`）、Apify Console の設定画面で API トークンを確認します。

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/app-store-reviews-scraper").call(run_input={
    "mode": "reviews",
    "appIds": ["324684580"],
    "countries": ["us", "gb", "de", "fr", "jp", "br"],
    "sort": "mostRecent",
    "maxItemsPerCountry": 500,
    "maxItems": 3000,
})

items = list(client.dataset(run.default_dataset_id).iterate_items())
df = pd.DataFrame(items)
df.to_csv("spotify_reviews_6_countries.csv", index=False)
```

まず国ごとの概要を出します。`oldest` 列は、各国の最新 500 件がどこまでさかのぼっているかを示します。何かを比べる前に、ここは必ず確認してください。

```python
df["postedAt"] = pd.to_datetime(df["postedAt"], utc=True)
df["appVersion"] = df["appVersion"].fillna("unknown")
df["low"] = df["rating"].le(2)  # 星 1 か 2

by_country = df.groupby("country").agg(
    reviews=("reviewId", "count"),
    avg_rating=("rating", "mean"),
    share_low=("low", "mean"),
    oldest=("postedAt", "min"),
)
print(by_country.round({"avg_rating": 2, "share_low": 2}))
```

次に、バージョン別・国別の評価です。1〜2 件のレビューで結果が決まらないように、その国でレビューが 30 件以上あるバージョンだけを残します。

```python
grouped = df.groupby(["appVersion", "country"])["rating"]
table = grouped.mean().where(grouped.size() >= 30).unstack().round(2)
print(table.dropna(how="all"))
```

最後に、多言語でテーマをざっくり数えます。キーワードは言語ごとに自分で書いてください。下はあくまで例です。

```python
topics = {
    "ads": r"\bads?\b|\badds\b|advert|werbung|publicité|\bpubs?\b|広告|anúncio",
    "price": r"premium|subscription|\babo|abonnement|prix|price|料金|有料|assinatura",
    "bugs": r"crash|bug|absturz|stürzt|plante|落ちる|バグ|trava",
}
text = (df["title"].fillna("") + " " + df["text"].fillna("")).str.lower()
for name, pattern in topics.items():
    df[name] = text.str.contains(pattern)

print(df.groupby("country")[list(topics)].mean().round(3))
```

日本語のキーワード（`広告`、`料金`、`落ちる` など）には `\b` を付けていない点に注意してください。Python の正規表現では日本語の文字も単語文字として扱われるので、スペースなしで続く日本語の文章に `\b広告\b` と書くと一致しないことがあります。

チームに見せる資料にするなら、先にレビューを翻訳してください。言語ごとに手書きした正規表現では、取りこぼしがかなり出ます。

## 料金

保存した結果ごとの課金で、**レビュー 1,000 件あたり 0.25 ドル**です。起動料金や月額料金はありません。

- 上の 20 件のテスト: 0.005 ドル
- 6 か国の最新レビュー 500 件ずつ（3,000 件）: 0.75 ドル
- 5 か国の最新 100 件を 1 か月毎日チェック（15,000 件）: 3.75 ドル

実行オプションで 1 回あたりの上限金額を設定でき、その金額に達すると実行は停止します。

## 注意点

- **アプリ、国、並び順ごとに最大 500 件です。** これは Apple 側の上限です。*Both* なら 1 か国あたり最大 1,000 件になります。それより古いレビューには届かないので、「リリース前」の状態も残したいなら、リリース前から集め始めてください。
- **入力に星の数の絞り込みはありません。** ストアによってはありますが、Apple のフィードには評価での絞り込みがないので、上のコードのように取得後に `rating` で絞ります。
- **本文のあるレビューだけです。** 星だけの評価はストアの平均には入りますが、取得はできません。
- **開発者の返信はありません。** Apple の公開レビューフィードに含まれていないためです。
- **個々のレビューへのリンクはありません。** `url` は、その国のアプリのレビューページを開きます。
- **ときどき空のページが返ります。** Apple が空のページを返すことがあり、Actor は最大 5 回まで再試行します。それでも空のままならログにその旨が出て、最大 50 件のレビューが欠けることがあります。
- **`appName` はリストの最初の国のものです。** アプリ名がその国の言語に訳されている場合でも同じです。
- **小さな国ではレビューが少ないか、まったくないことがあります。**
- **個人情報を含みます。** 結果には公開されているユーザー名とプロフィールへのリンクが含まれます。保存する場合は、GDPR や日本の個人情報保護法などに照らして正当な理由があるか確認するか、これらの列を削除してください。

Actor にはほかに、アプリ詳細とキーワード検索のモードもあります。アプリ詳細を複数の国で実行すると、各ストアの価格、評価数、現在のバージョンがわかるので、リリースが各国のストアにいつ届いたかをすぐ確認できます。

動かない、項目が足りないといったことがあれば、[Actor のページ](https://apify.com/pipiagent/app-store-reviews-scraper) の Issues タブから知らせてください。確認します。
