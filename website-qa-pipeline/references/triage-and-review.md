# Triage and review (Phases 6–7)

## Phase 6: Triage

1. **De-duplicate**: merge findings with the same root cause; list every place it appears (and every reporter in UAT mode).
2. **Root cause**: where several symptoms share a cause (e.g. a scroll container causing blank space and broken anchors), log one bug with the cause and link the symptoms.
3. **Classify**: BUG (something broken, wrong or non-compliant) vs SUGGESTION (works, but could be better). If the QA asks to switch one, update it everywhere (register, cards, rankings).
4. **Rate** each finding:
   - **Severity** – Critical: blocks purchase/conversion, legal or security exposure, wrong product or price, data loss. Moderate: degrades a key journey, misleading content, notable accessibility or SEO failure. Minor: cosmetic, copy, low-impact polish.
   - **Priority** – Critical (fix before launch), High (this sprint), Medium (next sprint), Low (backlog).
   - **Impact scores** (0–5): Revenue, UX, SEO; **Effort** (1 very low to 5 very high). Used for the rankings.
5. **Developer questions**: anything ambiguous, untestable or needing client confirmation (e.g. "Is the advertised certification claim true?", "Is the cart meant to sync across devices?"). Each with ID `Q-01`, context, why it matters, related finding/test case, who should answer (Dev / Client / Designer).

---

## Phase 7: Review gate

Before building files, show the QA:
- Counts: test cases by status, findings by severity/priority, ACs by status.
- The top 10 findings in one line each.
- The developer questions.
Ask: **"Anything to add, change, merge or reclassify (bug ↔ suggestion) before I build the report and tracker?"**
