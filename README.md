# Mercado Livre & Amazon BR Coupon Code Checker

Coupon sites list hundreds of Mercado Livre and Amazon Brazil codes, and many of them are dead, expired or just "click the link" bait. **This Actor checks each code live in the store's own coupon box**, the same way you would type it in the store's coupon box ("Inserir código" on Mercado Livre, "Cupom de desconto" at the Amazon checkout), and tells you if it works.

**[Run it on Apify](https://apify.com/pomlabs/mercadolivre-coupon-checker?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)**: no install, no login, free credit on a new Apify account.

## What you get

| Field | Example |
|---|---|
| `status` | `valid`, `expired`, `invalid`, `exists_not_applicable` (Amazon: the code exists but does not apply to our test item, so it is real but restricted to some products). `error`, `rate_limited`, `validator_offline` and `invalid_input` are never charged |
| `valid` | `true` / `false` |
| `storeMessage` | The exact message Mercado Livre shows ("Pronto! Você já adicionou seu cupom.", "O cupom não está mais disponível.", "Confira se o cupom está correto") |
| `discount` | `30% OFF` |
| `discountPercent` / `discountAmountBRL` | `30` / `null` |
| `minimumPurchaseBRL`, `minimumPurchaseText` | `0`, "Sem compra mínima." |
| `maxDiscountBRL`, `maxDiscountText` | `500`, "Limite de R$ 500" |
| `startsAt`, `expiresAt` | `2026-11-10T03:00Z`, `2026-12-11T02:59:59Z` |
| `appliesTo` | "Em produtos selecionados" |
| `eligibleProductsUrl` | Link to the products the coupon applies to |
| `campaignId` | Mercado Livre campaign id |

Terms (discount, limits and dates) are returned for working Mercado Livre codes. For Amazon you get the status and the store message.

## Pricing

**$0.01 per code checked.** No store account needed on your side. Pick the store with the `store` field.

That is the free-plan price; Apify paid plans (Bronze, Silver, Gold) pay less per item.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~mercadolivre-coupon-checker/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"codes": ["MELIACHA30", "MELIGAMER", "NAOEXISTE123"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/mercadolivre-coupon-checker").call(run_input={"codes": ["MELIACHA30", "MELIGAMER", "NAOEXISTE123"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add mercadolivre-coupon-chec "https://mcp.apify.com?tools=pomlabs/mercadolivre-coupon-checker" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

- [YouTube Transcript Scraper: Translate, No Login · $3/1K](https://apify.com/pomlabs/youtube-transcript-scraper?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [Instagram Transcript Scraper: Reels, TikTok, Facebook, Hook](https://apify.com/pomlabs/social-video-transcript?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [Reddit Scraper: Deleted & Removed, Mods, Hidden Profiles](https://apify.com/pomlabs/reddit-posts-comments-scraper?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [LinkedIn Company Scraper (No Cookies): Posts, Similar Companies](https://apify.com/pomlabs/linkedin-company-scraper?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [YouTube Comments Scraper + Replies, Shorts · No API Key · $1/1K](https://apify.com/pomlabs/youtube-comments-scraper?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [Instagram Profile Scraper: Exact Followers, Reels Views](https://apify.com/pomlabs/instagram-profile-data?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [LinkedIn Profile Scraper (No Cookies) + Similar Profiles](https://apify.com/pomlabs/linkedin-profile-scraper?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [Threads Scraper: Keyword Search, Posts & Profiles · No Login](https://apify.com/pomlabs/threads-scraper?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [AliExpress Scraper: Exact Units Sold, Prices, Search · $1/1K](https://apify.com/pomlabs/aliexpress-scraper?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [AI Brand Visibility Tracker - ChatGPT, Claude & Perplexity](https://apify.com/pomlabs/ai-brand-visibility?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [Page Time Machine · Wayback Diff + AI · No Login · $2.5/1K](https://apify.com/pomlabs/page-time-machine?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [Video Downloader: TikTok No Watermark, Instagram, YouTube, X](https://apify.com/pomlabs/video-downloader?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [NSFW Image Detector & Image Tagger - Moderation + Categories](https://apify.com/pomlabs/image-moderation-tagger?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)
- [Google Trends Scraper: Related Queries, No 429 · $2/1K](https://apify.com/pomlabs/google-trends-scraper?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker)

Full documentation, input fields and output format: [Mercado Livre & Amazon BR Coupon Code Checker on Apify](https://apify.com/pomlabs/mercadolivre-coupon-checker?utm_source=github&utm_medium=readme&utm_campaign=mercadolivre-coupon-checker).
