Create a complete Python script for Market Basket Analysis using the Apriori algorithm for a university assignment. Use exactly these specifications:

DATASET: "Groceries_dataset-1.csv" with columns: Membernumber, Date, itemDescription (38,006 rows of grocery purchases)

REQUIREMENTS:
1. Use mlxtend library version 0.23.4 
2. Group transactions by Membernumber + Date (each unique combination = 1 shopping basket)
3. Generate frequent itemsets with min_support=0.01
4. Generate association rules with min_confidence=0.3
5. Sort rules by 'lift' (descending)
6. Export top 20 rules to CSV
7. Create visualizations: bar chart of top 10 item supports, scatter plot of top rules (confidence vs lift)

CODE REQUIREMENTS:
- Import all necessary libraries (pandas, mlxtend.frequent_patterns, mlxtend.preprocessing, matplotlib.pyplot, seaborn)
- Load data properly handling the 3 columns
- Data preprocessing: create transaction lists, use TransactionEncoder
- Apply apriori() and association_rules()
- Filter and sort results professionally
- Save outputs: rules CSV, 2 plots as PNG files
- Print summary statistics and top 10 rules to console
- Add clear comments explaining each step
- Handle any missing values or empty transactions

DELIVERABLES TO CREATE:
1. "market_basket_rules.csv" - top 20 rules with all metrics
2. "top_items_support.png" - bar chart
3. "rules_scatter.png" - confidence vs lift scatter plot
4. Console output showing results

Make the code production-ready, well-commented, and ready to submit as the assignment Python source code deliverable. Deadline: Jan 10, 2026.
