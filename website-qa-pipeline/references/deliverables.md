# Deliverables and follow-ups (Phase 8)

## Phase 8: Deliverables

Load the relevant file skills first (docx for Word, xlsx for Excel) and follow them. Name files `<Client>_QA_Report_<mode>_<YYYY-MM-DD>.docx` and `<Client>_QA_Tracker_<YYYY-MM-DD>.xlsx` unless the QA set a naming convention. Verify both by opening/rendering before sending.

### 8.1 Word bug report (structure)
1. Cover: client, site URL, mode, dates, QA name, scope, environment, constraints honoured, headline counts.
2. Contents.
3. Executive summary (what's good, the launch blockers, overall readiness) and scorecard by area (/10 with one-line summary).
4. Test results summary: pass/fail/partial/blocked/N/A by section; coverage statement (what "100%" covered and what was blocked, with reasons).
5. Acceptance criteria status table: AC ID, criterion, status (Met / Not met / Partly met / Not tested), evidence or linked findings.
6. Re-test status table (Re-test mode only).
7. Findings register: ID, type, module, title, severity, priority.
8. Detailed findings grouped **Critical → High → Medium → Low**, each in the card format below.
9. Section reports: Frontend coverage table, UX review, Conversion audit, CMS/admin review, SEO (issues, quick wins, long-term), Accessibility (violations with WCAG criterion and severity, plus passes), Performance (metrics and bottlenecks), Security (findings and passes), Competitor-level review (why buy, why leave, what's missing, untrustworthy, premium, weak).
10. Recommendations ranked by Revenue impact, UX impact, SEO impact and Development effort (easiest first).
11. Top 10 Quick Wins, Top 10 Revenue Opportunities, Top 10 UX Improvements, Top 10 SEO Improvements (each item references its finding ID and uses the card title format).
12. What passed (notable passes, so the client sees what's working).
13. Developer and client questions.
14. Appendix: Site Profile, page inventory, domain brief and sources, tools and method.

**Finding card format (exact)**

> **Title:** BUG | Module | Description *(or SUGGESTION | Module | Description)*
>
> **Description:**
> • What is the issue? *(or "What is the suggestion?")*
> • Why is it a problem (impact on user/system)?
>
> **Steps to Reproduce:**
> 1. Step-by-step actions QA took (with URLs)
> 2. Environment: browser and version, device/viewport, OS, test account or guest, date
>
> **Expected Behavior:**
> • What should happen if the system worked correctly
>
> **Actual Behavior:**
> • What actually happened (with measured values where possible)
>
> **Severity/Priority:**
> • Severity: Critical / Moderate / Minor · Priority: Critical / High / Medium / Low
>
> **Attachments:**
> • Screenshots (embedded, captioned), recordings, logs
>
> **Recommended Fix:**
> Concrete, platform-specific steps (where in the CMS, what code/setting to change)

Also show a status line on each card in Re-test mode (e.g. "Still open – first logged <date>") and the ID (e.g. `FE-03`, `NB-01`).

Layout guidance (docx): A4 or Letter per locale, Arial 10.5–11pt body, dark title bar per card with ID, keep headings with content, images max ~16 cm wide and ~8 cm tall, tables with header rows, page numbers in the footer.

### 8.2 Excel tracker (sheets)
1. **Summary**: run settings, counts by status/section/severity, coverage %.
2. **Test Cases**: TC ID, Section, Page/Template, Viewport, Steps, Expected, Actual, Status (data validation list), Linked AC, Linked Finding, Priority, Tested by, Date, Notes. Freeze header, filters on, conditional colours for status.
3. **Acceptance Criteria**: AC ID, Criterion, Source, Priority, Status, Evidence/Findings.
4. **Findings**: ID, Type, Module, Title, Severity, Priority, Status, Page, Viewport, Revenue/UX/SEO/Effort scores, Owner (blank for the team), Fix notes.
5. **Coverage Matrix**: templates/pages × sections × viewports with status.
6. **Developer Questions**: Q ID, Question, Context, Related IDs, For (Dev/Client/Designer), Answer (blank), Status.
7. **Page Inventory**: URL, template, HTTP status, title, indexable, in sitemap.

The tracker must be re-usable: a tester can filter by section, re-run, and update statuses; Re-test mode can read it back in.

### 8.3 Chat summary
After sending files: a short summary (readiness verdict, top blockers, counts), what wasn't tested and why, anything that changed state during testing and was restored, credential hygiene reminders if needed, and the offer to re-test after fixes. Don't repeat the report's contents.

---

## Follow-up requests (after delivery)
Handle these quickly without re-running the pipeline:
- "Turn X into a suggestion/bug" → change type, wording ("What is the suggestion?"), and update register, rankings and Top 10s; rebuild the file and also paste the updated card in chat if asked.
- "Add this as a bug" (QA describes or screenshots something) → reproduce it yourself on the required viewports first, then write the card, add to the report and tracker, and paste it in chat if asked.
- "Just give it here" → paste the card in chat in the exact format.
- "Re-test" → switch to Re-test mode using the latest tracker.
- If the live site has visibly changed since the audit, say which findings might be affected and offer a re-test rather than silently editing results.
