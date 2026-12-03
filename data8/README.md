# Data 8 (Data C8, CS C8, Stat C8, Info C8) Study Guide: UC Berkeley Practice Problems with Solutions

Free practice for UC Berkeley Data 8 (Data8), Foundations of Data Science, also listed as Data C8, CS C8, Stat C8, and Info C8. The guides follow *Computational and Inferential Thinking* by Ani Adhikari, John DeNero, and David Wagner. Every question is new, not copied from an exam, and all the data is made up. These guides are my own and aren't affiliated with or endorsed by the course.

## Fall 2026 final: Tuesday, December 15, 11:30am to 2:30pm

| PDF | What it is |
|---|---|
| [Final Study Guide (Version A)](data8_uc_berkeley_final_study_guide_2026.pdf) | About one final's worth of practice on every topic from tables to Bayes, plus project and text questions. The big ideas come first in plain words, then in the textbook's exact words. Step-by-step solutions for 5 problems. 15 pages. |
| [Final Tips and Pitfalls](data8_uc_berkeley_final_tips_and_pitfalls_2026.pdf) | The traps past Data 8 finals set, each with a short example and the rule to remember. Part 1 covers reading the exam, and Parts 2 to 10 go topic by topic. 11 pages. |

### Six rules behind almost every trap

1. A p-value, a confidence level, and a cutoff describe the method, not this one result.
2. Bootstrap with replacement, same size. A/B test by shuffling labels, without replacement.
3. Only a randomized experiment supports "causes."
4. Use standard units for r, for regression in standard units, and for nearest-neighbor distances.
5. Neighbors and fitting use the training set. Accuracy uses the test set.
6. P(A given B) isn't P(B given A). Draw the tree.

## Practice by textbook chapter

One practice set per chapter of *Computational and Inferential Thinking*. In each set, the first four problems (1.1 to 1.4) have step-by-step solutions. Part 1 builds the core ideas, and the later parts are written like exam questions. There's no Chapter 14 set yet.

| Chapter | What it covers | PDF |
|---|---|---|
| 9. Randomness | Conditionals, iteration, simulation, Monty Hall, and finding probabilities | [Chapter 9 practice](data8_ch09_randomness_practice.pdf) |
| 10. Sampling and Empirical Distributions | The law of averages, sampling with and without replacement, parameters and statistics, and simulating a statistic | [Chapter 10 practice](data8_ch10_sampling_practice.pdf) |
| 11. Testing Hypotheses | Null and alternative hypotheses, test statistics, the total variation distance, p-values, and error probabilities | [Chapter 11 practice](data8_ch11_testing_hypotheses_practice.pdf) |
| 12. Comparing Two Samples | A/B testing, the difference of means, shuffling labels, and randomized controlled experiments and causality | [Chapter 12 practice](data8_ch12_comparing_two_samples_practice.pdf) |
| 13. Estimation | Percentiles, the bootstrap, confidence intervals, and using an interval to test a hypothesis | [Chapter 13 practice](data8_ch13_estimation_practice.pdf) |
| 15. Prediction | Correlation, the regression line, least squares, `minimize`, and reading residuals | [Chapter 15 practice](data8_ch15_prediction_practice.pdf) |
| 16. Inference for Regression | The regression model, bootstrapping the slope, testing whether the true slope is 0, and intervals for predictions | [Chapter 16 practice](data8_ch16_inference_for_regression_practice.pdf) |
| 17. Classification | Nearest neighbors, training and test sets, distance between rows, writing a classifier, accuracy, and classifying text | [Chapter 17 practice](data8_ch17_classification_practice.pdf) |
| 18. Updating Predictions | Prior, likelihood, and posterior, tree diagrams, Bayes' rule, and updating a belief with new evidence | [Chapter 18 practice](data8_ch18_updating_predictions_practice.pdf) |

## 2025 study guide

| PDF | What it is |
|---|---|
| [Data 8 Study Guide (2025)](data8_uc_berkeley_study_guide_2025.pdf) | Practice problems with solutions on the questions students most often find tricky: Python with tables and arrays, probability, standard units, correlation and linear regression, hypothesis testing and p-values, and confidence intervals. |

## Sample problem with a step-by-step solution

A table `video_insights` has one row per video, with columns `Views` (views in the first 24 hours) and `Trend Rank` (the highest trending position, where 1 is the top).

1. Fill in the last line so `calc_su` returns its input array in standard units.
2. Use it to find the correlation between `Views` and `Trend Rank`.

```python
def calc_su(array):
    mean_a = np.mean(array)
    sd = np.std(array)
    ...

views_in_su = calc_su(...)
trends_in_su = calc_su(...)
corr_value = ...
```

<details>
<summary><strong>Step-by-step solution</strong></summary>

**Standard units** means subtract the mean, then divide by the standard deviation. After that, the array has mean 0 and SD 1.

```python
def calc_su(array):
    mean_a = np.mean(array)
    sd = np.std(array)
    return (array - mean_a) / sd

views_in_su = calc_su(video_insights.column("Views"))
trends_in_su = calc_su(video_insights.column("Trend Rank"))
corr_value = np.mean(views_in_su * trends_in_su)
```

**Why the last line works:** once both variables are in standard units, the correlation $r$ is the average of their products. Each SD is already 1, so there's nothing left to divide by.

**Tips:**
- Make sure the column is numeric. You can't do math on a string column like `Title`.
- Use `np.std`, the SD Data 8 uses, so the result has SD exactly 1.
- Data 8 uses the `datascience` library, so you write `table.column("Views")`. In pandas, you'd write `df["Views"]`. The idea is the same.

</details>

## How to use these

1. Start with the chapter sets for the topics that feel shaky. Work the first four problems with their solutions, then try the exam-style parts on your own.
2. Take the Final Study Guide like a practice final, then check the five worked solutions.
3. The night before, read the Tips and Pitfalls guide and its six rules.

## Want 1:1 help?

I tutor Data 8 one on one. **Bring a classmate, and you each get 50% off a session.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring).
