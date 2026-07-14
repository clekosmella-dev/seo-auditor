---
name: seo-auditor
description: Audit a live or local website built by the agency for SEO issues, benchmarked against Google's own published Search documentation, and turn the findings into a prioritized, actionable fix plan. Use this skill whenever Clemens asks to audit, review, or check the SEO of a site — whether it's a pre-sale demo or a live client site. Also trigger if he references "the SEO audit," "SEO report," "check this site's SEO," or gives a URL or local file path and asks what's wrong with it from an SEO angle. Local SEO (NAP consistency, LocalBusiness schema, GBP linkage) is treated as core in this skill, not a nice-to-have, since the agency's clients are local SMBs. Always consult before running an ad hoc SEO review from scratch.
---

# SEO Auditor

Audits a site — live URL or local build — against Google's own published Search documentation, and turns the findings into a prioritized, actionable fix plan. Stops at the report; implementing fixes is a separate pass.

## Step 1 — Get the input and the context

Two things need to be established before anything else, because both change how the rest of this skill runs:

**What's being audited**, one of:
- **A live URL** — the public (or staging) site, reachable over HTTP.
- **A local path** — a dev build on Clemens's machine, not yet deployed.

If neither is given (Clemens just says "audit the site" with nothing attached), ask which one and get the URL or path before proceeding. Don't guess a domain.

**What stage the site is at**, one of:
- **Demo** (pre-sale, built per the `demo-site-builder` skill's conventions) — mandatory disclaimer overlay, `<!-- IMAGE: ... -->` placeholder comments, and `[Wird vor Go-Live befüllt]` legal-page placeholders are all *expected* here. Don't flag them as issues; they're intentional at this stage.
- **Live client site** (post-sale, real or about to go real) — the same markers are no longer acceptable. A surviving disclaimer overlay, image placeholder comment, or `[Wird vor Go-Live befüllt]` marker on a live site is a **Critical** finding: it means a demo-stage placeholder shipped to production.

If it's not obvious from context which stage this is, ask. This single distinction changes both what counts as an issue (see Step 7) and how the Local SEO section gets framed in the output (see Step 9) — don't skip it to save a question.

## Step 2 — Gather the site

**Live URL**: use Firecrawl if it's available in this environment to crawl the site (this renders JavaScript, so it reflects what a modern browser — though not necessarily Googlebot — sees). If Firecrawl isn't available, fall back to a direct fetch of each page's raw HTML.

Either way, also pull the **raw, unrendered HTML** of the homepage and at least one inner page directly (a plain HTTP GET, no JS execution) — this is the closest approximation to what a crawler sees before rendering, and you need it for the client-side-rendering check below.

**Local path**: read the built output files directly (the compiled/exported HTML, not framework source) if they exist. If what's on disk is unbuilt framework source (JSX/Vue components, no compiled `index.html` with real content), say so, and either build it first if you have a way to, or inspect the source directly and note in the final report that content-in-DOM couldn't be independently confirmed by rendering — flag this as a manual-verification item rather than silently assuming it's fine.

**Client-side rendering check** (do this regardless of source): compare the raw HTML `<body>` against the rendered page. If the raw body is essentially empty — a bare `<div id="root">` or `<div id="app">` with no real text content, and everything meaningful is injected by JavaScript — flag this under Technical SEO. This matters because Google does render JS during indexing, but rendering happens in a delayed second wave, and anything that depends on JS execution for its *first* crawl pass is slower to index and more fragile than server-rendered or static content. Note whether the framework is doing SSR/SSG (content present in raw HTML, hydrated later — fine) or pure CSR (content absent until JS runs — the actual risk case).

Also fetch `/robots.txt` and `/sitemap.xml` directly as their own requests — don't rely on finding them via crawl links, since their entire point is that they usually aren't linked from anywhere.

## Step 3 — Technical SEO

Run every check below against what you gathered in Step 2. Each is meant to be a yes/no or count-based check against the actual HTML/response — not a subjective read.

**robots.txt**
- Does `/robots.txt` return HTTP 200 and non-empty content?
- Does it accidentally disallow the whole site (`Disallow: /` with no path restrictions) or an important section (`/services/`, `/kontakt/`)? This is a common leftover from a staging environment that never got reverted.
- Does it include a `Sitemap:` line pointing to the actual sitemap URL?

**sitemap.xml**
- Does `/sitemap.xml` exist and parse as valid XML?
- Do the URLs listed in it actually return 200 (spot-check a sample), or does it contain stale/removed pages?
- Is it missing entirely? Not required for Google to find a small site (it finds pages via links regardless), but its absence is still worth flagging as an easy win, especially for a new site with a thin backlink profile that Google hasn't fully mapped yet.

**Meta robots tags**
- Check every page's `<meta name="robots" content="...">` (and any `X-Robots-Tag` HTTP header). Flag any unintended `noindex` — this is the single most common "why isn't my client's site showing up in Google" cause for a freshly launched site, because it's very easy to leave a staging-environment noindex in place after go-live.
- If a page is both blocked in robots.txt **and** carries a `noindex` tag, flag this as a conflict: Google can't see the noindex if it never crawls the page, so the URL can still surface bare (no snippet) in results despite the noindex intent. The fix is to allow crawling and let noindex do the actual blocking, or vice versa — not both.

**Canonical tags**
- Does every page have exactly one `<link rel="canonical">` in `<head>`?
- Does it point to itself (the expected default) rather than, say, every page pointing to the homepage — a real bug that happens when a canonical tag gets hardcoded in a shared layout component instead of computed per-route?
- Is it an absolute URL, and does the protocol/host match the live domain (no `http://` canonical on an `https://` site, no stale staging-domain canonical left over from before deployment)?

**Page speed signals** (what's checkable from markup/response, not a full Lighthouse run)
- Images: any using legacy JPG/PNG where WebP/AVIF would meaningfully shrink file size? Any image served at dimensions far larger than its displayed CSS size (e.g. a 4000px-wide source for a 400px-wide slot)?
- Every `<img>` should carry explicit `width`/`height` (or `aspect-ratio` in CSS) — missing this causes layout shift (CLS) as images pop in.
- Render-blocking resources: `<script>` tags in `<head>` without `async`/`defer`; large inline `<style>` blocks; synchronous third-party scripts (fonts, analytics, chat widgets) loading before content.
- These are directional flags, not a substitute for running PageSpeed Insights — say so in the report and suggest an actual Lighthouse/PageSpeed run for a precise Core Web Vitals reading (targets: LCP ≤2.5s, INP ≤200ms, CLS ≤0.1).

**Mobile-friendliness**
- Is `<meta name="viewport" content="width=device-width, initial-scale=1">` present?
- Any hardcoded fixed-pixel-width containers wider than a typical mobile viewport (a common tell in quickly-generated CSS)?
- Note that full mobile-usability testing (tap target size, overlap) is better confirmed by an actual rendered mobile-width check if you have the ability to render at mobile viewport width — do this if you can, otherwise flag as a manual check.

**HTTPS**
- Does the site load over `https://` with no mixed-content warnings (any `http://` resource references — images, scripts, stylesheets — embedded in an https page)?

**Structured data / schema markup**
- Is there any JSON-LD at all (`<script type="application/ld+json">`)? Zero structured data anywhere on the site is a known pattern on quickly-built sites and is worth flagging on its own even before checking specific types.
- Is `LocalBusiness` (or a more specific subtype — see Step 5, this is the same schema as the Local SEO section, don't double-count it as a separate technical finding) present?
- For any other schema present (Organization, Article, FAQPage, Review, etc.), validate it's internally consistent and — critically — that it matches what's actually visible on the page. Structured data that describes something not shown to visitors (a review score with no visible reviews, an address that doesn't match the visible footer) is a spam-policy risk (structured-data policy violations can cost a site *all* rich-result eligibility, not just for the one mismatched type), not just a quality nitpick.

**Broken links / redirect chains**
- Check every internal `<a href>` for its response code; flag any 404s.
- Flag any redirect chains (A→B→C rather than a direct A→C) — each hop adds latency and dilutes signal transfer.
- External links are lower priority but worth a pass too if time allows.

## Step 4 — On-page SEO

**Title tags**
- Present on every page? A missing `<title>` is critical — it's one of the primary sources Google uses for both the indexed title and the actual ranking-relevant text.
- Unique per page? Flag identical or near-identical titles across multiple pages (e.g. every service page titled the same generic phrase) — a very common templating bug where the `<title>` is hardcoded in a shared layout rather than computed per page.
- Reasonable length — practically around 50–60 characters / under ~600px of rendered width before Google truncates it in the SERP. Not a hard ranking rule, but a display/CTR one.
- For a local SMB: does it include business name + core service/product + city or region? Missing the location term specifically is a real gap for a business depending on local search.
- No leftover placeholder text — see the grep list in Step 6.

**Meta descriptions**
- Present on every page, unique per page, roughly 120–160 characters.
- Google explicitly does not use these as a ranking factor and may rewrite the visible snippet from on-page content anyway — frame any finding here as a **click-through-rate issue**, not a ranking issue, so the report doesn't overstate its importance relative to, say, a missing title tag or broken canonical.
- Not generic/templated ("Welcome to our website" copy repeated site-wide).

**Header hierarchy**
- Exactly one `<h1>` per page. Flag zero H1s and flag multiple H1s — the latter is an extremely common bug in component-based builds where a hero/banner component renders its own H1 and gets reused across pages that shouldn't each have one.
- Logical nesting (no jumping H1 straight to H3) is good practice for accessibility and page organization, but say explicitly in the report that Google has stated heading order/count is **not** a ranking factor — don't let this get flagged with the same severity as something that actually affects indexing or ranking.
- Does the H1 actually describe the page (not a generic "Welcome")?

**Image alt text**
- Every `<img>` has an `alt` attribute.
- Alt text isn't empty on meaningful/content images (empty `alt=""` is correct only for purely decorative images).
- Alt text isn't auto-generated filename noise (`IMG_2847.jpg`, `hero-image-1.png`, `photo.png`) — a classic default left in from an image CMS or an AI-assisted build that never got real descriptions written.
- Alt text is descriptive, not keyword-stuffed ("Friseur Arnsberg Haarschnitt Frisur Friseur Salon Arnsberg" is a stuffing violation, not good alt text).

**Internal linking**
- All nav links resolve to something real — flag any `href="#"` dead links (this is also a QA item in `demo-site-builder`'s own Step 8, so a demo that passed that QA pass should already clear this; if it doesn't, that's worth noting).
- Every important page (services, contact, location) has at least one inbound internal link — no orphaned pages.
- Anchor text is descriptive rather than "click here" / "read more" throughout.

**URL / slug structure**
- Readable, descriptive slugs (`/leistungen/haarschnitt` not `/page?id=12`).
- Consistent casing and separator convention across the whole site (not a mix of `/Über-Uns` and `/kontakt`).
- Consistent trailing-slash handling.
- German umlaut handling — cross-reference Step 6, don't duplicate the check, just flag it here if found.

**Keyword usage without stuffing**
- Does the primary service+location phrase appear naturally in title, H1, and the opening paragraph, without unnatural repetition?
- Watch for the specific stuffing pattern Google calls out explicitly: lists of city/region names with no real content around them, or the same phrase repeated enough times that it reads unnaturally to a human. If you see it, this is a spam-policy issue, not just a style note — say so plainly in the report.

## Step 5 — Local SEO (core, same rigor as Technical)

This section gets built out to the same depth as Step 3, not condensed — for this client base, getting this right matters more to actual lead flow than most of the generic on-page items above.

**NAP (Name / Address / Phone) consistency**
- Pull every instance of the business name, address, and phone number from across the site — header, footer, contact page, any schema markup, any map embed — and diff them against each other.
- Flag any mismatch in formatting, not just content: `Hauptstraße 12` vs `Hauptstr. 12`, different phone formats (`0291 12345` vs `+49 291 12345` vs `02911234-5`), abbreviated vs. spelled-out address components. Search engines (and directory services) treat inconsistent formatting as a weaker trust signal even when a human would read it as "obviously the same address."
- Specifically cross-check the **schema markup's** address/phone against the **visible** footer/contact-page address/phone. A mismatch here is a common vibecoded-site bug — the schema block gets written once from template/placeholder data early in the build and never gets updated when real client details come in later. This is a **Critical** finding, not Minor: structured data has to reflect actual visible content, and a stale placeholder in schema is exactly the kind of thing that undermines the "add structured data" effort entirely.

**LocalBusiness schema markup — check every property, not just presence**
- `@type`: is it the most specific applicable subtype (`Restaurant`, `HairSalon`, `BeautySalon`, etc.) rather than the generic `LocalBusiness`? A more specific type is eligible for more relevant rich-result treatment.
- `name` — matches the NAP check above.
- `address` — a full `PostalAddress` object: `streetAddress`, `addressLocality`, `postalCode`, `addressCountry` — not a single flattened string.
- `telephone` — matches NAP check.
- `openingHoursSpecification` (or the `openingHours` shorthand) — present and matches what's actually displayed on the page to human visitors.
- `geo` — `GeoCoordinates` with `latitude`/`longitude`. Missing this is common and easy to fix, and it's what actually anchors the business on map-based features.
- `priceRange`, `image`, `url` — present where applicable.
- Report each missing/incorrect property individually rather than a single pass/fail — this is where the granularity actually matters for a fix plan someone can act on directly.

**Google Business Profile linkage signals**
- Is there a Google Maps embed (`<iframe>` pointing at Google Maps) on at least the contact page?
- Does the schema's `sameAs` array (on `Organization` or the `LocalBusiness` entity) include a link to the Google Business Profile / Maps listing?
- Be explicit in the report about the limit of this check: this only confirms the **on-site linkage signal** exists. It cannot confirm the Business Profile itself is claimed, verified, or actively maintained — that lives entirely outside the website and needs a manual check (or direct access to the Business Profile account) to actually verify. Don't imply this check covers more than it does.

**City/region keywords**
- Title tag and H1 include the service area (cross-reference Step 4's title check — report it once, here, if it's specifically a *local* keyword gap rather than a generic title problem).
- Is there an explicit service-area statement in the body copy ("Serving Arnsberg and the surrounding Sauerland region") rather than the site reading as placeless? Generic, geography-free copy is a real risk on quickly-built sites and directly undercuts local relevance.

**Embedded map / visible location info**
- Map embed present (see GBP linkage above — same check, one finding).
- Opening hours and address visible to human readers on-page, not just encoded in schema for crawlers. A schema-only NAP with nothing visible to an actual visitor is backwards — schema should describe what's already on the page, not substitute for it.

**Framing note for Step 9**: every finding in this section needs the "🏠 Local SEO" tag in the output, and if the audit context (from Step 1) is a **live client site**, add the upsell framing described in Step 9 — this is the section most likely to justify an ongoing retainer conversation, not just a one-time fix.

## Step 6 — Content quality

**Thin or duplicate content**
- Word count per page is a *signal to look at*, not a rule to enforce — Google has explicitly stated there's no minimum word count for ranking. Flag a page only if it's genuinely thin in substance (a near-empty shell with no real information), not simply because it's short. Say this distinction explicitly in the report so it doesn't read as "add more words" advice, which isn't what Google actually rewards.
- Compare body text across pages (especially service/product pages) for near-identical paragraphs with only a noun swapped out — a very common template pattern ("We provide expert [service] for all your [service] needs...") repeated across every service page with minimal variation. This is a real duplicate-content and low-value-content problem worth flagging distinctly from the word-count point above.

**Leftover generic/template copy — direct grep list**
Search the full site text for these exact patterns; every hit is a placeholder that shipped:
- `Lorem ipsum`
- `[Your Business Name]`, `[City]`, `[Insert `, `[TODO`, `[Wird vor Go-Live befüllt]` (flag this last one per the Step 1 demo/live distinction — expected in a demo, critical on a live site)
- `Company Name`, `Business Name Here`
- `123 Main Street`, or any obviously fake placeholder address
- `email@example.com`, `test@test.com`, `your@email.com`
- Generic placeholder phone patterns (`555-1234`, `000-000-0000`, `+49 000 000000`)
- `Welcome to our website`, `We are a company that...`, or similarly generic boilerplate openers
- Broken image icon / missing `src` on any `<img>`

**German-language SEO specifics**
- **Umlaut handling in URLs**: check that slugs transliterate correctly — `ä`→`ae`, `ö`→`oe`, `ü`→`ue`, `ß`→`ss` (e.g. `Fußpflege` → `/fusspflege`, not a broken/unencoded raw umlaut in the URL, and not a silently dropped letter like `/fupflege`).
- `<html lang="de">` (or the correct regional variant) is set correctly — flag if it was left at a template default (`lang="en"`) despite German-language content, a real and easy-to-miss leftover.
- Natural German search phrasing rather than a literal English-SEO pattern translated word-for-word — Germans commonly search compound-noun style ("Zahnarzt Arnsberg") rather than the English preposition pattern ("Zahnarzt in Arnsberg"); check that titles/headings read like natural German search phrasing rather than a translated English SEO template.
- Date/number formatting conventions (DD.MM.YYYY, comma as decimal separator) — minor, but another template-leftover tell if you spot US-style formatting on an otherwise German-language site.
- **Legal pages**: Impressum and Datenschutzerklärung are a legal requirement for German commercial sites, not just an SEO nicety. Cross-reference Step 1's demo/live distinction: placeholder legal pages are expected and fine on a demo, but incomplete or placeholder legal pages on anything about to go live are a **Critical**, non-SEO-but-still-must-fix item — flag it even though it's technically a legal rather than a search-ranking issue, because it blocks go-live regardless.

## Step 7 — Cross-check against demo-site-builder's own conventions

Before finalizing severity, run one more pass specifically checking for the exact placeholder conventions the `demo-site-builder` skill introduces, since a site audited here may well have come from that skill originally:
- `<!-- IMAGE: ... — replace with real client photo before go-live -->` comments
- The mandatory disclaimer overlay/modal
- `[Wird vor Go-Live befüllt]` markers on legal pages
- The cosmetic-only, non-functional cookie banner

On a **demo**, none of these are findings — they're working as intended. On a **live site**, every one of these still present is a **Critical** finding, because it means the site went live without the demo-stage placeholder being replaced. Say this explicitly for each one found, rather than lumping them in with generic content-quality issues — it's a distinct, more serious category ("a demo artifact shipped to production") from "the copy is generic."

## Step 8 — Severity triage

Sort every finding from Steps 3–7 into one of three tiers. Use this as the actual rubric, not a vibe:

**Critical** — actively blocks indexing/ranking, or actively damages the business:
- Unintended `noindex` or robots.txt blocking the whole site or a key section
- Missing `<title>` on any page
- Structured data (especially NAP in schema) that contradicts visible page content
- Multiple/zero `<h1>` caused by a shared-component bug affecting every page
- Pure CSR with no content in raw HTML and no SSR/SSG fallback
- Broken HTTPS / mixed content
- Any demo-stage placeholder (Step 7) surviving on a live site
- Incomplete legal pages (Impressum/Datenschutz) on a live/about-to-launch site
- NAP mismatches between schema and visible content, or across the site

**Important** — meaningfully limits performance but doesn't outright block indexing:
- No sitemap.xml
- Missing meta descriptions site-wide
- No LocalBusiness schema at all, or missing key properties (geo, openingHours, address object)
- No Google Maps embed / no GBP linkage signal
- Missing city/region keywords in titles/content for a local business
- Generic/duplicated template copy across service pages
- Missing alt text at scale
- Redirect chains, broken internal links

**Minor** — polish, worth doing but not urgent:
- Suboptimal image formats/sizes (page-speed, not indexing-blocking)
- Title length slightly off-target
- Heading hierarchy skips (with the explicit note that this isn't a ranking factor)
- Missing `width`/`height` on images
- URL casing/trailing-slash inconsistency
- Minor date/number formatting mismatches

## Step 9 — Output the report

Structure the final output exactly like this:

1. **One-line context header**: site audited, URL or path, demo vs. live-client, date.
2. **Critical issues** — one entry per issue: **what's wrong** (one line), **why it matters** (one line, plain-language consequence — not a copy of Google's documentation prose), **exact fix** (concrete and specific enough to hand to whoever's implementing it — a code snippet or exact property name where relevant, not "improve your schema").
3. **Important issues** — same three-part format.
4. **Minor issues** — same three-part format, can be more terse.
5. **🏠 Local SEO findings — called out in their own subsection, not interleaved with the general On-Page findings**, even though some technically sort into Critical/Important/Minor above. Cross-reference severity but group them together so Clemens can see the local-specific picture at a glance.
   - **If this is a live client site**: close this subsection with one line naming the retainer/upsell angle directly — e.g. "This is exactly the kind of ongoing local-visibility work (NAP monitoring, GBP updates, review-schema upkeep) that's a natural fit for a retainer conversation, not a one-time fix." Say it once, plainly, don't oversell it.
   - **If this is a demo**: no upsell framing — just fix it before the pitch, same as everything else.
6. **Prioritized action checklist** — a flat, ordered list covering every issue found (Critical first, then Important, then Minor), phrased as directly actionable tasks someone could work through top to bottom without re-reading the narrative sections above. This is the part that actually gets used for implementation — make it stand alone.

## Step 10 — Hand-off note

Close with a short punch list, not a report-on-the-report:
- How the site was gathered (Firecrawl, direct fetch, or local file read) and anything that limited the audit (e.g. couldn't render JS, couldn't confirm GBP claim status)
- Total issue count by severity
- Anything you flagged as "needs manual verification" rather than confirmed (GBP claim status, actual Core Web Vitals numbers, mobile tap-target sizing) — be explicit these weren't independently checked, not just implied
- If demo vs. live-site context was assumed rather than confirmed with Clemens, say so
