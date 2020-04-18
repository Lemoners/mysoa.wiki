- Current API

| API prefix | type | para | return type | description |
| -- | -- | -- | -- | -- |
| GET /api/record/country/:name | Record | country English name | [{country, province, updateTime, confirmed, deaths, recovered}] |  |
| GET /api/record/latest | Record | None | [{country, province: {province: {confirmed, deaths, recovered}, updateTime, confirmed, deaths, recovered}] | |
| GET /api/record/all | Record | None | [{country, timeline: {date: {confirmed, deaths, recovered}},province: {province: {date: {confirmed, deaths, recovered}}} }] | |
| GET /api/record/time/:time | Record | updateTime, timestamp | [{id, name, updateTime, currentConfirmedCount, suspectedCount, deadCount}] | Ordered by updateTime, descent |
| GET /api/card/:provinceCode | BaiduIndex | provinceCode | [{id, province, date, type, index}] | Ordered by date, ascent |
| GET /api/news/all | News | None | [{id, pubDate, sourceUrl, title, summary}] | Ordered by pubDate, descent |
| GET /api/rumor/all | Rumor | None | [id, crawlTime, title, mainSummary, body}] | Ordered by crawlTime, descent |