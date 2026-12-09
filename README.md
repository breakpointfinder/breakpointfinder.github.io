# Breakpoint Finder

An independent reference and teaching tool for looking up EUCAST clinical MIC breakpoints. Pick an organism and an antimicrobial, enter an MIC, and the page shows S, I or R against every EUCAST row that applies, with site-specific rows, footnotes and EUCAST expected resistant phenotypes.

**Not validated for clinical use.** Always cross-check results against the current EUCAST breakpoint tables (https://eucast.org/clinical_breakpoints/) and your laboratory's report. This tool is not produced or endorsed by EUCAST.

## Data

- EUCAST Clinical Breakpoint Tables v16.1 and Antifungal Clinical Breakpoint Table v12.1, as structured in the open-source AMR package for R (version 3.1.0.9038, GPL-2.0).
- EUCAST Expected Resistant Phenotypes v1.2 (same source).
- 11 indications where EUCAST gives IE, Note, "-" or bracketed values were added from the official v16.1 spreadsheet so they show as "no breakpoint".

Not included: EUCAST expert rules (inference between agents), dosing, disk diffusion, ECOFFs, PK/PD breakpoints.

## How the data was checked

Breakpoint values were compared with EUCAST's own spreadsheets (v16.1 bacteria, v12.1 antifungals):

- 1,362 general rows (one breakpoint per agent and table): all matched.
- 71 of 76 species-specific rows matched; 5 (penicillin V and isoxazolyl penicillins for streptococci groups A, C and G) were not machine-checked.
- 115 antifungal cells (yeasts and Aspergillus): all matched.

S: MIC at or below the S breakpoint. I (susceptible, increased exposure): between. R: MIC above the R breakpoint.

## Files

`index.html` is the whole app. `bp.json` (breakpoint rows), `orgs.json` (organisms and the breakpoint groups that apply to each) and `meta.json` (agent names, footnotes, expected resistant phenotypes) are loaded by it. No build step; GitHub Pages serves the folder as is.
