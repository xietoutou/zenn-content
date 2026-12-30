---
title: "国連・NGO の求人を Python で機関・勤務地・グレード別に集計する"
emoji: "🌍"
type: "tech"
topics: ["python", "pandas", "スクレイピング", "apify", "求人"]
published: true
---

国際協力や人道支援の仕事を探したことがあれば、毎朝の手間はご存じだと思います。国連の各機関、赤十字、大手の NGO は、それぞれ自前の採用サイトを持っています。絞り込み条件もグレードの呼び方も、「コンサルタンシー」が何を指すかもサイトごとにばらばらです。10 サイトを毎日見て回るだけでもひと仕事で、それでも「いまナイロビで P-3 のポストはいくつ空いているか」のような単純な問いには答えられません。

Impactpool は、こうした求人を 1 か所に集めた求人サイトです。国連、NGO、開発銀行、EU の機関、財団の求人が載っていて、常時およそ 3,500 件が公開されています。出発点としては便利ですが、あくまでウェブサイトであって表ではありません。

この記事では、Impactpool の公開されている検索ページと求人ページを読み取り、1 求人 1 行で返す Apify の Actor を使います。そのあと数行の pandas で、機関・勤務地・グレード別に求人数を数え、今週締め切りの求人を一覧にし、毎日の新着を追う流れを紹介します。数字はすべて 2026 年 12 月 15 日に実際に 2 回実行した結果です。

:::message
**開示:** 記事で使う [Impactpool Jobs Scraper](https://apify.com/pipiagent/impactpool-jobs-scraper) は筆者が自作・運営している Apify 上の有料ツールです（結果 1,000 件あたり 0.80 ドル）。Impactpool、国連、および掲載されているどの組織とも無関係の非公式ツールで、承認や提携もありません。また、本記事は生成 AI の支援を受けて執筆しています。数値とコードは実際の実行結果をもとにしています。
:::

## 何ができるか

- **自分専用の国連・NGO 求人アラート:** 組織の種類、職種、国、レベルで絞り込み、まだ見ていない求人だけを受け取れます
- **キャリア支援やメールマガジン:** 大学のキャリアセンターや同窓会のネットワークが、開発・人道分野のインターン、コンサルタント、若手向けポストを毎週まとめて配信できます
- **採用動向の調査:** どの機関がどの勤務地で採用しているか、職員ポストと短期契約がそれぞれどれくらいあるかを数えられます

## Step 1: Apify Console で設定する

[Impactpool Jobs Scraper](https://apify.com/pipiagent/impactpool-jobs-scraper) を開いて **Try for free** を押します。入力項目は次のとおりです。

| 項目 | 内容 |
|---|---|
| **Keywords**（`keywords`） | Impactpool の検索ボックスに入れる語。例: `data`、`monitoring and evaluation`。1 行が 1 回の検索です。空にすると、絞り込み条件に合う求人をすべて取ります |
| **Organizations**（`organizations`） | サイトの Organization フィルタにある名前。`UNICEF`、`UNDP`、`World Bank`、`IRC` のような略称で指定できます |
| **Organization type**（`organizationTypes`） | `United Nations`、`Non-Governmental Organizations (NGO)`、`Development Banks`、`European Union`、`Foundation` ほか 6 種類 |
| **Seniority / job type**（`seniority`） | `Internship`、`Consultancy`、`Junior level`、`Mid level`、`Senior level`、`Volunteer` など |
| **Work location (countries)**（`countries`） | サイトのフィルタにある国名。例: `Kenya`、`Switzerland`、`USA`。`Home Based` も指定できます |
| **Job function**（`jobFunctions`） | `Humanitarian Aid and Coordination`、`Monitoring and Evaluation`、`Public Health and Health Service` など 125 分野 |
| **Only remote and home-based jobs**（`remoteOnly`） | 勤務地に Remote か Home Based とある求人だけを残します |
| **Open each job page**（`includeDetails`） | 既定でオン。締め切り、採用区分、言語、学歴要件、求人本文を追加します。一覧だけ速く欲しいときはオフにします |
| **Impactpool links**（`startUrls`） | 任意。求人のリンクや、impactpool.org で条件を設定した検索結果のリンクを貼れます |
| **Max results**（`maxItems`） | 実行全体の上限 |

絞り込みには Impactpool 自身のフィルタを使うので、サイト側で絞り込まれ、課金されるのは条件に合った求人だけです。ログイン、API キー、プロキシは不要です。

## Step 2: 実行して書き出す

この記事では 2 回実行しました。1 回目は、求人ページを開かずに国連の求人一覧だけを速く取るものです。

```json
{
  "organizationTypes": ["United Nations"],
  "includeDetails": false,
  "maxItems": 400
}
```

ログによると Impactpool には国連の求人が 1,634 件ありました。Actor は結果ページを 11 ページ読み、最初の 400 件を約 10 秒で保存しました。結果は新しい順に並ぶので、これは 1,634 件からの無作為抽出ではなく、直近の国連求人 400 件です。

2 回目は、組織の種類を問わず人道支援分野の求人を、求人ページも開いて取ります。

```json
{
  "jobFunctions": ["Humanitarian Aid and Coordination"],
  "maxItems": 100
}
```

この分野の求人は 365 件ありました。新しい 100 件を求人ページ付きで取るのに約 75 秒かかりました。Actor はページを 1 つずつ読むためです。

**Start** を押し、実行が終わったら **Output** タブを開いて JSON、CSV、Excel で書き出します。2 回目の実行から 1 行を載せます（一部の項目を省き、長いテキストは短くしています。値は変えていません）。

```json
{
  "jobId": "1252870",
  "title": "Field Programme Support Officer",
  "organization": "UNRWA - United Nations Relief and Works Agency for Palestinian Refugees",
  "organizationUrl": "https://www.impactpool.org/organizations/40/unrwa-united-nations-relief-and-works-agency-for-palestinian-refugees",
  "location": "Syria",
  "locations": ["Syria"],
  "isRemote": false,
  "grade": "P-4",
  "gradeText": "P-4, International Professional - Internationally recruited position - Mid level",
  "seniority": "Mid level",
  "recruitmentType": "International",
  "languages": ["English"],
  "educationLevel": "Advanced degree (Masters level) or higher",
  "deadline": "2027-01-02",
  "daysLeft": 18,
  "isExpired": false,
  "isNew": false,
  "url": "https://www.impactpool.org/jobs/1252870",
  "summary": "The Field Programme Support Officer at UNRWA will be based in Damascus, Syria, and will report to the Deputy Director of UNRWA Affairs (Programmes) ...",
  "candidateRequirements": [
    "Advanced university degree in relevant fields",
    "At least seven years of relevant experience",
    "Four years of international experience at a senior level",
    "Experience in programme or project management",
    "Fluency in English"
  ],
  "description": "Org. Setting and Reporting\nUNRWA, the largest United Nations operation in the Middle East with over 25,000 staff ...",
  "descriptionLinks": [],
  "detailsScraped": true,
  "scrapedAt": "2026-12-15T02:50:20Z"
}
```

国連の 400 行を見て気づいた点です。

- **締め切り済みの求人も混ざります。** 400 件中 6 件に「Job is closed」の表示があり（`isExpired: true`）、下のコードで除くと 394 件になります。
- **勤務地は求人票の書き方そのままです。** たいていは都市名（`Geneva`、`Nairobi`）ですが、国名のこともあります（上の行の `Syria` は、要約ではダマスカスと書かれています）。79 件は `Remote | Bonn` のように勤務地が複数あり、7 件は勤務地がありませんでした。
- **レベルの表示はよく欠けています。** 394 件中 178 件は `seniority` がありませんでした。`gradeText` は必ず入っているので、グループ分けにはこちらが向いています。
- **グレードの体系は 1 つではありません。** P-3、NO-A、GS-5 のほかに、`CON`、`ICSC-10`、`LICA-5`、`UG - Ungraded`、`Level 2 - Middle`、ただの `Mid` までありました。Step 3 でいくつかのグループにまとめます。

## Step 3: 国連の求人を機関・勤務地・グレード別に数える

```bash
pip install apify-client pandas
```

```python
from apify_client import ApifyClient
import pandas as pd

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("pipiagent/impactpool-jobs-scraper").call(run_input={
    "organizationTypes": ["United Nations"],
    "includeDetails": False,
    "maxItems": 400,
})
un = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())
un = un[un["isExpired"] != True]  # 「Job is closed」と表示された求人を除く
un["org"] = un["organization"].str.split(" - ").str[0]

print(len(un))
print(un["org"].value_counts().head(8))
```

```text
394
org
UNOPS     40
UNHCR     36
UNV       35
IOM       34
UNEP      32
WFP       24
UNESCO    21
FAO       12
```

グループ分けには「 - 」の前の略称で十分です。直近の求人では、UNOPS、UNHCR、UNV（国連ボランティア）、IOM の掲載が多くなっていました。

勤務地はリストで入っているので、先に explode します。

```python
stations = un["locations"].explode().dropna()
print(stations.value_counts().head(10))
print(un["isRemote"].sum())
```

```text
locations
Remote                             56
Geneva                             35
Home Based - May require travel    18
Nairobi                            16
New York City                      15
Beirut                             13
Lima                               12
Cairo                              11
Kinshasa                            9
Bonn                                9
56
```

394 件中 56 件がリモート（`isRemote`）で、どれも `Remote` に加えてもう 1 つの勤務地が書かれていました。`Home Based - May require travel`（18 件）か、ボン（6 件）やベイルート（5 件）のような都市です。つまり都市ごとの件数には在宅でできる求人も一部含まれます。気になるなら `isRemote` で絞ってください。ジュネーブは 35 件で、ナイロビ（16 件）とニューヨーク（15 件）を合わせたより多くなりました。

グレードは、小さな関数で `gradeText` をグループに分けます。最初の 3 つは国連でおなじみの職員区分で、それ以外で契約やコンサルタントを示すものは「Contract」にまとめます。

```python
import re

def grade_family(text):
    t = str(text).upper()
    if re.match(r"(P|D)[-. ]*\d", t):
        return "P/D"        # 国際採用の専門職・幹部職
    if re.match(r"NO-?[A-D]", t):
        return "NO"         # ナショナル・プロフェッショナル・オフィサー
    if re.match(r"GS?[- ]?\d", t):
        return "G"          # 一般職（現地採用）
    if "INTERNSHIP" in t:
        return "Intern"
    if "VOLUNTEER" in t:
        return "Volunteer"
    if re.search(r"CON|LICA|IICA|ICS|PSA|SB-|LSC", t):
        return "Contract"   # コンサルタント・個人契約
    return "Other"

un["family"] = un["gradeText"].apply(grade_family)
print(un["family"].value_counts())

top = un["org"].value_counts().head(7).index
print(pd.crosstab(un["org"], un["family"]).loc[top])
```

```text
family
Contract     151
Other         81
P/D           53
G             39
Intern        35
NO            25
Volunteer     10

family  Contract   G  Intern  NO  Other  P/D  Volunteer
org
UNOPS         39   0       1   0      0    0          0
UNHCR         32   2       1   1      0    0          0
UNV            2   0       4   0     19    0         10
IOM            0  14       0   1     18    1          0
UNEP          14   0      18   0      0    0          0
WFP            3   2       1  13      3    2          0
UNESCO         4   0       0   0     13    4          0
```

筆者がいちばん役に立つと思うのはこの表です。「国連で働く」と聞いて多くの人が思い浮かべる国際採用の職員ポスト、つまり P 職・D 職は、直近の国連求人 394 件中 53 件（13%）だけでした。151 件（38%）は契約やコンサルタントで、このサンプルの UNOPS と UNHCR はほぼすべてが LICA や ICS などの契約でした。UNEP はインターンが中心（32 件中 18 件）、WFP はナショナル・オフィサーのポストが中心（24 件中 13 件）です。

「Other」のグループは、データからはわからないことを正直に示しています。`UG - Ungraded`（18 件、すべて IOM）、`Mid`（14 件）、`Level 2 - Middle`（12 件）、`Junior`（10 件）、`Senior`（9 件）のように、レベルはわかっても契約の種類はわからないグレードです。職員ポストか契約かを数える前に、求人票を読んでください。

## Step 4: 今週締め切りの人道支援の求人

2 回目の実行は求人ページも読んでいるので、締め切り、採用区分、言語が入っています。

```python
run = client.actor("pipiagent/impactpool-jobs-scraper").call(run_input={
    "jobFunctions": ["Humanitarian Aid and Coordination"],
    "maxItems": 100,
})
hum = pd.DataFrame(client.dataset(run.default_dataset_id).iterate_items())
hum = hum[hum["isExpired"] != True]
hum["org"] = hum["organization"].str.split(" - ").str[0]

print(len(hum))
print(hum["org"].value_counts().head(8))
print(hum["recruitmentType"].value_counts(dropna=False))
print(hum["languages"].explode().value_counts().head(5))
```

```text
99
org
UNV      15
UNHCR    15
DRC      12
IOM      11
WFP       8
IFRC      7
ICRC      6
NRC       4

recruitmentType
International                      37
NaN                                24
Both national and international    19
National                           19

languages
English    70
French     26
Spanish    23
Arabic     20
Russian     3
```

1 件は前日に締め切られていたので、99 件になります。この分野は国連機関と NGO が混在していて、デンマーク難民評議会（DRC）、国際赤十字・赤新月社連盟（IFRC）、赤十字国際委員会（ICRC）、ノルウェー難民評議会（NRC）で 99 件中 29 件を占めていました。

国際採用だけの求人は 37 件で、19 件は現地採用、19 件はどちらも可でした。採用区分のない 24 件は主に DRC（11 件）と IFRC（7 件）の求人で、求人ページに記載がありません。英語以外ではフランス語、スペイン語、アラビア語がよく出てきて、それぞれ 26 件、23 件、20 件で求められていました。言語の記載がない求人は 17 件でした。

次に締め切りです。

```python
print(hum["daysLeft"].median())
soon = hum[hum["daysLeft"] <= 7].sort_values("daysLeft")
print(len(soon))
print(soon[["title", "org", "location", "deadline"]].head(8).to_string(index=False))
soon[["title", "org", "location", "deadline", "url"]].to_csv("closing_this_week.csv", index=False)
```

```text
8.0
37
                                                                          title     org       location   deadline
                                                          CIVIL AFFAIRS OFFICER MONUSCO       Kinshasa 2026-12-15
                        Officer, Planning, Monitoring, Evaluation and Reporting    IFRC       Kinshasa 2026-12-15
                                                   Specialist, Health Programme    IFRC          Kabul 2026-12-16
Officer, Planning, Monitoring, Evaluation and Reporting (PMER) - TRC Secondment    IFRC         Ankara 2026-12-16
                                                    Consultant - Field Assitant     IOM      Congo DRC 2026-12-17
                                           Economic Recovery Officer #1 -Diyala     DRC         Diyala 2026-12-17
                                     Administration / Human Resources Assistant    IFRC           Kyiv 2026-12-17
                                                         Country Representative    IFRC Guatemala City 2026-12-17
```

人道支援の求人は募集期間が短めです。締め切りまでの日数の中央値は 8 日で、99 件中 37 件が 1 週間以内（うち 2 件は実行当日）、83 件が 2 週間以内に締め切られます。週に 1 回見るだけだと多くを見逃すので、毎日検索を回す理由になります。

注意が要る締め切りが 2 つありました。GiveDirectly の求人は締め切りが 304 日先（2027-10-15）で、常設の募集のようです。Mercy Corps の求人には締め切りがありませんでした。`daysLeft` は数値なので、`<= 7` のようなフィルタではどちらも除外されます。

## Step 5: 毎日の新着を追う

結果は新しい順に並びます。国連の実行では、Impactpool の「New」ラベルが付いた 96 件は、ちょうど先頭の 96 行でした。なので、普段の 1 日の新着数より少し多めの `maxItems` で毎日実行すれば、新着はすべて拾えます。同じ求人を二度送らないように、見たことのある求人 ID をファイルに残しておきます。

```python
from pathlib import Path

seen_file = Path("seen_impactpool_ids.txt")
seen = set(seen_file.read_text().split()) if seen_file.exists() else set()
new = un[~un["jobId"].isin(seen)]
seen_file.write_text("\n".join(sorted(seen | set(un["jobId"]))))

print(len(new), "not seen before,", un["isNew"].sum(), "with the New label")
new[["org", "title", "location", "grade", "url"]].to_csv("new_today.csv", index=False)
```

```text
394 not seen before, 96 with the New label
```

初回はすべての求人が新着扱いになります。同じデータでもう一度実行すると `0 not seen before` と出ます。2 日目からは、`new_today.csv` に前日以降に出た求人だけが入ります。

Impactpool はログインしていない訪問者には掲載日を表示しないので、新着を知る手がかりは「New」ラベルと自分の既読リストだけです。スクリプトを回したくなければ、Apify で Actor のスケジュールを作り、Google スプレッドシート、Slack、メールの連携をつなぐこともできます。

## 料金

保存した求人 1 件ごとの課金で、**1,000 件あたり 0.80 ドル**です。起動料金や月額料金はなく、求人ページを開いても料金は変わりません。

- 筆者の国連一覧（400 件）: 0.32 ドル
- 筆者の人道支援の実行（詳細付き 100 件）: 0.08 ドル
- サイト上の国連求人すべて（1,634 件）: 約 1.31 ドル
- 国連の新着 100 件を毎日アラート: 1 日 0.08 ドル、30 日で 2.40 ドル

実行オプションで 1 回あたりの上限金額を設定でき、その金額に達すると Actor は停止します。

## 注意点

README に書かれていることと、今回の実行で見たことです。

- **掲載日と応募リンクはありません。** どちらも Impactpool にログインした会員にしか表示されません。求人票には組織自身の採用ページが書かれていることが多く、そのリンクは `descriptionLinks` に入ります（人道支援の 99 件中 38 件に 1 つ以上ありました）。
- **締め切りには求人ページが必要です。** **Open each job page** をオフにすると、`deadline`、`recruitmentType`、`languages`、求人本文は空になります。オンにすると、Actor はおよそ 0.7 秒に 1 ページのペースで読むので、全求人を詳細付きで取るとおよそ 45 分かかります。
- **締め切りが正しくないこともあります。** Impactpool 自身が締め切り日は不正確な場合があると注意書きしていて、常設の募集には遠い将来の仮の日付が入っていることがあります。
- **グレードと勤務地は自由記述です。** 多くの組織から集まったものなので、Step 3 のように自分でグループ分けし、重要な点は求人票で確かめてください。
- **キーワード検索はゆるめです。** Impactpool はキーワードをゆるく照合します。組織の種類、職種、レベル、国のフィルタのほうが正確です。
- **Impactpool に載っているものだけです。** この分野の多くをカバーしていますが、すべての組織やすべての求人ではありません。本当に応募したいポストは、組織自身のサイトも確認してください。

## 関連ツール

研究職も見ているなら、[EURAXESS Jobs Scraper](https://apify.com/pipiagent/euraxess-jobs-scraper) で EU の EURAXESS ポータルから博士課程、ポスドク、研究職の求人を書き出せます。企業の求人なら、[Career Site Jobs Scraper](https://apify.com/pipiagent/career-site-jobs-scraper) で各社の採用サイトを読み取れます。

入力フォームとほかの例は [Impactpool Jobs Scraper のストアページ](https://apify.com/pipiagent/impactpool-jobs-scraper) にあります。記事のとおりに動かないことがあれば、そこの Issues タブから知らせてください。確認します。
