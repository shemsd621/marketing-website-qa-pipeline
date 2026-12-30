# Research and test planning (Phases 3–4)

## Phase 3: Domain and industry research

Use web search (several queries; cite sources in the report appendix):
- **Industry expectations**: what top sites in this niche show (trust signals, product information, booking/checkout flows, typical content). Pick 3–5 comparable competitors and note what they do better.
- **Legal and compliance for the target country**, e.g. UK: Consumer Contracts Regulations (14-day cancellation, pre-contract information), Consumer Rights Act, UK GDPR/PECR cookie consent, Companies Act trading details; EU: GDPR, EAA accessibility (from June 2025); US: ADA/WCAG, CCPA. Industry-specific rules (e.g. jewellery hallmarking, food allergens, financial promotions, health claims).
- **Platform best practice** for the detected stack (e.g. Shopify policies, checkout settings, Search & Discovery; WordPress security hardening, caching, SEO plugin setup).
- **Search intent**: the main keywords the site should rank for.

Output a short **Domain Brief** (5–10 bullets) that feeds the acceptance criteria and the competitor review.

---

## Phase 4: Acceptance criteria and test plan (gate)

### 4.1 Draft acceptance criteria
Write them as testable statements grouped by area, each with an ID (`AC-01`…), source (Brief / Industry standard / Legal / Platform best practice / QA request) and priority (Must / Should / Could). Examples:
- AC-01 Must: Every page loads over HTTPS with no mixed content and no console errors.
- AC-02 Must: A visitor can find, add to cart and reach payment for any in-stock product in ≤ 4 clicks from the homepage, on desktop and mobile.
- AC-03 Must: Delivery cost, delivery area and returns terms are identical everywhere they appear (pages, FAQ, policies, product page, checkout).
- AC-04 Must: All text meets WCAG 2.2 AA contrast; every interactive element is keyboard-reachable with a visible focus state.
- AC-05 Should: Every indexable page has a unique title (≤ 60 chars) and meta description (≤ 155 chars) and exactly one H1.

Cover: functionality, content accuracy, responsive, UX, conversion, SEO, accessibility, performance, security, privacy/legal, analytics, CMS configuration and anything from uploaded briefs.

### 4.2 Ask for additional requirements
Always prompt: **"Are there any additional requirements, acceptance criteria, pages, flows or devices you want included? Anything the client specifically asked for?"** Add the answers as `Source: QA request`.

### 4.3 Build the test suite
Generate test cases from the checklists in Phase 5, applied to the page inventory and templates. Each test case has:

| Field | Content |
|---|---|
| TC ID | `FE-012`, `SEO-031`… (section prefix + number) |
| Section | Frontend, Responsive, Content, UX, CRO, SEO, A11y, Perf, Security, CMS, Analytics, Legal, Forms/Email, Cross-browser |
| Page / template | URL or template group |
| Viewport | Desktop / Tablet / Mobile / All |
| Test steps | Numbered |
| Expected result | One clear sentence |
| Linked AC | AC IDs |
| Priority | Critical / High / Medium / Low |
| Status | Not run (filled during Phase 5) |

Show the QA a summary: number of test cases by section, coverage matrix (templates × sections × viewports), what's out of scope and why. Send the draft tracker early if it's large.

**Gate:** "Here are the acceptance criteria and the test plan. Anything to add, remove or reprioritise before I start?"
