# Credibility of generative AI in education
UWE Bristol — Social Media and Web Science (UFCFJJ-15-M).

## Aim and question
Identify and compare credibility-related lexical indicators in educational Reddit discussions. Which indicators are most prevalent in each community, and how does their prevalence differ?

## Objectives
1. Identify credibility-related keywords from academic literature.
2. Analyse Reddit posts using computational text analysis.
3. Compare keyword prevalence between the two communities.
4. Test whether the differences are statistically significant.

Refined after exploratory analysis and tutor feedback.

## Reproduce the analysis
Open `notebooks/Revised_Credibility_Analysis.ipynb` in Google Colab, upload the authorised original `Data 2.csv` to the session, and select Runtime > Run all. See `data/README.md` for the source and checksum. Package versions are listed in `requirements.txt` (local rerun environment). Outputs are written to `phase3_aggregate/` in the runtime.

## Findings
976 eligible posts; 157 matched at least one indicator (16.09%). Source indicators lead in both communities (40/478 and 43/498). None of the five comparisons is significant after Holm correction. This is lexical screening, not a validated measure of trust. Independent validation is outstanding.

## Repository map
- `notebooks/`: final analysis
- `literature/`: candidate framework and working references
- `methodology/`: analytical procedure
- `results/`, `figures/`: aggregate results and three charts
- `poster/`: latest poster (contains student details; keep repository private)
- `presentation/`: speaking guide
- `archive/`: earlier exploratory stages, not final findings

Raw Reddit records, private pilot coding and copyrighted articles are not included. Obtain dataset through the original provider. Verify references, licence and institutional ethics requirements. The poster still shows the old repository URL; replace it with the new URL before submission. This package is intended for private academic review.
