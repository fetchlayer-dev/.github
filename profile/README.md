# FetchLayer: the public-data API for 41 platforms

<p align="center">
<a href="https://fetchlayer.dev/">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fetchlayer-dev/.github/main/profile/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/fetchlayer-dev/.github/main/profile/assets/banner-light.svg">
  <img alt="FetchLayer: every social platform, one structured API" src="https://raw.githubusercontent.com/fetchlayer-dev/.github/main/profile/assets/banner.png" width="100%">
</picture>
</a>
</p>

<p align="center">
<a href="https://fetchlayer.dev/"><picture><source media="(prefers-color-scheme: light)" srcset="https://fetchlayer.dev/api/badge/tile/requests.svg?theme=light"><img alt="FetchLayer Requests today (live)" src="https://fetchlayer.dev/api/badge/tile/requests.svg?theme=dark" width="200"></picture></a>&nbsp;
<a href="https://status.fetchlayer.dev/"><picture><source media="(prefers-color-scheme: light)" srcset="https://fetchlayer.dev/api/badge/tile/uptime.svg?theme=light"><img alt="FetchLayer Uptime, 30 days (live)" src="https://fetchlayer.dev/api/badge/tile/uptime.svg?theme=dark" width="200"></picture></a>&nbsp;
<a href="https://fetchlayer.dev/mcp"><picture><source media="(prefers-color-scheme: light)" srcset="https://fetchlayer.dev/api/badge/tile/mcp-tools.svg?theme=light"><img alt="FetchLayer MCP tools (live)" src="https://fetchlayer.dev/api/badge/tile/mcp-tools.svg?theme=dark" width="200"></picture></a>&nbsp;
<a href="https://fetchlayer.dev/documentation"><picture><source media="(prefers-color-scheme: light)" srcset="https://fetchlayer.dev/api/badge/tile/platforms.svg?theme=light"><img alt="FetchLayer Platforms (live)" src="https://fetchlayer.dev/api/badge/tile/platforms.svg?theme=dark" width="200"></picture></a>
</p>

**[FetchLayer](https://fetchlayer.dev/)** is one API for public data from Reddit, X (Twitter), Instagram, TikTok, YouTube, Google, Amazon, app stores, review sites and more. Each endpoint returns clean JSON. You pay per request, starting with 30 free requests, no card and no contract. It's built and run by HootCodes LTD at [fetchlayer.dev](https://fetchlayer.dev/).

## Quick start

**Use it from your AI agent (no code):**

```bash
npx fetchlayer
```

This finds Claude Code, Codex, Cursor, VS Code, Antigravity, OpenCode and Hermes on your machine, signs you up free and adds the FetchLayer MCP server to each one. To set it up around one platform, add its name: `npx fetchlayer reddit`, `npx fetchlayer x`, `npx fetchlayer amazon`.

**Use it from code:**

1. Get a free API key at [fetchlayer.dev](https://fetchlayer.dev/). It includes 30 free requests.
2. Call any endpoint:

```bash
curl -X POST https://api.fetchlayer.dev/reddit/search \
  -H "Authorization: Bearer $FETCHLAYER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "web scraping api", "limit": 3}'
```

The response is JSON, with `items[]` holding `title`, `score`, `permalink` and more. Full reference: [FetchLayer API documentation](https://fetchlayer.dev/documentation).

## Official SDKs

| SDK | Install | Docs |
| --- | --- | --- |
| **[FetchLayer JavaScript & TypeScript SDK](https://github.com/fetchlayer-dev/fetchlayer-js)**: all 41 platforms, one typed client | `npm i @fetchlayer/sdk` | [API documentation](https://fetchlayer.dev/documentation) |
| **[FetchLayer Python SDK](https://github.com/fetchlayer-dev/fetchlayer-python)**: all 41 platforms, sync and async | `pip install fetchlayer` | [PyPI](https://pypi.org/project/fetchlayer/) |
| **[FetchLayer Go SDK](https://github.com/fetchlayer-dev/fetchlayer-go)**: all 41 platforms, typed, standard library only | `go get github.com/fetchlayer-dev/fetchlayer-go` | [pkg.go.dev](https://pkg.go.dev/github.com/fetchlayer-dev/fetchlayer-go) |
| **[FetchLayer Rust SDK](https://github.com/fetchlayer-dev/fetchlayer-rust)**: all 41 platforms, async and blocking | `cargo add fetchlayer` | [docs.rs](https://docs.rs/fetchlayer) |
| [FetchLayer Reddit SDK (JS/TS)](https://github.com/fetchlayer-dev/reddit-scraper-js) | `npm i @fetchlayer/reddit` | [Reddit API docs](https://fetchlayer.dev/documentation/reddit) |
| [FetchLayer Twitter/X SDK (JS/TS)](https://github.com/fetchlayer-dev/twitter-scraper-js) | `npm i @fetchlayer/twitter` | [Twitter/X API docs](https://fetchlayer.dev/documentation/twitter) |
| [FetchLayer X (Twitter) Search API](https://github.com/fetchlayer-dev/twitter-search-api): real-time tweet search, operators, live monitor | `npm i @fetchlayer/twitter` | [X search landing page](https://fetchlayer.dev/twitter-scraper) |
| [FetchLayer TikTok SDK (JS/TS)](https://github.com/fetchlayer-dev/tiktok-scraper-js) | `npm i @fetchlayer/tiktok` | [TikTok API docs](https://fetchlayer.dev/documentation/tiktok) |
| [FetchLayer YouTube SDK (JS/TS)](https://github.com/fetchlayer-dev/youtube-scraper-js) | `npm i @fetchlayer/youtube` | [YouTube API docs](https://fetchlayer.dev/documentation/youtube) |
| [FetchLayer App Store SDK (JS/TS)](https://github.com/fetchlayer-dev/appstore-scraper-js) | `npm i @fetchlayer/appstore` | [App Store API docs](https://fetchlayer.dev/documentation/appstore) |

## Use FetchLayer from AI agents (MCP)

The [FetchLayer MCP server](https://fetchlayer.dev/mcp) gives Claude, ChatGPT, Cursor and other MCP clients tools for every platform below, using the same API key.

## Platforms

- **Social:** [Reddit](https://fetchlayer.dev/reddit-scraper) · [X / Twitter](https://fetchlayer.dev/twitter-scraper) · [Instagram](https://fetchlayer.dev/instagram-scraper-api) · [TikTok](https://fetchlayer.dev/tiktok-scraper-api) · [YouTube](https://fetchlayer.dev/youtube-comments-api) · [Threads](https://fetchlayer.dev/threads-api) · [Bluesky](https://fetchlayer.dev/bluesky-api) · [Weibo](https://fetchlayer.dev/weibo-api) · [Douyin](https://fetchlayer.dev/douyin-api) · [Link in Bio](https://fetchlayer.dev/link-in-bio-api)
- **Search & AI visibility:** [Google Search](https://fetchlayer.dev/google-search-api) · [Bing](https://fetchlayer.dev/bing-search-api) · [DuckDuckGo](https://fetchlayer.dev/duckduckgo-search-api) · [ChatGPT, Gemini, AI Overviews and more](https://fetchlayer.dev/ai-visibility-api)
- **Reviews:** [App Store](https://fetchlayer.dev/app-store-reviews-api) · [Google Play](https://fetchlayer.dev/google-play-reviews-api) · [Google Maps](https://fetchlayer.dev/google-maps-reviews-api) · [Trustpilot](https://fetchlayer.dev/trustpilot-reviews-api) · [Glassdoor](https://fetchlayer.dev/glassdoor-reviews-api) · [Tripadvisor](https://fetchlayer.dev/tripadvisor-reviews-api) · [Goodreads](https://fetchlayer.dev/goodreads-api) · [Product Hunt](https://fetchlayer.dev/product-hunt-api)
- **Ad libraries:** [Facebook](https://fetchlayer.dev/facebook-ad-library-api) · [Google](https://fetchlayer.dev/google-ad-library-api) · [TikTok](https://fetchlayer.dev/tiktok-ad-library-api) · [LinkedIn](https://fetchlayer.dev/linkedin-ad-library-api)
- **E-commerce:** [Amazon](https://fetchlayer.dev/amazon-product-api) · [eBay](https://fetchlayer.dev/ebay-api) · [AliExpress](https://fetchlayer.dev/aliexpress-api) · [Temu](https://fetchlayer.dev/temu-api) · [Shopify stores](https://fetchlayer.dev/shopify-store-api) · [WooCommerce stores](https://fetchlayer.dev/woocommerce-store-api) · [Facebook Marketplace](https://fetchlayer.dev/facebook-marketplace-api)
- **Travel & jobs:** [Airbnb](https://fetchlayer.dev/airbnb-api) · [Booking.com](https://fetchlayer.dev/booking-api) · [Flights](https://fetchlayer.dev/flight-search-api) · [Upwork jobs](https://fetchlayer.dev/upwork-jobs-api)
- **Makers & more:** [Printables](https://fetchlayer.dev/printables-api) · [MakerWorld](https://fetchlayer.dev/makerworld-api) · [Email Finder](https://fetchlayer.dev/email-finder-api) · [Web Unblocker](https://fetchlayer.dev/web-unblocker-api)

## FetchLayer for enterprise

<a href="https://fetchlayer.dev/enterprise"><img alt="FetchLayer Enterprise: dedicated platforms, guaranteed throughput" src="https://raw.githubusercontent.com/fetchlayer-dev/.github/main/profile/assets/enterprise.svg" width="100%"></a>

Running a platform at volume? [FetchLayer Enterprise](https://fetchlayer.dev/enterprise) gives that platform infrastructure set up for your account alone, and every other platform keeps working on the same key.

- **Dedicated platforms** from $400 a month: up to 5 requests a second, with 500k requests a month included. Instagram, TikTok, Reddit, X, Amazon, Google Maps and more.
- **Blocks of guaranteed throughput:** each adds about 21 requests a second, sustained, roughly 55M a month.
- **99.95% monthly uptime** on your dedicated platforms, with a private status page.
- **24-hour support** on Slack or Telegram, from the people who run your setup.
- **Price held up to 12 months**, in writing, month to month.
- **Failed requests are never billed.**
- **Live in 1 to 3 hours:** your keys work at checkout and nothing changes on your side.

[Build your plan →](https://fetchlayer.dev/enterprise#build) · [Contact us](https://fetchlayer.dev/contact)

## Links

[Website](https://fetchlayer.dev/) · [Documentation](https://fetchlayer.dev/documentation) · [Pricing](https://fetchlayer.dev/pricing) · [MCP server](https://fetchlayer.dev/mcp) · [Blog](https://fetchlayer.dev/blog) · [llms.txt](https://fetchlayer.dev/llms.txt) · [X @fetchlayerdev](https://x.com/fetchlayerdev)
