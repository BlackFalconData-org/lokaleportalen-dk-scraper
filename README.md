# Lokaleportalen Denmark Scraper [Just 💰$0.79/1k]

Extract structured data from [lokaleportalen.dk](https://lokaleportalen.dk) — Danish commercial premises for rent by category and area. Get addresses, floor areas in m², rent figures and landlord contacts where listed. Incremental mode delivers only new or changed listings on scheduled runs.

**[Lokaleportalen Denmark Scraper [Just 💰$0.79/1k] on Apify →](https://apify.com/blackfalcondata/lokaleportalen-dk-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 📝 description format, and more.

**Detail enrichment** — Fetch full descriptions, structured metadata for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run duplicate detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Limit the description length per listing to reduce output size.

**Result cap** — Stop after N listings (up to 1.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Use consistent field names to compare listings across runs.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from lokaleportalen.dk on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from lokaleportalen.dk.

**Change monitoring**
Use incremental mode to monitor new and changed listings across scheduled runs.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "kontorlokaler",
  "maxResults": 100,
  "includeDetails": true,
  "descriptionMaxLength": 0,
  "compact": false,
  "excludeEmptyFields": false,
  "incrementalMode": false,
  "skipReposts": false,
  "notifyOnlyChanges": false,
  "notificationLimit": 5,
  "descriptionFormat": "all"
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Premises category as it appears in the site's URL, e.g. kontorlokaler, butikslokaler, lagerlokaler, produktionslokaler. Leave empty to get all premises for rent. |
| `location` | string | — | Area as it appears in the site's URL, e.g. koebenhavn, aarhus, odense-c. Leave empty for all of Denmark. |
| `maxResults` | integer | `100` | Maximum total results (0 = unlimited). |
| `startUrls` | array | `[]` | Paste lokaleportalen.dk search-results URLs, e.g. https://www.lokaleportalen.dk/kontorlokaler/odense or https://www.lokaleportalen.dk/lokaler-til-leje/aarhus. Each URL becomes its own search task; results are merged and deduped by listing ID across all URLs. When provided, startUrls REPLACE the query/location fields (each supported URL becomes one task; unsupported URLs are skipped, and if none is supported the run stops with an input error). |
| `includeDetails` | boolean | `true` | Fetch full listing details. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N chars. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to a value derived from search inputs (queries, locations, startUrls) so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `skipReposts` | boolean | `false` | When incremental, skip listings whose content matches an expired listing from a prior run (cross-run duplicate detection). |
| `emitUnchanged` | boolean | `false` | When incremental mode is on, also emit listings whose content has not changed since the last run. |
| `emitExpired` | boolean | `false` | When incremental mode is on, also emit listings that were seen before but are no longer found. |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED listings. Has no effect outside incremental mode. |
| `notificationLimit` | integer | `5` | Maximum number of listings included in each notification message (1–20). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |
| `descriptionFormat` | enum | `"all"` | Choose which representation of the listing description to include. `all` keeps every variant; the others keep only the selected one. |

---

## Output fields

The full schema lists 41 fields. Output depends on your settings and the data available for each listing.

- `listingId`
- `url`
- `sourceUrl`
- `portalUrl`
- `title`
- `address`
- `street`
- `postalCode`
- `city`
- `municipality`
- `listingType`
- `propertyType`
- `size`
- `areaM2`
- `maxAreaM2`
- `pricePerMonth`
- `priceDisplay`
- `priceDkk`
- `priceFrequency`
- `yearlyRentDkk`
- `rentPerM2YearDkk`
- `priceCurrency`
- `operatingCostsIncluded`
- `datePosted`
- `dateModified`
- `listing`
- `landlord`
- `facts`
- `description`
- `seoText`
- `images`
- `imageUrl`
- `relatedListings`
- `detailEnriched`
- `scrapedAt`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `source`
- `contentHash`
- `changeType`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "listingId": "303348",
  "url": "https://www.lokaleportalen.dk/leje/kontorlokaler/ballerup/303348-industriparken",
  "sourceUrl": "https://www.lokaleportalen.dk/leje/kontorlokaler/ballerup/303348-industriparken",
  "portalUrl": "https://www.lokaleportalen.dk/leje/kontorlokaler/ballerup/303348-industriparken",
  "title": "Kontor til leje, Ballerup, Industriparken 22",
  "address": "Ballerup, Industriparken 22",
  "street": "Industriparken 22",
  "postalCode": "2750",
  "city": "Ballerup",
  "municipality": "Storkøbenhavn",
  "listingType": "rent",
  "propertyType": "Kontor"
}
```

*Truncated — full records contain 41 fields. See Output fields for the complete schema.*

**[Try Lokaleportalen Denmark Scraper [Just 💰$0.79/1k] now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/lokaleportalen-dk-scraper?fpr=1h3gvi)**

---

## Pricing

The table below lists the chargeable events.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.0015 |
| Result | $0.00079 |

See the [actor on Apify](https://apify.com/blackfalcondata/lokaleportalen-dk-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape lokaleportalen.dk?**
Use this actor on Apify to extract structured data from lokaleportalen.dk. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get lokaleportalen.dk data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape lokaleportalen.dk?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check lokaleportalen.dk's terms of service for your specific use case.

**How much does it cost?**
Check the pricing table and the current Store listing for all applicable charges, including any start fee.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Lokaleportalen Denmark Scraper [Just 💰$0.79/1k]](https://apify.com/blackfalcondata/lokaleportalen-dk-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 12*
