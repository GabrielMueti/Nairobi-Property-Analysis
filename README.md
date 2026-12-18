# Nairobi Property Analysis

This project examines 204 online property listings in Nairobi. It looks at data quality, advertised asking prices, differences between property groups, and whether listing details can help estimate prices. The main deliverable is a plain-language report for readers who want the findings without working through the notebooks.

## Report summary

The analysis uses advertised asking prices. These are prices listed by sellers or agents, not confirmed sale prices, so the results describe this dataset rather than the full Nairobi housing market.

Asking prices differed considerably across property types. In the modelling sample, the median asking price was KSh 14.75 million for apartments and KSh 110 million for both townhouses and vacant land. These figures summarize the listings available for each group; they should not be treated as standard market prices.

Bedroom count had a strong positive relationship with asking price among the 157 listings with bedroom information (Spearman correlation 0.888). This means listings with more bedrooms generally had higher asking prices in this sample. It does not show that bedroom count alone determines a property's price.

Several predictive models were compared. Gradient boosting and random forest had the lowest errors in the comparison, but their average errors on held-out listings were still about KSh 32–34 million. That uncertainty is large, so the model estimates are useful only as a rough comparison aid, not as property valuations.

The analysis flagged seven listings for further review against comparable records. A flag indicates a listing worth checking; it does not confirm that the property is underpriced or a good investment.

The dataset does not include completed sale prices, rents, property condition, operating costs, or financing details. The analysis therefore cannot establish rental yields, investment returns, or whether a particular property is a good purchase.

## Full report

Read the [Nairobi property market analysis report (PDF)](outputs/reports/nairobi_property_market_analysis.pdf) for the detailed findings, charts, statistical comparisons, model results, and recommendations for additional data to collect.

## Project contents

The notebooks are listed in the order used for the analysis:

| Notebook | Contents |
| --- | --- |
| `data_inspection.ipynb` | Checks the source listings, column types, missing values, and data quality issues. |
| `data_preparation.ipynb` | Cleans and prepares listing data for analysis. |
| `exploratory_data_analysis.ipynb` | Summarizes listings and explores asking prices by property details. |
| `research_questions_and_hypotheses.ipynb` | Sets out the questions and comparisons examined in the project. |
| `hypothesis_testing.ipynb` | Tests whether observed price differences between groups are statistically clear. |
| `correlation_and_regression.ipynb` | Examines relationships between asking prices and property features. |
| `predictive_modelling.ipynb` | Compares models that estimate asking prices from listing details. |
| `business_and_investment_insights.ipynb` | Summarizes practical findings, review flags, and additional data needs. |

`outputs/figures/` contains charts and `outputs/tables/` contains summary results from the analysis. The PDF report is in `outputs/reports/`.

## Data

The source listing file and prepared datasets are not included in this repository. To run the notebooks, obtain the source CSV separately and place it at:

```text
src/nairobi_house_prices_analysis/data/Nairobi propertyprices - Sheet1.csv
```

The preparation notebook creates the cleaned dataset in the same data directory. A listing-level file used to review potential pricing discrepancies is also kept out of the published repository.

## Run the notebooks

The project uses Python 3.12 or later and `uv` for dependency management. From the project folder, install the listed project dependencies and start Jupyter:

```powershell
uv sync
uv run jupyter notebook
```

Open the notebooks in the order shown above. The source CSV must be in the location specified in the Data section.

## Scope and limitations

The results are based on a small set of online listings and may not represent all neighborhoods, property types, or current market conditions. Asking prices can differ from final sale prices. Model estimates are especially uncertain for listings that differ from those used to build the models, so they should not be used on their own to make purchase or investment decisions.
