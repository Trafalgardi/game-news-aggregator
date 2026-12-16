# Диагностика источников

Обновлено: `2026-12-16T06:27:17Z`

Исключено вручную: **5**

## Сводка

- `no_recent_articles`: **26**
- `blocked`: **6**
- `timeout`: **6**
- `no_articles_found`: **5**
- `unknown`: **4**
- `rate_limited`: **1**
- `tls`: **1**

## Проблемные источники

### Appfigures (`appfigures-com`)

- Статус: `warning`
- Категория: `blocked`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `490 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://appfigures.com/
  - `feed-common` → `error` — https://appfigures.com/feed — HTTPError: 403 Client Error: Forbidden for url: https://appfigures.com/feed
  - `feed-common` → `error` — https://appfigures.com/rss — HTTPError: 403 Client Error: Forbidden for url: https://appfigures.com/rss
  - `feed-common` → `error` — https://appfigures.com/rss.xml — HTTPError: 403 Client Error: Forbidden for url: https://appfigures.com/rss.xml
  - `feed-common` → `error` — https://appfigures.com/feed.xml — HTTPError: 403 Client Error: Forbidden for url: https://appfigures.com/feed.xml
  - `feed-common` → `error` — https://appfigures.com/atom.xml — HTTPError: 403 Client Error: Forbidden for url: https://appfigures.com/atom.xml
  - `html-listing` → `empty` — https://appfigures.com/
  - `robots` → `ok` — https://appfigures.com/robots.txt
  - `sitemap` → `error` — https://appfigures.com/sitemap.xml — HTTPError: 403 Client Error: Forbidden for url: https://appfigures.com/sitemap.xml

### Appodeal (`appodeal-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `5775 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `12`

  - `homepage` → `ok` — https://appodeal.com/
  - `feed-common` → `empty` — https://appodeal.com/feed
  - `feed-common` → `empty` — https://appodeal.com/rss
  - `feed-common` → `error` — https://appodeal.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://appodeal.com/rss.xml
  - `feed-common` → `error` — https://appodeal.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://appodeal.com/feed.xml
  - `feed-common` → `error` — https://appodeal.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://appodeal.com/atom.xml
  - `html-listing` → `empty` — https://appodeal.com/
  - `robots` → `ok` — https://appodeal.com/robots.txt
  - `sitemap` → `ok` — https://appodeal.com/sitemap_index.xml
  - `sitemap-child` → `ok` — https://appodeal.com/page-sitemap.xml
  - `sitemap-child` → `ok` — https://appodeal.com/post-sitemap.xml
  - `sitemap-child` → `ok` — https://appodeal.com/case_studies-sitemap.xml

### AppQuantum (`appquantum-com`)

- Статус: `warning`
- Категория: `no_articles_found`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `3243 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://appquantum.com/
  - `feed-common` → `error` — https://appquantum.com/feed — HTTPError: 404 Client Error: Not Found for url: https://appquantum.com/feed
  - `feed-common` → `error` — https://appquantum.com/rss — HTTPError: 404 Client Error: Not Found for url: https://appquantum.com/rss
  - `feed-common` → `error` — https://appquantum.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://appquantum.com/rss.xml
  - `feed-common` → `error` — https://appquantum.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://appquantum.com/feed.xml
  - `feed-common` → `error` — https://appquantum.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://appquantum.com/atom.xml
  - `html-listing` → `empty` — https://appquantum.com/
  - `robots` → `error` — https://appquantum.com/robots.txt — HTTPError: 404 Client Error: Not Found for url: https://appquantum.com/robots.txt
  - `sitemap` → `error` — https://appquantum.com/sitemap.xml — HTTPError: 404 Client Error: Not Found for url: https://appquantum.com/sitemap.xml

### AppQuantum Hybrid Casual (`hybridcasual-appquantum-com`)

- Статус: `warning`
- Категория: `blocked`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1770 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://hybridcasual.appquantum.com/ — HTTPError: 403 Client Error: Forbidden for url: https://hybridcasual.appquantum.com/
  - `feed-common` → `error` — https://hybridcasual.appquantum.com/feed — HTTPError: 403 Client Error: Forbidden for url: https://hybridcasual.appquantum.com/feed
  - `feed-common` → `error` — https://hybridcasual.appquantum.com/rss — HTTPError: 403 Client Error: Forbidden for url: https://hybridcasual.appquantum.com/rss
  - `feed-common` → `error` — https://hybridcasual.appquantum.com/rss.xml — HTTPError: 403 Client Error: Forbidden for url: https://hybridcasual.appquantum.com/rss.xml
  - `feed-common` → `error` — https://hybridcasual.appquantum.com/feed.xml — HTTPError: 403 Client Error: Forbidden for url: https://hybridcasual.appquantum.com/feed.xml
  - `feed-common` → `error` — https://hybridcasual.appquantum.com/atom.xml — HTTPError: 403 Client Error: Forbidden for url: https://hybridcasual.appquantum.com/atom.xml
  - `robots` → `error` — https://hybridcasual.appquantum.com/robots.txt — HTTPError: 403 Client Error: Forbidden for url: https://hybridcasual.appquantum.com/robots.txt
  - `sitemap` → `error` — https://hybridcasual.appquantum.com/sitemap.xml — HTTPError: 403 Client Error: Forbidden for url: https://hybridcasual.appquantum.com/sitemap.xml

### Apptica (`apptica-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `5616 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `11`

  - `homepage` → `ok` — https://apptica.com/
  - `feed-common` → `empty` — https://apptica.com/en/feed
  - `feed-common` → `empty` — https://apptica.com/en/rss
  - `feed-common` → `empty` — https://apptica.com/en/rss.xml
  - `feed-common` → `empty` — https://apptica.com/en/feed.xml
  - `feed-common` → `empty` — https://apptica.com/en/atom.xml
  - `html-listing` → `empty` — https://apptica.com/en/
  - `robots` → `ok` — https://apptica.com/robots.txt
  - `sitemap` → `ok` — https://apptica.com/sitemap.xml
  - `sitemap-child` → `ok` — https://apptica.com/sitemap-0.xml
  - `sitemap-child` → `ok` — https://apptica.com/blog/sitemap.xml

### Azur Games Blog (`azurgames-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed-common`
- Получено кандидатов: `9`
- Принято: `0`
- Причины отбраковки: `{"too_old": 9}`
- Время: `2136 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://azurgames.com/
  - `feed-common` → `ok` — https://azurgames.com/feed

### Business of Apps (`businessofapps-com`)

- Статус: `warning`
- Категория: `blocked`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `365 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://businessofapps.com/ — HTTPError: 403 Client Error: Forbidden for url: https://businessofapps.com/
  - `feed-common` → `error` — https://businessofapps.com/feed — HTTPError: 403 Client Error: Forbidden for url: https://businessofapps.com/feed
  - `feed-common` → `error` — https://businessofapps.com/rss — HTTPError: 403 Client Error: Forbidden for url: https://businessofapps.com/rss
  - `feed-common` → `error` — https://businessofapps.com/rss.xml — HTTPError: 403 Client Error: Forbidden for url: https://businessofapps.com/rss.xml
  - `feed-common` → `error` — https://businessofapps.com/feed.xml — HTTPError: 403 Client Error: Forbidden for url: https://businessofapps.com/feed.xml
  - `feed-common` → `error` — https://businessofapps.com/atom.xml — HTTPError: 403 Client Error: Forbidden for url: https://businessofapps.com/atom.xml
  - `robots` → `error` — https://businessofapps.com/robots.txt — HTTPError: 403 Client Error: Forbidden for url: https://businessofapps.com/robots.txt
  - `sitemap` → `error` — https://businessofapps.com/sitemap.xml — HTTPError: 403 Client Error: Forbidden for url: https://businessofapps.com/sitemap.xml

### citybiz (`citybiz-co`)

- Статус: `warning`
- Категория: `unknown`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1395 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://citybiz.co/ — HTTPError: 415 Client Error: Unsupported Media Type for url: https://citybiz.co/
  - `feed-common` → `error` — https://citybiz.co/feed — HTTPError: 415 Client Error: Unsupported Media Type for url: https://citybiz.co/feed
  - `feed-common` → `error` — https://citybiz.co/rss — HTTPError: 415 Client Error: Unsupported Media Type for url: https://citybiz.co/rss
  - `feed-common` → `error` — https://citybiz.co/rss.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://citybiz.co/rss.xml
  - `feed-common` → `error` — https://citybiz.co/feed.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://citybiz.co/feed.xml
  - `feed-common` → `error` — https://citybiz.co/atom.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://citybiz.co/atom.xml
  - `robots` → `ok` — https://citybiz.co/robots.txt
  - `sitemap` → `error` — https://citybiz.co/sitemap.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://citybiz.co/sitemap.xml

### CrazyLabs (`crazylabs-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `2724 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://crazylabs.com/
  - `feed-common` → `error` — https://www.crazylabs.com/feed — HTTPError: 404 Client Error: Not Found for url: https://www.crazylabs.com/feed
  - `feed-common` → `error` — https://www.crazylabs.com/rss — HTTPError: 404 Client Error: Not Found for url: https://www.crazylabs.com/rss
  - `feed-common` → `error` — https://www.crazylabs.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://www.crazylabs.com/rss.xml
  - `feed-common` → `error` — https://www.crazylabs.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://www.crazylabs.com/feed.xml
  - `feed-common` → `error` — https://www.crazylabs.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://www.crazylabs.com/atom.xml
  - `html-listing` → `empty` — https://www.crazylabs.com/
  - `robots` → `ok` — https://www.crazylabs.com/robots.txt
  - `sitemap` → `ok` — https://www.crazylabs.com/sitemap.xml

### data.ai (`data-ai`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `2468 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `14`

  - `homepage` → `ok` — https://data.ai/
  - `feed-common` → `empty` — https://www.data.ai/account/login/feed
  - `feed-common` → `empty` — https://www.data.ai/account/login/rss
  - `feed-common` → `empty` — https://www.data.ai/account/login/rss.xml
  - `feed-common` → `empty` — https://www.data.ai/account/login/feed.xml
  - `feed-common` → `empty` — https://www.data.ai/account/login/atom.xml
  - `html-listing` → `empty` — https://www.data.ai/account/login/
  - `robots` → `ok` — https://www.data.ai/robots.txt
  - `sitemap` → `error` — https://www.data.ai/mkt/sitemap/index.xml — ParseError: not well-formed (invalid token): line 9, column 381
  - `sitemap` → `ok` — https://www.data.ai/cn/sitemap.xml
  - `sitemap` → `error` — https://www.data.ai/app_sitemap_index.xml — HTTPError: 404 Client Error: Not Found for url: https://www.data.ai/app_sitemap_index.xml
  - `sitemap` → `ok` — https://www.data.ai/sitemap.xml
  - `sitemap-child` → `error` — https://www.data.ai/app_sitemap_index.xml — HTTPError: 404 Client Error: Not Found for url: https://www.data.ai/app_sitemap_index.xml
  - `sitemap-child` → `error` — https://www.data.ai/mkt/sitemap/index.xml — ParseError: not well-formed (invalid token): line 9, column 381

### Ducky (`playducky-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1636 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://playducky.com/
  - `feed-common` → `error` — https://playducky.com/feed — HTTPError: 404 Client Error: Not Found for url: https://playducky.com/feed
  - `feed-common` → `error` — https://playducky.com/rss — HTTPError: 404 Client Error: Not Found for url: https://playducky.com/rss
  - `feed-common` → `error` — https://playducky.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://playducky.com/rss.xml
  - `feed-common` → `error` — https://playducky.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://playducky.com/feed.xml
  - `feed-common` → `error` — https://playducky.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://playducky.com/atom.xml
  - `html-listing` → `empty` — https://playducky.com/
  - `robots` → `ok` — https://playducky.com/robots.txt
  - `sitemap` → `ok` — https://playducky.com/sitemap.xml

### Elite Game Developers (`elitegamedevelopers-substack-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed`
- Получено кандидатов: `20`
- Принято: `0`
- Причины отбраковки: `{"too_old": 20}`
- Время: `555 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://elitegamedevelopers.substack.com/
  - `feed-discovered` → `ok` — https://elitegamedevelopers.substack.com/feed

### GamingonPhone (`gamingonphone-com`)

- Статус: `warning`
- Категория: `blocked`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `322 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://gamingonphone.com/ — HTTPError: 403 Client Error: Forbidden for url: https://gamingonphone.com/
  - `feed-common` → `error` — https://gamingonphone.com/feed — HTTPError: 403 Client Error: Forbidden for url: https://gamingonphone.com/feed
  - `feed-common` → `error` — https://gamingonphone.com/rss — HTTPError: 403 Client Error: Forbidden for url: https://gamingonphone.com/rss
  - `feed-common` → `error` — https://gamingonphone.com/rss.xml — HTTPError: 403 Client Error: Forbidden for url: https://gamingonphone.com/rss.xml
  - `feed-common` → `error` — https://gamingonphone.com/feed.xml — HTTPError: 403 Client Error: Forbidden for url: https://gamingonphone.com/feed.xml
  - `feed-common` → `error` — https://gamingonphone.com/atom.xml — HTTPError: 403 Client Error: Forbidden for url: https://gamingonphone.com/atom.xml
  - `robots` → `error` — https://gamingonphone.com/robots.txt — HTTPError: 403 Client Error: Forbidden for url: https://gamingonphone.com/robots.txt
  - `sitemap` → `error` — https://gamingonphone.com/sitemap.xml — HTTPError: 403 Client Error: Forbidden for url: https://gamingonphone.com/sitemap.xml

### Homa (`homagames-com`)

- Статус: `warning`
- Категория: `no_articles_found`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1122 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://homagames.com/
  - `feed-common` → `error` — https://www.homagames.com/feed — HTTPError: 404 Client Error: Not Found for url: https://www.homagames.com/feed
  - `feed-common` → `error` — https://www.homagames.com/rss — HTTPError: 404 Client Error: Not Found for url: https://www.homagames.com/rss
  - `feed-common` → `error` — https://www.homagames.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://www.homagames.com/rss.xml
  - `feed-common` → `error` — https://www.homagames.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://www.homagames.com/feed.xml
  - `feed-common` → `error` — https://www.homagames.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://www.homagames.com/atom.xml
  - `html-listing` → `empty` — https://www.homagames.com/
  - `robots` → `error` — https://www.homagames.com/robots.txt — HTTPError: 404 Client Error: Not Found for url: https://www.homagames.com/robots.txt
  - `sitemap` → `error` — https://www.homagames.com/sitemap.xml — HTTPError: 404 Client Error: Not Found for url: https://www.homagames.com/sitemap.xml

### How To Market A Game (`howtomarketagame-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed`
- Получено кандидатов: `10`
- Принято: `0`
- Причины отбраковки: `{"too_old": 10}`
- Время: `1272 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://howtomarketagame.com/
  - `feed-discovered` → `ok` — https://howtomarketagame.com/feed/

### ironSource (`is-com`)

- Статус: `warning`
- Категория: `timeout`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `69535 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://is.com/ — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /grow/ (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://is.com/feed — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /grow/ (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://is.com/rss — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /grow/ (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://is.com/rss.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /grow/ (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://is.com/feed.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /grow/ (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://is.com/atom.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /grow/ (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `robots` → `error` — https://is.com/robots.txt — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /grow/ (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `sitemap` → `error` — https://is.com/sitemap.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /grow/ (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))

### Liftoff (`liftoff-io`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed-common`
- Получено кандидатов: `11`
- Принято: `0`
- Причины отбраковки: `{"too_old": 11}`
- Время: `755 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://liftoff.io/
  - `feed-common` → `ok` — https://liftoff.ai/feed

### Liftoff Content (`content-liftoff-io`)

- Статус: `warning`
- Категория: `no_articles_found`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `2492 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://content.liftoff.io/ — HTTPError: 404 Client Error: Not Found for url: https://content.liftoff.io/
  - `feed-common` → `error` — https://content.liftoff.io/feed — HTTPError: 404 Client Error: Not Found for url: https://content.liftoff.io/feed
  - `feed-common` → `error` — https://content.liftoff.io/rss — HTTPError: 404 Client Error: Not Found for url: https://content.liftoff.io/rss
  - `feed-common` → `error` — https://content.liftoff.io/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://content.liftoff.io/rss.xml
  - `feed-common` → `error` — https://content.liftoff.io/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://content.liftoff.io/feed.xml
  - `feed-common` → `error` — https://content.liftoff.io/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://content.liftoff.io/atom.xml
  - `robots` → `ok` — https://content.liftoff.io/robots.txt
  - `sitemap` → `empty` — https://content.liftoff.io/sitemap.xml

### Liquid & Grit (`blog-liquidandgrit-com`)

- Статус: `warning`
- Категория: `blocked`
- Метод: `feed-common`
- Получено кандидатов: `10`
- Принято: `0`
- Причины отбраковки: `{"too_old": 10}`
- Время: `539 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `error` — https://blog.liquidandgrit.com/ — HTTPError: 403 Client Error: Forbidden for url: https://blog.liquidandgrit.com/
  - `feed-common` → `ok` — https://blog.liquidandgrit.com/feed

### Matej Lancaric (`lancaric-me`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `14109 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `15`

  - `homepage` → `ok` — https://lancaric.me/
  - `feed-common` → `empty` — https://lancaric.me/feed
  - `feed-common` → `empty` — https://lancaric.me/rss
  - `feed-common` → `error` — https://lancaric.me/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://lancaric.me/rss.xml
  - `feed-common` → `error` — https://lancaric.me/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://lancaric.me/feed.xml
  - `feed-common` → `error` — https://lancaric.me/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://lancaric.me/atom.xml
  - `html-listing` → `empty` — https://lancaric.me/
  - `robots` → `ok` — https://lancaric.me/robots.txt
  - `sitemap` → `ok` — https://lancaric.me/sitemap_index.xml
  - `sitemap-child` → `ok` — https://lancaric.me/post-sitemap.xml
  - `sitemap-child` → `ok` — https://lancaric.me/category-sitemap.xml
  - `sitemap-child` → `ok` — https://lancaric.me/quill_forms-sitemap.xml
  - `sitemap-child` → `ok` — https://lancaric.me/page-sitemap.xml
  - `sitemap-child` → `ok` — https://lancaric.me/xpro-themer-sitemap.xml
  - `sitemap-child` → `ok` — https://lancaric.me/author-sitemap.xml

### Matej Lancaric Substack (`lancaric-substack-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed`
- Получено кандидатов: `20`
- Принято: `0`
- Причины отбраковки: `{"too_old": 20}`
- Время: `322 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://lancaric.substack.com/
  - `feed-discovered` → `ok` — https://lancaric.substack.com/feed

### Mattel Corporate (`corporate-mattel-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1451 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://corporate.mattel.com/
  - `feed-common` → `error` — https://corporate.mattel.com/feed — HTTPError: 404 Client Error: Not Found for url: https://corporate.mattel.com/feed
  - `feed-common` → `error` — https://corporate.mattel.com/rss — HTTPError: 404 Client Error: Not Found for url: https://corporate.mattel.com/rss
  - `feed-common` → `error` — https://corporate.mattel.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://corporate.mattel.com/rss.xml
  - `feed-common` → `error` — https://corporate.mattel.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://corporate.mattel.com/feed.xml
  - `feed-common` → `error` — https://corporate.mattel.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://corporate.mattel.com/atom.xml
  - `html-listing` → `empty` — https://corporate.mattel.com/
  - `robots` → `ok` — https://corporate.mattel.com/robots.txt
  - `sitemap` → `ok` — https://corporate.mattel.com/sitemap.xml

### Metacore (`metacoregames-com`)

- Статус: `warning`
- Категория: `timeout`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `31902 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://metacoregames.com/
  - `feed-common` → `error` — https://metacoregames.com/feed — ConnectionError: HTTPSConnectionPool(host='metacoregames.com', port=443): Max retries exceeded with url: / (Caused by ReadTimeoutError("HTTPSConnectionPool(host='metacoregames.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://metacoregames.com/rss — ConnectionError: HTTPSConnectionPool(host='metacoregames.com', port=443): Max retries exceeded with url: / (Caused by ReadTimeoutError("HTTPSConnectionPool(host='metacoregames.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://metacoregames.com/rss.xml — ConnectionError: HTTPSConnectionPool(host='metacoregames.com', port=443): Max retries exceeded with url: / (Caused by ReadTimeoutError("HTTPSConnectionPool(host='metacoregames.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `empty` — https://metacoregames.com/feed.xml
  - `feed-common` → `empty` — https://metacoregames.com/atom.xml
  - `html-listing` → `empty` — https://metacoregames.com/
  - `robots` → `ok` — https://metacoregames.com/robots.txt
  - `sitemap` → `ok` — https://metacoregames.com/sitemap.xml

### Mobidictum (`mobidictum-com`)

- Статус: `warning`
- Категория: `unknown`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1853 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://mobidictum.com/ — HTTPError: 415 Client Error: Unsupported Media Type for url: https://mobidictum.com/
  - `feed-common` → `error` — https://mobidictum.com/feed — HTTPError: 415 Client Error: Unsupported Media Type for url: https://mobidictum.com/feed
  - `feed-common` → `error` — https://mobidictum.com/rss — HTTPError: 415 Client Error: Unsupported Media Type for url: https://mobidictum.com/rss
  - `feed-common` → `error` — https://mobidictum.com/rss.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://mobidictum.com/rss.xml
  - `feed-common` → `error` — https://mobidictum.com/feed.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://mobidictum.com/feed.xml
  - `feed-common` → `error` — https://mobidictum.com/atom.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://mobidictum.com/atom.xml
  - `robots` → `ok` — https://mobidictum.com/robots.txt
  - `sitemap` → `error` — https://mobidictum.com/sitemap_index.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://mobidictum.com/sitemap_index.xml

### MobileAction / MAF (`maf-ad`)

- Статус: `warning`
- Категория: `unknown`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1500 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://maf.ad/ — HTTPError: 415 Client Error: Unsupported Media Type for url: https://maf.ad/
  - `feed-common` → `error` — https://maf.ad/feed — HTTPError: 415 Client Error: Unsupported Media Type for url: https://maf.ad/feed
  - `feed-common` → `error` — https://maf.ad/rss — HTTPError: 415 Client Error: Unsupported Media Type for url: https://maf.ad/rss
  - `feed-common` → `error` — https://maf.ad/rss.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://maf.ad/rss.xml
  - `feed-common` → `error` — https://maf.ad/feed.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://maf.ad/feed.xml
  - `feed-common` → `error` — https://maf.ad/atom.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://maf.ad/atom.xml
  - `robots` → `ok` — https://maf.ad/robots.txt
  - `sitemap` → `error` — https://maf.ad/sitemap_index.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://maf.ad/sitemap_index.xml

### Naavik (`naavik-co`)

- Статус: `warning`
- Категория: `unknown`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `2039 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://naavik.co/ — HTTPError: 415 Client Error: Unsupported Media Type for url: https://naavik.co/
  - `feed-common` → `error` — https://naavik.co/feed — HTTPError: 415 Client Error: Unsupported Media Type for url: https://naavik.co/feed
  - `feed-common` → `error` — https://naavik.co/rss — HTTPError: 415 Client Error: Unsupported Media Type for url: https://naavik.co/rss
  - `feed-common` → `error` — https://naavik.co/rss.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://naavik.co/rss.xml
  - `feed-common` → `error` — https://naavik.co/feed.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://naavik.co/feed.xml
  - `feed-common` → `error` — https://naavik.co/atom.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://naavik.co/atom.xml
  - `robots` → `ok` — https://naavik.co/robots.txt
  - `sitemap` → `error` — https://naavik.co/sitemap_index.xml — HTTPError: 415 Client Error: Unsupported Media Type for url: https://naavik.co/sitemap_index.xml

### Playgama (`wiki-playgama-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `sitemap`
- Получено кандидатов: `2`
- Принято: `0`
- Причины отбраковки: `{"too_old": 2}`
- Время: `6138 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `14`

  - `homepage` → `ok` — https://wiki.playgama.com/
  - `feed-common` → `error` — https://wiki.playgama.com/playgama/feed — HTTPError: 404 Client Error: Not Found for url: https://wiki.playgama.com/playgama/feed
  - `feed-common` → `error` — https://wiki.playgama.com/playgama/rss — HTTPError: 404 Client Error: Not Found for url: https://wiki.playgama.com/playgama/rss
  - `feed-common` → `error` — https://wiki.playgama.com/playgama/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://wiki.playgama.com/playgama/rss.xml
  - `feed-common` → `error` — https://wiki.playgama.com/playgama/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://wiki.playgama.com/playgama/feed.xml
  - `feed-common` → `error` — https://wiki.playgama.com/playgama/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://wiki.playgama.com/playgama/atom.xml
  - `html-listing` → `empty` — https://wiki.playgama.com/playgama
  - `robots` → `ok` — https://wiki.playgama.com/robots.txt
  - `sitemap` → `ok` — https://wiki.playgama.com/playgama/sitemap.xml
  - `sitemap-child` → `ok` — https://wiki.playgama.com/playgama/sitemap-pages.xml
  - `sitemap-child` → `ok` — https://wiki.playgama.com/playgama/how-to-fix-issues/sitemap-pages.xml
  - `sitemap-child` → `ok` — https://wiki.playgama.com/playgama/bridge-sdk-v1/sitemap-pages.xml
  - `article-enrich` → `ok` — https://wiki.playgama.com/playgama/mcp/tools
  - `article-enrich` → `ok` — https://wiki.playgama.com/playgama/mcp

### ProGameDev (`progamedev-net`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed`
- Получено кандидатов: `10`
- Принято: `0`
- Причины отбраковки: `{"too_old": 10}`
- Время: `2317 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://progamedev.net/
  - `feed-discovered` → `ok` — https://progamedev.net/feed/

### QubicGames (`qubicgames-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed-common`
- Получено кандидатов: `9`
- Принято: `0`
- Причины отбраковки: `{"too_old": 9}`
- Время: `4781 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://qubicgames.com/
  - `feed-common` → `ok` — https://qubicgames.com/feed

### SayGames (`say-games`)

- Статус: `warning`
- Категория: `no_articles_found`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `710 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://say.games/
  - `feed-common` → `error` — https://say.games/feed — HTTPError: 404 Client Error: Not Found for url: https://say.games/feed
  - `feed-common` → `error` — https://say.games/rss — HTTPError: 404 Client Error: Not Found for url: https://say.games/rss
  - `feed-common` → `error` — https://say.games/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://say.games/rss.xml
  - `feed-common` → `error` — https://say.games/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://say.games/feed.xml
  - `feed-common` → `error` — https://say.games/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://say.games/atom.xml
  - `html-listing` → `empty` — https://say.games/
  - `robots` → `error` — https://say.games/robots.txt — HTTPError: 404 Client Error: Not Found for url: https://say.games/robots.txt
  - `sitemap` → `error` — https://say.games/sitemap.xml — HTTPError: 404 Client Error: Not Found for url: https://say.games/sitemap.xml

### Sensor Tower (`sensortower-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1860 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `15`

  - `homepage` → `ok` — https://sensortower.com/
  - `feed-common` → `error` — https://sensortower.com/feed — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/feed
  - `feed-common` → `error` — https://sensortower.com/rss — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/rss
  - `feed-common` → `error` — https://sensortower.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/rss.xml
  - `feed-common` → `error` — https://sensortower.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/feed.xml
  - `feed-common` → `error` — https://sensortower.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/atom.xml
  - `html-listing` → `empty` — https://sensortower.com/
  - `robots` → `ok` — https://sensortower.com/robots.txt
  - `sitemap` → `ok` — https://sensortower.com/sitemap.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-brand-sitemap.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-1.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-2.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-3.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-4.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-5.xml

### Sensor Tower Resources (`go-sensortower-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `6802 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `15`

  - `homepage` → `ok` — https://go.sensortower.com/
  - `feed-common` → `error` — https://sensortower.com/feed — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/feed
  - `feed-common` → `error` — https://sensortower.com/rss — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/rss
  - `feed-common` → `error` — https://sensortower.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/rss.xml
  - `feed-common` → `error` — https://sensortower.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/feed.xml
  - `feed-common` → `error` — https://sensortower.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://sensortower.com/atom.xml
  - `html-listing` → `empty` — https://sensortower.com/
  - `robots` → `ok` — https://sensortower.com/robots.txt
  - `sitemap` → `ok` — https://sensortower.com/sitemap.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-brand-sitemap.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-1.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-2.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-3.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-4.xml
  - `sitemap-child` → `ok` — https://sensortower.com/en-US-s3-blog-sitemap-5.xml

### Singular (`singular-net`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed-common`
- Получено кандидатов: `10`
- Принято: `0`
- Причины отбраковки: `{"too_old": 10}`
- Время: `2211 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://singular.net/
  - `feed-common` → `ok` — https://www.singular.net/feed

### Supersonic / Unity LevelPlay (`supersonic-com`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed`
- Получено кандидатов: `10`
- Принято: `0`
- Причины отбраковки: `{"too_old": 10}`
- Время: `1159 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://supersonic.com/
  - `feed-discovered` → `ok` — https://supersonic.com/feed/

### TapNation Blog (`tap-nation-io`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `3540 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://tap-nation.io/
  - `feed-common` → `error` — https://tap-nation.io/feed — HTTPError: 404 Client Error: Not Found for url: https://tap-nation.io/feed
  - `feed-common` → `error` — https://tap-nation.io/rss — HTTPError: 404 Client Error: Not Found for url: https://tap-nation.io/rss
  - `feed-common` → `error` — https://tap-nation.io/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://tap-nation.io/rss.xml
  - `feed-common` → `error` — https://tap-nation.io/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://tap-nation.io/feed.xml
  - `feed-common` → `error` — https://tap-nation.io/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://tap-nation.io/atom.xml
  - `html-listing` → `empty` — https://tap-nation.io/
  - `robots` → `ok` — https://tap-nation.io/robots.txt
  - `sitemap` → `ok` — https://www.tap-nation.io/sitemap.xml

### TechBriefly (`techbriefly-com`)

- Статус: `warning`
- Категория: `blocked`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `301 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://techbriefly.com/ — HTTPError: 403 Client Error: Forbidden for url: https://techbriefly.com/
  - `feed-common` → `error` — https://techbriefly.com/feed — HTTPError: 403 Client Error: Forbidden for url: https://techbriefly.com/feed
  - `feed-common` → `error` — https://techbriefly.com/rss — HTTPError: 403 Client Error: Forbidden for url: https://techbriefly.com/rss
  - `feed-common` → `error` — https://techbriefly.com/rss.xml — HTTPError: 403 Client Error: Forbidden for url: https://techbriefly.com/rss.xml
  - `feed-common` → `error` — https://techbriefly.com/feed.xml — HTTPError: 403 Client Error: Forbidden for url: https://techbriefly.com/feed.xml
  - `feed-common` → `error` — https://techbriefly.com/atom.xml — HTTPError: 403 Client Error: Forbidden for url: https://techbriefly.com/atom.xml
  - `robots` → `error` — https://techbriefly.com/robots.txt — HTTPError: 403 Client Error: Forbidden for url: https://techbriefly.com/robots.txt
  - `sitemap` → `error` — https://techbriefly.com/sitemap.xml — HTTPError: 403 Client Error: Forbidden for url: https://techbriefly.com/sitemap.xml

### Tenjin (`tenjin-com`)

- Статус: `warning`
- Категория: `timeout`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `64115 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://tenjin.com/ — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: / (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fc84d0a0>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://tenjin.com/feed — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /feed (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53f3056690>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://tenjin.com/rss — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /rss (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fe1a3980>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://tenjin.com/rss.xml — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /rss.xml (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fe84b6e0>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://tenjin.com/feed.xml — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /feed.xml (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fee91700>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://tenjin.com/atom.xml — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /atom.xml (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fdc52300>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `robots` → `error` — https://tenjin.com/robots.txt — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /robots.txt (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fee5e060>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `sitemap` → `error` — https://tenjin.com/sitemap.xml — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /sitemap.xml (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fef3b440>, 'Connection to tenjin.com timed out. (connect timeout=8)'))

### Tenjin Blog (`blog-tenjin-com`)

- Статус: `warning`
- Категория: `timeout`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `67648 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://blog.tenjin.com/ — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /blog/ (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53f353dfa0>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://blog.tenjin.com/feed — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /blog/feed (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53f3d84bc0>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://blog.tenjin.com/rss — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /blog/rss (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fea72f00>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://blog.tenjin.com/rss.xml — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /blog/rss.xml (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fe8eacc0>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://blog.tenjin.com/feed.xml — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /blog/feed.xml (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fe3e4bf0>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `feed-common` → `error` — https://blog.tenjin.com/atom.xml — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /blog/atom.xml (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fe8ebd40>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `robots` → `error` — https://blog.tenjin.com/robots.txt — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /blog/robots.txt (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fe8ebcb0>, 'Connection to tenjin.com timed out. (connect timeout=8)'))
  - `sitemap` → `error` — https://blog.tenjin.com/sitemap.xml — ConnectTimeout: HTTPSConnectionPool(host='tenjin.com', port=443): Max retries exceeded with url: /blog/sitemap.xml (Caused by ConnectTimeoutError(<HTTPSConnection(host='tenjin.com', port=443) at 0x7b53fef39550>, 'Connection to tenjin.com timed out. (connect timeout=8)'))

### Tenjin Resources (`resources-tenjin-com`)

- Статус: `warning`
- Категория: `no_articles_found`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1747 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://resources.tenjin.com/ — HTTPError: 404 Client Error: Not Found for url: https://resources.tenjin.com/
  - `feed-common` → `error` — https://resources.tenjin.com/feed — HTTPError: 404 Client Error: Not Found for url: https://resources.tenjin.com/feed
  - `feed-common` → `error` — https://resources.tenjin.com/rss — HTTPError: 404 Client Error: Not Found for url: https://resources.tenjin.com/rss
  - `feed-common` → `error` — https://resources.tenjin.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://resources.tenjin.com/rss.xml
  - `feed-common` → `error` — https://resources.tenjin.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://resources.tenjin.com/feed.xml
  - `feed-common` → `error` — https://resources.tenjin.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://resources.tenjin.com/atom.xml
  - `robots` → `ok` — https://resources.tenjin.com/robots.txt
  - `sitemap` → `empty` — https://resources.tenjin.com/sitemap.xml

### Torick (`torick-ru`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed`
- Получено кандидатов: `20`
- Принято: `0`
- Причины отбраковки: `{"too_old": 20}`
- Время: `1662 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://torick.ru/
  - `feed-discovered` → `ok` — https://torick.ru/feed/

### Udonis Blog (`blog-udonis-co`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `feed`
- Получено кандидатов: `40`
- Принято: `0`
- Причины отбраковки: `{"too_old": 40}`
- Время: `2301 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `2`

  - `homepage` → `ok` — https://blog.udonis.co/
  - `feed-discovered` → `ok` — https://www.blog.udonis.co/rss.xml

### Unity (`unity-com`)

- Статус: `warning`
- Категория: `timeout`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `64538 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://unity.com/ — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: / (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://unity.com/feed — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /feed (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://unity.com/rss — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /rss (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://unity.com/rss.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /rss.xml (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://unity.com/feed.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /feed.xml (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://unity.com/atom.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /atom.xml (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `robots` → `error` — https://unity.com/robots.txt — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /robots.txt (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `sitemap` → `error` — https://unity.com/sitemap.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /sitemap.xml (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))

### Unity Blog (`blog-unity-com`)

- Статус: `warning`
- Категория: `timeout`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `64760 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://blog.unity.com/ — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /blog/ (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://blog.unity.com/feed — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /blog/feed (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://blog.unity.com/rss — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /blog/rss (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://blog.unity.com/rss.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /blog/rss.xml (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://blog.unity.com/feed.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /blog/feed.xml (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `feed-common` → `error` — https://blog.unity.com/atom.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /blog/atom.xml (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `robots` → `error` — https://blog.unity.com/robots.txt — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /blog/robots.txt (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))
  - `sitemap` → `error` — https://blog.unity.com/sitemap.xml — ConnectionError: HTTPSConnectionPool(host='unity.com', port=443): Max retries exceeded with url: /blog/sitemap.xml (Caused by ReadTimeoutError("HTTPSConnectionPool(host='unity.com', port=443): Read timed out. (read timeout=8)"))

### VentureBeat (`venturebeat-com`)

- Статус: `warning`
- Категория: `rate_limited`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `290 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `error` — https://venturebeat.com/ — HTTPError: 429 Client Error: Too Many Requests for url: https://venturebeat.com/
  - `feed-common` → `error` — https://venturebeat.com/feed — HTTPError: 429 Client Error: Too Many Requests for url: https://venturebeat.com/feed
  - `feed-common` → `error` — https://venturebeat.com/rss — HTTPError: 429 Client Error: Too Many Requests for url: https://venturebeat.com/rss
  - `feed-common` → `error` — https://venturebeat.com/rss.xml — HTTPError: 429 Client Error: Too Many Requests for url: https://venturebeat.com/rss.xml
  - `feed-common` → `error` — https://venturebeat.com/feed.xml — HTTPError: 429 Client Error: Too Many Requests for url: https://venturebeat.com/feed.xml
  - `feed-common` → `error` — https://venturebeat.com/atom.xml — HTTPError: 429 Client Error: Too Many Requests for url: https://venturebeat.com/atom.xml
  - `robots` → `ok` — https://venturebeat.com/robots.txt
  - `sitemap` → `error` — https://venturebeat.com/sitemap.xml — HTTPError: 429 Client Error: Too Many Requests for url: https://venturebeat.com/sitemap.xml
  - `sitemap` → `error` — https://venturebeat.com/news-sitemap.xml — HTTPError: 429 Client Error: Too Many Requests for url: https://venturebeat.com/news-sitemap.xml

### VK Play Медиа (`vkplay-ru`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `7905 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `21`

  - `homepage` → `ok` — https://vkplay.ru/
  - `feed-common` → `empty` — https://vkplay.ru/feed
  - `feed-common` → `empty` — https://vkplay.ru/rss
  - `feed-common` → `empty` — https://vkplay.ru/rss.xml
  - `feed-common` → `empty` — https://vkplay.ru/feed.xml
  - `feed-common` → `empty` — https://vkplay.ru/atom.xml
  - `html-listing` → `empty` — https://vkplay.ru/
  - `robots` → `ok` — https://vkplay.ru/robots.txt
  - `sitemap` → `ok` — https://vkplay.ru/sitemap.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.0.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.1.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.extra.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.tags.xml
  - `sitemap` → `ok` — https://vkplay.ru/sitemap/sitemap.static.xml
  - `sitemap` → `ok` — https://vkplay.ru/sitemap/sitemap.media.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.news.0.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.news.1.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.news.2.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.news.latest.0.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.googlenews.news.xml
  - `sitemap-child` → `ok` — https://vkplay.ru/sitemap/sitemap.googlenews.feat.xml

### Voodoo (`voodoo-io`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `189 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://voodoo.io/
  - `feed-common` → `error` — https://voodoo.io/feed — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/feed
  - `feed-common` → `error` — https://voodoo.io/rss — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/rss
  - `feed-common` → `error` — https://voodoo.io/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/rss.xml
  - `feed-common` → `error` — https://voodoo.io/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/feed.xml
  - `feed-common` → `error` — https://voodoo.io/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/atom.xml
  - `html-listing` → `empty` — https://voodoo.io/
  - `robots` → `ok` — https://voodoo.io/robots.txt
  - `sitemap` → `ok` — https://voodoo.io/sitemap.xml

### Voodoo Blog (`blog-voodoo-io`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `473 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://blog.voodoo.io/
  - `feed-common` → `error` — https://voodoo.io/news/feed — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/news/feed
  - `feed-common` → `error` — https://voodoo.io/news/rss — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/news/rss
  - `feed-common` → `error` — https://voodoo.io/news/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/news/rss.xml
  - `feed-common` → `error` — https://voodoo.io/news/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/news/feed.xml
  - `feed-common` → `error` — https://voodoo.io/news/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://voodoo.io/news/atom.xml
  - `html-listing` → `empty` — https://voodoo.io/news
  - `robots` → `ok` — https://voodoo.io/robots.txt
  - `sitemap` → `ok` — https://voodoo.io/sitemap.xml

### Xsolla RU (`xsolla-ru`)

- Статус: `warning`
- Категория: `no_recent_articles`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `1669 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `9`

  - `homepage` → `ok` — https://xsolla.ru/
  - `feed-common` → `error` — https://ru.xsolla.com/feed — HTTPError: 404 Client Error: Not Found for url: https://ru.xsolla.com/feed
  - `feed-common` → `error` — https://ru.xsolla.com/rss — HTTPError: 404 Client Error: Not Found for url: https://ru.xsolla.com/rss
  - `feed-common` → `error` — https://ru.xsolla.com/rss.xml — HTTPError: 404 Client Error: Not Found for url: https://ru.xsolla.com/rss.xml
  - `feed-common` → `error` — https://ru.xsolla.com/feed.xml — HTTPError: 404 Client Error: Not Found for url: https://ru.xsolla.com/feed.xml
  - `feed-common` → `error` — https://ru.xsolla.com/atom.xml — HTTPError: 404 Client Error: Not Found for url: https://ru.xsolla.com/atom.xml
  - `html-listing` → `empty` — https://ru.xsolla.com/
  - `robots` → `ok` — https://ru.xsolla.com/robots.txt
  - `sitemap` → `ok` — https://ru.xsolla.com/sitemap.xml

### Бизнес-секреты (`secrets-tbank-ru`)

- Статус: `warning`
- Категория: `tls`
- Метод: `none`
- Получено кандидатов: `0`
- Принято: `0`
- Причины отбраковки: `{}`
- Время: `798 ms`
- Ошибка: `No accepted recent dated articles`
- Попыток: `8`

  - `homepage` → `error` — https://secrets.tbank.ru/ — SSLError: HTTPSConnectionPool(host='secrets.tbank.ru', port=443): Max retries exceeded with url: / (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1011)')))
  - `feed-common` → `error` — https://secrets.tbank.ru/feed — SSLError: HTTPSConnectionPool(host='secrets.tbank.ru', port=443): Max retries exceeded with url: /feed (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1011)')))
  - `feed-common` → `error` — https://secrets.tbank.ru/rss — SSLError: HTTPSConnectionPool(host='secrets.tbank.ru', port=443): Max retries exceeded with url: /rss (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1011)')))
  - `feed-common` → `error` — https://secrets.tbank.ru/rss.xml — SSLError: HTTPSConnectionPool(host='secrets.tbank.ru', port=443): Max retries exceeded with url: /rss.xml (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1011)')))
  - `feed-common` → `error` — https://secrets.tbank.ru/feed.xml — SSLError: HTTPSConnectionPool(host='secrets.tbank.ru', port=443): Max retries exceeded with url: /feed.xml (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1011)')))
  - `feed-common` → `error` — https://secrets.tbank.ru/atom.xml — SSLError: HTTPSConnectionPool(host='secrets.tbank.ru', port=443): Max retries exceeded with url: /atom.xml (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1011)')))
  - `robots` → `error` — https://secrets.tbank.ru/robots.txt — SSLError: HTTPSConnectionPool(host='secrets.tbank.ru', port=443): Max retries exceeded with url: /robots.txt (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1011)')))
  - `sitemap` → `error` — https://secrets.tbank.ru/sitemap.xml — SSLError: HTTPSConnectionPool(host='secrets.tbank.ru', port=443): Max retries exceeded with url: /sitemap.xml (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate in certificate chain (_ssl.c:1011)')))
