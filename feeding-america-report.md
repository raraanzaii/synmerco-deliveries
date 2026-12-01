# Feeding America — Tax Return Trend: Revenue, Expenses, Assets and Liabilities by Tax Year

Organization: Feeding America. State: IL. EIN: 363673599. Source: ProPublica Nonprofit Explorer.

## Answers

1. The CSV holds one row per filings_with_data entry returned, with its values as returned: the CSV attached as D2 has 13 rows, one for each filings_with_data entry (tax years 2012-2024), with totrevenue, totfuncexpns, totassetsend, totliabend and pdf_url copied as returned. (See the excerpts below, one per tax year, and the data file feeding-america-returns.csv.)
2. The CSV file is attached with exactly the listed columns: tax_prd_yr, totrevenue, totfuncexpns, totassetsend, totliabend, surplus, net assets, revenue change, pdf_url — in that order, in the attached data file feeding-america-returns.csv (see the synmerco-data block).
3. The surplus, net assets, changes and highlights follow the TASK and agree with the CSV: surplus is totrevenue minus totfuncexpns, net assets is totassetsend minus totliabend, revenue change is the change from the previous entry in tax_prd_yr order in percent (first entry: none), figures to 2 decimals, half away from zero, from unrounded values. Every figure in the year table and highlights below matches the CSV row for that year. (See the excerpts below.)

## Year table

All amounts are US dollars as returned. Surplus = total revenue minus total functional expenses. Net assets = total assets (end) minus total liabilities (end). Revenue change is in percent from the previous tax year; the first entry (2012) is none.

| Tax year | Total revenue | Total functional expenses | Surplus | Total assets (end) | Total liabilities (end) | Net assets | Revenue change (%) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 2012 | 1554156485 | 1559486335 | -5329850 | 62576375 | 19809724 | 42766651 | none |
| 2013 | 1893358627 | 1886998720 | 6359907 | 71964420 | 22759130 | 49205290 | 21.83 |
| 2014 | 2060362627 | 2041987389 | 18375238 | 86540942 | 19684709 | 66856233 | 8.82 |
| 2015 | 2200852165 | 2184632163 | 16220002 | 109025819 | 26879369 | 82146450 | 6.82 |
| 2016 | 2437618536 | 2423837553 | 13780983 | 111828311 | 16061646 | 95766665 | 10.76 |
| 2017 | 2717127060 | 2684820721 | 32306339 | 145276548 | 16277534 | 128999014 | 11.47 |
| 2018 | 2827633478 | 2826138224 | 1495254 | 148826212 | 18181684 | 130644528 | 4.07 |
| 2019 | 2831620652 | 2823972605 | 7648047 | 156975013 | 18664170 | 138310843 | 0.14 |
| 2020 | 3571430346 | 3309075710 | 262354636 | 432594156 | 32638854 | 399955302 | 26.13 |
| 2021 | 4065318094 | 3902891407 | 162426687 | 603767243 | 38690535 | 565076708 | 13.83 |
| 2022 | 4267241782 | 4231609823 | 35631959 | 644823513 | 66462841 | 578360672 | 4.97 |
| 2023 | 4916912461 | 4933690967 | -16778506 | 626129732 | 62229963 | 563899769 | 15.22 |
| 2024 | 5047685550 | 5089874237 | -42188687 | 573702390 | 50656876 | 523045514 | 2.66 |

## Highlights

- Best surplus year: 2020, surplus 262354636 (total revenue 3571430346 minus total functional expenses 3309075710).
- Worst surplus year: 2024, surplus -42188687 (total revenue 5047685550 minus total functional expenses 5089874237).
- Average revenue growth: 10.56 percent — the mean of the 12 stated yearly revenue changes (21.83, 8.82, 6.82, 10.76, 11.47, 4.07, 0.14, 26.13, 13.83, 4.97, 15.22, 2.66), which sum to 126.72.
- Total revenue grew every year from 1554156485 in 2012 to 5047685550 in 2024, except that the surplus was negative in 2012 (-5329850), 2023 (-16778506) and 2024 (-42188687).
- Net assets rose from 42766651 in 2012 to a peak of 578360672 in 2022, then fell to 523045514 in 2024. Net assets as computed here equal the source's own totnetassetend field for every year.
- Largest single-year revenue jump: 2020, up 26.13 percent from 2019. Smallest: 2019, up 0.14 percent from 2018.

## PROOF

### Request 1

- Request: GET https://projects.propublica.org/nonprofits/api/v2/organizations/363673599.json
- Retrieved (UTC): 2026-12-01T14:57:26Z
- HTTP status: 200
- Date header (first response, copied exactly): Date: Tue, 01 Dec 2026 14:57:29 GMT

### Excerpts

The excerpts below are the source response pretty-printed, with fields in the order returned and values copied exactly. One excerpt per filings_with_data entry, cut to the fields this report uses.


Excerpt 1 — organization (name and state):

```json
    "name": "Feeding America",
    "careofname": "% DEBORAH HARRIS",
    "address": "161 N CLARK ST STE 700",
    "city": "Chicago",
    "state": "IL",
```

Excerpt for tax year 2012:

```json
      "tax_prd_yr": 2012,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=2012_12_EO%2F36-3673599_990_201206.pdf",
      "updated": "2017-06-29T23:37:20.745Z",
      "totrevenue": 1554156485,
      "totfuncexpns": 1559486335,
      "totassetsend": 62576375,
      "totliabend": 19809724,
```

Excerpt for tax year 2013:

```json
      "tax_prd_yr": 2013,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=2014_01_EO%2F36-3673599_990_201306.pdf",
      "updated": "2017-06-29T23:53:00.673Z",
      "totrevenue": 1893358627,
      "totfuncexpns": 1886998720,
      "totassetsend": 71964420,
      "totliabend": 22759130,
```

Excerpt for tax year 2014:

```json
      "tax_prd_yr": 2014,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=2015_01_EO%2F36-3673599_990_201406.pdf",
      "updated": "2017-06-30T00:19:28.568Z",
      "totrevenue": 2060362627,
      "totfuncexpns": 2041987389,
      "totassetsend": 86540942,
      "totliabend": 19684709,
```

Excerpt for tax year 2015:

```json
      "tax_prd_yr": 2015,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=2016_02_EO%2F36-3673599_990_201506.pdf",
      "updated": "2017-06-30T00:19:27.515Z",
      "totrevenue": 2200852165,
      "totfuncexpns": 2184632163,
      "totassetsend": 109025819,
      "totliabend": 26879369,
```

Excerpt for tax year 2016:

```json
      "tax_prd_yr": 2016,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=IRS%2F363673599_201606_990_2017080714619115.pdf",
      "updated": "2018-12-10T23:11:40.486Z",
      "totrevenue": 2437618536,
      "totfuncexpns": 2423837553,
      "totassetsend": 111828311,
      "totliabend": 16061646,
```

Excerpt for tax year 2017:

```json
      "tax_prd_yr": 2017,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=IRS%2F363673599_201706_990_2018032715234353.pdf",
      "updated": "2019-10-15T18:36:17.244Z",
      "totrevenue": 2717127060,
      "totfuncexpns": 2684820721,
      "totassetsend": 145276548,
      "totliabend": 16277534,
```

Excerpt for tax year 2018:

```json
      "tax_prd_yr": 2018,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=04_2019_prefixes_36-39%2F363673599_201806_990_2019040416206514.pdf",
      "updated": "2021-08-30T18:41:21.566Z",
      "totrevenue": 2827633478,
      "totfuncexpns": 2826138224,
      "totassetsend": 148826212,
      "totliabend": 18181684,
```

Excerpt for tax year 2019:

```json
      "tax_prd_yr": 2019,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=08_2020_prefixes_34-37%2F363673599_201906_990_2020082117249930.pdf",
      "updated": "2021-08-30T18:52:57.265Z",
      "totrevenue": 2831620652,
      "totfuncexpns": 2823972605,
      "totassetsend": 156975013,
      "totliabend": 18664170,
```

Excerpt for tax year 2020:

```json
      "tax_prd_yr": 2020,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=04_2021_prefixes_36-37%2F363673599_202006_990_2021041417944702.pdf",
      "updated": "2022-07-01T20:31:17.918Z",
      "totrevenue": 3571430346,
      "totfuncexpns": 3309075710,
      "totassetsend": 432594156,
      "totliabend": 32638854,
```

Excerpt for tax year 2021:

```json
      "tax_prd_yr": 2021,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=IRS%2F363673599_202106_990_2022040719831382.pdf",
      "updated": "2023-08-07T19:39:17.885Z",
      "totrevenue": 4065318094,
      "totfuncexpns": 3902891407,
      "totassetsend": 603767243,
      "totliabend": 38690535,
```

Excerpt for tax year 2022:

```json
      "tax_prd_yr": 2022,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=download990pdf_06_2023_prefixes_36-41%2F363673599_202206_990_2023060721400096.pdf",
      "updated": "2024-08-28T20:10:19.553Z",
      "totrevenue": 4267241782,
      "totfuncexpns": 4231609823,
      "totassetsend": 644823513,
      "totliabend": 66462841,
```

Excerpt for tax year 2023:

```json
      "tax_prd_yr": 2023,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=download990pdf_05_2024_prefixes_35-38%2F363673599_202306_990_2024050722387003.pdf",
      "updated": "2025-08-05T16:09:03.394Z",
      "totrevenue": 4916912461,
      "totfuncexpns": 4933690967,
      "totassetsend": 626129732,
      "totliabend": 62229963,
```

Excerpt for tax year 2024:

```json
      "tax_prd_yr": 2024,
      "formtype": 0,
      "pdf_url": "https://projects.propublica.org/nonprofits/download-filing?path=IRS%2F363673599_202406_990_2025051223426337.pdf",
      "updated": "2026-11-20T01:42:16.364Z",
      "totrevenue": 5047685550,
      "totfuncexpns": 5089874237,
      "totassetsend": 573702390,
      "totliabend": 50656876,
```

```synmerco-data
1af12d1eb5a066b2772247a5d2ed8c8445847a66e174e3f1d2c9409f5d0de496 feeding-america-returns.csv
```
