# Technical

Web stack, SEO, and deployment reference for the AIG-managed web properties.

## Properties under management

| Domain | Repo | Stack | Status |
|---|---|---|---|
| sprayliquidgreen.com | github.com/awright-aig/liquid-green-spray-foam | Static HTML/CSS/JS | ✅ Live |
| accurateinformationgroup.com | (TBD) | TBD | ⏳ Setup pending |
| *(other properties)* | | | |

## Sections

- **[Web Stack](web-stack.md)** — technologies, decisions, conventions
- **[SEO Playbook](seo.md)** — schema, meta, performance, GEO/AEO strategy
- **[Deployment](deployment.md)** — Hostinger Git integration, deploy runbook

---

## Conventions

- **No build step** — Plain HTML/CSS/JS, edit and push, auto-deploys
- **Mobile-first responsive** — Test every change on phone viewport first
- **Semantic HTML** — Use proper tags (h1, h2, nav, main, article, section)
- **Image optimization** — Provide mobile variant for hero videos
- **Schema on every page** — JSON-LD with Organization, LocalBusiness, FAQPage, Service
- **3rd-party profiles in sameAs** — Every real profile on Angi, Yelp, HomeAdvisor, GBP, BBB, etc.
- **Commit messages** — `feat:`, `fix:`, `style:`, `chore:`, `docs:` — describe what + where
