# Launch Posts — Shopify ProductIQ Growth Kit

Ready-to-publish, builder-oriented posts without marketing fluff. All links below point to `https://github.com/gabrielex99/shopify-competitor-intelligence-kit`.

---

## 1. n8n Community Forum / Reddit (`r/n8n`)

**Title:**  
`I built a free n8n workflow to monitor Shopify competitors & extract AI pricing gaps`

**Body:**
```markdown
Hey everyone — I wanted a zero-maintenance way to track competitor Shopify catalogs every Monday morning (new SKUs, compare-at discounts, stockouts, and positioning shifts) without writing brittle custom parsers per store.

So I put together an open-source n8n workflow + Apify Actor setup and figured I'd share the JSON template here:

**GitHub Repo (n8n JSON + MCP config):** `https://github.com/gabrielex99/shopify-competitor-intelligence-kit`  
**Actor used:** https://apify.com/memorable_snow_g1k/shopify-product-iq

### How the n8n flow works
1. **Schedule Trigger** — runs every Monday at 09:00 UTC.
2. **HTTP Request (POST)** — triggers `memorable_snow_g1k/shopify-product-iq` synchronously (`run-sync-get-dataset-items`) with a list of Shopify store URLs. Under the hood it paginates `/products.json`, falls back to `/collections/all/products.json` or `/sitemap_products_1.xml` + JSON-LD if `/products.json` is disabled, and extracts variant prices, compare-at discounts, and in-stock counts.
3. **HTTP Request (GET)** — pulls `STORE_INTELLIGENCE_REPORT` from the run's default Key-Value Store (with `executeOnce: true` so it doesn't loop per product).
4. **Code Node (JS)** — merges the deterministic KPIs + AI positioning summary with the **Top 5 most discounted products** across all tracked stores.
5. **Slack Node** — posts a clean weekly digest (easy to swap for Telegram or Email).

### Cost / BYOK note
The AI enrichment step is strictly BYOK (pass your own OpenRouter or OpenAI key via `$env.OPENROUTER_API_KEY`), or you can flip `enableAiEnrichment` to `false` if you only want the deterministic catalog/discount data.

Happy to answer any questions about the n8n expressions (`$('...').all()` + `executeOnce`) or the Shopify sitemap fallback logic!
```

---

## 2. Reddit (`r/shopify` / `r/ecommerce`)

**Title:**  
`How I benchmark competitor Shopify pricing, discount rates, and assortment gaps automatically every week`

**Body:**
```markdown
When you're competing in a crowded DTC niche, checking competitor stores manually every week gets old fast — especially tracking which SKUs quietly went on discount (`compare_at_price`), which variants are stocking out, and where their catalog is thin.

I built a lightweight tool + automation kit around public Shopify catalog endpoints that turns any competitor's storefront into two clean outputs:
1. **SKU-level dataset:** min/max price, compare-at price, exact discount %, variant count, in-stock variant count, vendor, product type, tags, and images.
2. **Store-level executive summary:** average vs. median price, % of catalog currently discounted, top product categories, and an AI breakdown of price positioning, strengths, and assortment gaps.

I packaged the n8n weekly monitor and Claude/Cursor MCP prompts into a free repo here: `https://github.com/gabrielex99/shopify-competitor-intelligence-kit` (powered by `https://apify.com/memorable_snow_g1k/shopify-product-iq`, which you can test for free with Apify's free monthly credits).

Curious what metrics matter most when you audit a competitor store — would tracking SKU price deltas week-over-week or variant-level stockout alerts be more useful next?
```

---

## 3A. LinkedIn (Build-in-Public Post)

```text
Built a complete competitor intelligence pipeline for Shopify stores today — and open-sourced the n8n + MCP kit around it.

Instead of manually clicking through rival Shopify sites, one run extracts:
• Full product & variant pricing (min/max, compare-at, exact discount %)
• In-stock vs. out-of-stock variant counts
• Deterministic catalog KPIs (avg/median price, % discounted, top types)
• Structured AI positioning & competitive gaps (BYOK OpenRouter/OpenAI)

Here's a real excerpt from running it on Allbirds:

{
  "store_domain": "www.allbirds.com",
  "products_extracted": 15,
  "catalog_metrics": {
    "average_price": 70.42,
    "median_price": 93.95,
    "discounted_products_pct": 0.0
  },
  "ai_insights": {
    "niche_category": "Sustainable Footwear & Apparel",
    "price_positioning": "Premium",
    "competitive_gaps": [
      "Narrow assortment depth across apparel and accessories",
      "Zero promotional/entry-price shoe strategy creates a price barrier",
      "Inconsistent catalog tagging across SKUs"
    ]
  }
}

Included in the repo:
1. Importable n8n weekly monitor -> Slack digest
2. Claude Desktop & Cursor MCP config + 5 B2B prompts

Actor: https://apify.com/memorable_snow_g1k/shopify-product-iq
GitHub kit: https://github.com/gabrielex99/shopify-competitor-intelligence-kit
```

---

## 3B. X / Twitter (< 280 chars — attach `assets/apify-store-preview.png`)

```text
Built an AI competitor tracker for Shopify stores: extracts pricing, discounts & stock + generates positioning gaps.

Free n8n + MCP kit:
https://github.com/gabrielex99/shopify-competitor-intelligence-kit

Actor:
https://apify.com/memorable_snow_g1k/shopify-product-iq
```
