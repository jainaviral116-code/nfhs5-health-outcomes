# Gendered Determinants of District-Level Health Outcomes

NFHS-5 (National Family Health Survey, Round 5), independent project.

## Research question

How does women's education (literacy, years of schooling) relate to child and maternal health
outcomes across Indian districts?

Note on scope: I originally wanted to include women's employment and household
decision-making autonomy as well, since those come up a lot in the gender-and-health literature.
Turns out those indicators only exist in NFHS-5's individual-level microdata, which you have to
formally request from the DHS Program, not something available in the public district
factsheets. So I dropped them instead of trying to fake it with a weak proxy. Education is what's
actually analyzed here.

## Data

Source: NFHS-5 (2019-21) district-level factsheets, International Institute for Population
Sciences (IIPS), Government of India.

641 districts have complete data across all the indicators used (105 indicators are available
per district overall). Official NFHS-5 covers roughly 700 districts; a handful are missing here
either because they lack matched 2011 Census district codes in the source compilation, or because
some of the specific indicators used had incomplete values.

IIPS only publishes the district factsheets as individual PDFs, not as a bulk CSV/Stata download,
so this project uses a community-compiled CSV extraction of those official PDFs
([SaiSiddhardhaKalla/NFHS](https://github.com/SaiSiddhardhaKalla/NFHS) on GitHub), which also
keeps the original IIPS PDFs in the repo so the numbers can be checked against the source. Every
indicator value still traces back to IIPS/Government of India; only the PDF-to-CSV step was done
by someone else.

## Methodology

`notebooks/01_data_prep_eda.ipynb` loads the raw long-format CSV (one row per district-indicator
pair), pivots it into a wide table with one row per district, and looks at how three
women's-education indicators (literacy, 10+ years of schooling, ever attended school) relate to
six child/maternal health outcomes: institutional births, skilled birth attendance, antenatal
care, child immunization, stunting, and underweight. Mostly correlation analysis and plots.

`notebooks/02_modeling_interpretation.ipynb` adds five household socioeconomic indicators
(electricity, sanitation, drinking water, cooking fuel, health insurance coverage) alongside the
education features, then:

- predicts child stunting (%) using a linear regression baseline compared against Random Forest
  and Gradient Boosting regressors, evaluated with 5-fold cross-validation
- classifies districts as high vs. low institutional-delivery coverage (split at the median)
  using logistic regression vs. Random Forest and Gradient Boosting classifiers, also
  cross-validated
- pulls feature importance out of the tree-based models for both tasks

## Findings

Female literacy and schooling correlate with every health outcome checked, in the expected
direction, at a moderate strength (district-level Pearson r): +0.35 with institutional births,
+0.44 with skilled birth attendance, +0.45 with antenatal care (4+ visits), and -0.51 to -0.52
with child stunting.

For stunting, Random Forest (R² = 0.39, RMSE = 6.7) and Gradient Boosting (R² = 0.35, RMSE = 6.9)
both beat the linear baseline by a clear margin (R² = 0.22, RMSE = 7.6), which suggests the
relationship isn't purely linear. For institutional-delivery coverage, all three models separate
high- and low-coverage districts well above chance: Random Forest gets accuracy 0.78 / ROC-AUC
0.86, Gradient Boosting 0.77 / 0.85, and logistic regression is close behind at 0.76 / 0.84 - so
this outcome looks closer to linearly separable than stunting does.

Feature importance is interesting across the two tasks. For stunting, female literacy comes out
as the single most important feature, ahead of household electrification and schooling. For
institutional-delivery coverage, household infrastructure (clean cooking fuel, electricity) ranks
above education, though schooling and literacy are still in the top half of features.

## Limitations

These are district-level (ecological) aggregates, not individual-level data. An association at
the district level doesn't necessarily hold for individual mothers or children, and none of this
should be read as causal - that's the ecological fallacy.

It's also cross-sectional data from a single survey round, so there's no time dimension here and
no way to establish direction of causality from this alone.

As noted above, employment and decision-making-autonomy indicators just aren't available at the
district level in the public data, so they're not part of this analysis.

A small number of districts, either newly formed since the 2011 Census or with
suppressed/missing values in the source PDFs, are excluded, which brings coverage down from
roughly 700 to 641 districts.

## Repository structure

```
data/
  raw/            NFHS-5/NFHS-4 district-level CSV (long format), as sourced
  processed/      Cleaned, wide-format analysis dataset + saved figures
notebooks/
  01_data_prep_eda.ipynb
  02_modeling_interpretation.ipynb
requirements.txt
```

## Reproduce

```bash
python -m venv .venv
.venv/Scripts/activate   # Windows; use `source .venv/bin/activate` on macOS/Linux
pip install -r requirements.txt
jupyter notebook notebooks/01_data_prep_eda.ipynb
```
