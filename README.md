# Breakpoint Finder

An independent reference and teaching tool for EUCAST antimicrobial susceptibility interpretation. Pick an organism and an antimicrobial, enter an MIC, and the page shows:

- **S, I or R** against every EUCAST clinical breakpoint row that applies, including site-specific rows (meningitis, UTI, oral/IV) and EUCAST's footnotes
- **Expected resistant phenotypes** (intrinsic resistance)
- **Area of technical uncertainty (ATU)** warnings
- **ECOFF** (epidemiological cut-off): wild type or non-wild type
- **Bracketed breakpoints** handled as EUCAST advises: above the value report R; avoid reporting S or I
- Results that differ by indication (e.g. meningitis vs other) shown side by side
- **The dosages EUCAST breakpoints assume** (standard, high, uncomplicated UTI, special situations)
- **EUCAST expert and inference rules** for that organism and agent, shown for information and not applied
- Gram stain, shape and oxygen tolerance of the organism

**Not validated for clinical use.** Always cross-check results against the current EUCAST breakpoint tables (https://eucast.org/clinical_breakpoints/) and your laboratory's report. This tool is not produced or endorsed by EUCAST. The dosing table is not dosing guidance: EUCAST states it "should not be used as a guidance for dosing in clinical practice".

## Sources and how they were checked

| Content | Source | Checked against EUCAST? |
|---|---|---|
| Clinical MIC breakpoints (bacteria) | EUCAST Clinical Breakpoint Tables v16.1, via the AMR package for R (v3.1.0.9038, GPL-2.0) | Yes: 1,362 general rows all matched the v16.1 spreadsheet; 71 of 76 species-specific rows matched, 5 (penicillin V and isoxazolyl penicillins for streptococci groups A, C, G) not machine-checked |
| Clinical MIC breakpoints (fungi) | EUCAST Antifungal Clinical Breakpoint Table v12.1, via the AMR package | Yes: 115 cells all matched |
| "No breakpoint" indications (IE, Note, -, brackets) | 11 added from the v16.1 spreadsheet | Taken directly |
| ATU, dosages | EUCAST v16.1 spreadsheet | Taken directly (7/7 ATU, 92/92 dosage rows) |
| Expected resistant phenotypes | EUCAST v1.2, via the AMR package | Yes: Tables 1 to 4 checked against the EUCAST PDF; 5 corrections made |
| ECOFFs | EUCAST MIC distributions (2026), via the AMR package | Not yet |
| Expert and inference rules | EUCAST Expert Rules v3.3 and v16 breakpoint table notes, as encoded in the AMR package | Not yet |
| Gram stain, shape, oxygen tolerance | AMR package taxonomy (not EUCAST) | n/a |

Not included: disk diffusion; automatic application of expert rules; PK/PD breakpoints (EUCAST: "these values should never be used when clinical breakpoints are lacking").

An independent review (a separate check of species-specific rows, indications, footnotes, ATU, dosing and logic) found and led to fixes for: PK/PD fallback (removed), bracketed breakpoints, an E. faecalis indication row, K. aerogenes exclusions, per-indication display, "≥" values, one ATU and one footnote.

S: MIC at or below the S breakpoint. I (susceptible, increased exposure): between. R: MIC above the R breakpoint.

## Known-answer test

500 randomly generated organism/agent/MIC cases (including MICs exactly on breakpoints and off-scale values such as "<=0.25" and ">0.03") were given expected answers computed directly from the EUCAST v16.1 spreadsheet by a separate script, then run through the page: 471 matched exactly and 29 were correctly overridden to R as EUCAST expected resistant phenotypes; 0 mismatches.

## Files

`index.html` is the whole app. It loads `bp.json` (breakpoint rows), `orgs.json` (organisms, taxonomy and the breakpoint groups that apply to each), `meta.json` (agent names, footnotes, expected resistant phenotypes) and `ext.json` (ECOFFs, dosages, rules). No build step; GitHub Pages serves the folder as is. An empty `.nojekyll` file stops GitHub processing the README as the home page.
