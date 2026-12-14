---
title: "企業サイトの URL 一覧からメール・電話番号・SNS を集めて営業リストを作る（Python）"
emoji: "📇"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "apify", "csv"]
published: true
---

BtoB の営業リスト作りは、たいてい「会社の Web サイトの一覧」から始まります。業界団体の会員名簿、展示会の出展社リスト、地図検索の結果などから会社名と URL は集まった。次に必要なのは連絡手段です。代表メールアドレス、電話番号、できれば LinkedIn や Instagram のアカウントも欲しい。

手作業だと、サイトを 1 つずつ開いてフッターまでスクロールし、「お問い合わせ」ページを探し、ネットショップなら「特定商取引法に基づく表記」、欧州のサイトならインプリント（Impressum）ページも見に行くことになります。自分でスクレイパーを書くのも、最初は簡単そうに見えます。ところが細かい罠が多いのです。単純なメールアドレスの正規表現は `logo@2x.png` のような画像ファイル名まで拾いますし、Cloudflare のメール保護で隠されたアドレスや、`name [at] company [dot] com`、全角の `＠` で書かれたアドレスもあります。電話番号のパターンは注文番号や税番号、日付にも一致してしまいます。

この記事では、こうしたケースを処理して 1 サイト 1 行で結果を返す Apify の Actor を使い、pandas で営業リストに整えるところまでを紹介します。

:::message
**開示:** 記事で使う [Website Contact Scraper](https://apify.com/pipiagent/website-contact-scraper) は筆者が自作・運営している有料ツールです（1,000 サイトあたり 5.00 ドル。課金されるのはメール・電話番号・SNS のいずれかが 1 つ以上見つかったサイトだけです）。できないことも、できることと同じくらいはっきり書くようにしています。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何に使えるか

- **営業リストを作る:** たとえば梱包資材のメーカーが、スペシャルティコーヒーの焙煎所に卸の営業をかける。この記事の例です
- **CRM を補完する:** ドメインしか入っていない企業レコードに、代表メール・電話番号・SNS を追加する
- **リストを掃除する:** サイトが落ちている、ブロックされる、連絡先がまったく載っていない会社を見つける。これらは無料です

## Step 1: Apify Console で設定する

[Website Contact Scraper](https://apify.com/pipiagent/website-contact-scraper) を開いて **Try for free** を押します。入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **Websites**（`websites`） | 必須。URL でも `example.co.jp` のようなドメインだけでも可。スプレッドシートの列をまとめて貼り付けられます |
| **Max pages per website**（`maxPagesPerWebsite`） | 既定は `10`。お問い合わせ、会社概要、特定商取引法の表記、インプリント、チームなどのページから先に開きます。この数を増やしても料金は変わりません |
| **Max link depth**（`maxDepth`） | 既定は `2`。`0` ならトップページだけを読み、いちばん速いです |
| **Country for phone numbers**（`defaultCountry`） | 国番号なしで書かれた電話番号のための国コード（`JP`、`US` など）。空欄ならドメインとページの言語から判定します |
| **Save websites without contacts (free)**（`includeEmptyResults`） | 既定はオン。失敗したサイトや連絡先がなかったサイトも、ステータス付きの無料の行として保存します |
| **Websites in parallel**（`maxConcurrency`） | 既定は `10`。1 つのサイトの中のページは常に順番に読みます |
| **Proxy**（`proxyConfiguration`） | 任意。`blocked` になるサイトが多いときだけ試す価値があります |

ログインや API キーは不要です。

日本の会社のリストなら、`.com` ドメインで `03-xxxx-xxxx` のような国内表記の番号だけを載せているサイトもあるので、`defaultCountry` に `JP` を入れておくと確実です。

```json
{
  "websites": ["example.co.jp", "example.com"],
  "defaultCountry": "JP"
}
```

## Step 2: 実行してエクスポートする

**Start** を押し、終わったら **Output** タブから CSV、Excel、JSON で書き出します。Output タブには **Overview** と **Social profiles** の表もあります。

今回は、米国と欧州の有名なスペシャルティコーヒー焙煎所 12 社のサイトを既定の設定で入れました（以下の実行結果はこの 12 社のものです）。

```json
{
  "websites": [
    "bluebottlecoffee.com", "intelligentsia.com", "stumptowncoffee.com",
    "counterculturecoffee.com", "onyxcoffeelab.com", "vervecoffee.com",
    "lacolombe.com", "squaremilecoffee.com", "origincoffee.co.uk",
    "coffeecollective.dk", "the-barn.de", "timwendelboe.no"
  ]
}
```

約 24 秒で終わり、12 サイトすべてがステータス `ok` でした。1 件を載せます。一部のフィールドを削り、ページの一覧を短くしています（値はそのままです）。

```json
{
  "website": "https://origincoffee.co.uk/",
  "url": "https://www.origincoffee.co.uk/",
  "domain": "origincoffee.co.uk",
  "status": "ok",
  "companyName": "Origin Coffee",
  "primaryEmail": "info@origincoffee.co.uk",
  "primaryPhone": "+441326574337",
  "emails": ["info@origincoffee.co.uk", "wholesale@origincoffee.co.uk", "technical@origincoffee.co.uk"],
  "ownDomainEmails": ["info@origincoffee.co.uk", "wholesale@origincoffee.co.uk", "technical@origincoffee.co.uk"],
  "phones": ["+441326574337"],
  "linkedIn": ["https://www.linkedin.com/company/origin-coffee-roasters"],
  "facebook": ["https://www.facebook.com/origincoffeeroasters"],
  "instagram": ["https://www.instagram.com/origincoffeeroasters"],
  "youtube": ["https://www.youtube.com/channel/UCYrSCAvUq_cJQRAxwW0E02g"],
  "socialCount": 4,
  "language": "en",
  "contactPageUrl": "https://www.origincoffee.co.uk/pages/contact-us",
  "emailsFoundOn": [
    {
      "email": "technical@origincoffee.co.uk",
      "pageUrls": ["https://www.origincoffee.co.uk/pages/wholesale-coffee"]
    }
  ],
  "pagesCrawledCount": 8,
  "error": null,
  "scrapedAt": "2026-11-02T13:28:51Z"
}
```

電話番号はすでに国際表記（E.164）になっていて、`emailsFoundOn` を見ればどのアドレスがどのページにあったかがわかります。文脈を確認したいときに便利です。

12 行を通して見ると、いくつか気づいたことがありました。

- **サイトに載っているアドレス自体に誤字がある。** Onyx Coffee Lab のサポートページには、正しい `info@onyxcoffeelab.com` と並んで `info@onyxcoffelab.com`（e が 1 つ足りない）が載っていました。Counter Culture Coffee も `counterculturecoffe.com` のアドレスを 2 つ載せています。Actor はサイトの表記どおりに保存し、メールボックスの存在確認はしません。後の Python のステップでこれを検出します。
- **`ownDomainEmails` が空になることがある。** Intelligentsia のサイトは `intelligentsia.com` ですが、メールアドレスは `intelligentsiacoffee.com` なので `ownDomainEmails` は空でした。それでも `primaryEmail` には `customersupport@intelligentsiacoffee.com` が選ばれています。
- **チェーン店は電話番号が多い。** Verve Coffee Roasters は 18 件で、ほとんどが各店舗の番号でした。`primaryPhone` は最も多く出てきた番号です。
- **SNS のリンクはサイトがリンクしているものそのまま。** LinkedIn が見つかったのは 12 サイト中 3 サイトだけで、社名と一致しないハンドルの X アカウントにリンクしているサイトも 1 つありました。使う前に確認してください。

## Step 3: Python で営業リストに整える

公式クライアントと pandas を入れます。

```bash
pip install apify-client pandas
```

リストに対して Actor を実行します。たとえば `website` 列を持つ CSV から読み込む場合です。

```python
from difflib import SequenceMatcher

from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")
websites = pd.read_csv("roasters.csv")["website"].dropna().tolist()

run = client.actor("pipiagent/website-contact-scraper").call(run_input={
    "websites": websites,
    "maxPagesPerWebsite": 10,
})
items = list(client.dataset(run.default_dataset_id).iterate_items())
df = pd.DataFrame(items)

print(df["status"].value_counts())   # ok, noContacts, unreachable, blocked
ok = df[df["status"] == "ok"].copy()
```

次に営業に使う列を選びます。卸の営業なら宛先は卸担当の窓口が適切なので、`wholesale` を含むアドレスも探します。あわせて、ドメイン名がサイトのドメインと「ほぼ同じだが完全には一致しない」アドレスに印を付けます。

```python
def pick(emails, word):
    """@ より前に word を含む最初のアドレス（例: 'wholesale'）"""
    return next((e for e in emails if word in e.split("@")[0]), None)

def first(links):
    return links[0] if links else None

def likely_typos(row):
    """ドメイン名がサイトのものとほぼ同じだが一致しないアドレス"""
    site = row["domain"].split(".")[0]
    found = []
    for email in row["emails"]:
        name = email.split("@")[1].split(".")[0]
        if name != site and SequenceMatcher(None, name, site).ratio() > 0.9:
            found.append(email)
    return found

leads = pd.DataFrame({
    "company": ok["companyName"],
    "website": ok["url"],
    "email": ok["primaryEmail"],
    "wholesale_email": ok["emails"].apply(lambda e: pick(e, "wholesale")),
    "phone": ok["primaryPhone"],
    "linkedin": ok["linkedIn"].apply(first),
    "instagram": ok["instagram"].apply(first),
    "check_these": ok.apply(likely_typos, axis=1),
})
leads.to_csv("leads.csv", index=False, encoding="utf-8-sig")  # Excel で文字化けしないよう BOM 付き

print(leads["wholesale_email"].notna().sum(), "of", len(leads), "have a wholesale address")
print(leads.loc[leads["check_these"].str.len() > 0, ["company", "check_these"]].to_string(index=False))
```

12 社の焙煎所での出力は次のとおりです。

```text
5 of 12 have a wholesale address
               company                                                  check_these
       Onyx Coffee Lab                                      [info@onyxcoffelab.com]
Counter Culture Coffee [hr@counterculturecoffe.com, retail@counterculturecoffe.com]
```

誤字チェックはドメインの名前部分だけを比べているので、`lacolombe.com` のサイトにある `lacolombe.net` のアドレスや、`intelligentsiacoffee.com` のように明らかに別のドメインは対象になりません。

日本の会社に送る場合、`pick` の `word` を `sales` や `eigyo` に変えたり、`info` 以外の窓口を優先したりと、業界に合わせて調整してください。

### 送る前に確認しておくこと

会社の連絡先でも、担当者の氏名入りアドレスなどは個人情報にあたります。できるだけ代表アドレスを使ってください。また、日本で広告・宣伝のメールを送る場合は特定電子メール法の対象になり、原則として事前の同意（オプトイン）が必要です。Web サイトでアドレスを公表している法人などは例外になる場合がありますが、「広告メールお断り」のような表示があれば送れませんし、送信者の表示義務もあります。海外の会社に送るなら GDPR や CAN-SPAM 法なども関係します。詳細は所管官庁のガイドラインを確認してください。

## 料金

**連絡先が見つかったサイト 1,000 件あたり 5.00 ドル**（1 サイト 0.005 ドル）です。メール・電話番号・SNS のいずれかが 1 つでも見つかったサイトが課金対象で、つながらなかった・ブロックされた・連絡先がなかったサイトは無料です。読むページ数を増やしても料金は変わりません。起動料や月額はありません。

- 今回の 12 サイトのテスト（全サイトで連絡先あり）: 0.06 ドル
- 500 サイト: 85% で連絡先が見つかるとすると（README にある約 110 社のテストでの割合）約 425 件が課金され、約 2.13 ドル
- 10,000 サイトで同じ割合なら約 42.50 ドル

割合はリストによって変わります。実行オプションで 1 回あたりの上限金額も設定でき、その金額に達すると Actor は停止します。Apify の無料枠（毎月 5 ドル分）でも試せます。

## 注意点

- **自動アクセスをブロックするサイトがある。** README のテストでは約 8% のサイトがボット確認や「access denied」を返しました。これらは `blocked` になり、無料です。
- **JavaScript だけで描画するサイトは結果が少なくなる。** Actor はサーバーが返す HTML を読むだけで、ブラウザは動かしません。そうしたサイトは `noContacts` になり、`error` に説明が入ります。
- **サイト全体ではなく、連絡先がありそうなページを読む。** ブログ記事や深い階層の製品ページにしか載っていないアドレスは漏れることがあります。
- **他社のアドレスが混ざることがある。** たとえばインプリントに書かれた制作会社のアドレスです。`ownDomainEmails` で除外できますが、Intelligentsia の例のようにそこが空の行は確認してください。
- **メールアドレスの存在確認はしない。** サイト上の誤字もそのまま残ります。
- **電話番号は注文番号や税番号を避けるよう慎重に読む。** 国内表記の番号だけを載せている `.com` サイトでは **Country for phone numbers** が必要な場合があります。
- **1 サイト 1 行**で、1 アドレス 1 行ではありません。
- **速度。** README では 1 分あたり 10〜15 サイトを目安にしています。今回の 12 サイトはそれより速く終わりましたが、遅いサイトを含む大きなリストでは時間がかかります。

メールアドレスだけが必要なら、同じ巡回をしてメールが見つかったサイトだけに課金する [Website Email Extractor](https://apify.com/pipiagent/website-email-extractor) もあります。採用中の会社を狙うなら、各社の採用サイトから求人を取得する [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) も使えます。

不具合や「この項目も欲しい」といった要望は、[Actor のページ](https://apify.com/pipiagent/website-contact-scraper) の Issues タブからどうぞ。
