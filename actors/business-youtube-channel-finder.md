# Business YouTube Channel Finder: Subscribers & Activity

**Business YouTube Channel Finder: Subscribers & Activity** is a ready-to-run Apify actor from AutomationByExperts by Youssef Farhan. Find the YouTube channel of any business from its website, name or a Google Maps dataset. Get subscribers, videos, views, join date, latest upload and socials, verified by the channel linking back to the site. Spot leads with no YouTube.

[Run it on Apify](https://apify.com/fayoussef/business-youtube-channel-finder?fpr=youssef) | [Actor page on AutomationByExperts](https://automationbyexperts.com/apify/business-youtube-channel-finder?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis) | [All Lead Generation Actors](../categories/lead-generation.md)

## Key facts

| | |
|---|---|
| Category | [Lead Generation Actors](../categories/lead-generation.md) |
| Runs on | Apify cloud, nothing to install and no server to manage |
| Output | JSON, CSV, Excel, XML, HTML, API, webhooks |
| Pricing model | Pay per result or event (the current rate is shown on the [Store page](https://apify.com/fayoussef/business-youtube-channel-finder?fpr=youssef)) |
| Maintainer | [Youssef Farhan, AutomationByExperts](https://automationbyexperts.com/?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis) |
| Catalog updated | 2026-12-21 |

## What you can do with Business YouTube Channel Finder: Subscribers & Activity

- **[Find YouTube channels of plumbing and HVAC companies](https://apify.com/fayoussef/business-youtube-channel-finder/examples/home-services-youtube-channels?fpr=youssef)**: Check plumbing, HVAC, roofing and restoration companies for a YouTube channel: subscribers, videos, views, latest upload and uploads in the last 90 days, matched from each company's own website. Paste your own list of...

## How to use Business YouTube Channel Finder: Subscribers & Activity

### No code

1. Open the actor on Apify and sign in, or create a free Apify account.
2. Fill in the input form, or paste the example input below, and click **Start**.
3. Download the results as JSON, CSV, Excel, XML or HTML, or send them to Make, Zapier, n8n or a webhook.

### Example input

```json
{
  "websites": [
    "rotorooter.com",
    "https://www.benjaminfranklinplumbing.com",
    "https://efficienttexas.com/",
    "https://www.kiddroof.com/",
    "https://www.servpro.com",
    "https://www.mrhandyman.com/"
  ],
  "searchYoutube": true,
  "includeUploads": true
}
```

### Python

```bash
pip install apify-client
```

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run_input = {'websites': ['rotorooter.com',
              'https://www.benjaminfranklinplumbing.com',
              'https://efficienttexas.com/',
              'https://www.kiddroof.com/',
              'https://www.servpro.com',
              'https://www.mrhandyman.com/'],
 'searchYoutube': True,
 'includeUploads': True}
run = client.actor("fayoussef/business-youtube-channel-finder").call(run_input=run_input)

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
  "websites": [
    "rotorooter.com",
    "https://www.benjaminfranklinplumbing.com",
    "https://efficienttexas.com/",
    "https://www.kiddroof.com/",
    "https://www.servpro.com",
    "https://www.mrhandyman.com/"
  ],
  "searchYoutube": true,
  "includeUploads": true
};
const run = await client.actor('fayoussef/business-youtube-channel-finder').call(input);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### cURL (run and get the results in one call)

```bash
curl -X POST "https://api.apify.com/v2/acts/fayoussef~business-youtube-channel-finder/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"websites": ["rotorooter.com", "https://www.benjaminfranklinplumbing.com", "https://efficienttexas.com/", "https://www.kiddroof.com/", "https://www.servpro.com", "https://www.mrhandyman.com/"], "searchYoutube": true, "includeUploads": true}'
```

### From AI agents (MCP)

Add the Apify MCP server to Claude, ChatGPT, Cursor or any MCP client with this URL, and the agent can run the actor for you:

```text
https://mcp.apify.com?tools=fayoussef/business-youtube-channel-finder
```

Your Apify API token is under **Settings > API & Integrations** in the [Apify Console](https://console.apify.com/settings/integrations?fpr=youssef).

### From AI agents with no Apify account (x402 or Skyfire)

This actor accepts [agentic payments](../agentic-payments.md): an AI agent can run it and pay per run with USDC (x402) or a Skyfire token, with no Apify account.

```bash
# x402: TOKEN is the prepaid token bought from Apify AGI with USDC on Base
curl -X POST "https://api.apify.com/v2/acts/fayoussef~business-youtube-channel-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{}'

# Skyfire: send the PAY token instead
curl -X POST "https://api.apify.com/v2/acts/fayoussef~business-youtube-channel-finder/run-sync-get-dataset-items" \
  -H "skyfire-pay-id: $SKYFIRE_PAY_TOKEN" -H "Content-Type: application/json" -d '{}'
```

With MCP and Skyfire: `https://mcp.apify.com?payment=skyfire&tools=fayoussef/business-youtube-channel-finder`

## FAQ

### Is Business YouTube Channel Finder: Subscribers & Activity free to try?

Yes. You can start it with a free Apify account. Free runs have usage limits, and larger jobs need an [Apify plan](https://apify.com/pricing?fpr=youssef). The current rate is shown on the [Store page](https://apify.com/fayoussef/business-youtube-channel-finder?fpr=youssef).

### Do I need to know how to code?

No. The actor runs from a form in the Apify Console. Code is only needed if you want to call it from your own app, and the snippets above cover Python, JavaScript and cURL.

### What formats can I export the data in?

JSON, CSV, Excel, XML and HTML from the Console, or directly through the Apify API. Runs can also be scheduled and pushed to Make, Zapier, n8n or any webhook.

### Can AI agents use it?

Yes. Connect the Apify MCP server with `https://mcp.apify.com?tools=fayoussef/business-youtube-channel-finder` and Claude, ChatGPT, Cursor or any MCP client can run it and read the results.

### Can an AI agent run it without an Apify account?

Yes. This actor accepts agentic payments: an agent can pay per run with USDC through the x402 protocol, or with a Skyfire PAY token, and no Apify account is needed. See [AI agents and x402 payments](../agentic-payments.md).

### Can I get a custom version?

Yes. Youssef Farhan builds custom scrapers and automations. Email youssefarhan24@gmail.com or visit [AutomationByExperts](https://automationbyexperts.com/?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis).

## Related Lead Generation Actors

- [Journalist Request Finder: HARO Alternative for Digital PR](journalist-request-finder.md): Find live journalist source requests in one feed, pulled from SourceBottle call-outs and #journorequest posts on Bluesky and Mastodon...
- [Canada411 Scraper: Phone Numbers, Names & Addresses](canada411-ca.md): Scrape Canada411.ca, Canada's phone directory: names, phone numbers and addresses. Look up hundreds of names across many cities in one run...
- [Whop Scraper: Content Rewards, Clipping & UGC Campaigns](whop-clipping-campaigns-scraper.md): Scrape the Whop Content Rewards directory: reward per 1K views, budget left, burn rate, platforms, payout type and campaign URLs. Builds a...
- [Naukrigulf Jobs Scraper: UAE, Saudi & Gulf Jobs, 12 Languages](naukrigulf-scraper.md): Scrape Naukrigulf jobs in Dubai, the UAE, Saudi Arabia, Qatar, Kuwait, Bahrain and Oman. Search in Arabic, Hindi, Malayalam, Tagalog and 8...
- [GitHub Developer Lead Finder & Email Enricher](github-developer-leads.md): Find developers on GitHub and enrich each one with verified email, company, location, skills, and social links for recruiting and B2B...
- [Kijiji Dealer & Business Leads: Phones, Websites, Addresses](kijiji-business-leads.md): Turn any Kijiji.ca search into a B2B lead list: one row per dealer, property manager or local business, with phone, website, address...

## More

- Full catalog: [all 69 actors](../README.md)
- Website page: [https://automationbyexperts.com/apify/business-youtube-channel-finder](https://automationbyexperts.com/apify/business-youtube-channel-finder?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)
- Markdown version for AI tools: [https://automationbyexperts.com/apify/business-youtube-channel-finder.md](https://automationbyexperts.com/apify/business-youtube-channel-finder.md)
