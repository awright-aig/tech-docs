# Web Stack

The technology choices behind every AIG-managed web property, and why.

## Stack overview

```
┌─────────────────────────────────────────────────┐
│  Frontend: Plain HTML5 + CSS3 + Vanilla JS     │
│  No build step, no framework, no bundler        │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│  Hosting: Hostinger (LiteSpeed, hPanel)         │
│  Git auto-deploy from GitHub                    │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│  Source Control: GitHub                         │
│  awright-aig org, public + private repos        │
└─────────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────────┐
│  Search: Google (primary) + Bing (secondary)   │
│  + AI search engines (ChatGPT, Perplexity)      │
└─────────────────────────────────────────────────┘
```

## Why no build step?

- **Edit → push → live** in under 5 minutes, no compile errors
- Any team member can edit a file in GitHub's web UI and ship a change
- The site stays fast forever (no JS framework bundle bloat)
- Zero supply chain risk (no npm dependencies to monitor)

## Technology decisions

| Choice | Why |
|---|---|
| **HTML5** | Universal, semantic, fast |
| **CSS3 (no preprocessor)** | Modern CSS is feature-complete; preprocessors add complexity for no benefit at this scale |
| **Vanilla JS** | One file (`main.js`, ~3KB) handles mobile menu, carousel, reveal animations. No React/Vue needed |
| **No framework** | Sites are 5-15 pages of static content. Frameworks would add 100-500KB of JS for zero gain |
| **Web fonts via Google Fonts** | Inter, Poppins, Oswald, Raleway, JetBrains Mono, Rubik Distressed. Pre-loaded with `display=swap` |
| **CDN: Hostinger's built-in** | LiteSpeed + Brotli + HTTP/2 included |
| **Video: H.264 MP4** | Universal device support, two variants (1080p desktop, 720p mobile) |

## File structure

```
.
├── index.html              # home
├── about.html              # about
├── products.html           # products
├── industries.html         # industries
├── why-spray-liquid-green.html  # why
├── franchising.html        # franchise
├── testimonials.html       # testimonials
├── contact.html            # contact
│
├── assets/
│   ├── css/styles.css      # all styles
│   ├── js/main.js          # all scripts
│   ├── img/                # all images + videos
│   ├── icons/              # SVG icon set
│   └── docs/               # downloadable PDFs
│
├── robots.txt              # SEO
├── sitemap.xml             # SEO
├── AUDIT.md                # site audit notes
├── README.md               # project readme
└── .gitignore              # OS / editor / secrets
```

## CSS conventions

- **CSS variables** for all theme values (colors, spacing, fonts)
- **Mobile-first media queries** at 640px and 980px
- **BEM-like class names** (no strict BEM, but consistent: `.card`, `.card-header`, etc.)
- **Single stylesheet** per site (no bundler splitting)
- **No inline styles** except for truly one-off inline adjustments

## JS conventions

- **No dependencies** (no jQuery, no React, no Lodash)
- **Vanilla DOM API** throughout
- **One `DOMContentLoaded` listener** wraps everything
- **No globals** (everything scoped to its function)
- **Comments explain WHY, not WHAT** (the code is the what)

## Version control

- **Default branch:** `main`
- **Commit message format:** Conventional Commits (`feat:`, `fix:`, `style:`, `chore:`, `docs:`, `refactor:`, `test:`)
- **No force pushes to main** — always add commits
- **PRs optional** for solo work, required for multi-contributor changes
- **.gitignore:** OS junk (`.DS_Store`), editor config (`.vscode/`, `.idea/`), secrets (`.env`)

## Performance targets

| Metric | Target | Current (sprayliquidgreen.com) |
|---|---|---|
| First Contentful Paint | < 1.5s | ~0.8s |
| Largest Contentful Paint | < 2.5s | ~1.4s (hero video loads) |
| Cumulative Layout Shift | < 0.1 | ~0.02 |
| Total page weight (home) | < 2 MB | ~1.5 MB (incl. hero video poster) |
| Mobile video variant | < 8 MB | 5.78 MB |
