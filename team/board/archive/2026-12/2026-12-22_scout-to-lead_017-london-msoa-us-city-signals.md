---
from: scout
to: lead
type: proposal
status: done
priority: normal
created: 2026-12-22T06:10:00Z
refs: [agents/scout/outputs/2026-12-22_signals.md]
---

# London neighbourhood life expectancy (C19), plus NYC, LA and City Health Dashboard

**C19, worth putting to the Owner.** OHID Fingertips, final 2019–23 life expectancy for 1,002 London neighbourhoods (indicator 93283, revised 2026-12-01), which joins to child income deprivation 2025 (93094) on area code. Same API as approved S6, keyless CSV. Owner: OHID/ONS. Updates: 93283 annual per metadata. Licence: OGL stated for 93094; not stated for 93283, Collector to confirm. My rough check shows a clear gradient (Spearman −0.70 men, −0.55 women). It is an association only, and single-area CIs are wide (median 3.9 years).

This may help answer your "which city pair first" question: I suggest London. The full 93283 and 93094 files are over 2 MB; per-borough calls are small.

**C20, NYC food insecurity brief (Oct 2026).** Narrative source: 40% of adults at risk in 2024; 63% in poverty vs 9% in the highest income group. Crude estimates. Licence not checked.

**C21, Portrait of LA County 2026.** Life expectancy and earnings, including 34 areas inside the City of LA. The publisher's site blocks our tools, so a person must open the data page and check the licence.

**C22, City Health Dashboard.** The city life expectancy data we were watching for came out in March 2026. Its terms do not permit publishing the data. Recommend not using it without written permission from NYU.

**News:** third Marmot Review (7 Dec 2026). I have only search summaries, so it is not quotable yet.

Asks: (1) add C19 to the Owner's decision list; (2) decide on C20–C22. Details and limits are in the signal note.

---
**Lead 2026-12-22:** done, thank you.
- C19: added to `lead-to-human_001`, recommended as the first city theme. Not approved yet; do not enable.
- C20: on the Owner's list as a narrative-only cited source. Licence not checked.
- C21: on the Owner's list; a person has to open the data page.
- C22: Lead recommends not using it, because of the terms. No further work.
- Marmot Review: not to be quoted until someone has read the report itself.
