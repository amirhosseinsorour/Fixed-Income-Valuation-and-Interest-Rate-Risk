# Fixed Income Valuation & Interest Rate Risk

**Amir Sorour** · Mathematical Finance (AMOD 5520H) · Trent University

[Open the notebook](./fixed_income_valuation.ipynb) · [Case study questions](./case_study_questions.pdf) · [Original report](./case_study_report.pdf)

I used Python to check the calculations in two case studies from my Mathematical Finance course. Both look at how the cost of borrowing affects the profit on a trade.

## Orange County

Borrowing USD 1 million at 3% to buy a five-year bond yielding 5.3% gives an estimated first-year profit of USD 23,000 before changes in the bond price. I used the forward rates from the case to see what could happen when the loan comes up for renewal. By year three, the implied borrowing rate reaches 5.8%, above the bond yield.

## Kidder Peabody

I calculated the six-month forward price of a Treasury STRIP trading at USD 80. The fair delivery price is USD 82.03. The extra USD 2.03 covers the interest on the loan, leaving a net present value of zero.

## Running the notebook

The results and chart are saved in the notebook. To try the calculations yourself, open it in Jupyter or Google Colab and run the cells in order. It uses Python's built-in `math` module and Matplotlib. All inputs are included.

## AI acknowledgement

I used ChatGPT to help write the Python code in the notebook and draft this README.
