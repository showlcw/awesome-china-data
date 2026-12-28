# Awesome China Data [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **public data sources about China**: official statistics, markets, e-commerce, social media, culture and the environment. For each source: what it contains, whether you need an account, and how to get the data in a usable form.

Most Chinese sources are in Chinese only, change without notice, and behave differently inside and outside mainland China. This list notes those quirks so you don't have to rediscover them.

> **Legend:** 🆓 free and public · 🔑 needs an account · 🧰 ready-made export tool available · 🌏 behaves differently from outside mainland China

## Contents

- [Official statistics and macroeconomics](#official-statistics-and-macroeconomics)
- [Prices and markets](#prices-and-markets)
- [Trade, shipping and energy](#trade-shipping-and-energy)
- [E-commerce and sourcing](#e-commerce-and-sourcing)
- [Social media and trends](#social-media-and-trends)
- [Consumer voice](#consumer-voice)
- [Cars](#cars)
- [Film, TV and music](#film-tv-and-music)
- [Environment](#environment)
- [Guides and tips](#guides-and-tips)
- [What isn't publicly accessible](#what-isnt-publicly-accessible)

## Official statistics and macroeconomics

- [National Bureau of Statistics database (国家数据)](https://data.stats.gov.cn/) 🆓 🧰: 3,300+ tables of national, provincial and city data (GDP, CPI/PPI by category, industry, retail, investment, population, wages), monthly to annual, often going back decades. Has an English version. Downloads need an account; queries don't. Tip: price tables state their base in the name, e.g. `(上年同月=100)` = same month last year is 100. [Guide](https://china-data-guide.sheetsnap.workers.dev/guides/china-official-statistics-english) · [Export tool](https://apify.com/sinodata/china-statistics-database)
- [NBS monthly releases (统计数据发布)](https://www.stats.gov.cn/sj/zxfb/) 🆓 🧰: the CPI, PPI and PMI press releases with every component. Ready-made CSV since 2021 with English names on [Hugging Face](https://huggingface.co/datasets/showlcw/china-cpi-ppi-pmi) and [Kaggle](https://www.kaggle.com/datasets/showlcw/china-cpi-ppi-and-pmi-monthly-english). [Export tool](https://apify.com/sinodata/china-cpi-ppi-pmi)
- [70-city new and second-hand home price index](https://www.stats.gov.cn/sj/zxfb/) 🆓 🧰: monthly, month-on-month and year-on-year. Ready-made CSV since 2021 with English city names on [Hugging Face](https://huggingface.co/datasets/showlcw/china-70-city-home-prices) and [Kaggle](https://www.kaggle.com/datasets/showlcw/china-70-city-home-price-index-english). [Export tool](https://apify.com/sinodata/china-house-price-index)

## Prices and markets

- [CFETS / China Money (中国货币网)](https://www.chinamoney.com.cn/) 🆓 🧰: the official CNY central parity (fixing), Shibor, LPR and 75 bond yield curves. Curve history is limited to about one month. [Rates tool](https://apify.com/sinodata/china-cny-rates) · [Yield curves tool](https://apify.com/sinodata/china-bond-yields)
- [Shanghai Gold Exchange (上海黄金交易所)](https://www.sge.com.cn/) 🆓 🧰: Shanghai Gold and Silver Benchmark fixings since 2016/2019 and daily quotes for Au(T+D), Au99.99 and more. [Export tool](https://apify.com/sinodata/shanghai-gold-prices)
- [NBS circulation-sector commodity prices](https://www.stats.gov.cn/sj/zxfb/) 🆓 🧰: 50 commodities (steel, coal, chemicals, farm products) every 10 days. [Export tool](https://apify.com/sinodata/china-commodity-prices)
- [Beijing Xinfadi wholesale market (新发地)](http://www.xinfadi.com.cn/) 🆓 🧰: daily wholesale prices for vegetables, fruit, meat and eggs with origin province. [Export tool](https://apify.com/sinodata/china-agri-prices)
- [Fuel prices by province](https://data.eastmoney.com/cjsj/oil_default.html) 🆓 🧰: every NDRC price adjustment per province since 2008. [Export tool](https://apify.com/sinodata/china-fuel-prices)
- [ZOL (中关村在线)](https://detail.zol.com.cn/) 🆓 🧰: consumer electronics prices and specs (phones, laptops, GPUs, CPUs, TVs). Deeper list pages show a human check. [Export tool](https://apify.com/sinodata/china-electronics-prices)

## Trade, shipping and energy

- [Shanghai Shipping Exchange (上海航运交易所)](https://www.sse.net.cn/) 🆓 🧰: SCFI and CCFI container freight indexes with routes, dry bulk, tanker and coastal indexes. History is for members. [Export tool](https://apify.com/sinodata/china-shipping-indexes)

## E-commerce and sourcing

- [1688.com (阿里巴巴1688)](https://www.1688.com/) 🆓 🧰: Alibaba's domestic wholesale marketplace. Keyword "market" pages are public (40 products each); deeper pages and product details are closed to crawlers. Search in Chinese. [Guide](https://china-data-guide.sheetsnap.workers.dev/guides/1688-sourcing-research) · [Export tool](https://apify.com/sinodata/1688-product-search)
- [Taobao / Tmall catalogue pages](https://www.taobao.com/) 🆓 🌏 🧰: Taobao publishes catalogue pages for search engines and overseas visitors (top 20 bestsellers per keyword, product pages with ratings). From mainland IPs they show a slider check. [Guide](https://china-data-guide.sheetsnap.workers.dev/guides/taobao-product-research) · [Export tool](https://apify.com/sinodata/taobao-product-search)
- [Made-in-China.com (中国制造网)](https://www.made-in-china.com/) 🆓 🌏 🧰: export suppliers with USD prices, MOQ, audit status and certifications; many result pages per keyword. [Export tool](https://apify.com/sinodata/made-in-china-scraper)
- [China manufacturing clusters: 191 towns, 20 trades](https://vehun.com/cluster-figures) 🆓: 904 town-level figures on where a trade actually sits (bathroom fittings in Chaozhou, hardware in Yongkang, appliance and furniture towns in Shunde and Shouguang), each row carrying the publication year, source name and source URL instead of a refreshed estimate. Static CSV, no account and no captcha: [cluster-figures.csv](https://vehun.com/datasets/cluster-figures.csv) and [towns.csv](https://vehun.com/datasets/towns.csv); mirrored on [GitHub](https://github.com/Vinsonsu1990/china-manufacturing-clusters). Quirks: it is a curated secondary compilation, not an official statistics feed; rows whose source is 2018 or older keep that year on the label; some of the cited state PDFs answer 403 to HEAD requests. Maintained by VEHUN.

## Social media and trends

- **Hot lists (热榜)** 🆓 🧰: Weibo hot search, Douyin, Baidu, Zhihu, Toutiao, Bilibili, Kuaishou, Tieba and more publish their trending lists publicly. Hourly history of 22 lists as CSV on [Hugging Face](https://huggingface.co/datasets/showlcw/china-trending-topics-hourly) and [Kaggle](https://www.kaggle.com/datasets/showlcw/china-trending-topics-hourly-weibo-douyin-baidu). [Guide](https://china-data-guide.sheetsnap.workers.dev/guides/china-trending-topics-api) · [Export tool (20+ lists)](https://apify.com/sinodata/china-trending-topics) · [Douyin hot search](https://apify.com/sinodata/douyin-hot-search)
- [Weibo (微博)](https://weibo.com/) 🆓 🧰: hot search, posts, comments with IP region, profiles; keyword search shows the first page of each tab without login. [Guide](https://china-data-guide.sheetsnap.workers.dev/guides/weibo-brand-monitoring) · [Export tool](https://apify.com/sinodata/weibo-scraper)
- [Bilibili (B站)](https://www.bilibili.com/) 🆓 🧰: videos, comments, danmaku (bullet comments) and creator search. [Export tool](https://apify.com/sinodata/bilibili-scraper)
- [Douban (豆瓣)](https://www.douban.com/) 🆓 🧰: film, TV and book ratings, short and long reviews, Top 250. [Export tool](https://apify.com/sinodata/douban-scraper)

## Consumer voice

- [Black Cat (黑猫投诉)](https://tousu.sina.com.cn/) 🆓 🧰: Sina's public consumer complaints platform: company, issue, demand, amount and whether the company replied. [Guide](https://china-data-guide.sheetsnap.workers.dev/guides/china-consumer-complaints) · [Export tool](https://apify.com/sinodata/china-consumer-complaints)
- **Cross-platform brand monitoring** 🧰: mentions across Weibo, Bilibili, Black Cat and hot lists with share of voice. [Tool](https://apify.com/sinodata/china-brand-monitor)

## Cars

- [Dongchedi (懂车帝)](https://www.dongchedi.com/) 🆓 🧰: monthly retail sales for 600+ models with EV filters, recent launches, and dealer discounts by city. [Sales tool](https://apify.com/sinodata/china-car-sales) · [Price cuts tool](https://apify.com/sinodata/china-car-price-cuts)

## Film, TV and music

- [Maoyan (猫眼专业版)](https://piaofang.maoyan.com/) 🆓 🧰: daily box office by film, upcoming films' want-to-see counts and daily TV ratings. [Box office](https://apify.com/sinodata/china-box-office) · [Upcoming films](https://apify.com/sinodata/china-movie-wishlist) · [TV ratings](https://apify.com/sinodata/china-tv-ratings)
- **Music charts** 🆓 🧰: NetEase Cloud Music (65 charts), QQ Music (30, with rank changes) and Kugou (33, incl. TOP500 and short-video hits). [Export tool](https://apify.com/sinodata/china-music-charts)

## Environment

- [CNEMC national air quality (中国环境监测总站)](https://air.cnemc.cn:18007/) 🆓 🌏 🧰: hourly AQI for 338 cities and every station. The official platform only answers from inside China; a public archive mirrors it since 2014. [Export tool](https://apify.com/sinodata/china-air-quality)

## Guides and tips

- [China Data Guide](https://china-data-guide.sheetsnap.workers.dev/): what each source contains, how to read it and its limits.
- [Working with Chinese data](https://china-data-guide.sheetsnap.workers.dev/guides/working-with-chinese-data): encodings, dates, units (万, 亿) and names.
- **Search in Chinese.** Most platforms return far better results for 蓝牙耳机 than for "bluetooth earbuds".
- **Check where you connect from.** Several sites (Taobao, Made-in-China, CNEMC) behave differently for mainland and overseas IPs.
- **Read robots.txt.** Many Chinese sites allow catalogue and statistics pages while closing search and detail pages.

## What isn't publicly accessible

These need an account, a request signature or a captcha, so there is no public route: Douyin search and profiles, Xiaohongshu (RedNote), JD.com search, Xianyu, WeChat official account articles, Zhihu answers, Kuaishou (robots.txt disallows all), Baidu web search (robots.txt disallows all), Pinduoduo, Temu and AliExpress product pages (robots.txt). Official partner APIs (Taobao Union, JD Union, Duoduo Jinbao, AliExpress Affiliates) exist for some of them.

## Contributing

Know a public Chinese data source that's missing? Open an issue or a pull request with the link, what it contains, and whether it needs an account.

## Disclosure

The export tools linked above are maintained by the author of this list. Every source listed is public and can be used directly without them.
