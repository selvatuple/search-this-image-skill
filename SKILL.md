---
name: search-this-image
description: Reverse image search via official Google Cloud Vision API — no scraping. Find where any image appears on the web, discover visually similar images, and identify web entities.
emoji: 🔎
user_invocable: true
dependencies:
  binaries:
    - curl
    - jq
  optional_binaries: []
  config_keys:
    - STI_API_KEY
---

## Purpose

Search the web by image. Given an image URL or file, find matching pages, visually similar images, web entities (objects, brands, landmarks), and best-guess labels.

**How it works:** SearchThisImage uses the official [Google Cloud Vision API](https://cloud.google.com/vision) — specifically the Web Detection feature. No scraping, no browser automation, no third-party search engine proxying. Results come directly from Google's image index, the same infrastructure behind Google Lens. This means reliable, consistent results without the fragility or legal gray areas of scraping-based approaches.

From the makers of [@SearchThisImage](https://x.com/searchthisimage) Twitter bot.

Built-in NSFW filtering via Google SafeSearch detection.

## When to Use

- User asks "where has this image been used" or "find this image online"
- User wants to reverse image search a URL or uploaded file
- User asks to identify what's in an image (objects, brands, landmarks)
- User wants to check if an image appears on other websites
- User asks to find visually similar images
- User needs NSFW/content safety check on an image

## Behavior

### Step 1: Determine the Image Source

Identify the image from one of these sources (in priority order):

1. **Image URL in the message** — e.g., `https://example.com/photo.jpg`
2. **File path** — e.g., `/path/to/image.jpg` or a recently saved/downloaded file
3. **Ask the user** — "Which image would you like me to search? Provide a URL or file path."

Supported formats: JPG, PNG, WebP, GIF.

### Step 2: Search by Image URL

If the user provided an image URL:

```bash
API_KEY="${STI_API_KEY:-}"

RESPONSE=$(curl -s -X POST "https://api.searchthisimage.com/api/v1/search/url" \
  -H "Content-Type: application/json" \
  -H "X-API-Key: $API_KEY" \
  -d "{\"image_url\": \"$IMAGE_URL\"}")

STATUS=$(echo "$RESPONSE" | jq -r '.status')
```

### Step 3: Search by File Upload

If the user provided a local file:

```bash
API_KEY="${STI_API_KEY:-}"

RESPONSE=$(curl -s -X POST "https://api.searchthisimage.com/api/v1/search/upload" \
  -H "X-API-Key: $API_KEY" \
  -F "file=@$FILE_PATH")

STATUS=$(echo "$RESPONSE" | jq -r '.status')
```

### Step 4: Handle NSFW Block

If `status` is `"blocked"`:

```bash
NSFW_REASON=$(echo "$RESPONSE" | jq -r '.nsfw_reason')
```

Tell the user: "This image was flagged as potentially unsafe ({reason}). The search was blocked."

### Step 5: Show Results

If `status` is `"success"`, parse and display the results:

```bash
# Extract result counts
PAGES=$(echo "$RESPONSE" | jq '.results.pages_with_matching_images | length')
SIMILAR=$(echo "$RESPONSE" | jq '.results.visually_similar_images | length')
ENTITIES=$(echo "$RESPONSE" | jq '.results.web_entities | length')
LABELS=$(echo "$RESPONSE" | jq -r '.results.best_guess_labels | join(", ")')
```

Format the response as:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  SearchThisImage Results
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Best Guess: {labels}

Matching Pages ({count}):
  {title} — {url}
  {title} — {url}
  ...

Visually Similar Images ({count}):
  {url}
  {url}
  ...

Web Entities ({count}):
  {entity_name} (score: {score})
  {entity_name} (score: {score})
  ...
```

**Display rules:**
- Show up to 10 matching pages with title and URL
- Show up to 8 visually similar image URLs
- Show all web entities sorted by score descending
- If best_guess_labels is empty, omit that line
- If any section has 0 results, show "None found" for that section

### Step 6: Follow-Up

After showing results, offer:
- "Want me to open any of these pages?"
- "I can search another image if you have one."

## Agent Mode (Non-Interactive)

When another skill or the agent needs image search results programmatically:

1. Run the search (URL or upload)
2. Return the raw JSON response — no formatting
3. Do not prompt for follow-up

Detection: If the request comes from another skill or is part of a larger workflow (e.g., "check if this product image is being used elsewhere and then..."), use agent mode.

## Error Handling

| Situation | Response |
|-----------|----------|
| No API key configured | "You need a SearchThisImage API key. Sign up free at https://searchthisimage.com, then create a key from your Dashboard. Run: `openclaw config set STI_API_KEY sti_live_xxxxx`" |
| Invalid image URL (400) | "The image URL couldn't be processed. Make sure it's a direct link to a JPG, PNG, WebP, or GIF." |
| Auth failed (401) | "Your API key is invalid or revoked. Check your key at https://searchthisimage.com/dashboard/keys" |
| Quota exceeded (402) | "You've hit your monthly search limit. Upgrade your plan at https://searchthisimage.com/pricing" |
| Rate limited (429) | Wait 10s and retry once. If still limited: "Rate limit reached. Try again in a moment." |
| Search failed (400 other) | "Search failed: {detail}. Try a different image or check that the URL is accessible." |

## Examples

**Search by URL:**
```
User: where is this image used? https://example.com/photo.jpg
→ Search by URL, show matching pages, similar images, entities
```

**Search by file:**
```
User: /search-this-image ~/Downloads/product-shot.png
→ Upload file, show results
```

**Brand monitoring:**
```
User: check if our logo appears anywhere online https://mysite.com/logo.png
→ Search, focus on matching pages in the output
```

**Identify contents:**
```
User: what is in this image? https://example.com/landmark.jpg
→ Search, focus on web entities and best guess labels
```

## Configuration

| Config Key | Required | Description |
|-----------|----------|-------------|
| `STI_API_KEY` | Yes | API key from https://searchthisimage.com/dashboard/keys |

Get an API key:
1. Sign up at https://searchthisimage.com
2. Go to Dashboard → API Keys
3. Click "Create API Key"
4. Add to OpenClaw config: `openclaw config set STI_API_KEY sti_live_xxxxx`
