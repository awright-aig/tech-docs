# SEO Playbook

The recipe for ranking #1 in the tri-state area for spray foam insulation. Every AIG property follows this.

## Three pillars

1. **Google** — Traditional SERP, Local Pack, Knowledge Panel
2. **AEO** (Answer Engine Optimization) — Voice assistants, featured snippets
3. **GEO** (Generative Engine Optimization) — ChatGPT, Perplexity, Gemini, Copilot

## Required metadata (every page)

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Page Title | Brand Name</title>
  <meta name="description" content="155-character compelling summary.">
  <link rel="canonical" href="https://domain.com/page.html">
  <meta name="robots" content="index,follow,max-image-preview:large,max-snippet:-1">
  <meta name="theme-color" content="#0a0a0a">

  <!-- Open Graph (Facebook, LinkedIn, Slack) -->
  <meta property="og:type" content="website">
  <meta property="og:title" content="...">
  <meta property="og:description" content="...">
  <meta property="og:url" content="...">
  <meta property="og:image" content="https://domain.com/assets/img/og.jpg">
  <meta property="og:site_name" content="...">

  <!-- Twitter Card -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="...">
  <meta name="twitter:description" content="...">
  <meta name="twitter:image" content="...">

  <!-- JSON-LD structured data (see Schema section) -->
  <script type="application/ld+json">...</script>
</head>
```

## Required structured data (per page type)

### Every page

- **Organization** (once, on home): name, logo, address, phone, email, foundingDate, areaServed, sameAs (all 3rd-party profiles)
- **WebSite** (once, on home): name, url, publisher reference
- **LocalBusiness** or **HomeAndConstructionBusiness** (once, on home): NAP, hours, geo, areaServed, priceRange, aggregateRating
- **BreadcrumbList** (on every inner page): Home > Current Page
- **Page-specific schema** (on every page)

### Per page type

| Page | Schema |
|---|---|
| Home | Organization, LocalBusiness, WebSite, FAQPage, VideoObject, AggregateRating |
| About | BreadcrumbList, AboutPage |
| Products | BreadcrumbList, Service (per product) |
| Industries | BreadcrumbList, CollectionPage |
| Why | BreadcrumbList, WebPage |
| Franchising | BreadcrumbList, Service, VideoObject, FAQPage |
| Testimonials | BreadcrumbList, WebPage, FAQPage |
| Contact | BreadcrumbList, ContactPage |

## FAQ strategy (AEO)

Every page should have a FAQ section with 4-6 Q&A pairs, wrapped in `<details>/<summary>` tags for accessibility AND `FAQPage` JSON-LD schema.

- Write questions as a customer would actually ask them
- Keep answers to 2-3 sentences (Google uses ~50-100 word answers in featured snippets)
- Use specific numbers, dates, names (concrete facts that AI can cite)
- Include long-tail keyword variations naturally

## 3rd-party profile strategy (GEO)

Add the business's real profiles to `Organization.sameAs`. Each cross-reference tells AI search engines the entity is verified.

| Profile | Authority for AI |
|---|---|
| Google Business Profile (claimed + verified) | 🟢 Highest — Google trusts its own |
| Yelp | 🟢 High |
| Angi | 🟢 High |
| HomeAdvisor | 🟢 High |
| BBB | 🟢 High |
| Facebook | 🟡 Medium |
| Instagram | 🟡 Medium |
| LinkedIn (company) | 🟡 Medium |
| Birdeye / review aggregators | 🟡 Medium |
| MapQuest | 🟡 Low-Medium |

**Target:** 6+ real, claimed, public profiles per business.

## Local SEO checklist

- [ ] Google Business Profile claimed + verified
- [ ] GBP hours match website hours (NAP+W consistency)
- [ ] GBP categories filled (primary: Insulation contractor; secondary: Spray foam insulation contractor, etc.)
- [ ] GBP service area defined
- [ ] GBP photos: 10+ recent, real work
- [ ] First 1-3 Google reviews collected
- [ ] Citations consistent across all profiles (name, address, phone)
- [ ] "Near me" keywords in titles and H1s
- [ ] City/state mentioned in body copy

## Performance

- Hero video optimized (mobile variant < 8 MB, desktop < 50 MB)
- All images use `loading="lazy"` (except above-the-fold)
- CSS is single, minified-ish, served with Brotli
- No render-blocking JS (defer analytics)
- Fonts loaded with `display=swap`

## Content cadence

- **Reviews:** Ask every customer; target 1+ per week
- **GBP posts:** Weekly update (job photo + 1 sentence)
- **Social:** 2-3 posts per week
- **Blog/case studies:** Monthly (long-form, real projects, with photos)
- **Schema refresh:** Quarterly audit for new opportunities
