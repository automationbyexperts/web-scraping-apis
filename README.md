# Web Scraping APIs: 69 Ready-to-Run Scrapers and AI Tools (Apify)

> 69 ready-to-run Apify actors by AutomationByExperts (Youssef Farhan): car and real estate scrapers, e-commerce and price data, lead generation, bulk AI tools and SEO audits. No code and no servers: run them in the cloud and export to JSON, CSV or Excel.

**69 actors** | **5,443 users** | **67 ready-made use cases** | Updated 2026-12-21

[Website](https://automationbyexperts.com/apify?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis) | [All actors on Apify](https://apify.com/fayoussef?fpr=youssef) | [llms.txt for AI](llms.txt) | [JSON catalog](data/actors.json)

## What is this?

This repository is the open catalog of **AutomationByExperts**, the actor catalogue of Youssef Farhan, an independent Python developer who builds and maintains production web scrapers on the Apify platform. Every actor listed here is a hosted cloud tool: paste a URL or a search term, click Start, and download structured data. The catalog covers Car & Vehicle Scrapers, Real Estate Scrapers, E-commerce & Marketplace Scrapers, Price & Brand Monitoring, Lead Generation Actors, Bulk AI Tools, SEO & AI Visibility, Developer Tools & APIs. It is rebuilt every week from the live Apify Store, so the list stays current.

## Contents

- [Car & Vehicle Scrapers](#car--vehicle-scrapers) (14)
- [Real Estate Scrapers](#real-estate-scrapers) (10)
- [E-commerce & Marketplace Scrapers](#e-commerce--marketplace-scrapers) (9)
- [Price & Brand Monitoring](#price--brand-monitoring) (5)
- [Lead Generation Actors](#lead-generation-actors) (15)
- [Bulk AI Tools](#bulk-ai-tools) (5)
- [SEO & AI Visibility](#seo--ai-visibility) (4)
- [Developer Tools & APIs](#developer-tools--apis) (7)
- [How to run an Apify actor](#how-to-run-an-apify-actor)
- [AI agents: pay per run with x402 or Skyfire](agentic-payments.md)
- [FAQ](#faq)
- [Need a custom scraper?](#need-a-custom-scraper)

## Car & Vehicle Scrapers

Live car and classifieds listings, dealer website inventory and dealer reviews.

| Actor | What it does | Example use cases | Guide |
|---|---|---|---|
| [AutoTrader.ca Scraper: Car Prices, VIN, Mileage & Dealers](https://apify.com/fayoussef/autotrader-canada?fpr=youssef) | Scrape AutoTrader.ca car listings: price, mileage, VIN, specs, dealer phone and photos from any search or the filter form. Optional Find hidden VINs recovers the VIN... | [Export used pickup trucks under 40,000 CAD in Alberta](https://apify.com/fayoussef/autotrader-canada/examples/used-pickup-trucks-alberta-under-40000?fpr=youssef)<br>[Get hidden VINs for used cars for sale around Toronto](https://apify.com/fayoussef/autotrader-canada/examples/used-cars-toronto-hidden-vins?fpr=youssef) | [Guide](actors/autotrader-canada.md) |
| [CarGurus Scraper: US, Canada & UK Car Listings, VIN & Prices](https://apify.com/fayoussef/cargurus-listings-scraper?fpr=youssef) | Scrape CarGurus car listings from cargurus.com, .ca and .co.uk by search URL or ZIP code: price, deal rating, mileage, VIN, specs, dealer name and phone, and every... | [Find the best used car deals near New York on CarGurus](https://apify.com/fayoussef/cargurus-listings-scraper/examples/used-car-deals-near-new-york?fpr=youssef)<br>[Pull London used car deals from CarGurus UK](https://apify.com/fayoussef/cargurus-listings-scraper/examples/london-used-cars-cargurus-uk?fpr=youssef) | [Guide](actors/cargurus-listings-scraper.md) |
| [AutoScout24 Scraper: Car Listings, Price Drop Alerts & Dealers](https://apify.com/fayoussef/autoscout24?fpr=youssef) | Scrape AutoScout24 car listings from 9 European sites, or monitor a search: each scheduled run returns only new cars, price drops and sold cars, with Telegram, Slack or... | [Find used VW Golfs in Germany under 15,000 EUR](https://apify.com/fayoussef/autoscout24/examples/vw-golf-germany-under-15000?fpr=youssef)<br>[Export used electric cars in the Netherlands and Belgium](https://apify.com/fayoussef/autoscout24/examples/electric-cars-netherlands-belgium?fpr=youssef) | [Guide](actors/autoscout24.md) |
| [Kijiji.ca Scraper: Autos, Real Estate & Classifieds](https://apify.com/fayoussef/kijiji-scraper?fpr=youssef) | Scrape Kijiji.ca listings from any search or ad URL: cars, real estate and every other category. Get price, location, phone number, specs, description and images, with... | [Export apartments for rent in Ottawa from Kijiji](https://apify.com/fayoussef/kijiji-scraper/examples/ottawa-apartments-for-rent-kijiji?fpr=youssef) | [Guide](actors/kijiji-scraper.md) |
| [AutoTrader.ca Price Drop Monitor & Car Scraper](https://apify.com/fayoussef/autotrader-ca?fpr=youssef) | Monitor AutoTrader Canada searches and get only new listings, price drops and sold cars since the last run, with price history. Schedule it daily. Or scrape every... | [Track used Toyota RAV4 price drops around Toronto](https://apify.com/fayoussef/autotrader-ca/examples/rav4-price-drops-toronto?fpr=youssef) | [Guide](actors/autotrader-ca.md) |
| [AutoTrader South Africa Price Drop Monitor and Scraper](https://apify.com/fayoussef/autotrader-co-za-scraper?fpr=youssef) | Track autotrader.co.za for new listings, price drops and sold cars, or scrape every listing with price, mileage, specs and dealer. Optional seller phone numbers... | [Find used Toyota Hilux bakkies with seller phone numbers](https://apify.com/fayoussef/autotrader-co-za-scraper/examples/used-bakkies-with-seller-phone-numbers?fpr=youssef) | [Guide](actors/autotrader-co-za-scraper.md) |
| [Car Dealer Website Inventory Scraper: VIN, Price & Stock](https://apify.com/fayoussef/dealer-inventory-scraper?fpr=youssef) | Scrape vehicle inventory from any car dealership's own website, not a marketplace. Get every car at VIN level with price, mileage, days on lot and price history, plus... | [Export a dealership's used inventory from its own website](https://apify.com/fayoussef/dealer-inventory-scraper/examples/dealer-website-used-inventory-export?fpr=youssef) | [Guide](actors/dealer-inventory-scraper.md) |
| [AutoTrader Australia Scraper: Car Prices, Specs & Dealers](https://apify.com/fayoussef/autotrader-au-scraper?fpr=youssef) | Scrape Autotrader Australia. Paste any autotrader.com.au search URL to export every vehicle: price, make, model, variant, year, odometer, transmission, fuel type... | [Scrape used car listings in Sydney from Autotrader](https://apify.com/fayoussef/autotrader-au-scraper/examples/sydney-used-cars-autotrader-au?fpr=youssef) | [Guide](actors/autotrader-au-scraper.md) |
| [Canada Car Scraper: AutoTrader.ca, Kijiji, CarGurus & Carpages](https://apify.com/fayoussef/canada-car-scraper?fpr=youssef) | Search AutoTrader.ca, Kijiji and CarGurus.ca at once, plus Carpages.ca if you choose, with one filter form. Duplicates are merged into one row per car, with VIN, each... | [Compare used Toyota RAV4 prices across 3 sites in Toronto](https://apify.com/fayoussef/canada-car-scraper/examples/used-toyota-rav4-prices-toronto?fpr=youssef) | [Guide](actors/canada-car-scraper.md) |
| [PistonHeads Scraper: UK Used, Classic & Performance Cars](https://apify.com/fayoussef/pistonheads?fpr=youssef) | Our pistonheads.com scraper effortlessly gathers URLs from all pages and extracts detailed information from each listing card. | [Track Porsche 911s for sale on PistonHeads](https://apify.com/fayoussef/pistonheads/examples/porsche-911-for-sale-uk?fpr=youssef) | [Guide](actors/pistonheads.md) |
| [Car Dealer Review Alerts: DealerRater Bad Review Monitor](https://apify.com/fayoussef/dealer-reputation-monitor?fpr=youssef) | Get alerted when a car dealership gets a new 1 or 2 star review or its rating drops. Watch dealers by name, URL or market on DealerRater, see which salesperson the... | - | [Guide](actors/dealer-reputation-monitor.md) |
| [Clutch.ca Car Scraper: Used Car Prices, VIN & Carfax](https://apify.com/fayoussef/clutch-ca-scraper?fpr=youssef) | Scrape used cars from Clutch.ca, Canada's online car retailer. Filter by make, model, price, biweekly or monthly payment, year, mileage, body, fuel, features, colour and... | [Find used Toyota RAV4s for sale on Clutch in Ontario](https://apify.com/fayoussef/clutch-ca-scraper/examples/toyota-rav4-used-ontario?fpr=youssef) | [Guide](actors/clutch-ca-scraper.md) |
| [Canada VIN Decoder: Recalls & Market Value Report](https://apify.com/fayoussef/canada-vin-report?fpr=youssef) | Decode VINs in bulk and get US and Transport Canada recalls, NHTSA safety stars and complaints, plus the live Canadian market value from AutoTrader.ca, Kijiji and... | - | [Guide](actors/canada-vin-report.md) |
| [coches.net Scraper: Spain Used Car Prices, Deals & Dealers](https://apify.com/fayoussef/coches-net-scraper?fpr=youssef) | Scrape used cars from coches.net, Spain's largest car marketplace. Filter by make, model, price, year, km, province or radius, fuel, DGT label and price rating. Export... | [Find underpriced used cars for sale in Madrid](https://apify.com/fayoussef/coches-net-scraper/examples/underpriced-used-cars-madrid?fpr=youssef) | [Guide](actors/coches-net-scraper.md) |

More detail: [Car & Vehicle Scrapers guide](categories/vehicle-scrapers.md) | [on the website](https://automationbyexperts.com/apify/category/vehicle-scrapers?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)

## Real Estate Scrapers

Property listings, prices, agent contacts and GPS coordinates at scale.

| Actor | What it does | Example use cases | Guide |
|---|---|---|---|
| [Spitogatos Scraper: Greece Real Estate Listings & Agent Phones](https://apify.com/fayoussef/spitogatos-scraper?fpr=youssef) | Scrape Greece real estate listings from Spitogatos.gr, the country's largest property portal. Homes, land and commercial property for sale or rent with prices, size... | [Διαμερίσματα για ενοικίαση στο κέντρο της Αθήνας έως 800€](https://apify.com/fayoussef/spitogatos-scraper/examples/athens-center-apartments-for-rent-greek?fpr=youssef)<br>[Κατοικίες προς πώληση στη Θεσσαλονίκη από το Spitogatos](https://apify.com/fayoussef/spitogatos-scraper/examples/thessaloniki-homes-for-sale-greek?fpr=youssef) | [Guide](actors/spitogatos-scraper.md) |
| [XE.gr Greek Property Scraper](https://apify.com/fayoussef/xe-gr-scraper?fpr=youssef) | Scrape Greek real estate listings from XE.gr: prices, size, rooms, GPS coordinates, amenities, photos and phone numbers. Owners-only mode returns just listings posted... | [Find apartments for rent in Athens with phone numbers](https://apify.com/fayoussef/xe-gr-scraper/examples/athens-apartments-for-rent?fpr=youssef)<br>[Export homes for sale in Thessaloniki](https://apify.com/fayoussef/xe-gr-scraper/examples/thessaloniki-homes-for-sale?fpr=youssef) | [Guide](actors/xe-gr-scraper.md) |
| [RentFaster Scraper: Canada Rentals, Rents & Landlord Phones](https://apify.com/fayoussef/rentfaster-scraper?fpr=youssef) | Scrape Canadian rental listings from RentFaster.ca in 105 cities (Calgary, Edmonton, Toronto, Montreal...). Filter by type, bedrooms, rent, pets and utilities. Export... | [Calgary 2-Bedroom Rentals with Landlord Phone Numbers](https://apify.com/fayoussef/rentfaster-scraper/examples/calgary-2-bedroom-rentals-landlord-phones?fpr=youssef) | [Guide](actors/rentfaster-scraper.md) |
| [Centris.ca Scraper: Quebec Real Estate Listings & Photos](https://apify.com/fayoussef/centris-property-scraper?fpr=youssef) | Scrape Centris.ca real estate listings into clean structured data: MLS number, price, full address, rooms, bedrooms, bathrooms, the full description and characteristics... | [Export houses and condos for sale on Montreal Island](https://apify.com/fayoussef/centris-property-scraper/examples/montreal-houses-for-sale-centris?fpr=youssef) | [Guide](actors/centris-property-scraper.md) |
| [Spiti24.gr Scraper: Greek Property Listings with Agent Phones](https://apify.com/fayoussef/spiti24-scraper?fpr=youssef) | Scrape spiti24.gr property listings in Greece: apartments, houses, land and commercial, for sale or rent. Prices, size, rooms, energy class, amenities, coordinates, all... | [Kolonaki apartments for rent with agent phones](https://apify.com/fayoussef/spiti24-scraper/examples/kolonaki-apartments-for-rent-agent-phones?fpr=youssef) | [Guide](actors/spiti24-scraper.md) |
| [Plot.gr Scraper: Greek Real Estate Listings with Agent Phones](https://apify.com/fayoussef/plot-gr-scraper?fpr=youssef) | Scrape plot.gr property listings in Greece: apartments, houses, land and commercial, for sale or rent. Prices, area, bedrooms, coordinates, photos and the agent's phone... | [Glyfada apartments for sale with agent phones](https://apify.com/fayoussef/plot-gr-scraper/examples/glyfada-apartments-for-sale-agent-phones?fpr=youssef) | [Guide](actors/plot-gr-scraper.md) |
| [Indomio.gr Scraper: Greek Property Listings with Agency Phones](https://apify.com/fayoussef/indomio-gr-scraper?fpr=youssef) | Scrape Indomio.gr property listings in Greece: apartments, houses, land and commercial for sale or rent. Prices, sqm, GPS, photos and agency phones. Filter by area and... | [Athens apartments for rent with agency phones](https://apify.com/fayoussef/indomio-gr-scraper/examples/athens-apartments-for-rent-agency-phones?fpr=youssef) | [Guide](actors/indomio-gr-scraper.md) |
| [Cyprus Property Alerts: New Listings and Price Drops](https://apify.com/fayoussef/spitogatos-cy-scraper?fpr=youssef) | Get alerted to new Cyprus property listings and price drops on Spitogatos.com.cy, with webhook or Telegram alerts. Also scrapes listings and agents with price, area... | [Find apartments for rent in Limassol, Cyprus under 1500 EUR](https://apify.com/fayoussef/spitogatos-cy-scraper/examples/limassol-apartments-for-rent-under-1500?fpr=youssef) | [Guide](actors/spitogatos-cy-scraper.md) |
| [XE.gr Price Drop Alerts: Greek Property Price Cuts & Relists](https://apify.com/fayoussef/xe-gr-price-drop-radar?fpr=youssef) | Watch any XE.gr search and get only what changed: price cuts with percent and days on market, ads re-posted to look new, and homes priced under the area median. Schedule... | [Athens apartment price drop alerts (150k to 200k EUR)](https://apify.com/fayoussef/xe-gr-price-drop-radar/examples/athens-apartment-price-drop-alerts?fpr=youssef) | [Guide](actors/xe-gr-price-drop-radar.md) |
| [Fotocasa Scraper: Spain Property Listings, Agency Phones](https://apify.com/fayoussef/fotocasa-scraper?fpr=youssef) | Scrape property listings from Fotocasa.es, one of Spain's biggest real estate portals. Filter by province, city, price, rooms and size. Export prices, addresses... | [Find homes for sale in Malaga with agency phone numbers](https://apify.com/fayoussef/fotocasa-scraper/examples/homes-for-sale-malaga-agency-phones?fpr=youssef) | [Guide](actors/fotocasa-scraper.md) |

More detail: [Real Estate Scrapers guide](categories/real-estate-scrapers.md) | [on the website](https://automationbyexperts.com/apify/category/real-estate-scrapers?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)

## E-commerce & Marketplace Scrapers

Product data, prices, EAN/SKU, stock and seller info from major marketplaces.

| Actor | What it does | Example use cases | Guide |
|---|---|---|---|
| [Wallapop Scraper: Deal Alerts, New Listings & Price Drops](https://apify.com/fayoussef/wallapop-scraper?fpr=youssef) | Get alerted to new Wallapop listings and price drops, and spot the ones priced under the search median. Works for any search in Spain, Italy, Portugal and France. Also... | [Scrape used cars under 5,000 EUR on Wallapop Spain](https://apify.com/fayoussef/wallapop-scraper/examples/used-cars-spain-under-5000?fpr=youssef)<br>[Monitor iPhone listings on Wallapop Spain](https://apify.com/fayoussef/wallapop-scraper/examples/iphone-listings-wallapop-spain?fpr=youssef) | [Guide](actors/wallapop-scraper.md) |
| [Fnac.com Scraper: Products, Prices, EAN, Stock & Reviews](https://apify.com/fayoussef/fnac-data-scraping?fpr=youssef) | Scrape fnac.com products from any search, category or product URL, or by keyword with brand, category, price, seller and stock filters. Get price, list price, discount... | [Scrape Fnac laptop prices, EAN and stock in France](https://apify.com/fayoussef/fnac-data-scraping/examples/fnac-laptop-prices-france?fpr=youssef) | [Guide](actors/fnac-data-scraping.md) |
| [Skroutz Scraper: Greek Price Comparison, Offers & History](https://apify.com/fayoussef/skroutz-scraper?fpr=youssef) | Scrape Skroutz, Greece's largest price comparison site, plus Skroutz Cyprus, Bulgaria, Romania, Germany and Malta. Paste any category, brand, shop or search URL, or... | - | [Guide](actors/skroutz-scraper.md) |
| [G2G Price Monitor: Undercut & Price Drop Alerts](https://apify.com/fayoussef/g2g-offer-scraper?fpr=youssef) | Monitor G2G.com prices and get alerted when a seller undercuts you, a price drops or a new offer appears. Also scrapes every offer, seller and stock level from any... | [Get alerted when someone undercuts your WoW gold on G2G](https://apify.com/fayoussef/g2g-offer-scraper/examples/wow-classic-gold-undercut-alert-g2g?fpr=youssef) | [Guide](actors/g2g-offer-scraper.md) |
| [RONA Scraper: Canada Home Improvement Prices, Stock & Specs](https://apify.com/fayoussef/rona-scraper?fpr=youssef) | Scrape RONA.ca products in English and French from any category, search or product URL. Export price, sale price, regular price, stock by store, UPC, model, brand... | - | [Guide](actors/rona-scraper.md) |
| [Bike24 Scraper: Cycling Product Prices, Stock & Specs](https://apify.com/fayoussef/bike24-result-scraper?fpr=youssef) | Our bike24.com scraper effortlessly gathers URLs from all pages and extracts detailed information from each product page | [Track Bike24 prices and stock for a product category](https://apify.com/fayoussef/bike24-result-scraper/examples/bike24-category-price-and-stock-tracker?fpr=youssef) | [Guide](actors/bike24-result-scraper.md) |
| [Smyths Toys Scraper: Prices, EAN Codes, Stock & Product Data](https://apify.com/fayoussef/smythstoys-scraper?fpr=youssef) | Scrape Smyths Toys UK and Ireland by category, search or product URL. Get prices, was prices, discounts, EAN barcodes, brand, ratings, reviews, images and descriptions... | [Scrape LEGO prices and EAN codes from Smyths Toys UK](https://apify.com/fayoussef/smythstoys-scraper/examples/smyths-toys-lego-prices-ean?fpr=youssef) | [Guide](actors/smythstoys-scraper.md) |
| [Bazaraki Scraper: Cyprus Property, Cars & Classifieds](https://apify.com/fayoussef/bazaraki-scraper?fpr=youssef) | Scrape Bazaraki.com, Cyprus's biggest classifieds site: property for sale and rent, cars, jobs and every other category. Filter by district, price and keyword or paste... | [Limassol Apartments for Rent: Rents, Size and Location](https://apify.com/fayoussef/bazaraki-scraper/examples/limassol-apartments-for-rent?fpr=youssef) | [Guide](actors/bazaraki-scraper.md) |
| [Copart Deal Finder: Salvage Car Bids vs Value, US and Canada](https://apify.com/fayoussef/copart-deal-finder?fpr=youssef) | Find underpriced Copart salvage and used cars in the US and Canada. Scores every lot by price vs estimated retail value, repair estimate and transport from your ZIP... | - | [Guide](actors/copart-deal-finder.md) |

More detail: [E-commerce & Marketplace Scrapers guide](categories/ecommerce-scrapers.md) | [on the website](https://automationbyexperts.com/apify/category/ecommerce-scrapers?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)

## Price & Brand Monitoring

Know every retailer selling your product, at what price, and who is breaking MAP.

| Actor | What it does | Example use cases | Guide |
|---|---|---|---|
| [Amazon Best Sellers Scraper: Rank Tracker, 21 Marketplaces](https://apify.com/fayoussef/amazon-bestsellers-tracker?fpr=youssef) | Track Amazon Best Sellers and New Releases ranks 1-100 in 21 marketplaces (US, UK, DE, FR, JP, IN, BR and more). Each run shows what moved up, moved down, entered or... | - | [Guide](actors/amazon-bestsellers-tracker.md) |
| [Amazon, eBay, Best Buy & Newegg Price Checker by ASIN or UPC](https://apify.com/fayoussef/multi-marketplace-price-checker?fpr=youssef) | Paste ASINs, UPCs, model numbers or product names and get what that exact product sells for on Amazon, eBay, Best Buy and Newegg. AI verifies every match, so... | - | [Guide](actors/multi-marketplace-price-checker.md) |
| [SaaS Price Hike Monitor: Pricing Page Change Alerts](https://apify.com/fayoussef/saas-price-hike-monitor?fpr=youssef) | Watch the pricing pages of the software you pay for and get warned before renewal: price increases with old and new price, removed free plans, new tiers. AI reads each... | [Price hike alerts for Notion, Slack, Zapier, Figma, Airtable](https://apify.com/fayoussef/saas-price-hike-monitor/examples/saas-price-increase-alerts-notion-slack-zapier?fpr=youssef) | [Guide](actors/saas-price-hike-monitor.md) |
| [Brand Protection: Fake Shop, Counterfeit & Typosquat Finder](https://apify.com/fayoussef/brand-abuse-counterfeit-detector?fpr=youssef) | Find fake webshops, counterfeit marketplace listings, typosquatted domains and impersonation profiles abusing your brand. AI classifies every hit, scores the risk, saves... | - | [Guide](actors/brand-abuse-counterfeit-detector.md) |
| [Amazon MAP Violation Alerts: Sellers Below Your MAP](https://apify.com/fayoussef/map-violation-monitor?fpr=youssef) | Get a Slack, Discord, Telegram or webhook alert when an Amazon seller advertises your ASIN below MAP. Reads every new offer on each ASIN with seller name, seller ID, Buy... | - | [Guide](actors/map-violation-monitor.md) |

More detail: [Price & Brand Monitoring guide](categories/price-monitoring.md) | [on the website](https://automationbyexperts.com/apify/category/price-monitoring?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)

## Lead Generation Actors

Verified business contacts, newly licensed businesses, buying-intent posts and PR leads.

| Actor | What it does | Example use cases | Guide |
|---|---|---|---|
| [Journalist Request Finder: HARO Alternative for Digital PR](https://apify.com/fayoussef/journalist-request-finder?fpr=youssef) | Find live journalist source requests in one feed, pulled from SourceBottle call-outs and #journorequest posts on Bluesky and Mastodon. Filter by your topics, sort by... | [Find journalist requests about SaaS and marketing](https://apify.com/fayoussef/journalist-request-finder/examples/journalist-requests-saas-marketing?fpr=youssef)<br>[Daily alerts for new media requests in your niche](https://apify.com/fayoussef/journalist-request-finder/examples/daily-new-media-request-alerts?fpr=youssef) | [Guide](actors/journalist-request-finder.md) |
| [Canada411 Scraper: Phone Numbers, Names & Addresses](https://apify.com/fayoussef/canada411-ca?fpr=youssef) | Scrape Canada411.ca, Canada's phone directory: names, phone numbers and addresses. Look up hundreds of names across many cities in one run, reverse-lookup phone numbers... | [Find business phone numbers in Toronto](https://apify.com/fayoussef/canada411-ca/examples/find-business-phone-numbers-toronto?fpr=youssef)<br>[Look up people by name and city on Canada411](https://apify.com/fayoussef/canada411-ca/examples/lookup-people-by-name-canada411?fpr=youssef) | [Guide](actors/canada411-ca.md) |
| [Whop Scraper: Content Rewards, Clipping & UGC Campaigns](https://apify.com/fayoussef/whop-clipping-campaigns-scraper?fpr=youssef) | Scrape the Whop Content Rewards directory: reward per 1K views, budget left, burn rate, platforms, payout type and campaign URLs. Builds a private archive of campaigns... | [Find the highest paying clipping campaigns on Whop](https://apify.com/fayoussef/whop-clipping-campaigns-scraper/examples/high-paying-clipping-campaigns?fpr=youssef)<br>[Find low competition TikTok clipping campaigns](https://apify.com/fayoussef/whop-clipping-campaigns-scraper/examples/low-competition-tiktok-clipping-campaigns?fpr=youssef) | [Guide](actors/whop-clipping-campaigns-scraper.md) |
| [Naukrigulf Jobs Scraper: UAE, Saudi & Gulf Jobs, 12 Languages](https://apify.com/fayoussef/naukrigulf-scraper?fpr=youssef) | Scrape Naukrigulf jobs in Dubai, the UAE, Saudi Arabia, Qatar, Kuwait, Bahrain and Oman. Search in Arabic, Hindi, Malayalam, Tagalog and 8 more languages. 40+ fields per... | [Find nurse jobs across the Gulf posted this week](https://apify.com/fayoussef/naukrigulf-scraper/examples/nurse-jobs-gulf-last-7-days?fpr=youssef) | [Guide](actors/naukrigulf-scraper.md) |
| [GitHub Developer Lead Finder & Email Enricher](https://apify.com/fayoussef/github-developer-leads?fpr=youssef) | Find developers on GitHub and enrich each one with verified email, company, location, skills, and social links for recruiting and B2B outreach. | [Find TypeScript developers in London with emails](https://apify.com/fayoussef/github-developer-leads/examples/typescript-developers-london-with-emails?fpr=youssef) | [Guide](actors/github-developer-leads.md) |
| [Kijiji Dealer & Business Leads: Phones, Websites, Addresses](https://apify.com/fayoussef/kijiji-business-leads?fpr=youssef) | Turn any Kijiji.ca search into a B2B lead list: one row per dealer, property manager or local business, with phone, website, address, active ad count and sample... | - | [Guide](actors/kijiji-business-leads.md) |
| [Luma Events Scraper: New Event Alerts & Organizer Leads](https://apify.com/fayoussef/luma-events-scraper?fpr=youssef) | Get alerted to new Luma (lu.ma) events in your city or calendar, with the organizer's Instagram, LinkedIn, TikTok, X and YouTube handles. Webhook or Telegram alerts... | [Find upcoming AI events in San Francisco](https://apify.com/fayoussef/luma-events-scraper/examples/ai-events-in-san-francisco?fpr=youssef) | [Guide](actors/luma-events-scraper.md) |
| [Podcast Scraper for Guest Booking: Shows & Host Emails](https://apify.com/fayoussef/podcast-guest-finder?fpr=youssef) | Find podcasts that book guests, with the host's contact email. Search any niche across Apple Podcasts, keep active, guest-friendly shows with a public email, and let... | [Find B2B SaaS podcasts with host emails](https://apify.com/fayoussef/podcast-guest-finder/examples/b2b-saas-podcasts-with-host-emails?fpr=youssef) | [Guide](actors/podcast-guest-finder.md) |
| [Clinical Trials Scraper: ClinicalTrials.gov Data & Monitor](https://apify.com/fayoussef/clinical-trials-intelligence?fpr=youssef) | Scrape clinical trials from ClinicalTrials.gov via the official v2 API. Search 500,000+ studies by condition, sponsor, drug, phase, status and location, get 40+ fields... | - | [Guide](actors/clinical-trials-intelligence.md) |
| [11888.gr Scraper: Greek Business Phones, Emails & Websites](https://apify.com/fayoussef/11888-gr-scraper?fpr=youssef) | Scrape Greek businesses from the 11888.gr Yellow Pages by category and place: name, phones, mobile, email, website, address, GPS and WhatsApp/Viber. Search in English or... | [Accountants in Glyfada, Athens with phones and emails](https://apify.com/fayoussef/11888-gr-scraper/examples/accountants-glyfada-athens?fpr=youssef)<br>[Λογιστικά γραφεία στην Πάτρα με τηλέφωνα και email](https://apify.com/fayoussef/11888-gr-scraper/examples/logistika-grafeia-patra?fpr=youssef) | [Guide](actors/11888-gr-scraper.md) |
| [AI Account Watch: Custom Sales Trigger Alerts](https://apify.com/fayoussef/ai-account-watch?fpr=youssef) | Watch a list of companies and get alerted when one does what you describe in plain English: raises funding, hires a CMO, opens a location, gets sued. AI reads fresh... | - | [Guide](actors/ai-account-watch.md) |
| [New Business License Feed: Fresh Openings by City](https://apify.com/fayoussef/business-license-feed?fpr=youssef) | Every business, food, liquor and trade license newly issued in Chicago, Los Angeles, New York, Seattle and New Orleans, filtered to the trades you sell to, with only... | - | [Guide](actors/business-license-feed.md) |
| [Business YouTube Channel Finder: Subscribers & Activity](https://apify.com/fayoussef/business-youtube-channel-finder?fpr=youssef) | Find the YouTube channel of any business from its website, name or a Google Maps dataset. Get subscribers, videos, views, join date, latest upload and socials, verified... | [Find YouTube channels of plumbing and HVAC companies](https://apify.com/fayoussef/business-youtube-channel-finder/examples/home-services-youtube-channels?fpr=youssef) | [Guide](actors/business-youtube-channel-finder.md) |
| [Hiring Signal Alerts: New Jobs at Companies You Watch](https://apify.com/fayoussef/company-domain-to-job-postings?fpr=youssef) | Watch a list of company domains and get alerted when they post a new job matching your keywords. Finds each company's Greenhouse, Lever, Ashby, Recruitee... | [Pull remote jobs from a list of company domains](https://apify.com/fayoussef/company-domain-to-job-postings/examples/remote-jobs-from-a-prospect-list?fpr=youssef) | [Guide](actors/company-domain-to-job-postings.md) |
| [Greek Business Leads: New Business Alerts from XO.gr](https://apify.com/fayoussef/xo-gr-scraper?fpr=youssef) | Get Greek business leads from xo.gr (Chrysos Odigos, the Greek Yellow Pages) by category and place, and get alerted when new businesses appear. Phones, mobile, email... | [Lawyers in Athens with phones, emails and websites](https://apify.com/fayoussef/xo-gr-scraper/examples/lawyers-athens-phones-websites?fpr=youssef)<br>[Ηλεκτρολόγοι στη Θεσσαλονίκη με τηλέφωνα και email](https://apify.com/fayoussef/xo-gr-scraper/examples/ilektrologoi-thessaloniki?fpr=youssef) | [Guide](actors/xo-gr-scraper.md) |

More detail: [Lead Generation Actors guide](categories/lead-generation.md) | [on the website](https://automationbyexperts.com/apify/category/lead-generation?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)

## Bulk AI Tools

Run hundreds of prompts, images, voiceovers or translations in a single run.

| Actor | What it does | Example use cases | Guide |
|---|---|---|---|
| [Bulk AI Image Generator & Photo Editor: Nano Banana Pro](https://apify.com/fayoussef/bulk-ai-image-generator?fpr=youssef) | Generate hundreds of AI images from prompts or an Excel/CSV file, or edit your own product photos in bulk: white or transparent background with no AI, or lifestyle... | [Create social media ad creatives in bulk](https://apify.com/fayoussef/bulk-ai-image-generator/examples/social-media-ad-creatives?fpr=youssef)<br>[Generate product photos from an Excel or CSV catalog](https://apify.com/fayoussef/bulk-ai-image-generator/examples/product-photos-from-excel-catalog?fpr=youssef) | [Guide](actors/bulk-ai-image-generator.md) |
| [350+ AI Models: Run ChatGPT, Claude, Gemini in Bulk](https://apify.com/fayoussef/bulk-llm-runner?fpr=youssef) | Run hundreds of prompts in parallel across GPT, Claude, Gemini, Perplexity, DeepSeek, Qwen, Kimi and 350+ models, with web search, JSON columns and side-by-side model... | [Run a ChatGPT prompt for every row of a Google Sheet](https://apify.com/fayoussef/bulk-llm-runner/examples/run-chatgpt-prompts-from-google-sheet?fpr=youssef) | [Guide](actors/bulk-llm-runner.md) |
| [Bulk Text to Speech: MP3 + SRT Subtitles \| No API Key](https://apify.com/fayoussef/bulk-text-to-speech?fpr=youssef) | Convert texts or an Excel/CSV file into MP3 voiceovers with perfectly timed SRT/VTT subtitles. 322 neural voices in 75 languages, word-by-word TikTok captions... | [Generate TikTok voiceovers with word by word captions](https://apify.com/fayoussef/bulk-text-to-speech/examples/tiktok-voiceovers-word-captions?fpr=youssef) | [Guide](actors/bulk-text-to-speech.md) |
| [Translate Excel, CSV & Websites in Bulk with AI \| No API Key](https://apify.com/fayoussef/bulk-ai-translator?fpr=youssef) | Translate Excel, CSV and Google Sheets files, whole websites, PDFs and SRT/VTT subtitles into 42 languages in one run, and get the same file back translated. Pick from... | - | [Guide](actors/bulk-ai-translator.md) |
| [Ask YouTube: Bulk YouTube Video Analyzer & AI Extractor](https://apify.com/fayoussef/ask-youtube?fpr=youssef) | AI watches YouTube videos for you (picture and sound, no captions needed). Ask questions and get answers with timestamps, a combined answer across all videos, or your... | - | [Guide](actors/ask-youtube.md) |

More detail: [Bulk AI Tools guide](categories/ai-bulk-tools.md) | [on the website](https://automationbyexperts.com/apify/category/ai-bulk-tools?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)

## SEO & AI Visibility

Measure how you rank in Google - and whether ChatGPT recommends you at all.

| Actor | What it does | Example use cases | Guide |
|---|---|---|---|
| [SEO Audit + AI Crawler Check: SEO, GEO & AEO Score](https://apify.com/fayoussef/seo-geo-aeo-audit?fpr=youssef) | SEO audit and AI crawler checker in one run. See what GPTBot, ClaudeBot and PerplexityBot really receive, check robots.txt and llms.txt, validate schema, hreflang and... | [Audit a website for AI search readiness](https://apify.com/fayoussef/seo-geo-aeo-audit/examples/ai-search-readiness-audit?fpr=youssef) | [Guide](actors/seo-geo-aeo-audit.md) |
| [Google Maps Local Rank Tracker with Weekly Change Alerts](https://apify.com/fayoussef/geo-grid-local-rank-tracker?fpr=youssef) | Track where a business ranks on Google Maps across a grid, week after week. Get alerted when your Share of Local Voice drops, see which grid points you lost, and get an... | [Track a dentist's Google Maps ranking across a city](https://apify.com/fayoussef/geo-grid-local-rank-tracker/examples/dentist-google-maps-ranking-grid?fpr=youssef) | [Guide](actors/geo-grid-local-rank-tracker.md) |
| [AI Brand Visibility Tracker (ChatGPT, Perplexity & Gemini)](https://apify.com/fayoussef/ai-brand-visibility-tracker?fpr=youssef) | Is AI recommending you or your competitors? Track brand mentions, ranking position, sentiment, share of voice and cited sources in ChatGPT, Perplexity, Gemini, Claude... | [Check if AI recommends your CRM to small businesses](https://apify.com/fayoussef/ai-brand-visibility-tracker/examples/crm-brand-visibility-in-ai-answers?fpr=youssef) | [Guide](actors/ai-brand-visibility-tracker.md) |
| [llms.txt Generator: llms-full.txt for Any Website (AI SEO)](https://apify.com/fayoussef/llms-txt-generator?fpr=youssef) | Generate a spec-compliant llms.txt and llms-full.txt for any website in one run. Crawls your sitemap or internal links, extracts every page's title, meta description and... | [Generate llms.txt and llms-full.txt for any website](https://apify.com/fayoussef/llms-txt-generator/examples/generate-llms-txt-for-any-website?fpr=youssef) | [Guide](actors/llms-txt-generator.md) |

More detail: [SEO & AI Visibility guide](categories/seo-ai-visibility.md) | [on the website](https://automationbyexperts.com/apify/category/seo-ai-visibility?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)

## Developer Tools & APIs

A universal scraping API, change monitoring, and VAT and license compliance monitors.

| Actor | What it does | Example use cases | Guide |
|---|---|---|---|
| [Dataset Diff & Change Monitor: Only New Items From Any Actor](https://apify.com/fayoussef/dataset-diff?fpr=youssef) | Turn any Apify Actor, Task or dataset into a change monitor: get only the new, changed and removed items since the last run, deduplicated across runs. Push the delta to... | - | [Guide](actors/dataset-diff.md) |
| [VIES VAT Number Validator: Bulk EU VAT Check & Monitor](https://apify.com/fayoussef/eu-vat-compliance-monitor?fpr=youssef) | Bulk EU VAT number validation against VIES. Check a whole supplier or customer list, get the consultation number that proves you checked, and get alerted when a VAT... | - | [Guide](actors/eu-vat-compliance-monitor.md) |
| [License Lookup & Verification: Bulk Contractor, Nurse, NPI](https://apify.com/fayoussef/license-roster-monitor?fpr=youssef) | Bulk professional license lookup and verification for contractors, nurses, electricians, real estate agents and healthcare providers (NPI). Checks a whole roster against... | - | [Guide](actors/license-roster-monitor.md) |
| [USDA Report Watcher: New WASDE & ERS Data File Alerts](https://apify.com/fayoussef/usda-report-watcher?fpr=youssef) | Get every new or updated USDA data file the moment it is published: WASDE, ERS, NASS, AMS. Detects files still marked 'not yet available', downloads XLSX, XLS, CSV and... | [Get the WASDE report the moment USDA releases it](https://apify.com/fayoussef/usda-report-watcher/examples/wasde-report-release-alerts?fpr=youssef) | [Guide](actors/usda-report-watcher.md) |
| [Website Change Monitor and Competitor Price Tracker](https://apify.com/fayoussef/website-change-monitor?fpr=youssef) | Monitor any web page for changes with a line-by-line diff, and track competitor prices: old price, new price and percent change for any product page. Keyword watching... | - | [Guide](actors/website-change-monitor.md) |
| [Invoice & Utility Bill Data Extractor: Totals, kWh, Line Items](https://apify.com/fayoussef/invoice-utility-bill-extractor?fpr=youssef) | Bulk extract vendor, dates, totals, tax, kWh and line items from invoice and utility bill PDFs and photos. Auto-detects each document, runs one or several AI models... | [Extract Invoice Data from PDFs to a Spreadsheet](https://apify.com/fayoussef/invoice-utility-bill-extractor/examples/extract-supplier-invoices-pdf-to-spreadsheet?fpr=youssef) | [Guide](actors/invoice-utility-bill-extractor.md) |
| [Tennis Abstract Scraper: ATP & WTA Match Stats](https://apify.com/fayoussef/tennis-abstract-scraper?fpr=youssef) | Scrape every ATP and WTA player's full career match log from Tennis Abstract: score, opponent, ranks, surface, level, aces, double faults, first and second serve won %... | [ATP top 50: 2026 season match stats with serve stats](https://apify.com/fayoussef/tennis-abstract-scraper/examples/atp-top-50-2026-match-stats?fpr=youssef) | [Guide](actors/tennis-abstract-scraper.md) |

More detail: [Developer Tools & APIs guide](categories/developer-tools.md) | [on the website](https://automationbyexperts.com/apify/category/developer-tools?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)

## How to run an Apify actor

**No code:** open any actor above, sign in to Apify (a free account works), fill in the form and click Start. Results download as JSON, CSV, Excel, XML or HTML.

**Python:**

```python
from apify_client import ApifyClient

client = ApifyClient("<YOUR_APIFY_TOKEN>")
run = client.actor("fayoussef/<actor-name>").call(run_input={})
items = client.dataset(run["defaultDatasetId"]).list_items().items
```

**JavaScript:**

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: '<YOUR_APIFY_TOKEN>' });
const run = await client.actor('fayoussef/<actor-name>').call({});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

**AI agents (MCP):** connect `https://mcp.apify.com?tools=fayoussef/<actor-name>` in Claude, ChatGPT, Cursor or any MCP client.

Every actor guide has a ready-to-paste example input and snippets with the real actor name.

**AI agents with no Apify account:** 69 of these actors accept agentic payments, so an agent can run them and pay per run with USDC (x402) or a Skyfire token. See [Web scraping APIs for AI agents](agentic-payments.md).

## FAQ

### What is an Apify actor?

An actor is a cloud program that runs on the [Apify](https://apify.com/?fpr=youssef) platform. It takes an input (a URL, a search term, a list of products), does the scraping or automation, and stores the results in a dataset you can download or read through an API.

### Are these scrapers free to try?

Yes. Every actor can be started with a free Apify account. Free runs have usage limits, and bigger jobs need an [Apify plan](https://apify.com/pricing?fpr=youssef). Current rates are shown on each Store page.

### Do I need to know how to code?

No. Each actor has an input form in the Apify Console. Code is optional, for people who want to call the actors from their own apps.

### Can ChatGPT, Claude or other AI agents use these actors?

Yes, through the Apify MCP server. Add `https://mcp.apify.com?tools=fayoussef/<actor-name>` to any MCP client and the agent can run the actor and read the data.

### How do I schedule a scraper or send the data somewhere?

Save your input as a task in the Apify Console, add a schedule, and connect an integration such as Make, Zapier, n8n, Google Drive or a webhook.

### Can I get a scraper for a site that is not listed?

Yes. Youssef Farhan builds custom scrapers and automations. See below.

## Need a custom scraper?

- Email: youssefarhan24@gmail.com
- Website: [AutomationByExperts](https://automationbyexperts.com/?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)
- Got a site in mind? [Suggest it here](https://automationbyexperts.com/apify?utm_source=github&utm_medium=referral&utm_campaign=web-scraping-apis)

## License

The catalog text and code snippets are MIT licensed. Actor names and Store content belong to their author.
