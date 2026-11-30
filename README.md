# China Outbound Google SEO & GEO Checklist (B2B & Exporters)

A practical, evidence-first checklist and template kit for Chinese exporters, manufacturers, and B2B teams building organic search visibility across **Google Search**, **Bing Search**, and **AI-assisted answer engines** (ChatGPT Search, Perplexity, Microsoft Copilot, and Google AI Overviews).

Maintained by [Echo RedGrowth](https://www.echoredgrowth.com/).

> **Scope note:** Search engines and AI systems independently choose rankings, mentions, and citations. This checklist focuses on technical accessibility, multilingual clarity, and verifiable facts; rankings and AI citations cannot be guaranteed.

---

## Included Templates

Ready-to-adapt starter files in `/templates`:

- [`templates/multilingual-head-snippet.html`](./templates/multilingual-head-snippet.html) — Dual-engine (Google + Bing) `<head>` template with `canonical`, `hreflang`, `x-default`, and `content-language`
- [`templates/b2b-schema-template.json`](./templates/b2b-schema-template.json) — Connected JSON-LD entity graph (`Organization`, `WebSite`, `Service`, `FAQPage`) using stable `@id` links
- [`templates/llms-template.txt`](./templates/llms-template.txt) — Clean `/llms.txt` template for B2B manufacturers and exporters

---

## 1. Crawlability & Dual-Engine Indexing (Google + Bing)

Many export teams only verify Google Search Console and miss Bing Webmaster Tools—even though Bing's index is a major retrieval backbone for Copilot and AI search workflows.

- [ ] **Enforce one canonical host:** Redirect `http://` and non-canonical apex/`www` variants via `301` to one canonical HTTPS host.
- [ ] **Keep `robots.txt` clean:** Allow search crawlers (`Googlebot`, `Bingbot`) and disallow utility paths such as `/cdn-cgi/` or internal search parameters.
- [ ] **Use genuine `<lastmod>` dates in `sitemap.xml`:** Only list indexable `200 OK` canonical URLs and reflect each page's actual modification date rather than resetting every URL on each build.
- [ ] **Enable IndexNow for Bing:** Publish an IndexNow verification key and submit changed URLs (via API script or Cloudflare Crawler Hints).
- [ ] **Run Live URL inspection on both engines:** Confirm `200 OK` live fetches in Google Search Console and Bing Webmaster Tools to rule out CDN/WAF bot challenges.
- [ ] **Respect meta length limits:** Keep English `<title>` under 60–65 characters and `<meta name="description">` within 120–155 characters to avoid Bing SEO errors and truncation.

---

## 2. Multilingual Structure & Buyer-Language Alignment

- [ ] **Use distinct URLs per language:** Prefer subdirectories (`/`, `/zh/`, `/de/`, `/es/`) over IP-based redirects or cookie-only switching.
- [ ] **Configure reciprocal `hreflang` + `x-default`:** Every language variant should reference itself, all counterparts, and `x-default`.
- [ ] **Include explicit language cues for Bing:** Pair `<html lang="...">` with `<meta http-equiv="content-language" content="...">` (see [`templates/multilingual-head-snippet.html`](./templates/multilingual-head-snippet.html)).
- [ ] **Match procurement language, not literal translations:** Align product pages with the specifications, standards, and application queries overseas buyers actually search.

---

## 3. Entity Clarity & Structured Data for GEO (AI Search)

- [ ] **Consistent naming & disambiguation:** Use consistent company naming across the homepage, `About` page, structured data, and third-party profiles.
- [ ] **Connected JSON-LD entity graph:** Link `Organization`, `WebSite`, `WebPage`, `Service`/`Product`, and `FAQPage` through stable `@id` identifiers (see [`templates/b2b-schema-template.json`](./templates/b2b-schema-template.json)).
- [ ] **Avoid single-language `WebSite` conflicts:** On multilingual sites, declare all supported languages in the root `WebSite` schema (`"inLanguage": ["en", "zh-CN"]`) instead of overwriting the root site language on localized subpages.
- [ ] **Up-to-date `sameAs` profiles:** Ensure every external profile linked in `sameAs` is publicly accessible and reflects your current positioning.
- [ ] **Direct-answer blocks & HTML tables:** Place concise, verifiable capability summaries and spec tables in plain HTML rather than locking key specifications inside images or PDFs alone.
- [ ] **Optional `/llms.txt` index:** Publish a concise, factual summary of core pages and evidence boundaries (see [`templates/llms-template.txt`](./templates/llms-template.txt)).

---

## 4. B2B Conversion & Off-Site Trust Signals

- [ ] **Verifiable proof boundaries:** Publish only confirmed metrics, certifications, and case studies; clearly separate domestic-market results from overseas search outcomes.
- [ ] **Clear RFQ / inquiry path:** Provide an accessible contact path on every core service and product page with clear next steps.
- [ ] **Consistent external footprint:** New domains frequently stall in Bing's *"Discovered but not crawled"* queue without external references. Keep third-party company profiles, directories, and published guides aligned with your canonical `https://www...` URLs.

---

## References

- [China Outbound Google SEO Services](https://www.echoredgrowth.com/services/google-seo/)
- [Generative Engine Optimization (GEO) Services](https://www.echoredgrowth.com/services/geo/)
- [SEO and GEO Diagnostic Methodology](https://www.echoredgrowth.com/methodology/)

---

## License

Shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Feel free to fork or adapt for internal audits with attribution to [Echo RedGrowth](https://www.echoredgrowth.com/).
