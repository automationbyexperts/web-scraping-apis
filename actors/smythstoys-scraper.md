# Smyths Toys Scraper: Prices, EAN Codes, Stock & Product Data

**Smyths Toys Scraper: Prices, EAN Codes, Stock & Product Data** is a ready-to-run Apify actor from AutomationByExperts by Youssef Farhan. Scrape Smyths Toys UK and Ireland by category, search or product URL. Get prices, was prices, discounts, EAN barcodes, brand, ratings, reviews, images and descriptions, plus delivery and click & collect stock. Track LEGO and toy prices. Proxies included on paid plans.

[Run it on Apify](https://apify.com/fayoussef/smythstoys-scraper?fpr=youssef) | [Actor page on AutomationByExperts](https://automationbyexperts.com/apify/smythstoys-scraper?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis) | [All E-commerce & Marketplace Scrapers](../categories/ecommerce-scrapers.md)

## Key facts

| | |
|---|---|
| Category | [E-commerce & Marketplace Scrapers](../categories/ecommerce-scrapers.md) |
| Runs on | Apify cloud, nothing to install and no server to manage |
| Output | JSON, CSV, Excel, XML, HTML, API, webhooks |
| Pricing model | Pay per result or event (the current rate is shown on the [Store page](https://apify.com/fayoussef/smythstoys-scraper?fpr=youssef)) |
| Maintainer | [Youssef Farhan, AutomationByExperts](https://automationbyexperts.com/?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis) |
| Catalog updated | 2026-12-28 |

## What you can do with Smyths Toys Scraper: Prices, EAN Codes, Stock & Product Data

- **[Scrape LEGO prices and EAN codes from Smyths Toys UK](https://apify.com/fayoussef/smythstoys-scraper/examples/smyths-toys-lego-prices-ean?fpr=youssef)**: Collect every LEGO set listed on Smyths Toys UK with its current price, was price, discount, EAN barcode, rating, review count, age range and product images. Useful for LEGO price tracking, retail price comparison and...

## How to use Smyths Toys Scraper: Prices, EAN Codes, Stock & Product Data

### No code

1. Open the actor on Apify and sign in, or create a free Apify account.
2. Fill in the input form, or paste the example input below, and click **Start**.
3. Download the results as JSON, CSV, Excel, XML or HTML, or send them to Make, Zapier, n8n or a webhook.

### Example input

```json
{
  "startUrls": [
    {
      "url": "https://www.smythstoys.com/uk/en-gb/search?text=lego"
    }
  ],
  "maxItems": 100,
  "includeDetails": true,
  "includeStock": false,
  "maxConcurrency": 3
}
```

### Python

```bash
pip install apify-client
```

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run_input = {'startUrls': [{'url': 'https://www.smythstoys.com/uk/en-gb/search?text=lego'}],
 'maxItems': 100,
 'includeDetails': True,
 'includeStock': False,
 'maxConcurrency': 3}
run = client.actor("fayoussef/smythstoys-scraper").call(run_input=run_input)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

### JavaScript / Node.js

```bash
npm install apify-client
```

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: '<YOUR_APIFY_TOKEN>' });
const input = {
  "startUrls": [
    {
      "url": "https://www.smythstoys.com/uk/en-gb/search?text=lego"
    }
  ],
  "maxItems": 100,
  "includeDetails": true,
  "includeStock": false,
  "maxConcurrency": 3
};
const run = await client.actor('fayoussef/smythstoys-scraper').call(input);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### cURL (run and get the results in one call)

```bash
curl -X POST "https://api.apify.com/v2/acts/fayoussef~smythstoys-scraper/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"startUrls": [{"url": "https://www.smythstoys.com/uk/en-gb/search?text=lego"}], "maxItems": 100, "includeDetails": true, "includeStock": false, "maxConcurrency": 3}'
```

### From AI agents (MCP)

Add the Apify MCP server to Claude, ChatGPT, Cursor or any MCP client with this URL, and the agent can run the actor for you:

```text
https://mcp.apify.com?tools=fayoussef/smythstoys-scraper
```

Your Apify API token is under **Settings > API & Integrations** in the [Apify Console](https://console.apify.com/settings/integrations?fpr=youssef).

### From AI agents with no Apify account (x402 or Skyfire)

This actor accepts [agentic payments](../agentic-payments.md): an AI agent can run it and pay per run with USDC (x402) or a Skyfire token, with no Apify account.

```bash
# x402: TOKEN is the prepaid token bought from Apify AGI with USDC on Base
curl -X POST "https://api.apify.com/v2/acts/fayoussef~smythstoys-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{}'

# Skyfire: send the PAY token instead
curl -X POST "https://api.apify.com/v2/acts/fayoussef~smythstoys-scraper/run-sync-get-dataset-items" \
  -H "skyfire-pay-id: $SKYFIRE_PAY_TOKEN" -H "Content-Type: application/json" -d '{}'
```

With MCP and Skyfire: `https://mcp.apify.com?payment=skyfire&tools=fayoussef/smythstoys-scraper`

## FAQ

### Is Smyths Toys Scraper: Prices, EAN Codes, Stock & Product Data free to try?

Yes. You can start it with a free Apify account. Free runs have usage limits, and larger jobs need an [Apify plan](https://apify.com/pricing?fpr=youssef). The current rate is shown on the [Store page](https://apify.com/fayoussef/smythstoys-scraper?fpr=youssef).

### Do I need to know how to code?

No. The actor runs from a form in the Apify Console. Code is only needed if you want to call it from your own app, and the snippets above cover Python, JavaScript and cURL.

### What formats can I export the data in?

JSON, CSV, Excel, XML and HTML from the Console, or directly through the Apify API. Runs can also be scheduled and pushed to Make, Zapier, n8n or any webhook.

### Can AI agents use it?

Yes. Connect the Apify MCP server with `https://mcp.apify.com?tools=fayoussef/smythstoys-scraper` and Claude, ChatGPT, Cursor or any MCP client can run it and read the results.

### Can an AI agent run it without an Apify account?

Yes. This actor accepts agentic payments: an agent can pay per run with USDC through the x402 protocol, or with a Skyfire PAY token, and no Apify account is needed. See [AI agents and x402 payments](../agentic-payments.md).

### Can I get a custom version?

Yes. Youssef Farhan builds custom scrapers and automations. Email youssefarhan24@gmail.com or visit [AutomationByExperts](https://automationbyexperts.com/?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis).

## Related E-commerce & Marketplace Scrapers

- [Wallapop Scraper: Deal Alerts, New Listings & Price Drops](wallapop-scraper.md): Get alerted to new Wallapop listings and price drops, and spot the ones priced under the search median. Works for any search in Spain...
- [Fnac.com Scraper: Products, Prices, EAN, Stock & Reviews](fnac-data-scraping.md): Scrape fnac.com products from any search, category or product URL, or by keyword with brand, category, price, seller and stock filters. Get...
- [Skroutz Scraper: Greek Price Comparison, Offers & History](skroutz-scraper.md): Scrape Skroutz, Greece's largest price comparison site, plus Skroutz Cyprus, Bulgaria, Romania, Germany and Malta. Paste any category...
- [G2G Price Monitor: Undercut & Price Drop Alerts](g2g-offer-scraper.md): Monitor G2G.com prices and get alerted when a seller undercuts you, a price drops or a new offer appears. Also scrapes every offer, seller...
- [RONA Scraper: Canada Home Improvement Prices, Stock & Specs](rona-scraper.md): Scrape RONA.ca products in English and French from any category, search or product URL. Export price, sale price, regular price, stock by...
- [Bike24 Scraper & Price Tracker: Stock per Size, EAN](bike24-result-scraper.md): Get Bike24 prices, discounts, EAN codes and the exact stock of every size from any category on bike24.com, bike24.de and other country...

## More

- Full catalog: [all 66 actors](../README.md)
- Website page: [https://automationbyexperts.com/apify/smythstoys-scraper](https://automationbyexperts.com/apify/smythstoys-scraper?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)
- Markdown version for AI tools: [https://automationbyexperts.com/apify/smythstoys-scraper.md](https://automationbyexperts.com/apify/smythstoys-scraper.md)
