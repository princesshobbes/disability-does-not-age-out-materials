# Disability Does Not Age Out: materials

These are the materials behind "Disability Does Not Age Out: An Umbrella Review and Evidence and Gap Map of Online Harms Across Disability and Mental Health Conditions" (Travis Gilly, Real Safety AI Foundation), version 7, December 23, 2026. The paper is at https://doi.org/10.68481/yzt5es.

Full texts of the mapped studies are not included, because most are under publishers' copyright. Every record carries its DOI or a link to its source.

## What changed in version 7 (December 23, 2026)

- The map holds 6,933 records, against 3,125 in version 6. All 5,786 candidates that the December search had left on the long list were followed up, and 4,475 of them were added. 72 of the 432 condition and harm pairs hold no study, against 93.
- Every record, the older ones included, was charted again under one set of written rules by two groups of agents that could not see each other's charts. 667 records of version 6 do not meet those rules and came off the map. They are in the ledger with the reason, along with 129 new records left out for their subject.
- Two more sets of reviews went through the blind screening: 481 whose titles had left it open whether they fit (279 included), and 104 that turned up during the charting (90 included). The author settled the 13 on which the screeners still split.
- The umbrella review covers 1,183 reviews, against 276. 952 were read in full. It holds 1,963 findings from 561 reviews.
- Of the 952 reviews read in full, 758 rate critically low, 169 low, 22 moderate and 3 high on AMSTAR 2.
- The main associations hold. Statements in version 6 that no longer do: that 24 of 26 meta-analyses found the association unchanged or stronger in older samples (it is now 59 of 74, and 15 found it stronger in younger ones), and that psychosis has no pooled estimate (two reviews now have one). Version 6 had also missed seven tests of age and read two wrong (Liu et al., 2022; Molero et al., 2022).
- Pooled figures were tested against their own articles. 33 that contradict the article they come from stay in the data and are left out of the paper's counts, ranges and tables.
- 4,244 records have a full text in the map's word index, and 83 more were read through Wiley.
- Updated in the night of December 23 to 24, 2026, after version 7 was first put here: 43 more reviews were read in full, from free copies found through Google Scholar. The numbers above include them. The most visible changes: OCD now has usable pooled estimates, from two reviews; one test of age (Tokunaga, 2017) now counts as stronger in adults than in minors; and problematic use has the larger estimate in 19 of the 20 meta-analyses that measured it next to the amount of use.

## What changed in version 6 (December 23, 2026)

- The 668 reviews found in December were screened in the same two-screener blind review as the first ones: 44 were removed before screening, 624 were screened, and 566 were included, 55 excluded and three taken out. Agreement was 150 of 151 for meta-analyses (kappa 0.956) and 469 of 473 for systematic reviews (kappa 0.924).
- Screening rules version 1.3 adds three clarifications. It changes no rule and no October decision.
- On the map, 29 of the 32 December reviews passed and three were excluded. The other 537 that passed were charted for version 7.
- The findings of the umbrella review did not change. The December reviews were extracted for version 7.

## What changed in version 5 (December 22, 2026)

- 251 studies were added to the map, which then held 3,125 records. Of the 121 condition and harm pairs that had held no study, 28 gained at least one and 93 stayed empty.
- 210 more full texts were found, so 2,170 of the first 2,874 records have one.
- Every DOI was checked for retractions and corrections. None is marked retracted; 36 have a published correction, and each now carries a flag.
- The December search found 668 more reviews that look eligible (32 on the map, 636 on the long list). They were screened for version 6.

Version 4 of the paper (December 2026) corrected how two meta-analyses are counted among the tests of age. It changed no file here.

## How to cite

The paper:

Gilly, T. (2026). *Disability does not age out: An umbrella review and evidence and gap map of online harms across disability and mental health conditions* (Version 7) [Working paper]. Real Safety AI Foundation. https://doi.org/10.68481/yzt5es

These materials:

Gilly, T. (2026). *Materials for "Disability Does Not Age Out"* (Version 7) [Data set]. Real Safety AI Foundation. https://github.com/princesshobbes/disability-does-not-age-out-materials

## Contents

- `data/Online_Harms_Disability_Evidence_Ledger.xlsx`: the evidence ledger of 6,933 records. It holds the condition and harm groups, key findings, flags, the companion shortlist, the records left out with the reason, every change to an older record, review overlap, the screening sheets, the tests of age, the comparison of two measures inside single meta-analyses, the check of the pooled figures, the full text status of every record, and the lists from the December 2026 search. The Read me tab gives the history of every change.
- `data/Umbrella_Review_Extraction_Appendix.xlsx`: the settled extraction of the 1,183 included reviews. It holds 1,963 findings, each with a locator and a short verbatim quote, along with AMSTAR 2 item ratings, the settling record, and the findings set aside with reasons.
- `data/evidence_map_data.json`: the data behind the interactive evidence map. `rows` holds the records on the map and `left` the 796 that are off it, with the reason as the last field. In each row, the age field is 0 for minors, 1 for adults, 2 for both, 3 where no age is given and 4 where no people were studied; the screening field is 1 for a review that passed and 2 for one that was excluded; the full text field is 1 for a text in the word index and 2 for one read through Wiley and not indexed; and the last field marks the records added in December 2026 (in `left` it is the one before the reason).
- `protocols/`: the rules each group of agents worked from.
  - Screening: version 1.2 for the October reviews, version 1.3 for the December ones.
  - Charting: `charting_rules_v1_2.md`, and `age_group_rules_v1_0.md` for the records whose abstract gives no age.
  - Extraction: version 1.1 for the October reviews, version 1.2 for the December ones, with `settling_rules_v1_0.md` and `settling_precedents_october.md` for the differences.
  - Checks: `tests_of_age_rules_v1_0.md`, `two_measures_rules_v1_0.md` and `pooled_figure_check_v1_0.md`.
- `logs/screening/`: each screener's decision on every meta-analysis and systematic review screened in October, plus the resolutions of disagreements.
- `logs/screening_december_2026/`: the same for the December reviews. The first set (668 reviews) is in the folder itself; `second_set/` holds the 481 and `third_set/` the 104. Each has both screeners' decisions, the final decision on each review with the reason where it was settled, and the full text check. The first two sets also list the records removed before screening.
- `logs/charting_december_2026/`: both readers' charts and the final one for the 3,125 records of version 6 and 4,960 new ones, side by side (six of the older ones had no abstract to chart); the later readings of the hard cases under rules 1.1 and 1.2; and both readers' age groups for 2,661 records. One review (M237) was charted by one reader and is only in the ledger.
- `logs/extraction/`: each extractor's blind extraction of the October reviews before settling, plus the settling record and the findings set aside.
- `logs/extraction_december_2026/`: the same for 933 reviews, the 907 added in December and 26 of the first 276 that were read again in full. `findings_settled.json` gives what happened to each of the 1,719 findings and why.
- `logs/checks_december_2026/`: both readers' answers on the tests of age and on the two measures, and the check of 786 pooled figures.
- `logs/version2_M184/`: the two blind screening decisions and the two blind extractions for the meta-analysis added in version 2 (Iregbu et al., 2026).
- `logs/december_2026_search/`: the record of the December 22, 2026 search, with the 163 queries whose wording was saved.
- `checks/`: the November 1, 2026 link check of every DOI and link then on the map, and the December 22, 2026 check of every DOI for retractions and corrections.

## Who did what

Travis Gilly designed and approved the methodology, the scope, the rule sets and the guidelines; designed the searches and ran them through his paid Consensus and Scite accounts and the other sources named in the paper; settled every screening and extraction disagreement in October and November; and decided the 37 extraction items the rules did not settle in October, approving each decision and the reason logged with it. For version 7 he decided the points the rules left open on December 23, 2026: the last 13 reviews the screeners split on, 27 findings, the lower of two quality ratings where they differ, which subjects stay on the map, and what happens to older records that fail its test, to three reviews that name only an AI system as author, and to figures that contradict their own article.

Claude Opus 5.5 (Anthropic) did three things:
- wrote and ran the code;
- charted the records from their abstracts under the rules;
- ran the screening and extraction agents, in a multi-agent blind review where separate agents received only the rules, the records and the instruction.

The December 22, 2026 search ran at the author's direction through his Consensus, Scite and Wiley accounts and public databases. Claude Opus 5.6 (Anthropic) wrote and ran the scripts, read the titles and abstracts, charted the added records, and ran the agents that screened the December reviews, two groups that worked separately with only the rules, the records and the instruction. The author settled 13 of those records. For version 7, Claude Opus 5.6 wrote the charting and age rules on the model of his screening rules, and the instructions for the three checks. Separate groups of its agents charted every record, screened the two further sets, extracted 933 reviews, settled differences under the written rules, and ran the three checks. All agents in one round are the same model, so agreement between them is not agreement between people.

Correction (November 2, 2026): earlier versions of this README, the extraction appendix, and the paper credited Claude with the searches and with the 37 extraction decisions. Both were the author's.

## License

These materials are released under the Creative Commons Attribution 4.0 International License (CC BY 4.0); the full text is in `LICENSE`. You may share and adapt them for any purpose, including commercially, if you give credit to Travis Gilly, Real Safety AI Foundation, link to the license, and say what you changed.

The license covers the author's own work in these files: the coding, charting, extraction records, ratings, rules, logs and checks. It does not cover the bibliographic details of the mapped studies or the short verbatim quotes from them (25 words or fewer in the extraction, about 40 at most in the checks) that show where each figure sits; those remain with their authors and publishers.
