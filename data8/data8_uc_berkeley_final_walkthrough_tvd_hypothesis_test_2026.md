# UC Berkeley Data 8 Final Review: A Hypothesis Test with Total Variation Distance (TVD), Step by Step

UC Berkeley Data 8, Fall 2026. The final is Tuesday, December 15, 11:30am to 2:30pm. The big ideas in plain words, and practice on every topic from tables to Bayes, plus project and text questions.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The problem

A snack machine claims it gives three flavors in a 40% / 30% / 30% split, each snack chosen independently. In 200 snacks you got 70, 80, and 50. Run the full test at a 5% cutoff. When the computer simulates 10,000 samples of 200 snacks from the claim, about 90 of them have a TVD at least as big as yours.

## Step-by-step solution

**Answer:** observed TVD 0.1. Simulating 10,000 times gives a p-value of about 0.009 (the computer's number, not a hand calculation). Reject the null: the machine doesn't seem to give a 40/30/30 split.

**How you'd know to start:** one sample, **three** categories, and a claimed split. That combination means a TVD test against the model.

**The big idea of a TVD test.** Like every test, it asks "if the claim (40/30/30) were true, how surprising is what we saw?" What's special is the statistic. With three or more categories, the machine could be off in any of them, so you measure **how far** the sample is from the claim, not which way. A distance has no direction and is never negative, so "at least as extreme" always means "at least as far": the p-value is always the right tail, `>=`.

**Picture it.** The real sample next to the claim, flavor by flavor.

``` text
            claimed    got (of 200)    difference
 flavor 1    0.40      70 -> 0.35      -0.05   #
 flavor 2    0.30      80 -> 0.40      +0.10   ##
 flavor 3    0.30      50 -> 0.25      -0.05   #
                                     total |diff| = 0.20, halved = TVD 0.1
```

**Step 1. Hypotheses.** Null: each snack is drawn from the 40/30/30 split, and the differences are chance. Alternative: the machine doesn't follow that split. The alternative has no direction (any flavor could be off), so the statistic needs to measure **distance** from the model.

**Step 2. Statistic.** Three categories, and the machine could be off in any of them, so use the **total variation distance** (TVD). Big values point to the alternative.

| Choice for the statistic | Verdict |
|----|----|
| TVD between the sample's proportions and (0.4, 0.3, 0.3) | Correct. One number that grows when **any** flavor is off. |
| The sum of the absolute differences, without halving | Also works. It's always exactly 2 × TVD, so it gives the same p-value. Data 8 halves by convention. |
| Proportion of flavor 1 minus 0.4 | Wrong. It ignores flavors 2 and 3, and here flavor 2 is the one that's furthest off. |
| The average of the three proportions | Useless. The proportions always add to 1, so their average is always 1/3, for every sample. |

``` python
model = make_array(0.4, 0.3, 0.3)
np.mean(sample_proportions(200, model))
# Output: about 0.333
```

**Step 3. Observed value, by hand.** The proportions are 70/200, 80/200, 50/200 = 0.35, 0.40, 0.25. Subtract the model: -0.05, 0.10, -0.05. Absolute values: 0.05, 0.10, 0.05. Add: 0.20. Halve: **0.1**. (Halve because whatever one flavor gains, the others lose, so every shift is counted twice.)

``` python
observed_tvd = round(sum(abs(make_array(70, 80, 50) / 200 - model)) / 2, 6)
observed_tvd
# Output: 0.1
```

**Step 4. Simulate under the null.** Draw 200 snacks from the model and compute the same statistic, 10,000 times.

| Choice for one fake sample | Verdict |
|----|----|
| `sample_proportions(200, model)` | Correct. 200 snacks, same size as the real sample. |
| `sample_proportions(3, model)` | Wrong. That's 3 snacks, not 3 flavors. The size is the number of draws. |
| `np.random.choice(model, 200)` | Wrong. It draws the numbers 0.4 and 0.3 themselves, not flavors with those chances. |
| `sample_proportions(200, make_array(70, 80, 50) / 200)` | Wrong. It simulates from the **data**, not the claim. The null is what you simulate. |

``` python
tvds = make_array()
for i in np.arange(10000):
    sim = sample_proportions(200, model)
    tvds = np.append(tvds, round(sum(abs(sim - model)) / 2, 6))
np.count_nonzero(tvds >= observed_tvd) / 10000
# Output: near 0.009 (within 0.004)
```

**Step 5. Conclude.** Big TVDs support the alternative, so count `>=`.

``` text
 10,000 simulated TVDs, if the machine really is 40/30/30
  ####
  ########
  ###########
  ############
  ##############///
 -+--------------+--------
  0             0.1 (observed)
  /// = TVDs of 0.1 or more, about 0.9% of them
```

| Choice for the tail | Verdict |
|----|----|
| `tvds >= observed_tvd` | Correct. A TVD can't be negative, and only "far from the model" is evidence, so the tail is always on the right. |
| `tvds <= observed_tvd` | Wrong. That counts samples closer to the model than ours, or tied with it, about 99% of them. |
| `abs(tvds) >= abs(observed_tvd)` | Same as `>=`, since TVDs are never negative. The `abs` does nothing. |

About 0.9% of simulated TVDs are as big as ours. That's below 5%, so reject the null.

**What the bug looks like (Why `round`).** Many simulated samples land exactly on a TVD of 0.1, but the computer stores some of them as 0.09999999999999999 and the observed one as 0.10000000000000003. Without rounding, `>=` skips those ties and the p-value comes out about 0.006 instead of 0.009. On an exam you won't need `round`, but it's why your simulated p-value can come out a little low.

**Your routine for any test against a model:**

1.  Name the model (the null) and check you could simulate it.
2.  Two categories with a direction: use a count or proportion, and pick the tail. Three or more categories and no direction: Data 8 uses the TVD, and the tail is always `>=`.
3.  Simulate the **same** statistic from the model, with the **same** sample size.
4.  p-value = share of simulated values at least as extreme as the observed one. Compare with the cutoff.

**How to spot it:** one sample, many categories, and a model to compare against means a TVD test.

## More practice

This problem comes from the Data 8 final study guide, `data8_uc_berkeley_final_study_guide_2026.pdf`, which has practice on every topic from tables to Bayes.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
