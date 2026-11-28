# AI-managed online shop

A complete store: customer storefront, an AI chat assistant, a free-promotion studio and an admin panel.
Only dependency: Express. Needs Node 18+. Uses local JSON files by default, with optional Upstash Redis persistence for hosts with ephemeral disks.

## Run it

```bash
npm install
ADMIN_PASSWORD=choose-a-password GEMINI_API_KEY=your-key node server.js
```

- Shop: http://localhost:3000
- Admin: http://localhost:3000/admin (log in with ADMIN_PASSWORD)
- Get a free Gemini key at https://aistudio.google.com/apikey (free tier is enough to start).
- Without a key the shop still works and the chat answers basic shipping/returns/payment questions.

Optional environment variables: `PORT`, `SITE_URL` (your public URL, used in promo links and sitemap),
`GEMINI_MODEL`, `AUTOPILOT=off` (turn off the daily promo drafts), and `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` for optional Telegram alerts.

Persistence is optional. Set both `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` to use Upstash Redis.
Set neither to use local `data/` files. Setting only one stops startup with an error.

## Results, A/B tests, Telegram alerts

- Share links with `?ref=tiktok`, `?ref=pinterest`, `?ref=instagram`, etc. The source is saved for 7 days and credits visits, add-to-carts, orders and waitlist signups. `utm_source` works too.
- Admin > Results shows source performance and the A/B comparison. Use the 7/30/90-day buttons to change the window.
- A/B tests: Admin > Products > A/B test. Pick "Product headline" or "Offer line", then enter variant A and variant B. Visitors are assigned 50/50 and keep the same variant.
- A/B results say "not enough data" until each variant has 100 visits.
- Weekly AI review uses the last 7 days. Below 100 total visits it says there is not enough data and does not call Gemini.
- Telegram alerts are off unless both `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are set. They send a short message for a new order, a new waitlist signup, and the first time a chat needs a human. Alerts never block or fail a customer request, and the token is never logged.

## Persistence (optional Upstash Redis)

- Default: JSON files in `data/`, written atomically.
- With both Upstash variables set, the app loads these keys at startup: `shop:products`, `shop:settings`, `shop:orders`, `shop:waitlist`, `shop:chats`, `shop:promo`, `shop:subscribers`, `shop:autopilot`, `shop:results`.
- Missing Redis keys fall back to the matching local file or an empty default. The next save writes them to Redis.
- Saves write the local file first, then update Redis. If Redis is unreachable, the local file is kept and the next save retries.
- If Upstash is configured but the initial load fails, startup stops instead of silently using the ephemeral disk.
- `GET /healthz` returns `{"ok":true,"storage":"local"}` or `{"ok":true,"storage":"upstash"}`. It never exposes the Redis URL or token.
- Keep `UPSTASH_REDIS_REST_TOKEN` in your host's environment variables, never in the repo. Use one app instance; the in-memory cache assumes a single writer.

## What the AI agent does

| Job | How |
|---|---|
| Chats with customers | Chat bubble on the shop. Knows your products, shipping, returns, coupon and whether you are taking orders or pre-orders. Never invents facts. Passes angry or unclear cases to you with the customer's contact. |
| Free promotion | Admin > Free promotion. Writes TikTok/Reels scripts, Instagram captions, Pinterest pins, Facebook posts, X posts, WhatsApp Status text and SEO blog posts, with tracked links. Autopilot adds fresh drafts daily. |
| Writes product pages | Admin > Products > "AI write description". |
| Daily briefing | Dashboard summarises orders, chats needing you, and what customers keep asking. |
| Weekly results review | Admin > Results > Weekly AI review. Finds channel and A/B patterns once there are at least 100 visits. |

## What you still do (and why)

1. Post the promo drafts. TikTok, Instagram and Pinterest suspend accounts that auto-post, so copy, paste, post. About 5 minutes a day.
2. Confirm orders. Admin > Orders. Contact the customer, then order the item from your supplier (AliExpress, CJ Dropshipping, etc.) and paste the tracking number in.
3. Replace the demo products with real ones from your supplier. Use their real photos (Image URL field) and real specs. The demo products are placeholders.
4. Check the AI's text against the supplier listing before saving, especially specs.

## Before you take real orders

- Payments: checkout collects the order and you confirm it with the customer. When you are ready for card payments, add Stripe Checkout or another provider that supports the countries you sell to. Do not collect card numbers yourself.
- Pre-orders: switch Admin > Settings > Checkout mode to "Pre-Order / Waitlist" to collect emails and product interest before you wire a payment processor. No payment is taken in that mode.
- Costs: enter supplier, shipping and payment-fee costs per unit in Admin > Products. The admin dashboard and order list then show estimated net profit and margin in USD.
- Edit the shipping, returns and contact details in Admin > Settings so they are true. Customers rely on them.
- Add real customer reviews only after real customers leave them. Never fake them.
- Check the consumer and import rules for the countries you sell to.
- Back up the `data/` folder (it holds orders, chats, subscribers and waitlist signups), and keep your Upstash data backed up if you use it.

## Free hosting

Any Node host works (Render, Railway, Fly.io free tiers, or a small VPS). Set the environment variables above, `SITE_URL`, and optionally the Upstash pair.
Free tiers can sleep or wipe files, so use a host with a persistent disk for `data/`, set the Upstash variables, or back up often.

## Files

- `server.js`: API, AI agent, promo studio, SEO (sitemap, product meta tags)
- `public/index.html`: storefront (cart, checkout, order tracking, chat)
- `public/admin.html`: admin panel
- `data/`: products.json, settings.json, plus orders/chats/promo/waitlist/subscribers/autopilot/results created as you go
