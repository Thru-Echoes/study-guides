# Data 8 (Data C8, CS C8, Stat C8, Info C8) Study Guide: UC Berkeley Practice Problems with Solutions

Free practice for UC Berkeley Data 8 (Data8), Foundations of Data Science, also listed as Data C8, CS C8, Stat C8, and Info C8. The guides follow *Computational and Inferential Thinking* by Ani Adhikari, John DeNero, and David Wagner. Every question is new, not copied from an exam, and all the data is made up. These guides are my own and aren't affiliated with or endorsed by the course.

## Fall 2026 final: Tuesday, December 15, 11:30am to 2:30pm

| PDF | What it is |
|---|---|
| [Final Study Guide (Version A)](data8_uc_berkeley_final_study_guide_2026.pdf) | Practice on every topic from tables to Bayes, plus project and text questions. It ends with four long questions that follow one situation through many topics, the way most of a Data 8 final is written, so it runs longer than one final. The big ideas come first in plain words, then in the textbook's exact words. Step-by-step solutions for 5 problems, one of them (3.2, a TVD hypothesis test) a full walkthrough. 24 pages. |
| [Final Study Guide, Version C: six long questions](data8_final_study_guide_version_c_long_questions_2026.pdf) | Six more long final-style questions, none of them in Version A. Each follows one dataset or situation through several topics: classifying podcast episodes by their words, heat and drought in Fresno, comparing two recycling classifiers, testing a ride-share app's mix of trips, regression inference for basketball scoring, and Bayes from a table of late deliveries. Two build on the class projects. The questions are numbered 1 to 6. Answers aren't included. 10 pages. |
| [How to Study Chapters 15 to 18](data8_final_study_plan_chapters_15_to_18_2026.pdf) | A step-by-step plan for everything after Midterm 2 (Lectures 27 and 29 to 37, textbook Chapters 15 to 18, and Project 3): regression, regression inference, classification, text classification, and Bayes. Each step lists the questions to do, an easier one if you're stuck, and extra practice from the chapter sets, the final guides, and past finals, plus the past-final parts to skip because this term didn't teach them. 3 pages. |
| [Walkthrough: a hypothesis test with TVD](data8_uc_berkeley_final_walkthrough_tvd_hypothesis_test_2026.md) | Problem 3.2 worked in full as a readable page: the big idea, a picture, why each option is right or wrong, and what the common bug looks like. |
| [Final Tips and Pitfalls](data8_uc_berkeley_final_tips_and_pitfalls_2026.pdf) | The traps past Data 8 finals set, each with a short example and the rule to remember. Part 1 covers reading the exam, and Parts 2 to 10 go topic by topic. 11 pages. |

### Six rules behind almost every trap

1. A p-value, a confidence level, and a cutoff describe the method, not this one result.
2. Bootstrap with replacement, same size. A/B test by shuffling labels, without replacement.
3. A rejection supports "causes" only when chance decided who got the treatment.
4. Use standard units for r, for regression in standard units, and for nearest-neighbor distances.
5. Neighbors and fitting use the training set. Accuracy uses the test set.
6. P(A given B) isn't P(B given A). Draw the tree.

## Where the points have been on past Data 8 finals

I went through every question on the last 10 Data 8 finals (Fall 2021 to Spring 2026, 577 scored parts) and split each question's points across the subtopics it tests. One question can count toward more than one subtopic. For example, a code question that filters a table and then finds a residual counts partly as tables and partly as residuals. Each final's shares add up to 100%.

### By topic

| Topic | Average share of points | Median | SD across finals |
|---|---|---|---|
| Python and tables | 20.6% | 20.7% | 7.5 |
| Regression | 16.5% | 16.9% | 4.1 |
| Estimation (bootstrap and confidence intervals) | 14.4% | 13.5% | 4.7 |
| Classification (nearest neighbors) | 12.0% | 12.1% | 3.9 |
| Hypothesis testing | 7.8% | 7.7% | 3.2 |
| Bayes and conditional probability | 7.7% | 8.2% | 4.6 |
| Visualization | 6.3% | 5.0% | 4.4 |
| Probability and simulation | 5.1% | 4.3% | 3.1 |
| Center, spread, the normal curve, and the CLT | 4.8% | 5.4% | 1.8 |
| A/B testing and causality | 2.7% | 2.4% | 1.8 |
| Data science context and projects | 2.1% | 1.7% | 2.3 |

### The biggest subtopics

| Subtopic | Average share of points | Median | SD across finals | On how many of the 10 finals |
|---|---|---|---|---|
| The regression line: slope, intercept, units, and predictions | 6.5% | 7.0% | 2.8 | 10 |
| Residuals and residual plots | 4.7% | 4.7% | 2.1 | 10 |
| Nearest neighbors: predicting by majority vote | 4.7% | 5.1% | 2.1 | 10 |
| Array operations, comparisons, and reductions | 4.7% | 3.5% | 2.8 | 10 |
| Bayes' rule: prior, likelihood, and posterior | 4.3% | 4.5% | 2.4 | 10 |
| Distances between rows, standard units, and finding neighbors | 3.7% | 3.9% | 2.5 | 8 |
| Conditional probability and tree diagrams | 3.5% | 3.4% | 2.7 | 8 |
| Interval width, the normal approximation, and sample size | 3.5% | 3.7% | 1.6 | 9 |
| What a confidence interval means | 3.4% | 2.7% | 2.0 | 10 |
| Bootstrap resampling | 3.3% | 3.2% | 1.8 | 10 |
| Building tables and accessing columns | 3.2% | 2.9% | 2.0 | 10 |
| Probability rules: multiply, add, complement, and "at least one" | 3.2% | 2.7% | 2.7 | 8 |
| Training and test sets, accuracy, and overfitting | 3.2% | 3.4% | 1.2 | 10 |
| Filtering, sorting, and taking rows | 3.1% | 3.3% | 1.5 | 10 |
| `group` and aggregating | 2.5% | 2.6% | 1.6 | 9 |
| Choosing and coding the right chart | 2.5% | 2.4% | 2.2 | 7 |

A few things stand out. Nearest neighbors adds up to about 12% of points, more than all of hypothesis testing. Interpreting a p-value shows up on 8 of the 10 finals, but usually as one quick question worth about 1% of points. Code questions count partly toward Python and tables, which is why that topic is the largest.

### My hunch for this final

I have a feeling this final may put more weight on the subtopics below than past finals have. This is my own speculation, not knowledge of the actual exam. Every subtopic in the tables above is still worth studying at its usual weight.

![Data 8 final: subtopics that may get more emphasis this time](data8_final_points_more_emphasis.png)

| Subtopic | Average over the last 10 finals | My hunch for this final |
|---|---|---|
| Bayes' rule | 4.3% | 6.8% |
| Residuals and residual plots | 4.7% | 6.7% |
| Histograms: density and area | 1.2% | 6.7% |
| Interval width and sample size | 3.5% | 5.5% |
| Reading what a chart shows and doesn't show | 1.6% | 5.4% |
| Probability rules | 3.2% | 5.0% |
| Grouping and aggregating tables | 2.5% | 4.3% |

**How the shares were found:** each question was rated more than once, independently, against a fixed list of 45 subtopics, and each rating split the question's points across the subtopics it tests. The independent ratings agree on a question's main subtopic for about 88% of points. The 10-final averages are steady, but a single final's share for one subtopic can rest on one question.

## Practice by textbook chapter

One practice set per chapter of *Computational and Inferential Thinking*. Each set shows four step-by-step solutions: three warm-ups and one full walkthrough of a harder problem. The walkthrough is also a readable page of its own, linked below. Part 1 builds the core ideas, and the later parts are written like exam questions.

| Chapter | What it covers | PDF | Solutions shown | Full walkthrough |
|---|---|---|---|---|
| 9. Randomness | Conditionals, iteration, simulation, a game where switching pays, and finding probabilities | [Chapter 9 practice](data8_ch09_randomness_practice.pdf) | 1.1, 1.2, 1.3 | [7.1 The raffle jar: probability without replacement, add, multiply and the complement rule](data8_ch09_randomness_walkthrough.md) |
| 10. Sampling and Empirical Distributions | The law of averages, sampling with and without replacement, parameters and statistics, and simulating a statistic | [Chapter 10 practice](data8_ch10_sampling_practice.pdf) | 1.1, 1.2, 1.3 | [4.1 Simulating a sample count with `sample_proportions`](data8_ch10_sampling_walkthrough.md) |
| 11. Testing Hypotheses | Null and alternative hypotheses, test statistics, the total variation distance, p-values, and error probabilities | [Chapter 11 practice](data8_ch11_testing_hypotheses_practice.pdf) | 1.1, 1.2, 1.3 | [6.1 A hypothesis test for a proportion, from null to p-value](data8_ch11_testing_hypotheses_walkthrough.md) |
| 12. Comparing Two Samples | A/B testing, the difference of means, shuffling labels, and randomized controlled experiments and causality | [Chapter 12 practice](data8_ch12_comparing_two_samples_practice.pdf) | 1.1, 1.2, 1.3 | [2.1 A/B testing with a permutation test (shuffling labels)](data8_ch12_comparing_two_samples_walkthrough.md) |
| 13. Estimation | Percentiles, the bootstrap, confidence intervals, and using an interval to test a hypothesis | [Chapter 13 practice](data8_ch13_estimation_practice.pdf) | 1.1, 1.2, 1.3 | [2.1 A bootstrap confidence interval for the median](data8_ch13_estimation_walkthrough.md) |
| 14. Why the Mean Matters | The mean and the median, the SD, Chebyshev's bounds, standard units, the normal curve, the Central Limit Theorem, and choosing a sample size | [Chapter 14 practice](data8_ch14_why_the_mean_matters_practice.pdf) | 1.1, 1.2, 1.3 | [3.2 The Central Limit Theorem: simulating the distribution of a sample mean](data8_ch14_why_the_mean_matters_walkthrough.md) |
| 15. Prediction | Correlation, the regression line, least squares, `minimize`, reading residuals, and judging from the plots whether a line fits | [Chapter 15 practice](data8_ch15_prediction_practice.pdf) | 1.1, 1.3, 1.4 | [2.1 The regression line: correlation, slope and intercept](data8_ch15_prediction_walkthrough.md) |
| 16. Inference for Regression | The regression model, bootstrapping the slope, testing whether the true slope is 0, and intervals for predictions | [Chapter 16 practice](data8_ch16_inference_for_regression_practice.pdf) | 1.1, 1.2, 1.4 | [2.2 Bootstrapping the regression slope and testing for no association](data8_ch16_inference_for_regression_walkthrough.md) |
| 17. Classification | Nearest neighbors, training and test sets, distance between rows, writing a classifier, accuracy, classifying text, and predicting a number from the nearest neighbors | [Chapter 17 practice](data8_ch17_classification_practice.pdf) | 1.1, 1.3, 1.4 | [3.2 Writing a k-nearest-neighbor classifier](data8_ch17_classification_walkthrough.md) |
| 18. Updating Predictions | Prior, likelihood, and posterior, tree diagrams, Bayes' rule, and updating a belief with new evidence | [Chapter 18 practice](data8_ch18_updating_predictions_practice.pdf) | 1.1, 1.2, 1.4 | [2.1 Bayes' rule and the positive test](data8_ch18_updating_predictions_walkthrough.md) |

## 2025 study guide

| PDF | What it is |
|---|---|
| [Data 8 Study Guide (2025)](data8_uc_berkeley_study_guide_2025.pdf) | Practice problems with solutions on the questions students most often find tricky: Python with tables and arrays, probability, standard units, correlation and linear regression, hypothesis testing and p-values, and confidence intervals. |

## Sample problem with a step-by-step solution

You know r = 0.5, the mean of x is 10, the SD of x is 2, the mean of y is 50, and the SD of y is 8.

1. What is the slope of the regression line predicting y from x?
2. The intercept?
3. The prediction at x = 14?

<details>
<summary><strong>Step-by-step solution</strong></summary>

**Answers:** (1) 2 (2) 30 (3) 58

**How you'd know to start:** "slope" and "intercept" in original units always come from these two formulas. Write them down before plugging in.

**Step 1. Slope** = r × SD of y / SD of x = 0.5 × 8 / 2 = 2.

**Step 2. Intercept** = mean of y minus slope × mean of x = 50 - 2 × 10 = 30.

**Step 3. Predict.** 2 × 14 + 30 = 58.

**Check yourself:** x = 14 is 2 SDs above average. In standard units the prediction is 0.5 × 2 = 1 SD above, and 50 + 8 = 58. Both ways agree.

More problems like this, from warm-ups to full final questions, are in the [Chapter 15 practice set](data8_ch15_prediction_practice.pdf), with a full walkthrough in [The regression line: correlation, slope and intercept](data8_ch15_prediction_walkthrough.md).

</details>

## How to use these

1. Start with the chapter sets for the topics that feel shaky. Work the warm-ups with their solutions and read the full walkthrough, then try the exam-style parts on your own.
2. Work the Final Study Guide like a practice final, saving the four long questions at the end for a timed run, then check the five worked solutions.
3. The night before, read the Tips and Pitfalls guide and its six rules.

## Want 1:1 help?

I tutor Data 8 one on one. **Bring a classmate, and you each get 50% off a session.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring).
