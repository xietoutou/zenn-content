---
title: "Google Play のレビューを CSV に書き出し、Python で不満を集計する（API キー不要）"
emoji: "📱"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "googleplay", "apify"]
published: true
---

Android アプリを開発・運営していると、競合アプリのレビューは無料で手に入る最も役に立つ調査材料のひとつです。どの機能が足りないのか、どのアップデートで何が壊れたのか、どの値上げで離れたのか。ユーザーはそれを具体的に書いてくれています。問題は、そのレビューを Play ストアから取り出して、表として扱える形にすることです。

Google も開発者にレビューへのアクセス手段を用意していますが、対象は**自分のアプリだけ**です。Play Console では公開中の自分のアプリのレビューが見られ、Google Play Developer API ではレビューの取得や返信ができます。ただし API が返すのは、おおむね直近 1 週間に投稿・編集されたレビューに限られます。どちらも他社のアプリについては何も教えてくれません。

つまり競合調査では、ストアのページを手作業でコピーするか、スクレイパーを自作して保守し続けるか、既製のツールを使うかの 3 択になります。この記事では、API キーなしで Google Play のレビューを JSON / CSV / Excel で取得する Apify の Actor を使い、pandas で星 1 レビューの不満を集計する手順を紹介します。

:::message
**開示:** 記事で使う Actor は筆者が自作・運営している有料ツールです（1,000 件あたり 0.20 ドル）。Google とは無関係の非公式ツールです。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **競合調査:** 競合 3 アプリの最新 1,000 件ずつを取得して、それぞれ何が褒められ、何が叩かれているかを見る
- **要望とバグの洗い出し:** 星 1〜2 に絞ると、操作の流れが壊れている箇所や足りない機能が詳しく書かれています
- **リリースへの反応を追う:** レビューには投稿時のアプリのバージョンが付いているので、バージョンごとに不満をまとめ、リリースで良くなったか悪くなったかを確認できます

## Step 1: Apify Console で実行する

[Google Play Reviews Scraper](https://apify.com/pipiagent/google-play-reviews-scraper) を開いて **Try for free** を押します（Apify アカウントが必要です）。Google アカウント、ログイン、プロキシは不要です。主な入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| `mode` | `reviews`（レビュー）のままにします。ほかに `appDetails`（アプリ詳細）と `search`（キーワード検索）があります |
| `appIds` | Google Play の URL またはアプリ ID。アプリ ID は URL の `id=` 以降で、`https://play.google.com/store/apps/details?id=com.duolingo` なら `com.duolingo`。どちらの形式でも使えます |
| `maxItems` | 実行全体のレビュー件数の上限（既定 100） |
| `maxItemsPerApp` | アプリごとの上限。複数アプリを取るときに、大きなアプリ 1 つで上限を使い切らないようにします |
| `sort` | `newest`（新しい順、定点観測向き）、`mostRelevant`（Google Play が訪問者に見せる関連度順）、`rating`（評価の高い順） |
| `rating` | 星の数で絞り込み。`all`（既定）または `1`〜`5` |
| `language` | 言語コード（例: `en`、`de`、`pt-BR`、`ja`）。既定は `en` |
| `country` | ストアの国コード 2 文字（例: `us`、`gb`、`jp`）。既定は `us` |

**Start** を押し、実行が終わったら **Output** タブから JSON / CSV / Excel でエクスポートできます。

この記事のテストでは、Duolingo の英語・米国ストアの星 1 レビューを新しい順に 20 件取得しました。

```json
{
  "mode": "reviews",
  "appIds": ["https://play.google.com/store/apps/details?id=com.duolingo"],
  "sort": "newest",
  "rating": "1",
  "language": "en",
  "country": "us",
  "maxItems": 20
}
```

約 4 秒で 20 件が保存されました。

日本のストアの日本語レビューを取りたい場合は、`language` と `country` を次のように変えます（入力例です。この記事の実行結果は英語・米国のものです）。

```json
{
  "mode": "reviews",
  "appIds": ["com.duolingo"],
  "sort": "newest",
  "rating": "1",
  "language": "ja",
  "country": "jp",
  "maxItems": 20
}
```

## 出力のサンプル

20 件のうち 2 件です。ユーザー名とアバターのリンクだけ伏せています。

```json
[
  {
    "type": "review",
    "reviewId": "f3eaabac-31ec-4558-ab1d-610077774468",
    "appId": "com.duolingo",
    "appName": "Duolingo: Learn Languages",
    "userName": "(redacted)",
    "userImage": "https://play-lh.googleusercontent.com/...",
    "rating": 1,
    "text": "This app is very frustrating due to the endless screens you have to click through, even when you have a paid subscription. I really wish you could turn off all of these random screens for gems, chests, invites, progress, friend streaks, puzzles, and even more expensive subscriptions. It would be 5 stars if you could choose which features have popups instead of being forced to wade through the endless popups.",
    "thumbsUp": 233,
    "appVersion": "6.102.4",
    "postedAt": "2026-10-26T16:26:11Z",
    "developerReplyText": null,
    "developerReplyAt": null,
    "language": "en",
    "country": "us",
    "url": "https://play.google.com/store/apps/details?id=com.duolingo&reviewId=f3eaabac-31ec-4558-ab1d-610077774468",
    "scrapedAt": "2026-10-27T21:20:27Z"
  },
  {
    "type": "review",
    "reviewId": "4aa247ff-0567-49f5-a2bf-3cf62bb2dd20",
    "appId": "com.duolingo",
    "appName": "Duolingo: Learn Languages",
    "userName": "(redacted)",
    "userImage": "https://play-lh.googleusercontent.com/...",
    "rating": 1,
    "text": "You need to focus on better lessons and fixing all of these bugs! it's so bad! Instead they're pushing usless AI and tying them to higher priced subscriptions. They've lost their way and are actively making it a worse app. Removing a star because your speaking exercises don't even load anymore.",
    "thumbsUp": 0,
    "appVersion": "6.102.4",
    "postedAt": "2026-10-26T19:20:43Z",
    "developerReplyText": null,
    "developerReplyAt": null,
    "language": "en",
    "country": "us",
    "url": "https://play.google.com/store/apps/details?id=com.duolingo&reviewId=4aa247ff-0567-49f5-a2bf-3cf62bb2dd20",
    "scrapedAt": "2026-10-27T21:20:27Z"
  }
]
```

1 件目は、有料プランでも次々に出てくる画面（ジェム、宝箱、招待、フレンドとの連続記録など）をオフにできないことへの不満、2 件目はバグ修正より AI 機能と高額プランを優先していることへの不満です。

`thumbsUp` はほかのユーザーが「役に立った」を押した数で、不満を重要度順に並べるのに使えます。開発者が返信している場合は `developerReplyText` と `developerReplyAt` が入ります。

## Step 2: Python と pandas で不満を集計する

スクリプトで扱う場合は公式の `apify-client` を使います。API トークンは Console の設定画面で確認できます。

```bash
pip install apify-client pandas
```

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/google-play-reviews-scraper").call(run_input={
    "mode": "reviews",
    "appIds": ["com.duolingo"],
    "sort": "newest",
    "rating": "1",
    "language": "en",
    "country": "us",
    "maxItems": 1000,
})

items = list(client.dataset(run.default_dataset_id).iterate_items())
df = pd.DataFrame(items)
df.to_csv("duolingo_1star.csv", index=False)
```

星 1 レビューが何について書かれているかをざっと見ます。キーワードごとに、言及しているレビューの件数と、それらのレビューが集めた「役に立った」の合計を数えます。

```python
keywords = ["subscription", "ads", "bug", "crash", "refund", "streak", "ai"]
text = df["text"].fillna("").str.lower()

summary = pd.DataFrame({
    kw: {
        "reviews": text.str.contains(rf"\b{kw}\b").sum(),
        "helpful_votes": df.loc[text.str.contains(rf"\b{kw}\b"), "thumbsUp"].sum(),
    }
    for kw in keywords
}).T.sort_values("reviews", ascending=False)

print(summary)
```

日本語レビューに使う場合は、正規表現の `\b` を外してください。Python の正規表現では日本語の文字も単語文字として扱われるため、「サブスクが高い」のように単語の間にスペースがない文章では `\bサブスク\b` が一致しません。キーワードも `["課金", "広告", "バグ", "落ちる", "返金"]` のように日本語で書き、`text.str.contains(kw)` で数えます。

リリースへの反応を見るなら、バージョンでまとめます: `df.groupby("appVersion").size()`。ただし `appVersion` が空のレビューもある点に注意してください。

## 料金

保存した件数ぶんだけの従量課金で、**1,000 件あたり 0.20 ドル**です。起動料や月額はありません。

- この記事の 20 件のテスト: 0.004 ドル
- 1 アプリの最新の星 1 レビュー 1,000 件: 0.20 ドル
- 競合 5 アプリ × 2,000 件（10,000 件）: 2.00 ドル

実行オプションで 1 回あたりの上限金額を設定でき、そこに達すると実行は停止します。Apify の無料枠（毎月 5 ドル分）でもかなり試せます。

## 注意点

- **1 回の実行で 1 言語です。** Google Play は指定した言語のレビューを返します。複数言語が必要なら言語ごとに実行してください。この絞り込みは Google 側のもので厳密ではなく、英語指定のテスト 20 件のうち 1 件はフランス語でした。
- **本文のあるレビューだけです。** 多くのユーザーは星だけ付けて何も書きません。そうした評価は取得できないので、レビュー件数はストアに表示される評価数よりかなり少なくなります。
- **`appVersion` が空のことがあります。** テストでは 20 件中 1 件にバージョンがありませんでした。バージョン別の分析は大半のレビューをカバーしますが、全件ではありません。
- **日付は最終編集日時です。** 開発者の返信後にユーザーがレビューを編集すると、返信のほうがレビューより古い日付になることがあります。
- **個人情報を含みます。** 結果には公開されているユーザー名とアバターが含まれます。保存・処理する場合は、GDPR や日本の個人情報保護法などに照らして正当な理由があるか確認するか、これらの列を削除してください。
- **テスト済みの規模。** Apify 上では最大 20,000 件の実行をテストしています。それより大きな実行も動くはずですが、未検証です。

Actor にはほかに、アプリ詳細（評価の内訳、インストール数、価格、バージョン）とキーワード検索の 2 つのモードがあり、レビューを取る前に競合アプリの一覧を作るのに便利です。

不具合や「この項目も欲しい」といった要望は、[Actor のページ](https://apify.com/pipiagent/google-play-reviews-scraper) の Issues タブからどうぞ。
