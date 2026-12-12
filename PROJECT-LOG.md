# VISIONARQ — Project Log & Instructions

> Living log for the VISIONARQ website (Constructora y Consultora · Costa Rica).
> Keep this file updated so anyone (or any future session) can pick up where we left off.
> Committed to GitHub so it's always reachable.

**Last updated:** 2026-12-12

---

## 1. What this project is

- **Brand:** VISIONARQ — Constructora y Consultora
- **What they do:** design + build (architecture, construction, interior design, consulting) in Costa Rica
- **Language / market:** Spanish · San José & Gran Área Metropolitana (GAM), Costa Rica
- **Design reference:** mersi-architecture.com (look & motion) + enerblock.net (AutoCAD-ruler treatment)
- **Stack:** static HTML/CSS/vanilla JS + GSAP + Lenis, self-hosted fonts (Syne + Sora). No build step.

### Business facts (keep consistent everywhere — NAP)
| Field | Value |
|---|---|
| Email | vision.arqcr@gmail.com |
| Phone / WhatsApp | +506 6454 8401 |
| City | San José, Costa Rica |
| Domain | https://visionarqcr.com (bought on Namecheap) |
| Instagram | _TBD — need real handle_ |
| Google Business Profile | _TBD — not yet created_ |

---

## 2. Deployment architecture (IMPORTANT)

```
finestspaces-media (source repo, this sandbox works here)
   branch: claude/architecture-website-setup-ef3k08
        │
        │  GitHub Action "Mirror site to visionarq"  (.github/workflows/deploy-visionarq.yml)
        │  uses secret VISIONARQ_TOKEN  ← ⚠️ CURRENTLY EXPIRED
        ▼
visionarq (deploy repo, branch: main)
        │
        │  Netlify watches main
        ▼
   Live site  →  (eventually) visionarqcr.com
```

- The sandbox is scoped to `finestspaces-media`. It can also push **directly** to `visionarq` (push access was added), which is the current workaround while the token is dead.
- **Netlify:** static hosting, publish dir `.`, no build. The user is **conserving Netlify builds — batch changes into ONE push.**
- The mirror Action copies only: the site `.html` files, `netlify.toml`, `README.md`, the SEO root files (`robots.txt sitemap.xml llms.txt site.webmanifest _headers`), and `assets/`. Anything else in the repo (e.g. the large Finest Spaces media folders, this log) is NOT deployed.

### ⚠️ Known blocker: VISIONARQ_TOKEN expired
The auto-mirror fails with "Bad credentials." Two fixes:
1. **Direct push (current approach):** push site files straight to `visionarq` `main` from the sandbox. Token not needed.
2. **Restore automation:** new fine-grained PAT → Repo access `visionarq` → Permissions: Contents = Read & write → update secret `VISIONARQ_TOKEN` in `finestspaces-media` → Settings → Secrets and variables → Actions.

### How to deploy (direct-push method)
Copy site files from `finestspaces-media` into a clone of `visionarq`, commit, push to `main`. Netlify rebuilds automatically.

---

## 3. Status

### ✅ Done
- Full site structure (home, servicios, servicio, portafolio, proyecto, nosotros, blog, contacto, gracias).
- Mersi-style animations, AutoCAD-ruler service pages, animated counter on Nosotros.
- Dynamic nav contrast, AJAX page transitions, footer logo animation.
- **SEO/AEO/GEO foundation (2026-12-12):**
  - `robots.txt` (allows AI crawlers: GPTBot, ClaudeBot, PerplexityBot, Google-Extended, etc.)
  - `sitemap.xml`, `llms.txt`, `site.webmanifest`, `_headers`
  - Per-page canonical + Open Graph + Twitter cards + geo meta + optimized titles
  - Structured data: LocalBusiness (GeneralContractor + Architect) + WebSite + OfferCatalog on home; BreadcrumbList + page-type schema on inner pages
  - Branded 1200×630 `assets/img/og-default.png` share image

### ⏳ Pending
- [ ] **Google Business Profile** — biggest local-ranking lever. Create it (category Constructora / General Contractor, service area = GAM).
- [ ] **Real social links** → wire into structured data `sameAs` (Instagram, Facebook, GBP).
- [ ] **Project photos** — incoming via `PARA REDES.rar` (see §4). Build portfolio with real images, alt text, per-project pages + schema.
- [ ] **Domain DNS** — point visionarqcr.com (Namecheap) to Netlify.
- [ ] On-page content depth: service copy targeting real search terms (e.g. "construcción llave en mano Costa Rica"), 1–2 blog posts.

---

## 4. Asset intake — project photos

| Item | Detail |
|---|---|
| File | `PARA REDES.rar` (~81.1 MB) |
| From | User's brother (Robin) — folder "ROBIN-Vision ArQ" |
| Mac location | `~/Desktop/Finest Spaces/ROBIN-Vision ArQ/PARA REDES.rar` (iCloud Drive) |
| Status | ⏳ Not yet transferred to sandbox / not yet scanned |

### Before using these images
1. **Malware/content review** — a photo archive should contain ONLY image files (.jpg/.jpeg/.png/.heic/.webp/.tif). Red flags: any `.exe .scr .bat .cmd .js .vbs .app .dmg .lnk`, Office files with macros, or password-protected hidden entries. Inspect the archive listing before extracting.
2. **Optimize** — resize to web (long edge ~2000px for hero, ~1200px for cards), convert HEIC→JPG/WebP, compress. Keep originals separately.
3. **Rename** — descriptive, keyword-rich, lowercase-hyphen (e.g. `casa-escalante-fachada-san-jose.jpg`).
4. **Alt text** — every image gets Spanish alt text describing the project + location (SEO).

---

## 5. Working rules / preferences
- Confirm with screenshots before committing when asked; go one fix at a time so screenshots send; keep screenshots < 1 MB.
- Never put model/AI identifiers in commits, code, or pushed artifacts (chat only).
- Commit trailers: `Co-Authored-By: Claude …` + `Claude-Session: …`.
- Conserve Netlify builds — batch into one push.

---

## 6. Change history
- **2026-12-12** — SEO/AEO/GEO foundation built; pushed directly to `visionarq` `main` (token expired). Created this log.
