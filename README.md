# Upworthy Headline A/B Test Analysis

A/B testing analysis of a large dataset from Upworthy on how headline wording affects click-through rate. I focused on two questions:

1. Do headlines with a question mark get a different click rate than headlines without one?
2. Do "curiosity-gap" phrases (like "Here's why" or "You won't believe") change click rate?

## Data

- Source: Upworthy exploratory archive of randomized headline tests (https://osf.io/jd64p/overview).
- 22,666 headline rows across 4,873 tests, created between 2013 and 2015.
- In each test, several headlines for the same story were shown to similar readers, and impressions and clicks were recorded.

## Method

- Compared headlines only within the same test, so each test is its own control.
- Click-through rate (CTR) = clicks / impressions. Kept headlines with at least 500 impressions.
- Flagged question headlines by a "?" in the text. Flagged curiosity-gap headlines by a fixed list of phrases I chose before looking at results.
- For each test with both flagged and unflagged headlines, I compared the pooled CTR of each group, then averaged across tests.
- Calculated 95% confidence intervals with a bootstrap that resamples whole tests.
- Excluded the weeks (201325–201401) around a period when Upworthy's randomization had known problems, and compared against the full data.
- Robustness check: repeated the analysis with minimum impressions from 100 to 5,000.

## Results

https://colab.research.google.com/drive/11I6Sxp8SjLS8AS7kO2HBOlr6m4m2vInF#scrollTo=G6h2W2vhe7sb&fullscreenOutput=true 

| Headline type | Tests compared | Change in CTR | 95% CI |
|---|---|---|---|
| Question mark | 892 | -12.4% | -14.9% to -9.9% |
| Curiosity-gap phrase | 172 | +4.9% | -2.2% to +12.3% |

- Question headlines got about 12% fewer clicks than other headlines in the same test. This held across every check.
- Curiosity-gap phrases showed no clear effect. The interval includes zero, and few tests contained these phrases.

## Limitations

- These are associations. Headline wording was not randomized, so question headlines may differ in tone or topic.
- The curiosity-gap flag is a keyword list, not a validated classifier. A few matches were false positives.
- The date-window exclusion was approximated using whole weeks.
- Each test counts equally, so the results describe a typical test, not total clicks.
- Data are from one site in 2013–2015 and may not apply to headlines today.

## Files

full analysis notebook: 
https://github.com/mcpemodmaker1/Upworthy-headline-analysis/blob/main/upworthy_headline_analysis.ipynb

results chart:  https://colab.research.google.com/drive/11I6Sxp8SjLS8AS7kO2HBOlr6m4m2vInF#scrollTo=G6h2W2vhe7sb&fullscreenOutput=true

https://colab.research.google.com/drive/11I6Sxp8SjLS8AS7kO2HBOlr6m4m2vInF#scrollTo=KRl9uo97TWX0&fullscreenOutput=true

## Notes

An AI assistant helped with some analysis code and planning. I reviewed and ran all analysis and checked the outputs.
