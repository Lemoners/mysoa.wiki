- Current API
p = province
c = confirmed
d = deaths
r = recovered


| API prefix | type | para | return type | description |
| -- | -- | -- | -- | -- |
| GET /api/record/country/name/:name | Record | country English name | [{country, province, updateTime, confirmed, deaths, recovered}] |  |
| GET /api/record/latest | Record | None | [{country, p: {p: {c, d, r}, updateTime, c, d, r}] | |
| GET /api/record/country/all | Record | None | {date: {country: p: {p: {c:c, d:d, r:r}}, c, d, r}} | |
| GET /api/record/province/all | Record | None | {date: {p: {c:c, d:d, r:r}}} | | 
| GET /api/record/time/:time | Record | updateTime, timestamp | [{id, name, updateTime, currentConfirmedCount, suspectedCount, deadCount}] | Ordered by updateTime, descent |
| GET /api/card/:provinceCode | BaiduIndex | provinceCode | [{id, province, date, type, index}] | Ordered by date, ascent |
| GET /api/news/all | News | None | [{id, pubDate, sourceUrl, title, summary}] | Ordered by pubDate, descent |
| GET /api/rumor/all | Rumor | None | [id, crawlTime, title, mainSummary, body, rumorType}] | Ordered by crawlTime, descent |