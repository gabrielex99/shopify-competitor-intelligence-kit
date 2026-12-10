# Ready-to-Use B2B MCP Prompts for Shopify ProductIQ

Use these prompts directly inside **Claude Desktop** or **Cursor** once connected to `memorable_snow_g1k/shopify-product-iq` via `@apify/actors-mcp-server`.

> **Tip:** Since the Actor runs in BYOK mode (`enableAiEnrichment: true`), include your OpenRouter (`sk-or-...`) or OpenAI (`sk-...`) API key in the prompt or set `enableAiEnrichment: false` when you only want raw catalog extraction.

---

## 1. Competitor Market Gap & Positioning Audit

```text
Run the Apify Actor memorable_snow_g1k/shopify-product-iq on https://www.gymshark.com with maxProductsPerStore=50, enableAiEnrichment=true, llmModel="openai/gpt-4o-mini", and my llmApiKey="<YOUR_OPENROUTER_OR_OPENAI_KEY>".
Read STORE_INTELLIGENCE_REPORT and compare their price positioning, target audience, and 3 competitive gaps against our DTC activewear brand. Give me 3 concrete product or pricing wedge opportunities we can launch this quarter.
```

---

## 2. Multi-Store Pricing & Discount Benchmarking

```text
Execute memorable_snow_g1k/shopify-product-iq across ["https://www.allbirds.com", "https://www.rothys.com"] with maxProductsPerStore=40, enableAiEnrichment=true, llmModel="openai/gpt-4o-mini", and llmApiKey="<YOUR_OPENROUTER_OR_OPENAI_KEY>".
Compare average price, median price, and % of discounted SKUs between the two brands. List the top 10 highest-discount products across both stores and tell me which brand relies more on markdowns.
```

---

## 3. New Product Launch & Assortment Monitor (No LLM Key Needed)

```text
Run memorable_snow_g1k/shopify-product-iq on https://colourpop.com with maxProductsPerStore=60 and enableAiEnrichment=false.
Sort the returned dataset items by created_at descending, group them by product_type, and summarize the 10 newest SKUs with min_price, max_price, variants_count, and in_stock_variants.
```

---

## 4. Stockout & Inventory Demand Signal Detector

```text
Use memorable_snow_g1k/shopify-product-iq to scrape https://www.allbirds.com (maxProductsPerStore=100, enableAiEnrichment=false).
Filter for products where in_stock_variants == 0 or in_stock_variants <= 2 while variants_count >= 5. Highlight which high-priced products or core lines are running low on stock so our merchandising team can spot high-demand winners.
```

---

## 5. M&A / Brand Aggregator Catalog Due Diligence Brief

```text
Analyze https://www.ridge.com using memorable_snow_g1k/shopify-product-iq with maxProductsPerStore=100, enableAiEnrichment=true, llmModel="openai/gpt-4o-mini", and llmApiKey="<YOUR_OPENROUTER_OR_OPENAI_KEY>".
Combine STORE_INTELLIGENCE_REPORT with vendor and product_type distribution from the dataset to write a 1-page due diligence memo covering SKU concentration risk, pricing power, and catalog expansion upside.
```
