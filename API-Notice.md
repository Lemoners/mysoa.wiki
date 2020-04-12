- Current API

| API prefix | type | para | return type | description |
| -- | -- | -- | -- | -- |
| GET /api/record/area/:name | Record | province/country English name | [{id, name, updateTime, currentConfirmedCount, suspectedCount, deadCount}] |  |
| GET /api/record/latest | Record | None | [{name, updateTime, currentConfirmedCount, suspectedCount, curedCount, deadCount}] | |
| GET /api/record/all | Record | None | [{id, name, updateTime, currentConfirmedCount, suspectedCount, deadCount}] | Ordered by updateTime, descent |
| GET /api/record/time/:time | Record | updateTime, timestamp | [{id, name, updateTime, currentConfirmedCount, suspectedCount, deadCount}] | Ordered by updateTime, descent |
| GET /api/card/:provinceCode | BaiduIndex | provinceCode | [{id, province, date, type, index}] | Ordered by date, ascent |
| GET /api/news/all | News | None | [{id, pubDate, sourceUrl, title, summary}] | Ordered by pubDate, descent |
| GET /api/rumor/all | Rumor | None | [id, crawlTime, title, mainSummary, body}] | Ordered by crawlTime, descent |