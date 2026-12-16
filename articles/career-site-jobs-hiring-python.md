---
title: "データエンジニアを募集している会社はどこか。各社の採用ページ（Greenhouse・Lever・Ashby・Workday）の求人を Python で追う"
emoji: "💼"
type: "tech"
topics: ["python", "pandas", "scraping", "apify", "jobs"]
published: true
---

求人サイトの情報は数日遅れで、転載も多いものです。いまどの会社がその職種を募集しているのかを知りたいなら、いちばん確かなのは各社の採用ページそのものです。採用担当者は伸びているチームを見つけるために、営業は「採用している会社はお金を使う会社」だから、求職者は新しいポジションが広まる前に気づくために、これを見ています。

問題は、採用ページが会社ごとに違うシステムで動いていることです。Greenhouse、Lever、Ashby はそれぞれ公開の求人 API を持っていますが、URL の形も項目名もばらばらです。Workday の採用ページは少しずつしか求人を返さず、1 回の検索で返るのは最大 2,000 件なので、大企業だと何回かに分けて検索する必要があります。30 社を追おうとすると、いくつものクライアントを書いて保守し、それを 1 つの形式にそろえることになります。

この記事では、これらのシステムをまとめて読み、どの求人も同じ列で返す Apify の Actor を使います。

:::message
**開示:** 記事で使う [Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) は筆者が自作・運営している Apify 上の有料ツールです（結果 1,000 件あたり 1.00 ドル）。各採用システムや掲載企業とは無関係の非公式ツールです。できないことも、できることと同じくらいはっきり書くようにしています。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **ある職種を募集している会社を見る:** 気になる会社のリストについて、「data engineer」の求人が各社に何件あるかを数える
- **新規・終了した求人に気づく:** 同じリストを毎日実行して `jobId` を比べる
- **給与を調べる:** 会社が給与を公開していれば `salaryMin` と `salaryMax` に入ります

## Step 1: Apify Console で設定する

[Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) を開いて **Try for free** を押します。入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **Career pages**（`careerPages`） | 1 行に 1 社。`https://jobs.lever.co/spotify` のような求人ボードの URL、`greenhouse:stripe` のような短い ID、または会社自身の採用ページ |
| **Max jobs per company**（`maxJobsPerCompany`） | 1 社あたり、条件に合う求人をこの件数で打ち切ります。日付があるボードでは新しい順 |
| **Max results**（`maxItems`） | 実行全体の上限。既定は `1000` なので、会社が多いときは増やします |
| **Job title contains**（`titleKeywords`） | タイトルにこのどれかを含む求人だけ残す。例: `data engineer`。大文字・小文字は区別しません |
| **Job title does not contain**（`excludeTitleKeywords`） | タイトルにこのどれかを含む求人は除く。例: `manager` |
| **Location contains**（`locations`） | 勤務地か国にこのどれかを含む求人だけ残す。例: `London`、`Germany` |
| **Remote jobs only**（`remoteOnly`） | リモートと明示された求人だけ。ハイブリッドは含みません |
| **Posted within (days)**（`postedWithinDays`） | 直近 N 日に掲載された求人だけ。日付のない求人は除かれます |
| **Department or team contains**（`departments`） | 例: `Engineering`、`Sales` |
| **Include job description**（`includeDescription`） | 既定でオン。オフにすると Workday、SmartRecruiters、BambooHR などの実行がかなり速くなります |
| **Max description length**（`descriptionMaxLength`） | 説明文を切り詰めてデータセットを小さく保ちます |

対応しているのは Greenhouse、Lever、Ashby、Workday、SmartRecruiters、Workable、Recruitee、Personio、Teamtailor、BambooHR、Oracle Taleo、SAP SuccessFactors です。どのシステムかは URL から判別し、ログインもプロキシも不要です。URL は、会社の採用ページから求人一覧まで進んでアドレスバーをコピーすれば取れます。Workday の場合は `https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite` のように、ドメインの後ろの部分まで含めてください。

## Step 2: 実行して書き出す

**Start** を押し、実行が終わったら **Output** タブから JSON、CSV、Excel で書き出します。

今回は、4 種類のシステムを使う 6 社について、データ系と機械学習エンジニアの求人を調べました。

```json
{
  "careerPages": [
    "https://job-boards.greenhouse.io/airbnb",
    "https://boards.greenhouse.io/stripe",
    "https://jobs.lever.co/spotify",
    "https://jobs.ashbyhq.com/openai",
    "https://jobs.ashbyhq.com/notion",
    "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"
  ],
  "titleKeywords": ["data engineer", "analytics engineer", "machine learning engineer"],
  "maxJobsPerCompany": 5,
  "maxItems": 30,
  "includeDescription": false
}
```

約 64 秒で、6 社すべてから 28 件の求人が保存されました（Notion は該当 3 件、ほかの 5 社は上限の 5 件）。そのうち 2 件を、一部の項目を省いて載せます（値はそのままです）。

```json
[
  {
    "company": "OpenAI",
    "companySlug": "openai",
    "ats": "Ashby",
    "jobId": "2796d32a-9f7c-4008-a2c5-50dd53b0f2fe",
    "title": "Data Engineer, Core Experimentation",
    "department": "Applied AI",
    "team": "Applied AI Engineering",
    "location": "Seattle",
    "country": "United States",
    "countryCode": "US",
    "workplaceType": "hybrid",
    "isRemote": false,
    "employmentType": "Full-time",
    "salaryMin": 347000,
    "salaryMax": 385000,
    "salaryCurrency": "USD",
    "salaryPeriod": "year",
    "salaryText": "$347K – $385K • Offers Equity",
    "postedAt": "2026-10-06T20:36:36Z",
    "jobUrl": "https://jobs.ashbyhq.com/openai/2796d32a-9f7c-4008-a2c5-50dd53b0f2fe",
    "careerPageUrl": "https://jobs.ashbyhq.com/openai",
    "scrapedAt": "2026-11-02T13:26:50Z"
  },
  {
    "company": "Spotify",
    "companySlug": "spotify",
    "ats": "Lever",
    "jobId": "05b8d6ee-0773-4255-b8b9-ae73d74a5ee5",
    "title": "Senior Machine Learning Engineer, Personalization",
    "department": "Engineering",
    "team": "Personalization",
    "location": "New York, NY",
    "country": "United States",
    "countryCode": "US",
    "workplaceType": "remote",
    "isRemote": true,
    "employmentType": "Full-time",
    "salaryMin": null,
    "salaryMax": null,
    "postedAt": "2026-10-14T16:28:30Z",
    "jobUrl": "https://jobs.lever.co/spotify/05b8d6ee-0773-4255-b8b9-ae73d74a5ee5",
    "careerPageUrl": "https://jobs.lever.co/spotify",
    "scrapedAt": "2026-11-02T13:26:49Z"
  }
]
```

この小さな実行で気づいた点です。

- **フレーズのすべての単語がタイトルに含まれていればヒットします（順不同）。** 単語は先頭から一致し、よくある語尾の変化も一致とみなすので、`engineer` で「Engineering」もヒットします。そのため `analytics engineer` が Airbnb の「Software Engineer, Analytics Infrastructure」に、`machine learning engineer` が Spotify の「Senior Machine Learning Engineering Manager」にヒットしました。`manager` のような語は **Job title does not contain** で除いてください。
- **Workday は説明文なしだと項目が少なくなります。** NVIDIA の 5 件のうち 4 件は `location` が空で、2 件は `postedAt` が空でした。Workday ではこれらの項目に求人 1 件ごとの追加リクエストが必要なので、必要なら説明文をオンにしてください。
- **部署名は各社の書き方そのままです。** Stripe のインターンは「5112 General University」という部署に入っていました。

## Step 3: Python で募集している会社を見る

公式クライアントと pandas を入れます。

```bash
pip install apify-client pandas
```

会社のリストで Actor を実行します。該当する求人をすべて取るため、`maxJobsPerCompany` は外します。

```python
from pathlib import Path

from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/career-site-jobs-scraper").call(run_input={
    "careerPages": [
        "https://job-boards.greenhouse.io/airbnb",
        "https://boards.greenhouse.io/stripe",
        "https://jobs.lever.co/spotify",
        "https://jobs.ashbyhq.com/openai",
        "https://jobs.ashbyhq.com/notion",
        # ... 残りの会社
    ],
    "titleKeywords": ["data engineer", "analytics engineer"],
    "excludeTitleKeywords": ["manager"],
    "includeDescription": False,
    "maxItems": 5000,
})
items = list(client.dataset(run.default_dataset_id).iterate_items())
df = pd.DataFrame(items)
```

次に 1 社 1 行で、該当する求人数、いちばん新しい掲載日、リモート求人の数、国、公開されている給与の中央値を出します。通貨が混ざらないよう、給与は年額・米ドルのレンジだけで集計します。

```python
df["postedAt"] = pd.to_datetime(df["postedAt"], utc=True)
usd_year = df["salaryCurrency"].eq("USD") & df["salaryPeriod"].eq("year")
df["salaryMid"] = ((df["salaryMin"] + df["salaryMax"]) / 2).where(usd_year)

summary = (
    df.groupby("company")
    .agg(
        open_roles=("jobId", "count"),
        newest_post=("postedAt", "max"),
        remote_roles=("isRemote", lambda s: s.eq(True).sum()),
        countries=("countryCode", lambda s: ", ".join(sorted(s.dropna().unique()))),
        median_salary=("salaryMid", "median"),
    )
    .sort_values("open_roles", ascending=False)
)
print(summary)
```

28 件のサンプルで実行すると、次のように出力されました。件数が 5 で止まっているのは、テスト実行で 1 社 5 件に制限したためです。

```text
         open_roles               newest_post  remote_roles   countries  median_salary
company
Airbnb            5 2026-10-16 16:32:46+00:00             5      BR, US       226000.0
Nvidia            5 2026-10-31 00:00:00+00:00             0          CN            NaN
Spotify           5 2026-10-23 16:53:57+00:00             1  GB, SE, US            NaN
OpenAI            5 2026-11-02 01:05:15+00:00             0          US       292000.0
Stripe            5 2026-10-30 16:19:28+00:00             0      CA, US            NaN
Notion            3 2026-10-28 18:42:47+00:00             0          US            NaN
```

変化を追うには、実行ごとに結果を保存して前回と比べます。`jobId` が一意なのは 1 つの求人ボードの中だけなので、システム名・会社・ID を組み合わせてキーにします。

```python
df["key"] = df["ats"] + ":" + df["companySlug"] + ":" + df["jobId"]

snapshot = Path("jobs_previous.csv")
if snapshot.exists():
    before = pd.read_csv(snapshot)
    new_jobs = df[~df["key"].isin(before["key"])]
    closed = before[~before["key"].isin(df["key"])]
    print(f"{len(new_jobs)} new, {len(closed)} closed since last run")
    print(new_jobs[["company", "title", "location", "jobUrl"]].to_string(index=False))
df.to_csv(snapshot, index=False)
```

これを毎日スケジュール実行すれば、「new」の一覧がそのまま通知になります。条件は毎回同じにしておいてください。条件を変えると、それが求人の新規・終了に見えてしまいます。

## 料金

保存した求人 1 件ごとの課金で、**1,000 件あたり 1.00 ドル**です。起動料金や月額料金はありません。絞り込みは保存の前に行われるので、条件に合わない求人には料金がかかりません。

- 今回の 28 件のテスト: 約 0.03 ドル
- 絞り込んで毎日 100 件保存する場合: 1 回 0.10 ドル、30 日で約 3 ドル
- NVIDIA の全 2,683 件（README のテストで最大のボード）: 2.68 ドル

実行オプションで 1 回あたりの上限金額も設定でき、その金額に達すると Actor は停止します。

## 注意点

- **会社は自分で選びます。** Actor は渡された求人ボードを読むだけで、インターネット上のすべての会社を探すわけではありません。
- **大きなボードは数分かかります。** README によると、NVIDIA の全 2,683 件は説明文なしで約 3 分、説明文ありで約 11 分でした。小さなボードは数秒で終わります。同じ Workday サイトに対して多数の実行を同時に走らせないでください。遅くなります。
- **Lever、BambooHR、Workday では社名を URL から作ります**（`nvidia.wd5.myworkdayjobs.com` から「Nvidia」）。
- **国とリモートかどうかは、文字列から推定することがあります。** 「Remote - Germany」のような表記からで、たいていは正しいものの、いつもではありません。ボード側がフラグを持っている場合は会社の値をそのまま返します。勤務地が「US - Remote」の OpenAI の求人が `hybrid` で返ってきた例もありました。
- **給与は公開されているときだけ取れます。** Greenhouse のレンジには年額か時給かの区別がないため、500 未満のレンジは時給とみなしています。
- **非対応:** iCIMS、Jobvite、Taleo Business Edition、Oracle Recruiting Cloud、独自に作られた採用サイト。

## 関連ツール

追いたい会社がすべて同じシステムなら、同じ出力形式の単体版もあります。[Greenhouse Jobs Scraper](https://apify.com/pipiagent/greenhouse-jobs-scraper)、[Lever Jobs Scraper](https://apify.com/pipiagent/lever-jobs-scraper)、[Ashby Jobs Scraper](https://apify.com/pipiagent/ashby-jobs-scraper)、[Workday Jobs Scraper](https://apify.com/pipiagent/workday-jobs-scraper) です。企業ではなく求人サイトからリモート求人を集めたいなら、Remote OK、We Work Remotely、Jobicy、Working Nomads をまとめる [Remote Jobs Scraper](https://apify.com/pipiagent/remote-jobs-scraper) があります。

自分の会社リストで試すなら、入力フォームとほかの例は [Career Site Jobs Scraper のストアページ](https://apify.com/pipiagent/career-site-jobs-scraper) にあります。求人ボードが認識されない場合は、URL を添えてそこの Issues タブからどうぞ。
