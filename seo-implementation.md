# Technical SEO & structured-data implementation

## Site
- Static HTML, nginx, `root /var/www/outdooryaju.com/release-v1`; 346 indexed pages
  (305 product pages + 9 collections + spaces + guides + blog + trust/policy pages).
- `sitemap.xml`: 346 URLs, all with `<lastmod>`; declared in `robots.txt`.
- `robots.txt` explicitly allows GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended.
- `llms.txt` and `llms-full.txt` served at site root and linked from the homepage.
- `/quote/` is `index,follow` (was `noindex` — fixed 2026-12-26).

## Structured data (JSON-LD)
| Type | Where |
|---|---|
| Organization (+contactPoint, areaServed, knowsAbout) | all pages |
| WebSite + SearchAction | homepage |
| Product + Offer (quotation-based) + BreadcrumbList | 305 product pages |
| ItemList | collection pages |
| Article + BreadcrumbList + FAQPage | blog articles |
| FAQPage | homepage (8 real buyer questions, mirrors /faq/) |

## GA4
- Stream `YAJU Outdoor - www.outdooryaju.com`, measurement ID `G-BK6E943J63`
  (property `Yaju Furniture Website` 559912415; main site stream `G-4SYFKX4SS9` untouched).
- Events: `add_to_inquiry`, `whatsapp_click`, `email_click`, `quote_cta_click`,
  `quote_submit`, `planner_use`, `buyer_path_select`, `inquiry_action`.
- Resource-level key events `form_submit`, `generate_lead` active; stream-level key events
  to be starred once the stream accumulates 48 h of data.

## Performance
- Homepage HTML ≈ 24 KB; hero image WebP 75 KB (was 438 KB JPEG);
  WebP content negotiation via nginx `try_files $uri$webp_suffix` with `Vary: Accept`;
  HSTS enabled.
