---
title: "SEC EDGAR から米国上場企業の売上・純利益・EPS を pandas に取り込む（Python）"
emoji: "📊"
type: "tech"
topics: ["python", "pandas", "finance", "sec", "apify"]
published: true
---

NVIDIA、AMD、Intel の直近 5 年分の売上高、売上総利益、営業利益、純利益を 1 つの表にしたい。あるいは、ある会社が今年提出した 8-K をすべて、それぞれ何の開示だったかと一緒に一覧にしたい。こうした情報はすべて公開されています。米国企業は SEC に提出し、EDGAR がそれを無料で公開しているからです。

SEC は data.sec.gov で無料の JSON API も提供していて、1 社を 1 回調べるだけならこれで十分です。面倒になるのはその先です。ティッカーから 10 桁の CIK 番号への変換は自分でやる必要があり（ティッカー一覧は別ファイル）、自分を名乗る User-Agent を付け、SEC の上限である毎秒 10 リクエストを守らなければなりません。財務データは 1 社につき 1 つの大きな JSON で、XBRL のタグごとに整理されています。しかも企業は年によって使うタグを変えます。売上高が `Revenues` にある年もあれば、`SalesRevenueNet` や `RevenueFromContractWithCustomerExcludingAssessedTax` にある年もあります。これを 1 年 1 行にまとめるには、それなりのコードが必要です。

この記事では、その作業を済ませてフラットな行で返す Apify の Actor を使います。1 提出書類 1 行、または 1 社 1 期間 1 行で主な数値が列に並ぶ形です。

:::message
**開示:** 記事で使う [SEC EDGAR Scraper](https://apify.com/pipiagent/sec-edgar-scraper) は筆者が自作・運営している有料ツールです（結果 1,000 件あたり 1.00 ドル）。SEC とは無関係の非公式ツールで、返すデータはすべて SEC の公開 API から取得したものです。価値があるのは整形の手間を省く部分で、非公開のデータがあるわけではありません。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **企業を比べる:** 同業他社の売上成長率、売上総利益率、営業利益率を年次または四半期で並べる
- **提出書類を見張る:** 保有銘柄の新しい 8-K を、項目の説明（"Results of Operations and Financial Condition"、"Departure or Appointment of Directors..." など）付きで取得する
- **全提出書類を検索する:** 2001 年以降の全企業を対象にした全文検索。たとえば "going concern" に触れている 10-K や、直近 7 日に提出された S-1 をすべて探す

## Step 1: Apify Console で設定する

[SEC EDGAR Scraper](https://apify.com/pipiagent/sec-edgar-scraper) を開いて **Try for free** を押します。入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **What to scrape**（`mode`） | `filings`（企業の提出書類、既定）、`search`（全文検索または最新の提出書類）、`financials`（損益計算書・貸借対照表・キャッシュフローの数値） |
| **Companies**（`companies`） | ティッカー（`AAPL`）、CIK 番号（`320193`）、または社名（`Microsoft`）。filings と financials で必要 |
| **Form types**（`formTypes`） | 任意。`10-K`、`10-Q`、`8-K`、`4`、`S-1`、`DEF 14A` など |
| **Search words**（`searchQuery`） | 全文検索用。完全一致はダブルクォートで囲みます。空欄なら最新の提出書類を返します |
| **From date / To date**（`dateFrom`、`dateTo`） | `YYYY-MM-DD`。filings と search では提出日、financials では期末日で絞ります |
| **Include amendments**（`includeAmendments`） | 10-K/A などの訂正報告書も残す。既定はオン |
| **Financial periods**（`financialPeriod`） | `annual`（既定）、`quarterly`、`both` |
| **Max results**（`maxItems`） | 既定は 100 |
| **Max results per company**（`maxItemsPerQuery`） | 新しい順に取るので、1 社で上限を使い切らないようにできます |

API キー、ログイン、プロキシは不要です。

## Step 2: 実行してエクスポートする

この記事では、半導体 3 社について financials モードで実行しました。

```json
{
  "mode": "financials",
  "companies": ["NVDA", "AMD", "INTC"],
  "financialPeriod": "annual",
  "maxItemsPerQuery": 5,
  "maxItems": 15
}
```

約 4 秒で終わり、1 社 5 年分、計 15 行が保存されました。NVIDIA の最新年度の行です（いくつかの項目を削っただけで、値はそのままです）。

```json
{
  "type": "financials",
  "companyName": "NVIDIA CORP",
  "cik": "0001045810",
  "tickers": ["NVDA"],
  "period": "CY2025",
  "periodType": "annual",
  "periodStart": "2025-01-27",
  "periodEnd": "2026-01-25",
  "fiscalPeriod": "FY",
  "form": "10-K",
  "filedAt": "2026-02-25",
  "accessionNumber": "0001045810-26-000021",
  "currency": "USD",
  "revenue": 215938000000,
  "costOfRevenue": 62475000000,
  "grossProfit": 153463000000,
  "researchAndDevelopment": 18497000000,
  "operatingIncome": 130387000000,
  "netIncome": 120067000000,
  "epsDiluted": 4.9,
  "operatingCashFlow": 102718000000,
  "capitalExpenditure": null,
  "totalAssets": 206803000000,
  "stockholdersEquity": 157293000000,
  "cashAndEquivalents": 10605000000,
  "longTermDebt": 7469000000
}
```

2 点補足します。まず、`period` は暦年のラベルです。NVIDIA の決算期末は 1 月下旬なので、2026-01-25 に終わる年度は `CY2025` になります。SEC はこの方法で数値をそろえていて、決算期の違う企業を横に並べられるのはこのおかげです。次に、ここでは `capitalExpenditure` が `null` です。Actor は標準的なタグ名を読むので、企業が別のタグで報告している数値は空になります。

生の行にはもう 1 つ気になる点がありました。NVIDIA の希薄化後 EPS は `CY2021` が 3.85、`CY2022` が 0.17 です。CY2021 の数値は 2022 年に提出された 10-K、つまり 2024 年の 1 対 10 の株式分割より前のもので、CY2022 の数値は分割後に提出された書類のものです。1 株あたりの値を年をまたいで比べる前に `filedAt` を確認するか、代わりに `netIncome` で比べてください。

## Step 3: Python から実行する

```bash
pip install apify-client pandas
```

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/sec-edgar-scraper").call(run_input={
    "mode": "financials",
    "companies": ["NVDA", "AMD", "INTC"],
    "financialPeriod": "annual",
    "maxItemsPerQuery": 5,
})
df = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())

df["ticker"] = df["tickers"].str[0]
df = df.sort_values(["ticker", "periodEnd"])
df["grossMargin"] = df["grossProfit"] / df["revenue"]
df["operatingMargin"] = df["operatingIncome"] / df["revenue"]
df["revenueGrowth"] = df.groupby("ticker")["revenue"].pct_change()

# 売上高（10 億ドル単位）を企業ごとに 1 列で
revenue = df.pivot(index="period", columns="ticker", values="revenue") / 1e9
print(revenue.round(1))

latest = df[df["period"] == "CY2025"]
print(latest[["ticker", "periodEnd", "grossMargin", "operatingMargin", "revenueGrowth"]].round(3))
```

筆者のテストデータでは、売上高の表は次のようになりました。

```
ticker   AMD  INTC   NVDA
period
CY2021  16.4  79.0   26.9
CY2022  23.6  63.1   27.0
CY2023  22.7  54.2   60.9
CY2024  25.8  53.1  130.5
CY2025  34.6  52.9  215.9
```

最新年度の売上総利益率は NVIDIA が 0.711、AMD が 0.495、Intel が 0.348 で、売上成長率はそれぞれ 0.655、0.343、-0.005 でした。

提出書類も同じクライアントで取れます。次のコードは 3 社の最新の 8-K を取得し、決算発表（item 2.02）だけを残します。

```python
run = client.actor("pipiagent/sec-edgar-scraper").call(run_input={
    "mode": "filings",
    "companies": ["NVDA", "AMD", "INTC"],
    "formTypes": ["8-K"],
    "maxItemsPerQuery": 20,
})
filings = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())
earnings = filings[filings["items"].apply(lambda items: "2.02" in items)]
print(earnings[["companyName", "filingDate", "documentUrl"]])
```

## 料金

保存した結果の件数ぶんだけの従量課金で、**結果 1,000 件あたり 1.00 ドル**です。提出書類 1 件、検索結果 1 件、財務データ 1 期間がそれぞれ 1 件です。起動料や月額はありません。

- この記事の 15 行のテスト: 0.015 ドル
- 1 社の直近 100 件の提出書類: 0.10 ドル
- 100 社の年次データ 10 年分（約 1,000 行）: 約 1.00 ドル

実行オプションで 1 回あたりの上限金額も設定でき、そこに達すると Actor は停止します。

## 注意点

README の記載と、EDGAR のデータの性質によるものです。

- **財務データは XBRL から取っています。** 米国企業が XBRL で提出するようになったのはおおむね 2009〜2011 年以降です。ファンド、20-F を提出する外国企業、ごく小さな企業の多くは XBRL のデータがほとんどないか、まったくありません。
- **四半期モードでは第 4 四半期が欠けがちです。** 多くの企業は Q4 を年次報告書の中でしか報告しないためです。年次の数値から第 1〜3 四半期を引いて求めてください。
- **企業が標準タグを使っていない数値は空になります。** 上の NVIDIA の `capitalExpenditure` や、銀行の売上総利益がその例です。
- **各数値は、SEC がその期間に対応づけた提出書類から取られます。** それが最新の書類とは限りません。株式分割をまたいで EPS が跳ぶのはこのためで、`fiscalYear` が期間そのものではなく、その書類の年度を示すこともあります（NVIDIA の `CY2024` の行は `fiscalYear: 2026`）。日付には `period`、`periodStart`、`periodEnd` を使ってください。
- **全文検索の対象は 2001 年以降で、1 回の検索で返るのは最大 10,000 件です。** すべて取りたいときは日付や書類の種類で絞ってください。
- **ティッカーのない企業**は CIK 番号で指定する必要があります。
- **リンク先は sec.gov です。** Actor は書類本体はダウンロードしません。

## 関連ツール

提出書類の前後のニュースも見たいなら、キーワードと期間で記事を書き出せる [Google News Scraper](https://apify.com/pipiagent/google-news-scraper) があります。マクロの状況を見るなら、[Kalshi Markets Scraper](https://apify.com/pipiagent/kalshi-markets-scraper) で予測市場のオッズ（たとえば FRB の利下げ・利上げを市場がどの程度見込んでいるか）を書き出せます。

入力フォームとほかの例は [SEC EDGAR Scraper のストアページ](https://apify.com/pipiagent/sec-edgar-scraper) にあります。数値がおかしい、項目が足りないといったことがあれば、そこの Issues タブからどうぞ。
