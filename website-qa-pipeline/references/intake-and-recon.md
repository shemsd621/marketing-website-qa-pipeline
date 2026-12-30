# Intake and reconnaissance (Phases 1–2)

## Phase 1: Mode and intake (gate)

### 1.1 Choose a mode
Ask the QA which mode to run:
1. **New audit**: full pipeline on a site.
2. **Re-test**: re-check a previous report or tracker (QA uploads it). Every earlier item gets Fixed / Partly fixed / Still open / Regressed / Not re-checked, plus a pass for new issues.
3. **UAT write-up**: turn testers' notes, sheets and screenshots into formatted bug reports (merge duplicates, list reporters, keep testers' ratings next to yours).
4. **Targeted check**: one area only (e.g. "SEO only", "checkout only", "mobile only"). Still uses the same formats.

### 1.2 Collect inputs (one message)
Ask for all of these together:
- **Target URL(s)**: production, staging, specific pages to prioritise.
- **Access**:
  - Is the site password-protected (e.g. Shopify storefront password, HTTP basic auth, coming-soon page)? *You will open it; the QA types the password.*
  - Customer/test account to use? (QA signs in.)
  - CMS/admin access (Shopify admin, WP admin, Webflow, etc.)? Read-only? (QA signs in.)
- **Context**: client/brand name, what the site sells or does, target market and country, launch date or release, known issues, anything out of scope.
- **Materials** (optional uploads): brief, SOW, designs (Figma/screenshots), brand guide, previous reports, UAT sheet, analytics access.
- **Report details**: QA name, company name for the cover, report language (UK/US English), file naming preference.
- **Devices**: required browsers and devices (default: Chrome desktop on Windows + mobile 375px + tablet 768px emulated; real-device checks listed as recommendations).

### 1.3 Permissions (one consolidated question)
Ask the QA to tick everything allowed for this run. Default is **off** for all:
- Submit contact/newsletter/enquiry forms with test data (sends a real email to the client).
- Create a test customer account.
- Add items to cart and proceed through checkout to the payment step (no payment).
- Make test payments with gateway test cards (only if test mode is confirmed).
- Read-only CMS/admin review.
- Run automated scans that send many requests (link checker, crawler); say how many pages.
- Use third-party testing services (PageSpeed Insights, W3C validator, SSL Labs, securityheaders.com) via web fetch.
- Test on the live production site (vs staging only).

Record the answers in a **Run Settings** block and repeat them back. **Gate:** "Here's what I'll test and what I'm allowed to do. OK to start?"

---

## Phase 2: Reconnaissance and tech fingerprint

Goal: know exactly what you're testing before planning.

1. **Open the site** in the browser (new tab). If there's a password or login, ask the QA to enter it and confirm.
2. **Fingerprint the stack** (record evidence for each):
   - Shopify: `window.Shopify`, `/cdn/shop/`, `/products.json`, `/meta.json`, `powered-by: Shopify` header.
   - WordPress: `/wp-content/`, `/wp-json/`, `<meta name="generator">`, `/wp-login.php`.
   - WooCommerce: `woocommerce` body classes, `/wp-json/wc/store/`.
   - Webflow: `data-wf-site`, `webflow.js`. Wix: `wix.com` assets. Squarespace: `static1.squarespace.com`.
   - Custom/headless: framework hints (`__NEXT_DATA__`, `__NUXT__`, React/Vue roots), hosting (Vercel, Netlify, Cloudflare headers).
   - Third parties: analytics, tag managers, chat, reviews, payments, consent, fonts, CDNs.
3. **Build the page inventory** (this is the denominator for coverage):
   - Read `/robots.txt` and every sitemap (`/sitemap.xml`, sitemap indexes, `/sitemap_index.xml` for WP).
   - Crawl internal links from the homepage, header, footer and menus (respect the permission for request volume).
   - Platform endpoints: Shopify `/products.json?limit=250`, `/collections.json`, `/pages`, `/policies/*`; WordPress `/wp-json/wp/v2/pages?per_page=100`, `/posts`; WooCommerce store API.
   - Add standard URLs even if unlinked: 404 test, `/search`, `/cart`, `/checkout`, `/account`, `/login`, policy pages, `/.well-known/security.txt`.
   - Group pages by **template type** (home, listing/collection, product/service, content page, blog post, legal, form page, cart/checkout, account, search, 404). Every page gets tested on core checks; deep checks run on every template and on every page where content differs.
4. **Output:** a Site Profile (stack, third parties, page count by template, environments, access status) and the page inventory. Save both for the tracker.

**Tool techniques that work**
- Large JS outputs get truncated (about 1,000 characters). Write the data into the page (replace `document.body` with a `<pre>`) and read it with the page-text tool, or return it in slices. Re-define helper functions after every navigation.
- If a tool blocks or redacts output, respect the block; return only the fields needed for the check (for example paths without query strings).
- Fetch pages with `fetch()` plus `DOMParser` to audit many URLs quickly (title, meta, H1s, canonical, robots, alt, links, JSON-LD, word count).
- If the page scrolls inside a container (html/body `overflow:hidden`), find the scrolling element before scrolling; that pattern is itself worth flagging.
