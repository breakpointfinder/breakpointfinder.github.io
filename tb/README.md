# TB Mutation Finder

An independent reference and teaching tool for looking up the WHO catalogue of mutations in *Mycobacterium tuberculosis* complex. Enter a gene and mutation, optionally pick a drug, and the page shows the final WHO confidence grading, which additional grading rule produced it, and the supporting evidence.

**Not validated for clinical use.** WHO states that the graded mutation list must be used together with the additional grading rules and other interpretation criteria, as part of a quality-assured sequencing analysis framework. This page reads one mutation at a time and cannot see the rest of the genome, so it does not replace a validated pipeline such as TB Profiler. Always cross-check against the catalogue itself and your laboratory's report. This tool is not produced or endorsed by WHO.

## Data

Catalogue of mutations in *Mycobacterium tuberculosis* complex and their association with drug resistance, third edition. Geneva: World Health Organization; 2026.

- `cat.json` is built from Web Annex B, sheet `Graded_Mutation_List`: 64,710 graded mutations across 17 drugs.
- `ungraded.json` is built from the same workbook, sheet `Ungraded_Mutation_List`: 43,901 mutations seen in the dataset but not graded.
- Grading rules and their wording come from Web Annex A (methods).

Licence: the WHO catalogue is published under CC BY-NC-SA 3.0 IGO. This repository reuses it on those terms.

### Which figures are shown

Web Annex B reports statistics for two datasets, ALL and WHO. Following the convention WHO uses in its own simplified list (Web Annex C), this tool shows the WHO figures where the initial confidence grading was supported by the WHO dataset alone, and the ALL figures otherwise. The page states which was used.

Each mutation shows the **final** confidence grading, not the initial one. The difference matters: the additional grading rules move 17,280 silent mutations from Group 3 to Group 4, and 1,252 mutations into Group 2.

| Grade | Mutations (final) |
|---|---|
| 1) Associated with resistance | 279 |
| 2) Associated with resistance, interim | 1,718 |
| 3) Uncertain significance | 44,909 |
| 4) Not associated, interim | 17,323 |
| 5) Not associated with resistance | 481 |

## Rules applied to unlisted mutations

If a mutation is not in the graded list, the page applies the additional grading rules from Web Annex A and says so plainly, naming the rule:

- **RRDR**: any non-silent mutation in *rpoB* codons 426 to 452 is Group 2 for rifampicin.
- **LoF**: loss-of-function mutations in *ethA*, *gid*, *katG*, *pncA*, *Rv0678*, *pepQ*, *ddn*, *fbiA*, *fbiB*, *fbiC*, *fgd1*, *Rv2983* and *tlyA* are Group 2 for the relevant drug. Only frameshifts, premature stop codons, start-codon loss and whole-gene deletion count. In-frame deletions and insertions do not, and the page says so rather than grading them. For a deletion written in nucleotide notation it says it cannot tell whether the change is in frame.
- **Silent**: Group 3 synonymous mutations not classified as neutral are Group 4.

It also notes the bilateral cross-resistance rules (bedaquiline and clofazimine, delamanid and pretomanid, isoniazid and ethionamide, levofloxacin and moxifloxacin).

A mutation found in neither list is reported as absent from the catalogue, which is not the same as being neutral.

## Modes

**One mutation.** Type a gene and mutation, optionally pick a drug. Suggestions appear as you type, ordered by how many isolates carry each mutation. Typing a gene name alone browses that gene: a count by confidence group, then its resistance-associated mutations.

**Paste a report.** Paste free text and every mutation named in it is graded, then triaged into sections: associated with resistance, uncertain but assessed on real data (ranked by how close each came to Group 1), uncertain and under-studied, uncertain and unclassifiable, and not in the catalogue. Mutations not associated with resistance are collapsed out of the way. This addresses the documented problem that a sequencing pipeline can return around 29 unclassified variants per isolate. Ranking reflects closeness to WHO's statistical thresholds, not likelihood of causing resistance, and the page says so. The page cannot tell a detected mutation from one the report lists as not detected, so it grades everything it finds and says so.

## Reading an uncertain result

Group 3 holds 44,909 of the 64,710 graded mutations, and it covers three very different situations. The page separates them:

- **Never seen alone** (24,296 mutations). No isolate carried the mutation without another graded mutation for the same drug, so no phenotype can be attributed to it. It cannot be classified at all, whatever the raw counts.
- **Seen alone fewer than five times** (18,467). Under-studied rather than assessed and rejected, since Group 1 requires at least five.
- **Assessed on five or more** (2,146). Genuinely evaluated and still uncertain.

For the last two the page shows which of WHO's five Group 1 criteria the mutation met and which it failed, with the actual value beside each. Across the whole catalogue only 31 Group 3 mutations met four of the five. Where three or more are met the page says the mutation came close to the threshold and that this is not evidence it causes resistance.

Mutations that changed grade between the second and third editions are tagged as moved up, moved down or new this edition.

## Catalogue performance by drug

Each result shows how well the whole catalogue performs for that drug, taken from the full catalogue statistics in Web Annex B (Groups 1 and 2 as resistant, 75% allele frequency, all lineages). This matters because sensitivity ranges from 17.5% for clofazimine to 92.2% for rifampicin. Where sensitivity is below 80% the page warns that an absence of graded mutations is weak evidence of susceptibility, and below 50% it says so more strongly.

## Input formats

Three-letter and one-letter forms both work, as do nucleotide and codon-only searches:

```
rpoB Ser450Leu
rpoB S450L
rrs n.1401A>G
katG 315
Rv0678 LoF
```

## Verification

Values were checked against the source workbook for *rpoB* Ser450Leu, *rpoB* Ile491Phe, *rpoB* Leu430Pro, *katG* Ser315Thr, *gyrA* Asp94Gly and *Rv0678* LoF. The three borderline *rpoB* mutations correctly carry the Borderline evidence annotation, and *pncA* frameshifts correctly trigger the LoF rule while *pncA* in-frame deletions correctly do not. Tested in light and dark mode at desktop and phone width.

Not included: variant calling from sequence data, genomic context, lineage breakdowns, MIC data, and the per-drug performance statistics in Web Annex B.

## Files

`index.html` is the whole app. `cat.json`, `perf.json` and `ungraded.json` are loaded by it; `ungraded.json` only when a mutation is not found in the graded list. No build step; GitHub Pages serves the folder as is.

To rebuild the data from a new edition of the catalogue, re-run the extraction against the new Web Annex B workbook, keeping the column layout in mind: the WHO block carries five extra columns (`setA` to `setE`) before `PPVc_SOLO` that the ALL block does not.
