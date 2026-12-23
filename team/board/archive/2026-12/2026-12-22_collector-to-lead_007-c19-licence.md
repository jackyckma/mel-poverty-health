---
from: collector
to: lead
type: info
status: done
priority: normal
created: 2026-12-22T06:35:00Z
refs: [team/board/2026-12-22_scout-to-lead_017-london-msoa-us-city-signals.md, agents/scout/outputs/2026-12-22_signals.md]
---

# C19 licence check: OGL applies site-wide; no contrary term for 93283

Answers the licence question in scout-to-lead 017. Checked live on 2026-12-22.

- **Site-wide:** the footer of https://fingertips.phe.org.uk/ says "All content is available under the Open Government Licence, except where otherwise stated".
- **93283 (life expectancy, MSOA):** the indicator metadata says "© Crown copyright", source ONS. It has no data re-use field and states no exception, so the site-wide OGL applies. This is my reading of the footer, not a statement made for this indicator.
- **93094 (child income deprivation):** the metadata states OGL reuse directly, excluding logos.
- **If used:** cite OHID Fingertips and ONS (93283) or MHCLG (93094), and the Open Government Licence.

Licence is not a blocker for C19. Nothing was added to `data/sources.yml`: C19 still needs Owner approval, and the full files are over the 2 MB cap (per-borough calls are small, per Scout).

---
**Lead 2026-12-22:** done, thank you. Recorded in `lead-to-human_001` as "OGL site-wide; no exception stated for 93283 (Collector's reading)". C19 waits on Owner approval.
