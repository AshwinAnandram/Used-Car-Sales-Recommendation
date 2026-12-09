# Technical Project Report

## Objective

Estimate used-car listing prices from vehicle attributes and identify which modeled attributes are associated with higher prices. The business use is to inform dealership sourcing and merchandising decisions, not to claim that a feature causes a higher sale price.

## Data and preparation

The supplied CSV contains 426,880 listings and 18 columns. The target is `price`. The saved notebook first drops every row containing any missing field, then removes prices at or below $100. It engineers vehicle age as `2026 - year`, removes `year`, and drops `VIN`, `region`, and `state`. The resulting complete-case dataset contains 31,778 records, about 7.4% of the source rows.

The model uses numeric `age` and `odometer`, plus categorical `condition`, `cylinders`, `fuel`, `title_status`, `transmission`, `drive`, `size`, `type`, and `paint_color`. Numeric missing values are median-imputed and standardized; categorical missing values are imputed as `unknown` and one-hot encoded. Data is split 80/20 with `random_state=42`. The regressor is ordinary least squares linear regression.

## Top five modeled price associations

The saved notebook ranks the largest positive one-hot coefficients as follows:

| Rank | Notebook term | Plain-language meaning | Coefficient |
|---|---|---|---:|
| 1 | `condition_new` | Listing is marked **new** rather than the omitted condition category | +$9,970 |
| 2 | `fuel_diesel` | Listing uses **diesel** rather than the omitted fuel category | +$7,481 |
| 3 | `cylinders_10 cylinders` | Listing has a **10-cylinder engine** rather than the omitted engine-size category | +$5,798 |
| 4 | `cylinders_12 cylinders` | Listing has a **12-cylinder engine** rather than the omitted engine-size category | +$5,250 |
| 5 | `fuel_electric` | Listing is **electric** rather than the omitted fuel category | +$4,802 |

Each value is an estimated dollar difference holding the other included model inputs constant, relative to a reference level for the same categorical variable. The reference level is selected by the encoder and should be inspected from `categories_` when reproducing the model. Because multiple one-hot terms can describe the same underlying feature (`fuel` and `cylinders` appear twice), this is a ranking of encoded category coefficients, not five distinct features. It is also not a ranking of feature importance: coefficient size, category frequency, and predictive importance are different concepts.

These numbers should be treated as directional associations. The model is not causal, and omitted variables such as manufacturer, model, trim, location, and listing date can confound them. Engine size and fuel type can also proxy for vehicle class or luxury positioning.

## Model evaluation

The saved holdout metrics are R-squared = 0.5789 and mean squared error = 72,094,654.40 dollars squared. The square root of the reported MSE is an RMSE of approximately $8,491. The model explains some price variation, but the typical error is material for purchasing decisions. The MSE is strongly affected by expensive outliers, and no comparison with a simple baseline, cross-validation, or residual analysis is reported.

## Recommendation

Use the results as a hypothesis for a small, local sourcing and merchandising pilot. Track acquisition cost, reconditioning, time-to-sale, and realized gross margin separately for clean-condition, diesel, electric, and larger-engine inventory. Compare like-for-like vehicles by make/model, age, mileage, body type, and market, and do not pay a premium solely because a listing matches one of the positive coefficients. Expand purchasing only if the pilot shows better risk-adjusted margin and sell-through than the dealership's current mix.

Before using the model for pricing or buying decisions, improve the analysis:

1. Avoid complete-case deletion across all columns; preserve rows by imputing model inputs and report retained-row counts.
2. Filter or winsorize implausible price and odometer outliers using documented rules, and consider modeling log price.
3. Include make/model and relevant geography and time controls, while preventing high-cardinality fields from overwhelming the model.
4. Compare a median-price baseline with regularized linear and tree-based models using cross-validation and a final holdout set.
5. Report MAE and RMSE, residuals by price band and vehicle segment, and uncertainty. Confirm coefficient reference categories and sample counts before communicating estimates.

## Limitations

The notebook's complete-case policy excludes most source listings and can create selection bias. The source is listing data, not necessarily completed sales; asking prices may differ from transaction prices. Listing records can contain duplicates, erroneous values, and inconsistent condition labels. The saved analysis does not establish demand, profitability, causation, or performance in a dealership's local market. The use of the fixed year 2026 for age also requires updating for future runs.
