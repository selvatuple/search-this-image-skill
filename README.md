# SearchThisImage — OpenClaw Skill

Reverse image search skill for [OpenClaw](https://openclaw.com). Find where any image appears on the web, discover visually similar images, and identify objects, brands, and landmarks.

**Uses the official [Google Cloud Vision API](https://cloud.google.com/vision) — no scraping.** Results come directly from Google's image index (the same infrastructure behind Google Lens), not from scraping search engines or proxying third-party services. Reliable, consistent, and production-safe.

From the makers of [@SearchThisImage](https://x.com/searchthisimage) Twitter bot. Powered by [SearchThisImage](https://searchthisimage.com).

## What it does

Give your Claw the ability to:

- **Find matching pages** — every webpage where an image appears
- **Discover similar images** — visually similar images across the web
- **Identify web entities** — objects, brands, landmarks via AI
- **Check content safety** — built-in NSFW filtering
- **Search by URL or file** — supports JPG, PNG, WebP, GIF

## Setup

1. Sign up at [searchthisimage.com](https://searchthisimage.com)
2. Create an API key from your [Dashboard](https://searchthisimage.com/dashboard/keys)
3. Add to OpenClaw:

```bash
openclaw config set STI_API_KEY sti_live_xxxxx
```

## Usage

```
> where has this image been used? https://example.com/photo.jpg

> /search-this-image ~/Downloads/screenshot.png

> check if our logo appears on other sites https://mysite.com/logo.png
```

## Pricing

| Plan | Searches/mo | Rate Limit | Price |
|------|------------|------------|-------|
| Free | 25 | 3/min | $0 |
| Plus | 150 | 10/min | $5/mo |
| Pro | 1,000 | 30/min | $19/mo |
| Enterprise | Unlimited | Custom | Contact us |

See [full pricing](https://searchthisimage.com/pricing).

## Links

- [SearchThisImage](https://searchthisimage.com) — sign up & manage keys
- [API Docs](https://searchthisimage.com/docs) — full API reference
- [OpenClaw](https://openclaw.com) — AI agent platform
