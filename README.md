# Used Car Price Drivers and Inventory Recommendations

This project analyzes a sample of used-car listings to identify listing characteristics associated with price and translate the results into practical inventory guidance for a dealership.

## Project files

- [`practical_application_II_starter/prompt_II.ipynb`](practical_application_II_starter/prompt_II.ipynb): exploratory analysis, preprocessing, linear regression, evaluation, and coefficient output.
- [`practical_application_II_starter/data/vehicles.csv`](practical_application_II_starter/data/vehicles.csv): source listing data (426,880 rows and 18 columns).
- [`TECHNICAL_REPORT.md`](TECHNICAL_REPORT.md): data and modeling details, top five coefficient interpretation, evaluation, caveats, and next steps.
- [`NON_TECHNICAL_REPORT.md`](NON_TECHNICAL_REPORT.md): decision-focused summary for dealership stakeholders.

## Main finding

The saved linear regression fit has an R-squared of 0.5789 on its held-out test split. Its five largest positive category coefficients are new condition (+$9,970), diesel (+$7,481), 10-cylinder (+$5,798), 12-cylinder (+$5,250), and electric (+$4,802). These are adjusted associations relative to each category's omitted reference level in this particular model; they are not standalone causal effects or a universal ranking of all vehicle attributes. See the reports for interpretation and limits.

## Run the notebook

From the `practical_application_II_starter` directory, open the notebook in Jupyter and run its cells in order. The notebook uses pandas, matplotlib, seaborn, and scikit-learn. The saved output is included for review; rerunning may produce different values if preprocessing, data, or library versions change.

## Scope

This is an educational analysis, not a production valuation system. The recommendation is to use the findings to guide a controlled sourcing pilot and validate margins, demand, and local market prices before changing purchasing targets.
