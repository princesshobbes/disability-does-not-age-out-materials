# Search record, December 22, 2026

This is the record of the second search behind the evidence map. The map held 2,874 records before it and holds 3,125 after it. The umbrella review was not changed: it still covers 276 reviews.

## Where the search ran

| Source | Used for | Queries |
|---|---|---|
| Consensus | Studies and reviews in the first round (25 queries); reviews in the second (48) | 73 |
| OpenAlex | Reviews and single studies, by title and abstract | 52 |
| Europe PMC | Reviews and single studies, by title and abstract, preprints included | 27 |
| Wiley Scholar Gateway | Topic searches of article text | 11 |
| Scite, PubMed, SciSpace, alphaXiv | Extra searches, mostly on the cells that held no study | wording not saved |

`queries.csv` holds the 163 queries whose wording was saved, exactly as sent, with the number of records returned where it was kept. The wording of the Scite, PubMed, SciSpace, and alphaXiv searches was not saved.

## Years covered

Consensus, Scite, PubMed, Wiley, SciSpace, and alphaXiv were searched without a date limit. In OpenAlex and Europe PMC, the queries for reviews covered all years. The queries for single studies covered all years for the condition groups the map covered thinly (speech and language, learning disabilities, physical disability, chronic illness and pain, Deaf and hard of hearing, brain injury, blind and low vision, bipolar, OCD, dementia, neurological conditions, intellectual disability, and in OpenAlex also psychosis and PTSD). For the best studied conditions (depression, anxiety, eating disorders and body image, suicidality, ADHD, autism, substance use, gambling), they took only records dated or added since the middle of October 2026.

## Why there was a second round

The first round's review search had left out the words "mental health" and "gambling" and some plural condition names, and an automatic filter had dropped some titles unread. The second round searched Consensus, OpenAlex, and Europe PMC again for reviews with the missing words, and the dropped titles that name both a tracked condition and an online exposure were read.

## What came back and what was kept

| Step | Records |
|---|---|
| Gathered, after merging repeats by DOI or title | about 42,000 |
| Kept as candidates | 6,433 |
| Picked for charting (New studies, short list) | 286 |
| Added to the map (Evidence rows 2,876 to 3,126) | 251 |
| Look eligible on the title, not charted (New studies, long list) | 4,025 |
| Unclear on the title (New studies, long list) | 1,761 |
| Set aside with a reason (New studies, set aside) | 361 |

Most of the records that are not on any list were removed by keyword, because the title did not name both a tracked condition and an online exposure or named a treatment or a detection method. They were not read one by one.

The 4,025 are 636 systematic, scoping, and umbrella reviews and meta-analyses, 477 other reviews, and 2,912 single studies.

## How the 286 were charted

They were charted from their abstracts in the way of the October records: design, sample size, population, age group, conditions as the paper names them, platforms, direction, and finding, with condition and harm groups from the map's own lists. They were picked for cells with few or no studies and for subjects the first searches reached thinly (AI chatbots, scams, privacy, surveillance, accessibility). Of these, 35 were left off the map:

- 15: no readable abstract
- 8: theses
- 2: uploads without peer review
- 2: preprints whose authors have no indexed journal papers
- 2: only part of the abstract is public
- 1: about game content, with a weak online element
- 1: a student report
- 1: student work in a university archive
- 1: about veterans, which is not a tracked condition
- 1: about harm from hospital systems failing in cyberattacks, not from what happened to the data
- 1: about gambling of any kind, not only online

## Why 361 were set aside

- 195: A plan or registration, not finished research
- 36: Read and dropped, with the reason on the sheet
- 36: Repeat of another record found in the search
- 34: About pornography, which the map does not track
- 24: Already in the map, as the same paper or an earlier version of it
- 18: Not a study
- 14: Preprint whose only author has no indexed journal papers (the rule used in October)
- 1: A data or software deposit
- 1: Partly retracted in December 2022, according to Retraction Watch
- 1: Retracted March 31, 2026: the journal found six citations that do not exist
- 1: Simulated participants, not real people

## How far to trust the title judgments

The abstracts of 226 records marked as likely fits, drawn at random in three batches, were read against the screening rules by one reader (Claude). 186 fit, 29 were unclear, and 11 did not fit.

## How complete it is

The last six Consensus searches (600 results) turned up two new systematic reviews that clearly fit, so the search for reviews is close to exhausted. The search for single studies on common topics is not; it was still turning up new ones when it was stopped. At least one OpenAlex query (blind and low vision, all years) reached the limit of 3,000 records set for one query, so some of its results were not fetched.

## What has not been done

- The new reviews had not been screened when this record was written. All 668 (the 32 on the map and the 636 on the long list) were screened on December 22 and 23, 2026; the decisions are in `logs/screening_december_2026/`. They are counted in the umbrella review from version 7 on.
- Of the 90 included reviews that were extracted from the abstract alone, 20 now have a full text. Their extraction has not been redone.
- Scite's check for editorial notices has not been run on the new records. Crossref and OpenAlex were used instead.
- Three questions of scope are open: tobacco and vaping content on social media; bias or ableism in AI models and hiring tools; and gambling or compulsive buying studied in general and not only online. Records on these are marked Unclear.

## Who did what

The searches ran at the direction of the map author, Travis Gilly, through his Consensus, Scite, and Wiley accounts and the public databases named above. Claude Opus 5.6 (Anthropic) wrote and ran the scripts, read the titles and abstracts, and charted the added records.
