# UC Berkeley Data 100 Final Review: Classification Thresholds, Precision, Recall, and the Confusion Matrix, Step by Step

UC Berkeley Data 100, Fall 2026. The final is Wednesday, December 16, 11:30 AM to 2:30 PM, on paper. Where the points went on the last six finals, then practice on every likely question type, from simpler versions to exam-sized ones. Every problem is original.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The problem

A classifier gives these predicted probabilities on 10 validation points:

| Probability | 0.95 | 0.85 | 0.80 | 0.70 | 0.65 | 0.55 | 0.45 | 0.40 | 0.30 | 0.10 |
|-------------|------|------|------|------|------|------|------|------|------|------|
| True label  | 1    | 1    | 0    | 1    | 1    | 0    | 1    | 0    | 0    | 0    |

Predict 1 when the probability is at least the threshold.

**(a)** With threshold 0.5, find TP, FP, FN, TN, the precision, the recall and the accuracy.

**(b)** Repeat with threshold 0.7.

**(c)** Raising the threshold changed precision and recall in opposite directions here. Which way did each go, and why is that the usual pattern?

## Step-by-step solution

**Answers:** (a) TP 4, FP 2, FN 1, TN 3. Precision 4/6, about 0.67, recall 4/5 = 0.8, accuracy 0.7. (b) TP 3, FP 1, FN 2, TN 4. Precision 3/4 = 0.75, recall 3/5 = 0.6, accuracy 0.7. (c) Precision went up and recall went down.

**How you'd know to start:** split the points at the threshold first. Everything at or above it is "predicted 1." Then count by true label.

**The big idea.** A logistic model never says "1" or "0." It gives a probability, and **you** turn it into a decision by choosing a threshold. Moving the threshold trades one kind of mistake for the other. Precision asks "when I said 1, how often was I right?" Recall asks "of the real 1s, how many did I catch?" They have different denominators, which is why they can move in opposite directions while accuracy stays the same.

**Picture it.** Sort the points by probability and draw the threshold as a line. Everything above the line is predicted 1.

``` text
 prob   label     at threshold 0.5     at threshold 0.7
 0.95     1            TP                   TP
 0.85     1            TP                   TP
 0.80     0            FP                   FP
 0.70     1            TP                   TP     <- exactly 0.70 counts ("at least")
                                       ------------ 0.7 line
 0.65     1            TP                   FN
 0.55     0            FP                   TN
                  ------------ 0.5 line
 0.45     1            FN                   FN
 0.40     0            TN                   TN
 0.30     0            TN                   TN
 0.10     0            TN                   TN
```

**Step 1. (a), the split.** At 0.5, the first 6 points (0.95 down to 0.55) are predicted 1. Their labels are 1, 1, 0, 1, 1, 0, so TP = 4 and FP = 2.

**Step 2. (a), the rest.** The last 4 are predicted 0. Their labels are 1, 0, 0, 0, so FN = 1 and TN = 3.

**Step 3. (a), the rates.** Write each one as "right ones over the group you're asking about."

``` text
                    predicted 1    predicted 0
 truly 1             TP = 4         FN = 1        <- recall looks along this row: 4 / 5
 truly 0             FP = 2         TN = 3
                       ^
                       precision looks down this column: 4 / 6
```

| Choice for precision | Verdict |
|----|----|
| TP / (TP + FP) = 4/6 | Correct. Out of everything **predicted** 1. |
| TP / (TP + FN) = 4/5 | Wrong. That's recall: out of everything that **is** 1. |
| (TP + TN) / 10 = 0.7 | Wrong. That's accuracy. |
| TP / 10 = 0.4 | Wrong. The denominator must be a group, not all points. |

| Choice for recall | Verdict |
|----|----|
| TP / (TP + FN) = 4/5 | Correct. Out of everything that **is** 1. |
| TP / (TP + FP) = 4/6 | Wrong. That's precision. |
| TN / (TN + FP) = 3/5 | Wrong. That's the true negative rate (specificity), recall for the 0s. |

**Step 4. (b)** At 0.7, the first 4 points are predicted 1, with labels 1, 1, 0, 1: TP = 3, FP = 1. The other 6 have labels 1, 0, 1, 0, 0, 0: FN = 2, TN = 4. Precision = 3/4, recall = 3/5. The point at exactly 0.70 is predicted 1, because the rule is "at least the threshold."

**Step 5. (c)** A higher threshold predicts 1 less often. The positives you keep are the most confident ones, so precision tends to rise. But you miss more true 1s, so recall falls.

| Claim about raising the threshold | Verdict |
|----|----|
| Recall can only go down or stay the same | True. Fewer points are predicted 1, so you can only lose true positives. |
| Precision always goes up | False. It **usually** goes up, but if the points you drop are mostly true 1s, it can go down. |
| Accuracy always goes up | False. Here it stayed at 0.7: one fewer FP, one more FN. |
| The number of predicted 1s can only go down or stay the same | True. That's what a higher bar means. |

**What the bug looks like:** two mistakes give answers that look reasonable.

- Swapped denominators: you report precision 0.8 and recall 0.67 at threshold 0.5. A check: with **more** FPs than FNs (2 against 1), precision must be the **lower** of the two.
- `>` instead of "at least": at 0.7 the point at exactly 0.70 drops out, giving TP 2 and FN 3, so recall comes out 0.4 instead of 0.6.

**Your routine for any threshold question:**

1.  Sort by probability and draw the threshold line. "At least" includes points on the line.
2.  Label every point TP, FP, FN or TN.
3.  Precision: down the "predicted 1" column. Recall: along the "truly 1" row.
4.  Raising the threshold: predicted 1s go down, recall can only fall, precision usually rises.
5.  Sanity check: more FPs than FNs means precision is below recall.

**How to spot it:** a list of predicted probabilities with true labels, a threshold, and the words precision, recall, or confusion matrix.

## More practice

This problem comes from the Data 100 final practice guide, `data100_uc_berkeley_final_practice_2026.pdf`, which has practice on every unit of the course.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
