# はじめに
祝！Qiita１５周年:tada:１５周年をお祝いして日本語プログラミング言語タグと各日本語プログラミング言語名タグのこの１５年の記事数といいね数の推移をQiitaAPIで集計してみました。

# 日本語プログラミング言語 この１５年の記事数といいね数の推移グラフ
## 累積記事数の推移

```mermaid
---
config: {"themeVariables":{"xyChart":{"plotColorPalette":"#0072B2, #D55E00, #009E73, #CC79A7, #E69F00, #56B4E9"}}}
---
xychart-beta
    title "タグ別累積記事数"
    x-axis [2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026]
    y-axis "記事数" 0 --> 1002
    line [1, 1, 1, 2, 5, 10, 14, 19, 23, 74, 112, 143, 214, 279, 337, 367]
    line [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 23, 29, 69, 137]
    line [0, 0, 0, 0, 2, 5, 8, 11, 40, 41, 67, 82, 111, 130, 271, 319]
    line [0, 0, 0, 0, 0, 0, 16, 19, 24, 56, 56, 56, 141, 314, 464, 569]
    line [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 3, 3, 3, 37]
    line [0, 0, 0, 0, 0, 0, 0, 0, 1, 11, 23, 27, 199, 402, 751, 1002]
```

### 凡例

記号の色は目安。実際の線の色は色コードを参照。

| 線の色 | タグ名またはタググループ |
|---|---|
|  `#56B4E9`水色 | 日本語プログラミング言語 |
|  `#CC79A7`赤紫 | Mind |
|  `#0072B2`青 | なでしこ |
|  `#009E73`緑 | プロデル |
|  `#D55E00`赤みの橙 | あおい |
|  `#E69F00`黄みの橙 | ドリトル |



## 累積いいね数

縦軸の上限は全系列中の最大値、2,543件。

いいね数は**記事作成年別の、取得時点（2026/12/20）でのいいね数**を累積したものであり、各年末時点のいいね数や、その年に付いたいいね数ではないのでご注意ください。取得時点（2026/12/20）での各記事のいいね数が、各記事の作成年に帰属して集計されているイメージです。

```mermaid
---
config: {"themeVariables":{"xyChart":{"plotColorPalette":"#0072B2, #D55E00, #009E73, #CC79A7, #E69F00, #56B4E9"}}}
---
xychart-beta
    title "タグ別累積いいね数"
    x-axis [2011, 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020, 2021, 2022, 2023, 2024, 2025, 2026]
    y-axis "いいね数" 0 --> 2543
    line [1, 1, 1, 1, 12, 59, 63, 78, 108, 281, 376, 490, 848, 983, 1090, 1144]
    line [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 301, 320, 442, 581]
    line [0, 0, 0, 0, 14, 24, 29, 33, 102, 108, 155, 176, 298, 347, 357, 360]
    line [0, 0, 0, 0, 0, 0, 80, 88, 103, 112, 112, 112, 768, 1211, 1697, 1997]
    line [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 168, 168, 168, 225]
    line [0, 0, 0, 0, 0, 0, 0, 0, 4, 39, 80, 114, 987, 1446, 2031, 2543]
```


### 凡例

記号の色は目安。実際の線の色は色コードを参照。

| 線の色 | タグ名またはタググループ |
|---|---|
|  `#56B4E9`水色 | 日本語プログラミング言語 |
|  `#CC79A7`赤紫 | Mind |
|  `#0072B2`青 | なでしこ |
|  `#D55E00`赤みの橙 | あおい |
|  `#009E73`緑 | プロデル |
|  `#E69F00`黄みの橙 | ドリトル |

## 年次集計の根拠　この１５年の記事数といいね数の年集計表

各セルは「記事数 / いいね数」。出力に年がない場合は `0 / 0` としています。

| 年 | なでしこ | あおい | プロデル | Mind | ドリトル | 日本語プログラミング言語 |
|---|---|---|---|---|---|---|
| 2011 | 1 / 1 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| 2012 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| 2013 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| 2014 | 1 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| 2015 | 3 / 11 | 0 / 0 | 2 / 14 | 0 / 0 | 0 / 0 | 0 / 0 |
| 2016 | 5 / 47 | 0 / 0 | 3 / 10 | 0 / 0 | 0 / 0 | 0 / 0 |
| 2017 | 4 / 4 | 0 / 0 | 3 / 5 | 16 / 80 | 0 / 0 | 0 / 0 |
| 2018 | 5 / 15 | 0 / 0 | 3 / 4 | 3 / 8 | 0 / 0 | 0 / 0 |
| 2019 | 4 / 30 | 0 / 0 | 29 / 69 | 5 / 15 | 0 / 0 | 1 / 4 |
| 2020 | 51 / 173 | 0 / 0 | 1 / 6 | 32 / 9 | 0 / 0 | 10 / 35 |
| 2021 | 38 / 95 | 0 / 0 | 26 / 47 | 0 / 0 | 0 / 0 | 12 / 41 |
| 2022 | 31 / 114 | 0 / 0 | 15 / 21 | 0 / 0 | 0 / 0 | 4 / 34 |
| 2023 | 71 / 358 | 23 / 301 | 29 / 122 | 85 / 656 | 3 / 168 | 172 / 873 |
| 2024 | 65 / 135 | 6 / 19 | 19 / 49 | 173 / 443 | 0 / 0 | 203 / 459 |
| 2025 | 58 / 107 | 40 / 122 | 141 / 10 | 150 / 486 | 0 / 0 | 349 / 585 |
| 2026 | 30 / 54 | 68 / 139 | 48 / 3 | 105 / 300 | 34 / 57 | 251 / 512 |

# 集計用QiitaAPI Powershell
各スクリプトは、集計グループ内で記事IDが重複する記事を一度だけ数えています。異なるグループ間の重複は除外しないため、複数グループのタグを持つ記事はそれぞれのグラフ系列に含まれます。

| 凡例 | 実行するスクリプト | 対象タグ | 両グラフ共通の色 |
|---|---|---|---|
| なでしこ | `nadeshiko.ps` | なでしこ、なでしこ3、なでしこさん、Nadesiko | `#0072B2` |
| あおい | `aoi.ps` | aoi、re_mind | `#D55E00` |
| プロデル | `Produire.ps` | プロデル、Produire | `#009E73` |
| Mind | `mind.ps` | mind | `#CC79A7` |
| ドリトル | `dolittle.ps` | ドリトル | `#E69F00` |
| 日本語プログラミング言語 | `jpl.ps` | 日本語プログラミング言語 | `#56B4E9` |



実際にはなでしこ以外のタググループは、なでしこ用に作成した下記のスクリプトのタグパラメータを入れ替えて実行しています。タグの構成はわたしの知っている範囲となりますので、なでしこさんとかわたしの知らないタグがあってはいっていないのがあったらごめんなさい。

```powershell:nadeshiko.ps
param(
    [string[]]$tag_names = @("なでしこ", "なでしこ3", "なでしこさん", "Nadesiko")
)

# 記事IDを格納する配列を初期化
$articleIds = @()
# 年度別の集計用ハッシュテーブル 
$yearlyStats = @{} 
# 各タグについてループして記事を集計
foreach ($tag_name in $tag_names) {
    # ページネーション設定 
    $page = 1
    $per_page = 100
    do {
        $apiUrl = "https://qiita.com/api/v2/tags/$tag_name/items?page=$page&per_page=$per_page"
        $res = Invoke-RestMethod -Uri $apiUrl -Method Get -ErrorAction Stop
        foreach ($article in $res) {
            if ($articleIds.Contains($article.id)) {
                continue
            } 
            $articleIds += $article.id
            $year = (Get-Date $article.created_at).Year

            if (-not $yearlyStats.ContainsKey($year)) {
                $yearlyStats[$year] = @{
                    ArticleCount = 0
                    TotalLikes   = 0
                }
            }

            $yearlyStats[$year].ArticleCount++
            $yearlyStats[$year].TotalLikes += $article.likes_count
        }
        
        $page++
    } while ($res.Count -eq $per_page)
}
# 年度別の集計結果を表示
foreach ($year in $yearlyStats.Keys | Sort-Object -Descending) {
    $stats = $yearlyStats[$year]
    Write-Output "年度: $year 記事数: $($stats.ArticleCount) 合計いいね数: $($stats.TotalLikes)"
}
```
```powershell:aoi.ps
$collector = [scriptblock]::Create([System.IO.File]::ReadAllText((Join-Path (Get-Location) 'nadeshiko.ps')))
& $collector -tag_names @('aoi', 're_mind')

```
```powershell:Produire.ps
$collector = [scriptblock]::Create([System.IO.File]::ReadAllText((Join-Path (Get-Location) 'nadeshiko.ps')))
& $collector -tag_names @('プロデル', 'Produire')

```
```powershell:mind.ps
$collector = [scriptblock]::Create([System.IO.File]::ReadAllText((Join-Path (Get-Location) 'nadeshiko.ps')))
& $collector -tag_names @('mind')
```
```powershell:dolittle.ps
$collector = [scriptblock]::Create([System.IO.File]::ReadAllText((Join-Path (Get-Location) 'nadeshiko.ps')))
& $collector -tag_names @('ドリトル')
```
```powershell:jpl.ps
$collector = [scriptblock]::Create([System.IO.File]::ReadAllText((Join-Path (Get-Location) 'nadeshiko.ps')))
& $collector -tag_names @('日本語プログラミング言語')
```


# おわりに
いかがでしたでしょうか？この表はなにか日本語プログラミング言語同士の優劣を競うものではなく、今後もQiitaの繁栄とともに日本語プログラミング言語が歩んでいけたらいいなという願いをこめております。
