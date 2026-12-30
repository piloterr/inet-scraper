<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=inet-scraper"><img src="images/banner.png" alt="Inet Scraper API by Piloterr – scrape Inet data as JSON" width="100%"></a>
</p>

# Inet Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=inet-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Inet Scraper API** lets you extract public data from Inet as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Inet Product API** — Get an Inet product by article number or URL: price in Swedish kronor, stock, rating, description, images and technical specs.
- **Inet Search API** — Search Inet, a Swedish electronics retailer, by keyword or category link: products, prices in kronor, stock, ratings and pagination.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Inet Product API](#inet-product-api) | `/v2/inet/product` | 100 | Get an Inet product by article number or URL |
| [Inet Search API](#inet-search-api) | `/v2/inet/search` | 100 | Search Inet, a Swedish electronics retailer, by keyword or category link |

## Table of contents

- [How it works](#how-it-works)
- [Inet Product API](#inet-product-api)
- [Inet Search API](#inet-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=inet-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Inet Product API

Get an Inet product by article number or URL: price in Swedish kronor, stock, rating, description, images and technical specs.

`GET | POST https://api.piloterr.com/v2/inet/product` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Inet article number or product URL. A search link returns 400. |
| `return_page_source` | boolean | — | Set to true to get the raw HTML of the page in result instead of parsed data. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/inet/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "4306208",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type InetProduct = {
  sku?: string;
  url?: string;
  brand?: string;
  price?: number;
  specs?: {
    name?: string;
    value?: string;
  }[];
  title?: string;
  images?: string[];
  rating?: number;
  category?: string;
  currency?: string;
  in_stock?: boolean;
  image_url?: string;
  highlights?: string[];
  is_bargain?: boolean;
  product_id?: string;
  breadcrumbs?: {
    url?: string;
    title?: string;
  }[];
  description?: string;
  review_count?: number;
  price_display?: string;
  selling_point?: string;
  stock_quantity?: number;
  purchase_status?: string;
  reference_price?: number;
  reference_price_display?: unknown;
};

const params = new URLSearchParams({
  "query": "4306208",
});

const response = await fetch(`https://api.piloterr.com/v2/inet/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as InetProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/inet/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "4306208"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "sku": "CT2000X10SSD9",
  "url": "https://www.inet.se/produkt/4306208/crucial-x10-portable-ssd-2tb",
  "brand": "Crucial",
  "price": 2999,
  "specs": [
    {
      "name": "Storlek",
      "value": "2 TB"
    },
    {
      "name": "Hårddisktyp",
      "value": "SSD"
    }
  ],
  "title": "Crucial X10 Portable SSD 2TB",
  "images": [
    "https://cdn.inet.se/product/1600x900/4306208_hirbw9.png",
    "https://cdn.inet.se/product/86x86/4306208_hirbw9.jpg"
  ],
  "rating": 4.8,
  "category": "Extern Lagring > Ext. Lagring Portabel > SSD > Crucial",
  "currency": "SEK",
  "in_stock": true,
  "image_url": "https://cdn.inet.se/product/1600x900/4306208_hirbw9.png",
  "highlights": [
    "Storlek: 2 TB",
    "Tillverkarens garanti: 3 år"
  ],
  "is_bargain": false,
  "product_id": "4306208",
  "breadcrumbs": [
    {
      "url": "https://www.inet.se/kategori/108/extern-lagring",
      "title": "Extern Lagring"
    },
    {
      "url": "https://www.inet.se/kategori/111/ext-lagring-portabel",
      "title": "Ext. Lagring Portabel"
    }
  ],
  "description": "Snabb och tålig lagring för allt du älskar. Crucial X10 Portable SSD erbjuder upp till 2 100 MB/s läshastighet, IP65-klassat skydd mot da…",
  "review_count": 5,
  "price_display": "2 999 kr",
  "selling_point": "Snabb och pålitlig",
  "stock_quantity": 68,
  "purchase_status": "Purchasable",
  "reference_price": null,
  "reference_price_display": null
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `sku` | string | Part number of the product. |
| `url` | string | URL of the product page. |
| `brand` | string | Manufacturer name. |
| `price` | integer | Current price in kronor. |
| `specs[]` | object[] | Technical data as name and value pairs. |
| `specs[].name` | string |  |
| `specs[].value` | string |  |
| `title` | string | Product name. |
| `images` | string[] | Image URLs of the product. |
| `rating` | number | Average review score. |
| `category` | string | Category path as one string. |
| `currency` | string | Currency code, SEK. |
| `in_stock` | boolean | True when at least one unit is in stock. |
| `image_url` | string | Main image URL. |
| `highlights` | string[] | Key points shown on the product. |
| `is_bargain` | boolean | True when Inet flags the item as a bargain. |
| `product_id` | string | Inet article number. |
| `breadcrumbs[]` | object[] | Category path as title and url pairs. |
| `breadcrumbs[].url` | string |  |
| `breadcrumbs[].title` | string |  |
| `description` | string | Product text in Swedish, may contain br tags. |
| `review_count` | integer | Number of reviews. |
| `price_display` | string | Price formatted with kr. |
| `selling_point` | string | Short sales line in Swedish. |
| `stock_quantity` | integer | Units in stock, added up over the warehouses. |

## Inet Search API

Search Inet, a Swedish electronics retailer, by keyword or category link: products, prices in kronor, stock, ratings and pagination.

`GET | POST https://api.piloterr.com/v2/inet/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or an inet.se search or category link. A product link returns 400. |
| `page` | number | — | Results page number, starting at 1. |
| `return_page_source` | boolean | — | Set to true to get the raw HTML of the page in result instead of parsed data. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/inet/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "ssd",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type InetSearch = {
  results?: {
    url?: string;
    brand?: string;
    price?: number;
    title?: string;
    rating?: number;
    currency?: string;
    in_stock?: boolean;
    image_url?: string;
    highlights?: string[];
    is_bargain?: boolean;
    product_id?: string;
    review_count?: number;
    price_display?: string;
    selling_point?: string;
    stock_quantity?: number;
    purchase_status?: string;
    reference_price?: unknown;
    reference_price_display?: unknown;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "ssd",
});

const response = await fetch(`https://api.piloterr.com/v2/inet/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as InetSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/inet/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "ssd"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.inet.se/produkt/4306208/crucial-x10-portable-ssd-2tb",
      "brand": "Crucial",
      "price": 2999,
      "title": "Crucial X10 Portable SSD 2TB",
      "rating": 4.8,
      "currency": "SEK",
      "in_stock": true,
      "image_url": "https://cdn.inet.se/product/86x86/4306208_hirbw9.jpg",
      "highlights": [
        "Storlek: 2 TB",
        "Tillverkarens garanti: 3 år"
      ],
      "is_bargain": false,
      "product_id": "4306208",
      "review_count": 5,
      "price_display": "2 999 kr",
      "selling_point": "Snabb och pålitlig",
      "stock_quantity": 68,
      "purchase_status": "Purchasable",
      "reference_price": null,
      "reference_price_display": null
    },
    {
      "url": "https://www.inet.se/produkt/5414467/ubiquiti-monteringsram-for-nvme-ssd",
      "brand": "Ubiquiti",
      "price": 299,
      "title": "Ubiquiti Monteringsram för NVMe SSD",
      "rating": 4,
      "currency": "SEK",
      "in_stock": true,
      "image_url": "https://cdn.inet.se/product/86x86/5414467_0.jpg",
      "highlights": [],
      "is_bargain": false,
      "product_id": "5414467",
      "review_count": 3,
      "price_display": "299 kr",
      "selling_point": "Monteringsram för SSD",
      "stock_quantity": 44,
      "purchase_status": "Purchasable",
      "reference_price": null,
      "reference_price_display": null
    }
  ],
  "pagination": {
    "next": "https://www.inet.se/hitta?q=ssd&page=2",
    "page": 1,
    "per_page": 60,
    "total_pages": 7,
    "total_results": 391
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Product cards: product_id, title, url, brand, image_url, price, reference_price, currency, stock, rating, review_count, is_bargain, purchase_status, selling_poi |
| `results[].url` | string |  |
| `results[].brand` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].rating` | number |  |
| `results[].currency` | string |  |
| `results[].in_stock` | boolean |  |
| `results[].image_url` | string |  |
| `results[].highlights` | string[] |  |
| `results[].is_bargain` | boolean |  |
| `results[].product_id` | string |  |
| `results[].review_count` | integer |  |
| `results[].price_display` | string |  |
| `results[].selling_point` | string |  |
| `results[].stock_quantity` | integer |  |
| `results[].purchase_status` | string |  |
| `results[].reference_price` | null |  |
| `results[].reference_price_display` | null |  |
| `pagination` | object | page, per_page, total_results, total_pages and next, the URL of the following page or null. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Inet plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=inet-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Inet?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/inet/product` **100**, `/v2/inet/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=inet-scraper) for plans.

### What data does the Inet API return?

Each endpoint returns structured JSON: **Inet Product** — `sku`, `url`, `brand`, `price`, `specs[]`, `specs[].name`; **Inet Search** — `results[]`, `results[].url`, `results[].brand`, `results[].price`, `results[].title`, `results[].rating`.

### How do I paginate Inet results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=inet-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=inet-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=inet-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=inet-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Inet is a trademark of its respective owner. This repository is not affiliated with or endorsed by Inet. Examples are released under the MIT license.</sub>
