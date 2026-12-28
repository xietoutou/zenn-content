---
title: "Telegram の告知チャンネルを Python で定点観測する（投稿の分類・時間帯・リンク先）"
emoji: "📢"
type: "tech"
topics: ["python", "pandas", "telegram", "スクレイピング", "apify"]
published: true
---

取引所の上場廃止のお知らせ、プロジェクトのリリース告知、ニュースの速報。こうした情報は、公式サイトより先に Telegram の公開チャンネルに流れることがよくあります。市場や競合を追っていると、気になるのは個々の投稿よりも傾向のほうです。このチャンネルは上場廃止をどれくらいの頻度で出しているのか。毎日何時ごろに投稿するのか。リンクの行き先はどのサイトか。

これを知るには、投稿を毎日たまっていく表にする必要があります。ところが公式の手段は、この用途には少し重すぎます。Bot API で読めるのは自分のボットが管理者になっているチャンネルだけで、MTProto API を使うには電話番号付きのアカウント、`api_id`、セッションファイルの管理が必要です。読みたいのは、ブラウザで `t.me/s/<channel>` を開けば誰でも見られる投稿なのにです。

この記事では、その公開ウェブプレビューを読む Apify の Actor で投稿を取得し、pandas で「投稿の種類」「投稿時間帯」「リンク先ドメイン」を集計して、毎日の差分を追記していく流れを紹介します。

:::message
**開示:** 記事で使う [Telegram Channel Scraper](https://apify.com/pipiagent/telegram-channel-scraper) は筆者が自作・運営している Apify 上の有料ツールです（結果 1,000 件あたり 1.00 ドル）。Telegram とは無関係の非公式ツールで、読み取るのは公開チャンネルのウェブプレビューに誰でも見られる形で出ている情報だけです。できないことは末尾の「注意点」にまとめています。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 定点観測で見たいもの

- **投稿の種類の内訳:** 取引所のお知らせなら「上場廃止」「新規上場」「メンテナンス」「キャンペーン」に分けて数える
- **投稿のタイミング:** 何時台に出ることが多いか、予約投稿のように決まった時刻に出ているか
- **リンク先:** 本文の「Learn more here」のような文字の裏に隠れたリンクも含めて、どのサイトに誘導しているか
- **反応の大きさ:** 種類ごとの閲覧数と反応数の中央値

## Step 1: 入力を決める

[Telegram Channel Scraper](https://apify.com/pipiagent/telegram-channel-scraper) を開いて **Try for free** を押します。定点観測で使う主な項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **What to scrape**（`mode`） | 投稿を取るなら `posts`。ほかに `search`（キーワードを含む投稿）と `channelInfo`（1 チャンネル 1 行、登録者数と説明文） |
| **Channels**（`channels`） | `durov`、`@durov`、`https://t.me/durov` のどの形でも指定できます |
| **Only posts newer than**（`postedAfter`） | `2026-10-01` のような日付か `7 days` のような期間。それより古い投稿に達したらそのチャンネルの読み込みを止めます。毎日の実行ではここが要になります |
| **Max posts per channel**（`maxItemsPerChannel`） | 投稿の多いチャンネル 1 つで上限を使い切らないようにします |
| **Max results**（`maxItems`） | 実行全体の上限。課金は保存された結果の分だけです |

Telegram アカウント、電話番号、API キー、プロキシは不要です。

## Step 2: まず小さく試す

最初に、Binance のお知らせチャンネルと Telegram 公式のニュースチャンネルから最新 10 件ずつ取ってみました。

```json
{
  "mode": "posts",
  "channels": ["binance_announcements", "telegram"],
  "maxItemsPerChannel": 10,
  "maxItems": 20
}
```

約 4 秒で 20 件が保存されました。Binance の 1 件を載せます（`textHtml`、`media` のリスト、空の項目の多くは省きました。残した値は変えていません。どちらも企業の公式チャンネルで、投稿者の署名もなく、伏せるべき個人情報はありませんでした）。

```json
{
  "type": "post",
  "channel": "binance_announcements",
  "channelTitle": "Binance Announcements",
  "messageId": 9089,
  "url": "https://t.me/binance_announcements/9089",
  "text": "Notice of Removal of Spot Trading Pairs - 2026-10-30\n\n\nBased on our most recent reviews, Binance will remove and cease trading on the following spot trading pairs:\n- At 2026-10-30 03:00 (UTC): AAVE/BTC, ATOM/BTC, CAKE/BTC, DASH/BTC, ETC/BTC, ICP/BTC, PENDLE/BTC, RENDER/BTC, TAO/BTC, THETA/BTC, XAUT/BTC and XTZ/BTC\n\n👉🏻 Learn more here",
  "postedAt": "2026-10-27T08:31:38Z",
  "views": 20700,
  "isEdited": false,
  "mediaTypes": ["photo"],
  "mediaCount": 1,
  "links": ["https://www.binance.com/en/support/announcement/detail/de45689cbd7b4e1fa87055cdf5a85997?utm_source=EnglishTelegram&utm_medium=GlobalCommunity&utm_campaign=AnnouncementBot"],
  "hashtags": [],
  "mentions": [],
  "reactionsTotal": 93,
  "reactions": [
    {"emoji": "❤", "count": 35, "isPaid": false, "customEmojiId": null},
    {"emoji": "🤔", "count": 26, "isPaid": false, "customEmojiId": null},
    {"emoji": "👍", "count": 16, "isPaid": false, "customEmojiId": null},
    {"emoji": "🤯", "count": 8, "isPaid": false, "customEmojiId": null},
    {"emoji": "👏", "count": 5, "isPaid": false, "customEmojiId": null},
    {"emoji": "🙏", "count": 3, "isPaid": false, "customEmojiId": null}
  ],
  "scrapedAt": "2026-10-27T21:24:28Z"
}
```

本文の最後は「Learn more here」という文字だけですが、`links` にはその裏にあるお知らせページの URL が入っています。リンク先を集計するときはこの列を使います。

20 件だけでも、定点観測で見えてくる種類の傾向がもう出ていました。

- **Binance は予約投稿らしい。** 10 件は 5 日間にまたがり、すべて毎時 0 分か 30 分の 2 分以内（UTC で 07:02、08:01、08:31、09:01 など）に出ていました。
- **Telegram 公式はまとめて出す。** 10 件は 7 月と 8 月の 2 回の新機能発表のもので、どちらも 1〜2 分のうちに立て続けに投稿されていました。
- **反応がないのと 0 は別。** Telegram 公式のチャンネルには反応が表示されないので、`reactionsTotal` は 0 ではなく `null` になります。集計では欠損値として扱います。

## Step 3: 30 日分を取って分類する

```bash
pip install apify-client pandas
```

Binance のチャンネルを過去 30 日分取り、平らな列だけ CSV に保存します。

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/telegram-channel-scraper").call(run_input={
    "mode": "posts",
    "channels": ["binance_announcements"],
    "postedAfter": "30 days",
    "maxItems": 2000,
})

df = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())

# media や reactions のような入れ子のリストは JSON のまま扱うほうが楽
cols = ["channel", "messageId", "postedAt", "views", "reactionsTotal", "text", "url"]
df[cols].to_csv("binance_announcements_30d.csv", index=False)
```

次に、本文のキーワードで投稿を種類分けします。本文のない投稿や反応のない投稿もあるので、欠損値を前提に書きます。

```python
df["postedAt"] = pd.to_datetime(df["postedAt"], utc=True)
text = df["text"].fillna("").str.lower()

categories = {
    "delisting": r"removal|delist|will remove",
    "new listing": r"will list|new trading pairs|will support",
    "maintenance": r"maintenance|upgrade",
    "promotion": r"competition|campaign|rewards?|giveaway",
}
df["category"] = "other"
for name, pattern in categories.items():
    # 先に当たった種類を優先する（上場廃止 > 新規上場 > ...）
    df.loc[df["category"].eq("other") & text.str.contains(pattern), "category"] = name

summary = df.groupby("category").agg(
    posts=("messageId", "count"),
    median_views=("views", "median"),
    median_reactions=("reactionsTotal", "median"),
).sort_values("posts", ascending=False)
print(summary)
```

このキーワードはこのチャンネル向けの出発点にすぎません。数十件読んでから、`other` に落ちた投稿を見て調整してください。

投稿時間帯とリンク先ドメインは、それぞれ 1〜2 行です。

```python
# 投稿時間帯（UTC）
print(df["postedAt"].dt.hour.value_counts().sort_index())

# リンク先ドメインの上位 10
domains = df["links"].explode().dropna().str.extract(r"https?://([^/?]+)")[0]
print(domains.value_counts().head(10))
```

## Step 4: 毎日実行して差分を貯める

定点観測にするには、同じ入力を Apify のスケジュールで毎日実行し、`"postedAfter": "1 day"` にして新しい投稿だけ取ります。実行の間隔と期間は少し重なることがあるので、追記するときは `channel` と `messageId` の組で重複を除きます。

```python
import os

new = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())[cols]
path = "binance_announcements_log.csv"

if os.path.exists(path):
    log = pd.concat([pd.read_csv(path), new])
else:
    log = new

# 同じ投稿は最後に取得した行（閲覧数が新しい）を残す
log = log.drop_duplicates(subset=["channel", "messageId"], keep="last")
log.to_csv(path, index=False)
```

複数のチャンネルを追うなら、`channelInfo` モードも毎日実行しておくと、登録者数の推移が残ります。

## 料金

保存した結果ごとの課金で、**1,000 件あたり 1.00 ドル**です。起動料金や月額料金はありません。写真 10 枚のアルバム付きの投稿も 1 件として数えます。

- 上の 20 件のテスト: 0.02 ドル
- 1 日 10 件ほど投稿するチャンネルの 30 日分（約 300 件）: 約 0.30 ドル
- 50 チャンネルのチャンネル情報（登録者数、説明文）: 0.05 ドル

実行オプションで 1 回あたりの上限金額を設定でき、そこに達すると Actor は停止します。

## 注意点

ほとんどは、Telegram が公開ウェブプレビューに何を出しているかで決まります。

- **公開チャンネルだけです。** 非公開チャンネル、招待リンク（`t.me/+...`）、グループ、ボット、個人アカウントは読めず、ログに警告を出して飛ばします。
- **ウェブプレビューのない公開チャンネルもあります。** オーナーがオフにできるほか、Telegram が一部の制限付きチャンネルを隠しています。Apify のサーバーがある国でブロックされているチャンネルは、存在しないように見えます（プロキシで解決することがあります）。
- **コメントは取れません。** 投稿へのコメントはウェブプレビューに含まれません。
- **閲覧数と反応数は 1,000 を超えると丸められます。** "20.7K" は 20700 になるので、投稿間の小さな差には意味がありません。
- **閲覧数は投稿後も増え続けます。** 筆者のサンプルでは、4 日前の Binance の投稿は最新の投稿の 2 倍以上の閲覧数でした。比べるなら投稿からの経過時間がそろったもの同士にするか、あとで取り直してください。上の追記コードで `keep="last"` にしているのはこのためです。
- **中身がウェブに出ない投稿もあります。** ライブ配信、プレゼント企画、有料メディアは本文が空で、`mediaNote` が付きます。
- **メディアのリンクは期限切れになります。** 保存されるのは写真や動画へのリンクで、ファイルそのものではありません。必要なら早めにダウンロードしてください。
- **search モードはチャンネルとキーワードごとに最大 22 件ほどです。** それ以上欲しいときは、上の例のように投稿を取ってから自分で絞り込みます。
- **古い投稿までさかのぼると時間がかかります。** 新しい順に 1 分あたり約 1,000 件のペースで読みます。
- **個人情報に注意してください。** 投稿者の署名や転送元の名前で個人が特定できることがあります。保存するなら、GDPR や日本の個人情報保護法などに照らして正当な理由があるか確認してください。

入力例はほかにも [Telegram Channel Scraper のストアページ](https://apify.com/pipiagent/telegram-channel-scraper) にあります。記事のとおりに動かないことがあれば、そこの Issues タブから知らせてください。確認します。
