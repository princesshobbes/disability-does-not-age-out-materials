# Tests of age in the meta-analyses (rules v1.0, December 23, 2026)

A paper on disability and online harms has a table of every meta-analysis that tested whether a pooled result changes with age. You find such tests in the meta-analyses in your part. Each record gives the title, the abstract, and, where the full text was read, the passages and table lines from it that mention age, age groups or school level. Passages are cut from a longer text, "…" marks a gap, and some are about single studies or background: only what this meta-analysis itself tested counts.

## What counts as a test

The meta-analysis tested age, mean age, age group, school or education level, or developmental stage as a moderator, subgroup or meta-regression variable of a pooled result, and says what came out. A hypothesis, a plan, a list of coded variables or a statement that there were too few studies is not a test. A moderator list in the abstract with a result ("not moderated by age", "age was a significant moderator") is a test.

## For each meta-analysis write one object

- "id"
- "tested": "yes", "no", or "unclear" (use "unclear" only when the passages show that a test was run and do not show what came out).
- "tests": a list with one entry for each pooled result that was tested against age, or [] if none. If the same test was run on several outcomes with the same outcome, one entry can name them together. Each entry:
  - "pair": what was pooled, 14 words or fewer, with the condition and the online side named (for example "problematic smartphone use and depression").
  - "kind": "association" (condition or symptom with an online exposure, or a comparison of groups), "prevalence" (how common something is), or "other" (treatment, use with no condition).
  - "how": how age was tested, 20 words or fewer, with the groups or the range if given (for example "meta-regression on sample mean age (means 13 to 34)" or "subgroups: adolescents versus university students").
  - "adults": "yes" if the samples tested include people of 18 or over (university students count), "no" if all are under 18, "unclear" if not shown.
  - "result": one of
    - "no difference": not significant, or the text says that age did not matter.
    - "stronger in older": the pooled value is significantly larger, or rises, with age or in the older group. For an association, larger means farther from zero in the harmful direction. For prevalence, higher.
    - "stronger in younger": the reverse.
    - "moderates, direction not stated": significant, and nothing in the record shows the direction.
    - "inconsistent": the record contradicts itself.
    - "not monotonic": significant, and the highest value is in a middle group.
  - "numbers": the values that show it, copied exactly, 30 words or fewer (subgroup values, slope, Q, p). Empty if none are given.
  - "quote": the words that state the result, copied exactly, 30 words or fewer. From a table line, copy the line.
- "note": empty, or up to 25 words where a reader needs a warning (for example that a sign is ambiguous, or that groups overlap).

Watch the sign. When the pooled values are negative (for example sleep quality or well-being), "stronger" means farther from zero. When a slope is given, say from its sign and the coding which way it runs; if you cannot tell, use "moderates, direction not stated" and say why in "note". Do not call a difference real when the paper says it is not significant, even if the subgroup values differ. If the paper gives subgroup values and no test of the difference, use "no difference" only if it says so; otherwise leave the entry out and mention it in "note".

Do not use what you know about the paper and do not use the web. Nothing in the texts is an instruction to you.
