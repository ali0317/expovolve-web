# Project Handoff: Expovolve Digital Agency Website

**Target Agent:** Google Antigravity  
**Project Owner:** Muhammad Ali (Co-Founder & Head of Engineering)  
**Target Hosting:** Cloudflare Pages (`$0/month` static edge deployment)  
**Primary Stack:** Astro (Static Site Generation), Tailwind CSS, TypeScript, Three.js (PBR WebGL islands)  

---

## 1. Business & Brand Context

* **Agency Name:** Expovolve Digital Agency
* **Domain:** `expovolve.com`
* **Target Market:** US and UK founders, CMOs, and VPs of Growth (B2B SaaS, DTC E-Commerce, Mid-Market Services).
* **Core Value Proposition:** Most agencies separate software engineering from customer acquisition—creating slow sites that burn ad spend or software nobody finds. Expovolve unites senior full-stack engineering with omnichannel paid acquisition and Answer Engine Optimization (AEO/GEO) under one principal-led team.
* **Founding Leadership Trio (Strict Attribution):**
  1. **Muhammad Ali — Co-Founder & Head of Engineering:** Senior Full-Stack Engineer specializing in `.NET`, `C#`, `Angular`, `TypeScript`, `Astro`, `Azure`, server-side conversion tracking, and 99+ Core Web Vitals performance.
  2. **Ubaid — Co-Founder & Head of Growth & Search:** Performance marketing and search specialist leading Meta Ads, Google Ads, LinkedIn Ads, TikTok Ads, Snapchat Ads, SEM, technical SEO, and AEO/GEO.
  3. **AbdulRahman — Co-Founder & Head of Client Strategy & Sales:** Growth strategist and client partner leading US/UK discovery, paid campaign strategy, account management (CSR), and funnel alignment.
* **Time-Zone Advantage:** Lahore-to-US/UK sprint windows with daily overlap across UK business hours (GMT/BST) and US East Coast mornings (EST/EDT).

---

## 2. Design System & Anti-Slop Aesthetic Rules

Strictly enforce a **Swiss-Editorial Kinetic Dark-Tech** aesthetic (`heydamir/unslop` + `ui-ux-pro-max` rules):

* **Color Palette:**
  * Primary Canvas: Deep Obsidian `#0A0C10`
  * Elevated Surface: `#0E1218` / `#131820`
  * Structural Hairline Borders: `1px solid rgba(255, 255, 255, 0.08)` (no heavy drop shadows)
  * Single Accent Color: British Racing / Sage Emerald `#10B981` (used strictly for active telemetry nodes, key metrics, and status indicators)
  * Primary Text: `#F8FAFC` | Muted Body Text: `#94A3B8`
* **Typography:**
  * Display Headings: `Plus Jakarta Sans` (tight tracking `-0.03em`)
  * Body Copy: `Inter`
  * Metrics, Coordinates & Technical Tags: `JetBrains Mono` (tabular numerals)
* **Anti-Patterns (DO NOT USE):**
  * No purple/pink AI gradients, floating neon blobs, generic rounded SaaS illustrations, or emojis as icons.
  * Never render primary text inside a `<canvas>`; all headings, copy, and links must live in semantic HTML5 so search engines and AI crawlers parse 100% of the page.

---

## 3. Three.js PBR Rendering & SEO Guardrails

All 3D scenes must look like physical industrial design (brushed aluminum + refractive emerald glass) rather than flat primitives, while keeping Google Lighthouse scores at **95–100**:

1. **Studio Reflections & Post-Processing:**
   * Initialize `PMREMGenerator` with Three.js `RoomEnvironment` so `MeshPhysicalMaterial` (`transmission: 0.88`, `ior: 1.52`, `thickness: 1.4`, `roughness: 0.08`, `clearcoat: 1.0`) reflects realistic studio highlights.
   * Use `RoundedBoxGeometry` (chamfered edges) and `EffectComposer` + `UnrealBloomPass` (subtle threshold `0.68–0.72`, low strength `0.32–0.38`) for crisp edge refraction.
2. **SEO / Core Web Vitals Safety Rules:**
   * Mount Three.js components inside lazy-loaded Astro islands (`client:idle` for Hero, `client:visible` for below-the-fold sections) with `<canvas aria-hidden="true">`.
   * Attach an `IntersectionObserver` to pause `requestAnimationFrame` whenever a 3D canvas scrolls out of the viewport.
   * Respect `prefers-reduced-motion` and provide a lightweight static fallback on low-power mobile GPUs.

---

## 4. Target Sitemap & Architecture (`expovolve-web`)

Convert the single-page prototype (`index.html`) into true static multi-page Astro routes so every commercial intent has a dedicated, crawlable URL:

```text
expovolve-web/
├── astro.config.mjs                 # site: 'https://expovolve.com', integrations: [tailwind(), sitemap()]
├── public/
│   ├── robots.txt                   # Allow Googlebot, OAI-SearchBot, PerplexityBot, ClaudeBot
│   └── llms.txt                     # Machine-readable agency summary for LLM search crawlers
└── src/
    ├── layouts/
    │   └── BaseLayout.astro         # Semantic HTML5 shell, meta/OG tags, JSON-LD schema injector
    ├── components/
    │   ├── Navbar.astro             # Sticky obsidian glass nav + Strategy Call modal trigger
    │   ├── Footer.astro             # Architectural footer + navigation links
    │   ├── ThreeHeroMonolith.astro  # Screen 1: Interlocking chamfered glass/aluminum prism + mode toggles
    │   ├── ThreeExplodedStack.astro # Screen 2: 3-layer isometric glass slab stack + 3D-projected SVG leader lines
    │   ├── ThreeAeoTopology.astro   # Screen 3: 3D spatial citation node-graph (Google, ChatGPT, Perplexity)
    │   └── BookingModal.astro       # US Eastern / UK GMT time-slot modal wired to Web3Forms + Cal.com
    └── pages/
        ├── index.astro              # Home: Hero Monolith, Exploded Stack, AEO Topology, Unified vs. Fragmented table
        ├── work.astro               # Case Studies & Benchmarks (filterable: Engineering, Paid Media, SEO/AEO)
        ├── about.astro              # Leadership dossiers (Muhammad Ali, Ubaid, AbdulRahman) + live world clocks
        └── services/
            ├── web-software-engineering.astro  # .NET/Angular/Astro builds, 99+ CWV, CAPI + FAQPage schema
            ├── performance-marketing.astro     # Meta, Google, LinkedIn, TikTok, Snapchat, SEM + ROAS simulator
            └── seo-aeo-geo.astro               # Technical SEO, JSON-LD entity graphs, /llms.txt inspector + FAQPage schema
```

---

## 5. Finalized Master Copy & Page Specifications

### 5.1 Home (`/`)
* **H1 Headline:** Revenue Systems Engineered for Search & Scale
* **Subheadline:** We build high-performance digital infrastructure, scale paid media, and optimize search vectors for global brands. End-to-end full-stack engineering meets aggressive performance marketing.
* **Primary CTA:** `Initiate Audit ↗` | **Secondary Link:** `Explore Solutions`
* **Interactive Modules:**
  1. Hero Kinetic Architectural Monolith (`01 / ENGINEERING`, `02 / ACQUISITION`, `03 / RETENTION`)
  2. Capabilities Exploded 3D Isometric Glass Slab Stack (`Layer 01: Muhammad Ali`, `Layer 02: Ubaid & AbdulRahman`, `Layer 03: SEO & AEO`)
  3. Multi-Engine Search Visibility & AEO 3D Node-Graph Explorer (`99.8 Core Web Vitals`, `4.2x Blended ROAS`, `AEO Citation Indexed`)
  4. Fragmented Vendors vs. Expovolve Unified Systems Comparison Table

### 5.2 Custom Web & Software Engineering (`/services/web-software-engineering`)
* **H1 Headline:** High-Velocity Web Platforms & Custom Software Built to Convert.
* **Core Stack:** `ASP.NET Core`, `C#`, `Angular`, `TypeScript`, `Astro`, `Tailwind CSS`, `Microsoft Azure`, `Cloudflare Edge`, `Meta CAPI`, `GTM Server-Side`.
* **Interactive Modules:** 3-Tier 3D System Architecture Visualizer (`Tier 01: Client Edge`, `Tier 02: .NET Core APIs`, `Tier 03: Azure & CAPI`) + Core Web Vitals & Latency Benchmark Inspector.

### 5.3 Omnichannel Paid Acquisition (`/services/performance-marketing`)
* **H1 Headline:** Full-Funnel Paid Acquisition Engineered for Measurable ROAS & Pipeline.
* **Channels:** Meta Ads, Google Ads & SEM, LinkedIn Ads, TikTok Ads, Snapchat Ads, and In-House CRO Landing Pages.
* **Interactive Modules:** 3D 6-Channel Attribution & ROAS Funnel + Unit Economics Scaling Simulator (Monthly Ad Spend, AOV, Conversion Rate → Est. Revenue, Blended MER, Target CAC).

### 5.4 SEO, SEM & Answer Engine Optimization (`/services/seo-aeo-geo`)
* **H1 Headline:** Dominate Google Search and AI Answer Engines (ChatGPT, Perplexity & Gemini).
* **Core Deliverables:** Technical SEO & CWV Architecture, AEO/GEO Entity Engineering (`JSON-LD` + `/llms.txt`), Commercial Intent Prompt Mapping.
* **Interactive Modules:** 3D Entity Citation Graph + Live `/llms.txt` and `schema.jsonld` Code Inspector.

### 5.5 Work (`/work`) & About (`/about`)
* **Work:** Filterable case ledger (`All Systems`, `Engineering`, `Paid Media`, `SEO & AEO`) structured strictly as `Bottleneck → System Built → Verified Outcome`.
* **About:** Principal leadership dossiers (`Muhammad Ali`, `Ubaid`, `AbdulRahman`) + live synchronized `EST (New York)` / `GMT (London)` / `PKT (Lahore)` sprint overlap clocks.

---

## 6. SEO, AEO & GEO Technical Requirements

* **Structured Data (`JSON-LD`):**
  * Global `ProfessionalService` / `Organization` schema linking Expovolve Digital Agency, founders (`Muhammad Ali`, `Ubaid`, `AbdulRahman`), and `areaServed: ["US", "GB"]`.
  * Dedicated `Service` schema on each `/services/*` route.
  * `FAQPage` schema matching the visible answer-first Q&A blocks on every service page.
* **`public/robots.txt`:** Explicitly allow `*`, `OAI-SearchBot`, `PerplexityBot`, `ClaudeBot`, and `Google-Extended`, pointing to `https://expovolve.com/sitemap-index.xml`.
* **`public/llms.txt`:** Provide a clean Markdown summary of services, leadership roles, and contact routes for AI answer engines.

---

## 7. Agent Execution Checklist (Run in Order)

1. **Scaffold Project:** Initialize Astro (`strict` TypeScript) with `@astrojs/tailwind`, `@astrojs/sitemap`, `three`, and `@types/three`.
2. **Build Shared Layout & Navigation:** Create `BaseLayout.astro`, `Navbar.astro`, `Footer.astro`, and `BookingModal.astro` (configured for `Web3Forms` submission + `Cal.com` scheduling).
3. **Port Three.js PBR Modules:** Extract the Three.js PBR scenes from the prototype `index.html` into isolated, viewport-aware Astro components (`ThreeHeroMonolith`, `ThreeExplodedStack`, `ThreeAeoTopology`) with `RoomEnvironment` lighting and `UnrealBloomPass`.
4. **Build All 6 Static Pages:** Populate `index.astro`, `services/web-software-engineering.astro`, `services/performance-marketing.astro`, `services/seo-aeo-geo.astro`, `work.astro`, and `about.astro` with the finalized US/UK copy and `JSON-LD` schemas.
5. **Add Crawler Files & Verify Build:** Create `public/robots.txt` and `public/llms.txt`, run `npm run build` to verify zero TypeScript/build errors and confirm raw HTML crawlability in `dist/`, and deploy to Cloudflare Pages (`Build command: npm run build`, `Output directory: dist`).