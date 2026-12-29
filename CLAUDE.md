# 10x Studio — site context for Claude

This file is the onboarding brief for any future Claude session working in this repo.
Read it before doing anything else. The goal: get to "useful change" in the
first response without rediscovering the project from scratch.

---

## What this is

A secondary brand for the primary 10xVelocity business. **10x Studio** sells
custom web platforms, ecommerce, internal tools, AI-enabled workflows, and
integrations to mid-market clients. The site is positioned as a **senior
build partner** — AI-native, opinionated, no vaporware.

Domain: **`10xstudio.dev`** — live on Cloudflare (served by a Cloudflare Worker;
`www` 301s to the apex).
Primary brand (separate site): `10xvelocity.ai`. The two are deliberately
**not** visually coupled — different domains, different positioning.

---

## Tech stack

- **Framework:** Astro 7 (static-first, zero JS shipped per page by default)
- **Content:** Astro content collections (`blog`, `case-studies`)
- **Styling:** plain CSS; tokens in `site/src/styles/tokens/`, spec in `DESIGN.md`
- **Hosting:** **Cloudflare Workers** (live at `10xstudio.dev`). Production config
  is **`site/wrangler.jsonc`**, with the Worker at `site/worker/index.js` (serves
  the static `dist/` build and handles `POST /api/contact`). Deploys on push to
  GitHub `main`. Housekeeping: a **redundant `wrangler.jsonc` at the repo root**
  lingers from a merge — `site/wrangler.jsonc` is authoritative; the root copy is
  dead weight and safe to delete. The old `site/netlify.toml` is legacy (Netlify
  retired 2026-06), and a `cloudflare/workers-autoconfig` branch points assets at
  `prototype/` — ignore both. The site was briefly double-deployed on Vercel +
  Cloudflare during a DNS cutover and is now Cloudflare-only.
- **Forms:** The contact form is **working** (tested June 2026). It POSTs to
  `/api/contact`, handled by `site/worker/index.js`, which emails the submission to
  the operator via Cloudflare Email Routing's `send_email` binding (no third-party
  form service). The leftover `data-netlify="true"` attribute is inert and can be
  removed on the next `contact.astro` edit.
- **Icons:** inline-SVG `<Icon>` component (6 icons). **Do not** add the Lucide
  CDN script back — it was removed for Lighthouse perf. Add new icons by
  pasting Lucide path data into `site/src/components/Icon.astro`.
- **Sitemap:** auto-generated via `@astrojs/sitemap`
- **Fonts:** Funnel Display, Funnel Sans, Martian Mono, self-hosted in
  `site/public/fonts/` (no third-party requests; see `tokens/fonts.css`)

---

## Repository layout

```
10x-studio-site/
├── CLAUDE.md                        ← you are here
├── project.md                        ← original positioning brief from the operator
├── prototype/                        ← v1 static HTML mocks (design reference, not deployed)
├── case-study-drafts/                ← outputs from the case-study-from-repo skill
│   └── <ProjectName>/
│       ├── <slug>.md                 ← draft case study (placeholders + body)
│       └── <slug>.research.md        ← audit-trail sidecar
├── site/                             ← THE LIVE SITE (Astro project)
│   ├── astro.config.mjs              ← site URL, MDX + sitemap integrations
│   ├── wrangler.jsonc                ← Cloudflare Worker config (assets, send_email, vars)
│   ├── worker/index.js               ← Worker: serves dist/, handles POST /api/contact
│   ├── netlify.toml                  ← legacy (Netlify deploy retired)
│   ├── package.json                  ← deps: astro, @astrojs/mdx, @astrojs/sitemap, mimetext
│   ├── public/                       ← static assets served at /
│   │   ├── assets/                   ← favicon + logo-mark (registration mark), og-image; logo-lockup/motif-grid are retired Bauhaus files
│   │   ├── case-studies/             ← case-study illustration PNGs
│   │   ├── robots.txt
│   │   └── _lab/                     ← (future) staging area for non-prod experiments
│   └── src/
│       ├── components/
│       │   ├── Nav.astro             ← top nav, 5 links + Start a project CTA
│       │   ├── Footer.astro          ← graphite footer: wordmark + 3 link cols + meta line
│       │   ├── Icon.astro            ← inline SVG icons (replaces Lucide runtime)
│       ├── content.config.ts         ← Zod schemas + loaders for blog, case-studies, guides
│       ├── content/
│       │   ├── blog/                 ← engineering/case-study journal essays
│       │   └── case-studies/         ← LIVE case studies (one .md per study)
│       ├── layouts/
│       │   └── Base.astro            ← HTML shell, head meta, OG/Twitter/canonical
│       ├── pages/
│       │   ├── index.astro           ← Home (with Organization JSON-LD)
│       │   ├── services.astro
│       │   ├── about.astro
│       │   ├── contact.astro         ← form POSTs to /api/contact (Worker)
│       │   ├── contact/thanks.astro  ← post-submit confirmation
│       │   ├── blog/
│       │   │   ├── index.astro
│       │   │   └── [...slug].astro
│       │   └── case-studies/
│       │       ├── index.astro       ← ruled list of studies (drawing-set index)
│       │       └── [slug].astro      ← detail page (renders Variant A or B)
│       └── styles/
│           ├── styles.css            ← imports tokens
│           ├── tokens/               ← colors, typography, spacing, effects, fonts, base
│           ├── site.css              ← SHARED components only (nav, footer, buttons, type, .part, .spec, .titleblock, article)
│           └── case-studies.css      ← case-study index + Variant A/B detail chrome
└── .claude/
    └── skills/
        └── case-study-from-repo/     ← skill that turns a repo into a draft case study
            ├── SKILL.md
            ├── README.md
            └── templates/
                ├── case-study.md.tmpl
                └── research.md.tmpl
```

---

## Design system

**"The Drawing Set"** (redesign, Nov 2026). The site reads like the technical
drawings for a serious build. The full spec lives in **`DESIGN.md`** (tokens,
components, do's and don'ts) and the strategy in **`PRODUCT.md`** (audience,
personality, anti-references), both at the repo root. Read them before any
visual work; the `/impeccable` skill loads them automatically. The old
`/10x-design` skill describes the retired Bauhaus identity: don't use it for
this site. The PiiI pages (`site/src/pages/piii/`) are Astro pages in the
Drawing Set too; their shared styles are in `site/src/styles/piii.css`.

Quick reference (tokens in `site/src/styles/tokens/`):

- **Palette:** graphite on bone, one accent. `--bone` page, `--bone-deep`
  hover/sunken, `--sheet` form fields, `--graphite` type/rules/buttons,
  `--graphite-soft` body text (lightest allowed text on bone), `--highlighter`
  (yellow-green marker) for ONE phrase per screen via `<mark>` or `.accent`.
- **Type:** Funnel Display (800 headlines), Funnel Sans (body), Martian Mono
  only for dimension-style labels (dates, file types, table headers).
- **Signatures:** visible 12-column drafting grid (`.grid-bg`), numbered
  sections with the number in the margin (`.part`), spec tables (`.spec`),
  the hero title block (`.titleblock`), live system diagrams. 1px rules,
  square corners, **no shadows, no rounded corners, no eyebrow labels above
  headings, no primary-color blocks.**
- **Styles:** `site/src/styles/site.css` holds only shared components;
  page-specific CSS lives in each page's scoped `<style>` block.
- **Voice:** declarative, blunt, engineering-literate. Address client as
  "you", speak as "we" (one accountable team). Specific over fluffy.
  Never hedge with "we think" / "we might".
- **Disallowed phrases** (project.md): "digital transformation", "unlock
  your potential", "next-gen", "AI-powered everything", "Book a free
  consultation", "Get started now".

---

## Workflow: add a new case study

This is the most common ongoing work. The path is well-paved.

### 1. Run the skill against the target repo

```
/case-study-from-repo /path/to/some/project
```

The skill (at `.claude/skills/case-study-from-repo/`) will:
1. Read the repo (README, manifest, git history, spine files, integrations scan)
2. Write a research sidecar (`case-study-drafts/<slug>/<slug>.research.md`)
3. Ask the operator ~5 questions (client framing, naming, thesis, headline
   metric, variant + color)
4. Write a draft (`case-study-drafts/<slug>/<slug>.md`) with frontmatter
   matching the content collection schema and `<<< FILL IN: … >>>`
   placeholders for the things only the operator knows

**Hard rules baked in:** never fabricate metrics, never invent named clients,
never write outside `case-study-drafts/`, never modify the target repo.

### 2. Add the illustration

Each case study gets a custom illustration (square PNG, hand-drawn line art
with brand-color flats on white background). The operator typically generates
these separately and drops them in.

- **Filename:** `<slug>.png` (kebab-case), e.g. `data-guardian.png`
- **Destination:** `site/public/case-studies/<slug>.png`
- **Format:** 1000–1500px square PNG, white background, brand-color flats.
  Pages render it with CSS `mix-blend-mode: multiply` so the white
  background drops out against the bone page.

### 3. Promote the draft

Copy `case-study-drafts/<slug>/<slug>.md` → `site/src/content/case-studies/<slug>.md`
and resolve every placeholder:

- **`clientUrl`** — if not public, **delete the line entirely**. The Zod
  schema requires a valid URL string; the placeholder text will fail
  validation.
- **`heroQuote` / `heroQuoteAttribution`** — both optional. If absent,
  delete both. The Variant B template conditionally renders the principle
  quote band only when `heroQuote` exists.
- **Body `<<< FILL IN: … >>>`** — strip or resolve. Sections still read
  cleanly without the anecdotal beats; never invent numbers to fill them.
- **`heroImage`** — set to `/case-studies/<slug>.png` (matches step 2).
- **`metrics`** — only use real numbers from the repo or research sidecar.
  Drop the array entirely if there are no shareable numbers.
- **`draft: true` → `draft: false`** when you're ready to publish.

### 4. Build + verify

```
cd site && npm run build
```

A successful build shows the new page at `dist/case-studies/<slug>/index.html`
and the index now includes the new row. The homepage "Shipped, not
slideware" section features `data-guardian` and lists the next three by date
(`FEATURED` in `site/src/pages/index.astro`).

---

## Workflow: add a new blog post

Lower cadence, simpler than case studies.

1. Create `site/src/content/blog/<kebab-slug>.md` with frontmatter:
   ```yaml
   ---
   title: "..."
   description: "1-sentence dek"
   pubDate: 2026-XX-XX
   author: "Jay Smith"        # default
   tags: ["..."]
   kind: "essay"              # essay | case-study | note
   heroSet: "ops"             # web | ecom | ops | ai | auto (schema field; no longer rendered)
   draft: false
   ---
   ```
2. Write the body in Markdown. Long-form, slow cadence, no listicles —
   matches the journal's editorial voice (see existing posts as reference).
3. `npm run build`. New post appears at `/blog/<slug>/`.

---

## Workflow: deploy

The site is live on **Cloudflare Workers** (migrated from Netlify 2026-06),
deployed continuously from GitHub `main`. A single Worker (`10x-studio-site`)
serves the static `dist/` build and handles the contact-form POST at `/api/contact`.

**To ship a change:** commit to `main` and push to GitHub — Cloudflare Workers
Builds runs the build in `site/` and redeploys. No dashboard step for routine
pushes. Manual fallback: `cd site && npm run build && npx wrangler deploy`.

**To verify a deploy:** fetch a page with a cache-busting query string (e.g.
`/services/?v=check`) to bypass Cloudflare's edge cache; a changed `/_astro/*.css`
hash confirms a fresh rebuild (vs. a cached page).

**If a push doesn't go live:** check the project's **Deployments** tab in the
Cloudflare dashboard for a failed/queued build, and confirm the production branch
is `main` (not `cloudflare/workers-autoconfig`, whose config wrongly points assets
at `prototype/`).

**Setup already in place (don't redo):**

- `site/wrangler.jsonc` — assets dir `./dist`, `run_worker_first: ["/api/*"]`,
  `nodejs_compat` flag (required by mimetext), `send_email` binding
  `CONTACT_EMAIL`, vars `SENDER_ADDRESS` / `DESTINATION_ADDRESS`.
- Custom domain `10xstudio.dev` attached to the Worker; `www` is a proxied
  CNAME + Redirect Rule (301 → apex); Always Use HTTPS enabled.
- Email Routing enabled on the zone; form submissions are emailed to the
  verified destination address with Reply-To set to the submitter.

Form pipeline: contact form → `POST /api/contact` → `site/worker/index.js`
(honeypot check, validation) → Email Routing → operator inbox → browser
redirected to `/contact/thanks/`.

**Local-build note:** the build verifies in CI cleanly, but local sandboxes that
share a Windows checkout can choke on platform-specific `node_modules` binaries
(rollup/esbuild) and an immutable `.vite` cache — do a clean `npm ci` if a local
build fails for those reasons.

---

## Content collection schemas

Defined in `site/src/content.config.ts`. Don't modify without updating the
case-study-from-repo skill's template at
`.claude/skills/case-study-from-repo/templates/case-study.md.tmpl`.

### `blog`
```
title, description, pubDate, [updatedDate], [author=Jay Smith], tags[],
kind = 'essay' | 'case-study' | 'note',
heroSet = 'web' | 'ecom' | 'ops' | 'ai' | 'auto',
draft = false
```

### `case-studies`
```
title, description, client, [clientUrl], industry, pubDate,
role = string (default 'Build partner'),
variant = 'A' | 'B' | 'C',   ← only A and B are built; C falls through to B
color = 'blue' | 'red' | 'yellow',  ← drives detail-page chrome only
[duration], tags[],
[heroQuote], [heroQuoteAttribution],
metrics[] = { value, label },
stack[],
[heroImage],
draft = false
```

---

## Case-study variants

Both built variants render in the drawing-set system (DESIGN.md); they differ
only in hero arrangement. `data.color` is still in the schema but no longer
affects rendering.

- **Variant A: illustration beside the title.** Grid-bg hero with the
  illustration on a bordered sheet; `heroQuote` renders as a quote band between
  graphite rules after the narrative. Best for before/after stories.
- **Variant B: thesis first.** Full-width hero with `heroQuote` promoted above
  the title. Best when the study proves a principle.
- **Variant C: System/Scope.** Deferred; falls back to Variant B.

The renderer at `site/src/pages/case-studies/[slug].astro` switches on
`data.variant`. Both share: title block (client / industry / role /
duration), ruled metrics band, narrative + sticky aside, CTA band.

---

## Critical files (the ones future work will touch)

| File | When to edit |
|---|---|
| `site/src/content/case-studies/<slug>.md` | Adding/editing a case study |
| `site/src/content/blog/<slug>.md` | Adding/editing a blog post |
| `site/public/case-studies/<slug>.png` | Case-study illustration |
| `site/src/pages/case-studies/index.astro` | Case-study index list |
| `site/src/pages/case-studies/[slug].astro` | Variant A/B chrome |
| `site/src/styles/case-studies.css` | Index + detail page styling |
| `site/src/styles/site.css` | Shared components only; page styles live in each page's scoped `<style>` |
| `site/src/components/Icon.astro` | Adding new icons (paste Lucide path data) |
| `site/src/layouts/Base.astro` | Head meta, OG, canonical, JSON-LD |
| `site/src/content.config.ts` | Content collection schemas (rare) |
| `.claude/skills/case-study-from-repo/SKILL.md` | Skill behavior (rare) |

---

## Conventions and hard rules

- **Voice:** match the brand. Confident, declarative, engineering-literate.
  No emoji. No marketing-speak. Specific numbers earn their place; round
  numbers don't.
- **Never fabricate metrics, testimonials, or client names.** Honest framing
  beats invented numbers every time. The skill enforces this; humans must too.
- **Anonymize when the client hasn't approved naming.** Pattern:
  "A Midwest outdoor-goods distributor" is fine; faking a logo is not.
- **`/public/` assets ship as-is.** Don't reference them from `/src/`; use
  root-absolute URLs (`/case-studies/data-guardian.png`).
- **Markdown bodies render with `<Content />` from Astro.** Use H2 to break
  sections; the body CSS picks up h2/h3/p/blockquote/code/pre/ul/ol/strong/em.
- **Icons:** inline SVG only. If a new icon is needed, paste the Lucide path
  data into `Icon.astro`'s `ICONS` map and add it to the `name` union.
- **No client-side JavaScript** unless it earns its weight. The site is
  intentionally JS-free outside of the contact-form POST and the
  `<script type="application/ld+json">` structured-data blocks.
- **No fabricated metrics on the index card** — the index uses the case
  study's `metrics[]` only if present; missing arrays are fine.

---

## Things explicitly NOT to do

- **Don't add the Lucide CDN script back.** Use `Icon.astro` for new icons.
- **Don't modify the global `~/.claude/CLAUDE.md`.** That's user-wide behavioral
  guidance, not project-specific.
- **Don't remove `width`/`height` attrs from `<img>` tags.** They prevent CLS.
- **Don't restructure `public/` paths without updating every `heroImage`
  reference in `src/content/case-studies/*.md`.**
- **Don't change the contact form's `action="/api/contact"` or the field
  `name`s** — `site/worker/index.js` reads those exact names, and the hidden
  `bot-field` input is the spam honeypot. (The leftover `data-netlify="true"`
  attr is inert — safe to remove, but it's the field names that matter.)
- **Don't fix typos in the upstream Mac source referenced by ClickyWin**
  (e.g., `leanring-buddy/`). They're preserved on purpose to maintain lineage.

---

## Open threads / known deferrals

These are intentional gaps the operator is aware of. Don't surprise-fix them.

- **Variant C** is not built (see above).
- **WebP conversion** of case-study illustrations is deferred. PNGs at 50–340 KB
  ship as-is. Doing WebP cleanly requires moving the assets from `public/` to
  `src/assets/` and switching to Astro's `<Image>` component.
- **`og:image` per page** is not set. Needs proper 1200×630 PNG/JPEG assets;
  the existing 1254×1254 illustrations are wrong aspect ratio.
- **Structured data — DONE (June 2026).** Home now emits `ProfessionalService`
  (with Louisville/KY address + `OfferCatalog`) and `WebSite`; Services emits
  `Service` `ItemList` + `FAQPage` (with a visible buyer-intent FAQ incl. pricing);
  every case study and blog post emits `Article`/`BlogPosting` + `BreadcrumbList`
  with publish/modified dates. Rendered via a reusable `jsonLd` prop on
  `Base.astro`. See `seo/SEO-AEO-Strategy.md` for the full plan.
- **Guides hub + content cadence — DONE (June 2026).** `/guides/` collection with
  three pillar guides (pricing, custom-vs-off-the-shelf, AI-native), each with
  `Article` + `FAQPage` + `BreadcrumbList` schema. Tier 3 Journal posts and a
  backlog/cadence plan live in `seo/content-calendar.md`. A monthly AEO visibility
  probe runs as a scheduled task (`aeo-citation-probe`).
- **Privacy / Terms** live at `/privacy/` and `/terms/` (Dec 2026). Update both when
  an app is added or its data flow changes. `/piii/privacy-policy/` stays: it is the
  extension's own policy.
- **`hello@10xstudio.dev`** has no mail forwarding configured yet.
- **About page principle quote** (*"If you can't explain why the software did
  something, you don't have a product — you have a liability."*) is borrowed
  from the 10x Web Development brand voice guide. Swap for an original when
  one exists.
- **Race-o-Bot "Don"** has no last name in the published body (the broadcaster
  hasn't been asked about attribution). Strip-resolved during promotion; can
  be expanded when permission is in hand.

---

## When in doubt

1. Read `project.md` for the original positioning brief.
2. Look at an existing case study (e.g. `site/src/content/case-studies/citesight.md`)
   for the canonical frontmatter shape and body voice.
3. Look at an existing blog post (`site/src/content/blog/ai-as-engineering-not-theater.md`)
   for the editorial register.
4. Run `cd site && npm run build` after every meaningful change. Build is
   ~1.5s; verifies schemas, links, and asset paths.
5. If you're considering a significant change to the design system, palette,
   or voice — **stop and confirm with the operator first.** The brand is
   deliberate and built up over many decisions; don't undo them silently.
