# UC Berkeley Data 8, Chapter 18 (Updating Predictions): Bayes' Rule and the Positive Test (Why Most Positives Are False Alarms), Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 18: prior, likelihood and posterior, tree diagrams, Bayes' rule, the "more likely than not" classifier, and updating a belief with new evidence.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

A food allergy affects 1 in 400 people. A skin test for it is positive for 98% of people who have the allergy, and for 3% of people who don't.

## The problem

A person picked at random tests positive. What's the chance they have the allergy? You may leave it unsimplified.

## Step-by-step solution

**Answer:** 0.0025 × 0.98 / (0.0025 × 0.98 + 0.9975 × 0.03), which is 98 / 1,295, about 0.076

**How you'd know to start:** draw the tree (allergy or not, then positive or not) and keep only the **positive** paths.

**The big idea of Chapter 18.** Bayes' rule is "keep only what's consistent with the evidence, then rescale." Before the test, your belief is the **prior** (1 in 400). The test result rules out every path that ends in "negative." Among the paths that are left, the share that runs through "allergy" is the **posterior**. The prior can matter as much as the test: when people with the allergy are rare, even a good test produces mostly false alarms.

**Picture it.** The same tree with counts instead of chances. Imagine 40,000 people.

``` text
                        40,000 people
                     /                \
        has allergy (1/400)        no allergy (399/400)
               100                      39,900
             /     \                   /        \
       pos (0.98)  neg            pos (0.03)     neg
           98       2              1,197        38,703
           ^                          ^
           '--------- keep these -----'    1,295 positives in all

 P(allergy | positive) = 98 / 1,295, about 0.076
```

Only 98 of the 1,295 people who test positive have the allergy. The other 1,197 are people without it, caught by the 3% false-positive rate, because there are so many of them.

**Step 1. The true-positive path.** Allergy, then positive: 0.0025 × 0.98 = 0.00245.

**Step 2. The false-positive path.** No allergy, then positive: 0.9975 × 0.03 = 0.029925.

**Step 3. Rescale.** The posterior is the allergy path's share of all positive paths.

``` python
p_allergy = 0.0025 * 0.98 / (0.0025 * 0.98 + 0.9975 * 0.03)
p_allergy
# Output: about 0.076
98 / (98 + 1197)
# Output: about 0.076
```

| Choice for the answer | Where it comes from | Verdict |
|----|----|----|
| 0.98 | P(positive \| allergy), the likelihood | Wrong. That's the question read backwards: the chance of a positive **given** the allergy. |
| 0.97 | 1 - 0.03, the chance someone without the allergy tests negative | Wrong. It's about people without the allergy, not about who has it. |
| 0.0025 | The prior | Wrong. It ignores the test result. |
| 0.00245 | The true-positive path alone | Wrong. That's P(allergy **and** positive). It still has to be divided by P(positive). |
| about 0.082 | 0.00245 / 0.029925 | Wrong. That compares the two paths to each other. The bottom must be **both** paths added. |
| about 0.076 | 0.00245 / (0.00245 + 0.029925) | **Correct** |

**What the bug looks like:** an answer near 0.98 means the tree was read backwards (the likelihood instead of the posterior), and an answer equal to the prior, 0.0025, means the test result was ignored. A quick check: evidence moves the posterior **from the prior toward** what the evidence suggests. With a prior between 0 and 1, it stays at the prior only when the evidence is equally likely either way, as in 2.3(b). Here it moves from 0.0025 up to 0.076, about 30 times higher, but nowhere near 0.98.

**Why "accurate" isn't enough.** Change only the prior, and the same positive test means something very different:

``` python
priors = make_array(0.0025, 0.05, 0.5)
np.round(priors * 0.98 / (priors * 0.98 + (1 - priors) * 0.03), 3)
# Output: array([0.076, 0.632, 0.97 ])
```

With a 1 in 400 prior, a positive means about a 1 in 13 chance. With a 5% prior, it's about 63%. With a coin-flip prior, it's about 97%.

**Your routine for any Bayes question:**

1.  Draw the tree: the prior first, then the evidence given each branch.
2.  Multiply along each path that ends in the evidence you saw.
3.  Posterior = the matching paths you care about / the sum of all matching paths.
4.  Sanity check with counts: imagine a big round number of people and count each leaf.
5.  For "more likely than not," compare the matching paths directly, since the bottom is the same.

**How to spot it:** a base rate ("1 in 400"), a test or signal with rates for each group, and a question that starts "given that ..." or "a person tests positive. What's the chance ...?"

## More practice

This problem comes from the Chapter 18 practice set, `data8_ch18_updating_predictions_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
