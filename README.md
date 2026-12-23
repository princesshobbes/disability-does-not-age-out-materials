# Disability Does Not Age Out: materials

These are the materials behind "Disability Does Not Age Out: An Umbrella Review and Evidence and Gap Map of Online Harms Across Disability and Mental Health Conditions" (Travis Gilly, Real Safety AI Foundation), version 5, December 22, 2026. The paper is at https://doi.org/10.68481/yzt5es.

Full texts of the mapped studies are not included, because most are under publishers' copyright. Every record carries its DOI or a link to its source.

## What changed in version 5 (December 22, 2026)

- 251 studies were added to the map, which now holds 3,125 records. Of the 121 condition and harm pairs that held no study, 28 now hold at least one and 93 are still empty.
- 210 more full texts were found, so 2,170 of the first 2,874 records have one.
- Every DOI was checked for retractions and corrections. None is marked retracted; 36 have a published correction, and each now carries a flag.
- The findings of the umbrella review are unchanged. It covers the 276 reviews that passed screening by November 1, 2026. The December search found 668 more reviews that look eligible (32 on the map, 636 on the long list), and none of them has been screened.

Version 4 of the paper (December 2026) corrected how two meta-analyses are counted among the tests of age. It changed no file here.

## How to cite

The paper:

Gilly, T. (2026). *Disability does not age out: An umbrella review and evidence and gap map of online harms across disability and mental health conditions* (Version 5) [Working paper]. Real Safety AI Foundation. https://doi.org/10.68481/yzt5es

These materials:

Gilly, T. (2026). *Materials for "Disability Does Not Age Out"* (Version 5) [Data set]. Real Safety AI Foundation. https://github.com/princesshobbes/disability-does-not-age-out-materials

## Contents

- `data/Online_Harms_Disability_Evidence_Ledger.xlsx`: the evidence ledger of 3,125 records. It holds the condition and harm groups, key findings, flags, the companion shortlist, review overlap, both screening sheets, the full text status of every record, and the lists from the December 2026 search (short list, long list, and records set aside). The Read me tab gives the history of every change.
- `data/Umbrella_Review_Extraction_Appendix.xlsx`: the settled extraction of the 276 included reviews. It holds 708 findings, each with a locator and a verbatim quote of 25 words or fewer, along with AMSTAR 2 item ratings, the settling record, and the findings set aside with reasons.
- `data/evidence_map_data.json`: the data behind the interactive evidence map. Version 5 adds three codes to each row of the list: 3 in the screening field (a review that has not been screened), 2 in the full text field (read through Wiley, not in the word index), and a last field that marks the records added on December 22, 2026.
- `protocols/`: the screening rules (version 1.2) and the extraction rules (version 1.1).
- `logs/screening/`: each screener's decision on every meta-analysis and systematic review, plus the resolutions of disagreements.
- `logs/extraction/`: each extractor's blind extraction of every review before settling, plus the settling record and the findings set aside.
- `logs/version2_M184/`: the two blind screening decisions and the two blind extractions for the meta-analysis added in version 2 (Iregbu et al., 2026).
- `logs/december_2026_search/`: the record of the December 22, 2026 search, with the 163 queries whose wording was saved.
- `checks/`: the November 1, 2026 link check of every DOI and link then on the map, and the December 22, 2026 check of every DOI for retractions and corrections.

## Who did what

Travis Gilly designed and approved the methodology, the scope, the rule sets and the guidelines; designed the searches and ran them through his paid Consensus and Scite accounts and the other sources named in the paper; settled every screening and extraction disagreement; and decided the 37 extraction items the rules did not settle, approving each decision and the reason logged with it.

Claude Opus 5.5 (Anthropic) did three things:
- wrote and ran the code;
- charted the records from their abstracts under the rules;
- ran the screening and extraction agents, in a multi-agent blind review where separate agents received only the rules, the records and the instruction.

The December 22, 2026 search ran at the author's direction through his Consensus, Scite and Wiley accounts and public databases. Claude Opus 5.6 (Anthropic) wrote and ran the scripts, read the titles and abstracts, and charted the added records. No new record has been through the blind screening.

Correction (November 2, 2026): earlier versions of this README, the extraction appendix, and the paper credited Claude with the searches and with the 37 extraction decisions. Both were the author's.

## License

These materials are released under the Creative Commons Attribution 4.0 International License (CC BY 4.0); the full text is in `LICENSE`. You may share and adapt them for any purpose, including commercially, if you give credit to Travis Gilly, Real Safety AI Foundation, link to the license, and say what you changed.

The license covers the author's own work in these files: the coding, charting, extraction records, ratings, rules, logs and checks. It does not cover the bibliographic details of the mapped studies or the short verbatim quotes from them (25 words or fewer) that show where each extracted figure sits; those remain with their authors and publishers.
