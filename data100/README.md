# Data 100 (Data C100) Study Guide: UC Berkeley Final Practice with Solutions

Free final practice for UC Berkeley Data 100 (Data100), Principles and Techniques of Data Science, also listed as Data C100, CS C100, and Stat C100. Every problem is original, and all the data is made up. These guides are my own and aren't affiliated with or endorsed by the course.

## Final exam: Wednesday, December 16, 11:30 AM to 2:30 PM, on paper

| PDF or page | What it is |
|---|---|
| [Final Practice](data100_uc_berkeley_final_practice_2026.pdf) | Where the points went on the last six finals, then practice in 10 parts, from Warm-up to Challenge. Part 1 asks each data question in both pandas and SQL. Step-by-step solutions for 5, one of them (7.2, thresholds and the confusion matrix) a full walkthrough. 15 pages. |
| [Walkthrough: thresholds, precision, recall, and the confusion matrix](data100_uc_berkeley_final_walkthrough_precision_recall_threshold_2026.md) | Problem 7.2 worked in full as a readable page: the big idea, a picture, why each option is right or wrong, and what the common bug looks like. |
| [Final Tips and Pitfalls](data100_uc_berkeley_final_tips_and_pitfalls_2026.pdf) | The traps recent finals set, each with a short example and the rule. Part 1 covers reading the exam, and Parts 2 to 9 go topic by topic. 7 pages. |

### What the final practice covers

- pandas and SQL: granularity, grouping, joins, and counting rows
- Text and visualization: regular expressions and choosing plots
- Sampling, random variables, and estimators
- Loss functions, OLS by hand, and one-hot encoding
- Gradient descent
- Features, regularization, and cross-validation
- Logistic regression, thresholds, and the confusion matrix
- PCA and clustering
- Inference and causality, new this term

### Six rules behind almost every trap

1. Name the granularity before you write code. What one row is decides every groupby and join.
2. Rows are filtered before grouping, groups after. `WHERE` and a boolean mask work on rows. `HAVING` and `groupby().filter` work on groups.
3. Constants come out of a variance squared, and variances add only for independent pieces.
4. Training error never rises when the model gets more freedom. Only validation error tells you when to stop.
5. Precision divides by what you predicted, recall by what's true.
6. PCA works with squared singular values, on centered (and usually scaled) data.

## How to use these

1. Read Where the points go first, and plan your time around the biggest topics.
2. Work the practice part by part. If a Practice problem stalls, go back to its Warm-up. There's no calculator on the final, so do the arithmetic by hand.
3. The night before, read the Tips and Pitfalls guide and its six rules.

## Want 1:1 help?

I tutor Data 100 one on one. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring).

Studying with classmates? Book together and you each get 50% off a one-hour session, for up to 5 discounted hours per person, through December 18, 2026.
