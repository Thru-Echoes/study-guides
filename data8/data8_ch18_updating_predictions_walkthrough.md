# UC Berkeley Data 8, Chapter 18 (Updating Predictions): Bayes' Rule and the Positive Test (Why Most Positives Are False Alarms), Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 18: prior, likelihood and posterior, tree diagrams, Bayes' rule, the "more likely than not" classifier, and updating a belief with new evidence.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

A disease affects 1 in 1000 people. A test is positive for 99% of people who have it, and for 0.5% of people who don't.

## The problem

A person picked at random tests positive. What's the chance they have the disease? Give three decimals.

## Step-by-step solution

**Answer:** about 0.165

**How you'd know to start:** draw the tree (disease or not, then positive or not) and keep only the **positive** paths.

**The big idea of Chapter 18.** Bayes' rule is "keep only what's consistent with the evidence, then rescale." Before the test, your belief is the **prior** (1 in 1000). The test result rules out every path that ends in "negative." Among the paths that are left, the share that runs through "disease" is the **posterior**. The prior can matter as much as the test: when sick people are rare, even a good test produces mostly false alarms.

**Picture it.** The same tree with counts instead of chances. Imagine 200,000 people.

``` text
                       200,000 people
                     /                \
          has disease (0.001)      no disease (0.999)
               200                      199,800
             /     \                   /        \
       pos (0.99)  neg            pos (0.005)    neg
          198        2               999       198,801
           ^                          ^
           '--------- keep these -----'    1,197 positives in all

 P(disease | positive) = 198 / 1,197, about 0.165
```

Only 198 of the 1,197 people who test positive are sick. The other 999 are healthy people caught by the 0.5% false-positive rate, because there are so many healthy people.

**Step 1. The true-positive path.** Disease, then positive: 0.001 × 0.99 = 0.00099.

**Step 2. The false-positive path.** No disease, then positive: 0.999 × 0.005 = 0.004995.

**Step 3. Rescale.** The posterior is the disease path's share of all positive paths.

``` python
p_disease = 0.001 * 0.99 / (0.001 * 0.99 + 0.999 * 0.005)
p_disease
# Output: about 0.165
198 / (198 + 999)
# Output: about 0.165
```

| Choice for the answer | Where it comes from | Verdict |
|----|----|----|
| 0.99 | P(positive \| disease), the likelihood | Wrong. That's the question read backwards: the chance of a positive **given** the disease. |
| 0.995 | 1 - 0.005, the chance a healthy person tests negative | Wrong. It's about healthy people, not about who is sick. |
| 0.001 | The prior | Wrong. It ignores the test result. |
| 0.00099 | The true-positive path alone | Wrong. That's P(disease **and** positive). It still has to be divided by P(positive). |
| about 0.198 | 0.00099 / 0.004995 | Wrong. That compares the two paths to each other. The bottom must be **both** paths added. |
| about 0.165 | 0.00099 / (0.00099 + 0.004995) | **Correct** |

**What the bug looks like:** an answer near 0.99 means the tree was read backwards (the likelihood instead of the posterior), and an answer near 0.001 means the test result was ignored. A quick check: the posterior must move **from the prior toward** what the evidence suggests. Here it moves from 0.001 up to 0.165, a big jump, but nowhere near 0.99.

**Why "accurate" isn't enough.** Change only the prior, and the same positive test means something very different:

``` python
priors = make_array(0.001, 0.05, 0.5)
np.round(priors * 0.99 / (priors * 0.99 + (1 - priors) * 0.005), 3)
# Output: array([0.165, 0.912, 0.995])
```

With a 1 in 1000 prior, a positive means about a 1 in 6 chance. With a 5% prior, it's about 91%. With a coin-flip prior, it's about 99.5%.

**Your routine for any Bayes question:**

1.  Draw the tree: the prior first, then the evidence given each branch.
2.  Multiply along each path that ends in the evidence you saw.
3.  Posterior = the path you care about / the sum of all matching paths.
4.  Sanity check with counts: imagine a big round number of people and count each leaf.
5.  For "more likely than not," compare the matching paths directly, since the bottom is the same.

**How to spot it:** a base rate ("1 in 1000"), a test or signal with rates for each group, and a question that starts "given that ..." or "a person tests positive. What's the chance ...?"

## More practice

This problem comes from the Chapter 18 practice set, `data8_ch18_updating_predictions_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
