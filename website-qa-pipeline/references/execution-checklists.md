# Execution checklists (Phase 5)

## Phase 5: Execution (sections)

Run each section, updating every test case to **Pass / Fail / Partial / Blocked / N/A** with a one-line actual result and evidence (screenshot file, log line, measured value). Log failures as findings immediately (finding card format in [deliverables.md](deliverables.md), triage rules in [triage-and-review.md](triage-and-review.md)). Pause only for blockers or permissions.

Evidence rules: take full-scale screenshots saved to disk for every Fail/Partial; name them by finding ID; crop out personal data and credentials; note the URL, viewport and date.

### 5.1 Frontend functional (all templates)
- Homepage: every section renders; every link and button works; carousels and tabs work; no placeholder or lorem text; no broken images.
- Navigation: desktop menu, mobile drawer (same items as desktop), dropdowns, active state on current page, logo links home, breadcrumbs, skip link.
- Listing/collection pages: product count matches; filters actually filter (check results, counts and URL state); sort works; pagination or infinite load; empty states; category names consistent.
- Product/service pages: title, price, compare-at price, variants (each variant updates price, image, availability), quantity, add to cart feedback (drawer or message), sold-out handling, image gallery and zoom, description and specs present, related/recommended items (relevant, in stock, not the current item), structured content matches photos (catch misdescription).
- Bundles and sets: the products attached match the name, photo and description; set price logic; piece counts.
- Cart: add, update quantity, remove, totals, discount field, recommendations, free-shipping message, express buttons, persistence across pages.
- Checkout up to payment (if permitted): guest and logged-in paths, address validation, shipping methods and costs vs the site's delivery page, taxes, policies linked, branding, payment methods shown. Stop before payment unless test payments were permitted.
- Search: relevant results for 10–15 queries (product names, categories, materials, misspellings, no-result terms); no-results state; suggestions; styling consistent; input escaped (enter `<b>qa</b>` and check it's not rendered as HTML).
- Forms (contact, newsletter, enquiry, booking): labels, required fields, validation messages, invalid email, success message, spam protection. Submit only if permitted; otherwise test client-side validation and note "not submitted".
- Account: register (if permitted), login page, password reset page exists, account pages (orders empty state, profile), logout link present (don't sign out of the QA's session).
- Error handling: 404 page styled with a way back; broken internal links (check every internal link's HTTP status); redirects for old/misspelt URLs.
- Console: JavaScript errors and failed network requests on every template.

### 5.2 Responsive and cross-device
- Viewports: 375×812 (mobile), 768×1024 (tablet), 1366 and 1536+ (desktop). If the browser window can't be resized, render the live HTML in same-origin `srcdoc` iframes at those widths (normal iframes are often blocked by `X-Frame-Options`).
- Check: no horizontal scroll; header spacing (logo vs icons); menu drawer content; tap targets ≥ 24×24 px (aim for 44); price and add-to-cart visible early on mobile; sticky elements don't cover content; images not cropped badly; tables usable; forms usable.
- Cross-browser: note which browsers were actually tested; list Safari/iOS and Firefox checks as recommendations if they can't be run.

### 5.3 Content and copy
- Spelling, grammar, capitalisation, punctuation consistency (house style), placeholder text, broken characters.
- Consistency of facts across the site: prices, delivery terms, returns window, contact details, opening hours, product facts vs photos.
- Unverified claims (certifications, awards, "best", reviews, guarantees). Flag for client confirmation.
- Naming consistency (category names, product names, URL handles vs labels, singular/plural).

### 5.4 UX review
Evaluate and score /10: trustworthiness, professional appearance, branding consistency, readability, navigation clarity, product discovery, purchasing journey, first impression. List where users may get confused or abandon, and UX improvements prioritised by impact.

### 5.5 Conversion (CRO)
Hero and value proposition, CTAs, product presentation (photos, specs), descriptions, trust signals (reviews, payment icons, guarantees, company details), checkout funnel friction, cart experience, upsell and cross-sell, gifting, urgency, email capture incentive, sold-out handling (notify me), seasonal campaigns. List every improvement likely to increase conversion.

### 5.6 SEO
Per page: title (unique, length), meta description, one H1 and logical heading order, canonical, robots meta, indexability, internal links, image alt text, Open Graph and share image, structured data (Organization, Product with brand/SKU/offers, BreadcrumbList, FAQ where relevant; brand not a placeholder), URL handles (spelling, plural), duplicate and thin pages, sitemap contents vs real pages, robots.txt, hreflang if multi-region, favicon. Deliver Critical/Moderate issues, quick wins and long-term recommendations.

### 5.7 Accessibility (WCAG 2.2 AA)
Contrast (compute ratios, including semi-transparent text over its real background), keyboard navigation (Tab through header, menus, filters, pop-ups, forms; no traps; Escape closes dialogs), visible focus (≥ 2px, sufficient contrast), focus not obscured by sticky bars, landmarks, headings, labels and error messages, alt text quality, `aria-current` on nav, dialogs announced, motion respects `prefers-reduced-motion`, language set, target size. Report each violation with WCAG criterion and severity.

### 5.8 Performance
Measure with the Performance API on key templates (LCP and its element, CLS, TTFB, DOMContentLoaded, load), request count by type, transfer sizes, largest assets, image formats and dimensions vs display size, render-blocking CSS/JS, number of scripts, third-party hosts, prefetching behaviour, font loading. If permitted, run PageSpeed Insights for field-like mobile scores. Identify critical and major bottlenecks.

### 5.9 Security (non-destructive only)
HTTPS and HSTS, security headers (CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy), cookie flags, mixed content, information disclosure (platform endpoints such as Shopify `/meta.json`, WordPress `/wp-json/wp/v2/users`, `readme.html`, directory listing, exposed `.env`/`.git` via a single GET), admin/login URL exposure, open redirects (observe only), reflected input in search and forms (harmless marker only), third-party apps and integrations with admin access (from the CMS review), email domain authentication (SPF/DKIM/DMARC status in the CMS or DNS lookups if available), credential handling observed during the project. Never brute-force, fuzz, inject or load-test.

### 5.10 CMS / admin review (read-only, if access granted)
Platform-specific checklist; record misconfigurations, missing opportunities, broken settings, duplicate content, redundant apps, performance risks:
- **Shopify:** products (vendor, type/category, SKUs, weights, inventory tracking, images, alt, SEO fields, status and channels), collections (empty, published, conditions), menus (unused defaults, desktop vs mobile), themes (live vs drafts), pages, blog, discounts, apps and their access, payments (test mode, providers' setup state), shipping and markets, taxes (registration and collection), policies (refund, shipping, privacy, terms, contact, legal notice), customer accounts, notifications and email authentication, preferences (home title, meta, share image, password page), customer events/pixels, orders (test orders tagged and archived), domains.
- **WordPress/WooCommerce:** core/theme/plugin versions and update status, unused or duplicate plugins, SEO plugin settings, permalink structure, search-engine visibility setting, users and roles, caching and image optimisation, forms plugin and its email routing, WooCommerce tax, shipping, payments (sandbox), emails, backups and security plugin.
- **Webflow/Wix/Squarespace/custom:** SEO settings per page, redirects, forms and notification emails, integrations, publishing environment.

### 5.11 Analytics, tracking and consent
Which tags fire (GA4, GTM, Meta, ads), before or after consent; consent banner behaviour (reject option, no tracking before consent); key events (add to cart, begin checkout, purchase, form submit) present; UTM handling; Search Console and Merchant Center (ask dev if unknown).

### 5.12 Legal and trust (country-specific, from Phase 3)
Business name, address and contact details; terms, privacy, cookie, returns and shipping policies present, linked from footer and checkout, and consistent with each other; cookie consent compliant; pricing including tax as required; accessibility statement where needed; industry rules.

### 5.13 Re-test mode specifics
For each earlier item: re-run its steps, set status (Fixed / Partly fixed / Still open / Regressed / Not re-checked) with a one-line note and new evidence; then run the normal sections to find new issues. Update titles or descriptions that no longer match the current state rather than leaving stale text.
