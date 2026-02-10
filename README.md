# Venture Capital Data Analysis Project

## Project Overview As a QA Engineer for a simulated project at VentureInsight, a research firm providing analytics to investors, I was tasked with ensuring data integrity following a major database migration. The goal was to validate that the new application logic was correctly recording and retrieving sensitive financial data used by venture capital firms.
The Challenge The database underwent a schema update to include new metrics for startup funding, acquisition details, and investor profiles. My role was to verify the accuracy of this data before the system went live for client reporting. Specifically, I needed to:
- Confirm Startup Status: Verified that the system correctly identified and flagged companies that had ceased operations.
- Analyze Investment Strategies: Calculated the average number of funding rounds per fund to determine if higher activity levels correlate with deeper portfolio engagement.
- Validate Fund Categorization: Ensured venture funds were correctly classified into 'High', 'Middle', and 'Low' activity tiers based on their investment history.
- Verify Geographic Data: Checked the accuracy of funding total calculations across different countries to support global investment analysis.
## Technical Solution I utilized SQL (PostgreSQL) to perform backend testing and data validation. By querying the database directly, I was able to bypass the user interface and verify the raw data structure.
- Complex Querying: Used JOINs to link funding rounds with specific investors and startups.
- Data Logic Verification: Implemented CASE statements to categorize funds into 'High', 'Middle', and 'Low' activity tiers based on their portfolio size.
- Aggregation: Used GROUP BY and aggregate functions (SUM, AVG, COUNT) to cross-reference the totals in the database against expected reporting figures.

## Key Results
- Successfully identified and categorized funds based on activity volume, enabling more accurate client matching.
- Verified the integrity of "cash-only" acquisition data for the post-recession period analysis.
- Validated the "Influencer" search logic by using pattern matching (LIKE) to filter specific user profiles for the marketing team.
