# Data Analyst Interview Preparation

## Five technical questions

**1. What is a LEFT JOIN?**  It returns every row from the left table and matching rows from the right table. Where there is no match, right-table columns are NULL. I use it when I must retain all records from the primary table.

**2. How do you handle missing data?**  First measure how much is missing and whether the pattern is systematic. Then check the business meaning, choose a justified treatment (impute, remove, flag or retain as unknown), document it and compare results before and after cleaning.

**3. Mean versus median?**  The mean is the arithmetic average and is sensitive to extreme values. The median is the middle value and is more robust for skewed distributions such as transaction values or household income.

**4. What does a p-value mean?**  It is the probability, assuming the null hypothesis and test assumptions are true, of observing a result at least as extreme as the one obtained. It is not the probability that the null hypothesis is true and does not measure practical importance.

**5. How would you investigate a sudden drop in sales?**  Verify the metric and pipeline first; compare the same period with prior periods; segment by product, branch, channel and customer; check stockouts, pricing, promotions, seasonality and outages; then quantify likely drivers and recommend a test or action.

## Two STAR behavioural stories — personalise before interview

**Story 1: Learning a new technical workflow**
- **Situation:** During PLP data-analysis practice, I needed to turn raw sales/rainfall data into a repeatable analysis.
- **Task:** Clean the data, analyse it and communicate useful findings.
- **Action:** I used Python, pandas/NumPy and clear validation checks; I documented assumptions and presented the results in a structured way.
- **Result:** I produced reproducible assignment work and learned to explain both the result and its limitations. Add a verified metric or link from the final repository before using this story.

**Story 2: Troubleshooting a data task**
- **Situation:** A practical analysis required joining and summarising data from multiple sources/tables.
- **Task:** Ensure the output was consistent and could be checked by another analyst.
- **Action:** I checked keys and data types, used SQL aggregation and pandas validation, and compared row counts and totals.
- **Result:** I improved my ability to detect data issues and explain the steps. Replace this draft with a specific real example, challenge and measurable outcome from your own work.
