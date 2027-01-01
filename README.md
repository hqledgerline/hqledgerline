# Ledgerline Data

**UK and EU public data, ready to use: government tenders, visa sponsors, food hygiene ratings, grants and website technology stacks.**

We turn official registers, open data APIs and public websites into clean, structured datasets you can use in a spreadsheet, CRM, pipeline or AI agent.

## Actors on Apify

| Actor | What it does |
| --- | --- |
| [UK Tenders Scraper – Contracts Finder & Find a Tender](https://apify.com/ledgerlinehq/uk-public-contracts-intel) | Search UK government tenders, planning notices and awards by keyword, buyer, CPV, region, stage and value, and monitor new notices. |
| [UK Visa Sponsor Register Scraper – Licensed Sponsors](https://apify.com/ledgerlinehq/uk-visa-sponsor-register) | Search licensed worker and student sponsors by town, route and rating, and track added, removed or changed employers. |
| [UK Food Hygiene Ratings Scraper – FSA Register](https://apify.com/ledgerlinehq/uk-food-hygiene-leads) | Export official FSA food hygiene ratings for restaurants, cafes, pubs, hotels and food shops by town or postcode area. |
| [UK & EU Grants Scraper – Find a Grant, UKRI & EU Funding](https://apify.com/ledgerlinehq/uk-eu-grants-monitor) | Find open funding from Find a Grant, UKRI, Innovate UK and the EU Funding & Tenders portal, and monitor new matches. |
| [Tech Stack Detector – Wappalyzer & BuiltWith Alternative](https://apify.com/ledgerlinehq/b2b-domain-intel-mcp) | Detect the CMS, ecommerce, analytics, CDN, hosting and email providers behind company websites. |

All Actors: [apify.com/ledgerlinehq](https://apify.com/ledgerlinehq)

## Pricing

Since 30 December 2026, these Actors have used pay-per-event pricing. The links lead to each Actor's Pricing tab, which shows the current prices.

| Actor | Pay-per-event pricing (USD) |
| --- | --- |
| [UK Tenders Scraper](https://apify.com/ledgerlinehq/uk-public-contracts-intel/pricing) | Contract Notice Extracted: $0.005 per event |
| [UK Visa Sponsor Register Scraper](https://apify.com/ledgerlinehq/uk-visa-sponsor-register/pricing) | Sponsor Record: $0.002 per event<br>Sponsor Change: $0.008 per event |
| [UK Food Hygiene Ratings Scraper](https://apify.com/ledgerlinehq/uk-food-hygiene-leads/pricing) | Food Establishment Extracted: $0.003 per event |
| [UK & EU Grants Scraper](https://apify.com/ledgerlinehq/uk-eu-grants-monitor/pricing) | Grant Opportunity: $0.005 per event<br>New Grant Opportunity: $0.010 per event |
| [Tech Stack Detector](https://apify.com/ledgerlinehq/b2b-domain-intel-mcp/pricing) | Domain Enriched: $0.002 per event |

Each Actor also charges an Actor start event of $0.00005 per GB of memory, with a minimum of one start event. Apify platform usage is included in these prices and is not charged separately to the user. Set a result limit and a maximum charge per run to control spending.

## Examples and guides

- [UK open data examples for Apify](https://github.com/hqledgerline/uk-open-data-apify-examples): Python scripts, example inputs, CSV export and MCP setup.
- [How to monitor new UK government tenders automatically](https://github.com/hqledgerline/uk-open-data-apify-examples/blob/main/guides/monitor-uk-government-tenders.md)
- [How to track new UK visa sponsor licences automatically](https://github.com/hqledgerline/uk-open-data-apify-examples/blob/main/guides/track-uk-visa-sponsor-licences.md)
- [How to export UK food hygiene ratings to CSV](https://github.com/hqledgerline/uk-open-data-apify-examples/blob/main/guides/export-uk-food-hygiene-ratings.md)
- [How to check the technology stack of a list of company websites](https://github.com/hqledgerline/uk-open-data-apify-examples/blob/main/guides/check-website-technology-stack.md)
- [How to monitor new UK and EU grant funding opportunities](https://github.com/hqledgerline/uk-open-data-apify-examples/blob/main/guides/monitor-uk-eu-grants.md)

## Why use them

- **Official sources first**: built on government APIs and open data wherever possible.
- **Monitor mode**: schedule runs and get only what is new since last time.
- **Agent-ready**: clean field names that work well with MCP and AI agents.
- **Privacy-minded**: output is limited to organisation-level data, designed with UK GDPR in mind.

Missing a field, filter or data source? Open an issue on the relevant Actor and we will take a look.
