# Changelog

## 2026-12-26 — full optimisation & launch (4 deploy waves)
1. **Wave 1** – text patch (342 pages): GA4 `G-BK6E943J63`, product-page trade facts,
   trust pages, blog articles, sitemap with lastmod, WebP-optimised images (75 MB) deployed.
2. **Wave 2** – nginx: HSTS on the outdoor server block; WebP negotiation fixed
   (`try_files $uri$webp_suffix`) + 484 `.jpg.webp` symlinks; hero image 438 KB → 75 KB.
3. **Wave 3** – Round 2 GEO & conversion: `llms.txt`/`llms-full.txt`, AI-crawler allow-list,
   homepage fact block + FAQPage, buyer-path CTAs (`?buyer=`), 5-step inquiry process,
   `quote_submit` tracking fix, 2 buyer guides (hotel sourcing, mixed containers).
4. **Wave 4** – Round 3 content (restaurant patio, pool loungers) + Round 4 Product `Offer`
   enrichment on all 305 product pages (single-pass JSON-LD rewrite after first attempt
   silently no-op'd — see runbook rule 11).

## Verification
- Local gate: 350 pages, 0 dead links, 0 JSON-LD errors, only `/privacy/` noindex.
- Live gate: 22/22 pages & assets pass; WebP negotiation, HSTS, `Vary: Accept` confirmed.
- GSC: sitemap submitted (350 URLs pending re-read); 43-page noindex verification started; 9 key URLs
  (/quote/ + 8 buyer guides) individually requested for indexing.
- PageSpeed mobile (homepage): Performance 99 / Accessibility 100 / Best Practices 100 / SEO 100;
  Agentic Browsing 3/3 after rewriting llms.txt to llmstxt.org spec (markdown links).
- GA4: measurement-protocol endpoint check 5/5 (test cid `test-oy-round2-20261226` — exclude
  from real-conversion analysis); stream key-event starring pending 48 h data.
