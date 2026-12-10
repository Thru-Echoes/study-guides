# UC Berkeley Data 8, Chapter 11 (Testing Hypotheses): A Hypothesis Test for a Proportion, from Null to p-Value, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 11: assessing a model, null and alternative hypotheses, test statistics, the total variation distance, p-values, and error probabilities.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The problem

Campus housing says that 60% of its 6,000 residents want quiet hours to start later. Priya thinks the true share is lower. She asks 200 residents chosen at random (6,000 is large compared with 200, so treat them as random draws with replacement) and stores their answers in the table `survey`, one row per resident:

- `Resident` (int): an ID number for the resident.
- `Later` (bool): `True` if the resident wants quiet hours to start later.

| Resident | Later |
|----------|-------|
| 5108     | True  |
| 233      | False |
| 4870     | True  |

*... (197 rows omitted)*

In the sample, 106 of the 200 residents (53%) answered `True`.

**(a)** Choose the null hypothesis. Choose one.

- A. Of the 200 residents in `survey`, 60% want quiet hours to start later.
- B. Of all 6,000 residents, 60% want quiet hours to start later. The lower share in the sample is due to chance.
- C. Of all 6,000 residents, fewer than 60% want quiet hours to start later.
- D. Of the 200 residents in `survey`, fewer than 60% want quiet hours to start later.

**(b)** Choose the alternative hypothesis from the same four choices.

**(c)** Which test statistics would work for this test? Select all that apply.

- A. The number of residents in the sample who answered `True`
- B. \|number who answered `True` - 120\|
- C. 120 - number who answered `True`
- D. The proportion of residents in the sample who answered `True`
- E. The TVD between the sample's distribution and (0.6, 0.4)
- F. None of the above

**(d)** Priya uses the number who answered `True`. Under which hypothesis does she simulate it? Choose one.

- A. Null
- B. Alternative
- C. Either is possible

**(e)** Fill in the blanks to simulate 10,000 values of the statistic and compute the p-value.

``` python
model = make_array(0.6, 0.4)
simulated = make_array()
for i in np.arange(10000):
    one_count = ___[A]___
    simulated = np.append(simulated, one_count)
p_value = ___[B]___
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

**(f)** Priya uses a 5% cutoff. In her simulation, 4.9% of `simulated` is 108 or less. Which can she conclude? Select all that apply.

- A. Fewer than 60% of all residents want later quiet hours. The test shows it for certain.
- B. The data favor the claim that fewer than 60% of all residents want later quiet hours.
- C. If 60% of all residents wanted later quiet hours, random samples of 200 would rarely have 106 or fewer `True` answers.
- D. 53% of all residents want later quiet hours.
- E. Now that she has seen the p-value, Priya should switch to a 1% cutoff to be safe.

**(g)** True or false: a classmate uses the statistic (number who answered `True` - 120) and says that large, positive values favor the alternative.

## Step-by-step solution

**Answers:** (a) B (b) C (c) A, C, and D (d) A (e) \[A\] `np.round(sample_proportions(200, model).item(0) * 200)`, \[B\] `np.count_nonzero(simulated <= 106) / 10000`, about 0.026 (f) B and C (g) False

**How you'd know to start:** circle two things in the story: the population (all 6,000 residents) and the direction of the claim ("lower"). Every part depends on one of them.

**The big idea of Chapter 11.** A test asks one question: "if the boring explanation were true, how surprising is what we saw?" The boring explanation is the null, and it has to be a chance model you can run on a computer. You run it thousands of times, see where the real result lands, and the p-value is the share of runs at least as extreme as the real one, in the direction of the claim.

**Picture it.** Two boxes. The big box is everyone, and the hypotheses live there. The small box is the 200 you asked, and the data live there.

``` text
 +--------------------------------------+
 |  ALL 6,000 residents                 |   <- hypotheses are about this box
 |  share wanting later quiet hours = ? |      null: 60%   alternative: less than 60%
 |      +-------------------------+     |
 |      |  the 200 in `survey`    |     |   <- data come from this box
 |      |  106 said True (53%)    |     |      you already KNOW this number
 |      +-------------------------+     |
 +--------------------------------------+
```

**Step 1. (a) and (b) Hypotheses are about the big box.** You already know the small box's share: 53%. There's nothing to test about it. So cross out every choice that talks about the 200 in `survey`.

| Choice | Verdict |
|----|----|
| A. The 200 in `survey` are 60% True | Wrong box, and false besides: they're 53%. |
| B. All 6,000 are 60% True, and the gap is chance | **The null.** It's a model with exact chances you can simulate. |
| C. Fewer than 60% of all 6,000 | **The alternative.** It's Priya's claim, about everyone. |
| D. Fewer than 60% of the 200 | Wrong box. That's just a fact about the sample. |

**Step 2. (c) The statistic must point one way.** Ask "if the alternative is true, does the statistic come out big or small?" A one-sided claim needs a statistic that moves one clear way.

| Choice | If fewer than 60% of everyone say True | Verdict |
|----|----|----|
| A. Count of True | small | Works |
| B. \|count - 120\| | big if too few **or** too many | Doesn't work. It can't tell "lower" from "higher." |
| C. 120 - count | big | Works (big values favor the alternative) |
| D. Proportion True | small | Works. It's just the count divided by 200. |
| E. TVD from (0.6, 0.4) | big if too few **or** too many | Doesn't work. A TVD is a distance, so it has no direction. |

**Step 3. (d) Always simulate the null.** Only the null gives exact chances (0.6 and 0.4). "Fewer than 60%" doesn't say how many fewer, so there's nothing to simulate.

**Step 4. (e) Blank \[A\]: one fake count.** Build it from the inside out.

``` text
 sample_proportions(200, model)             ->  array([0.565, 0.435])   one fake sample of 200
 sample_proportions(200, model).item(0)     ->  0.565                   share answering True
 ... .item(0) * 200                         ->  112.99999999999999      the count, plus decimal dust
 np.round( ... )                            ->  113.0                   a clean count
```

| Choice for \[A\] | Verdict |
|----|----|
| `np.round(sample_proportions(200, model).item(0) * 200)` | Correct. One count out of 200. |
| `sample_proportions(200, model).item(0)` | Wrong. That's a proportion, but \[B\] compares with the count 106. |
| `sample_proportions(200, model).item(1) * 200` | Wrong. Item 1 is the False share. |
| `sample_proportions(6000, model).item(0) * 6000` | Wrong. Priya's sample is 200, so each fake sample must be 200 too. |

**Step 5. Blank \[B\]: the tail.** The alternative is "lower," so count fake samples with 106 **or fewer** True.

``` python
model = make_array(0.6, 0.4)
simulated = make_array()
for i in np.arange(10000):
    one_count = np.round(sample_proportions(200, model).item(0) * 200)
    simulated = np.append(simulated, one_count)
p_value = np.count_nonzero(simulated <= 106) / 10000
p_value
# Output: near 0.026 (within 0.006)
np.count_nonzero(simulated >= 106) / 10000
# Output: near 0.98 (within 0.01)
```

**What the bug looks like:** if \[A\] leaves out `* 200`, every simulated value is a proportion below 1, so every one is "at most 106," and the p-value is exactly 1. A p-value of exactly 1 (or near 1, from the wrong tail) is the sign to recheck units and direction.

``` python
wrong = make_array()
for i in np.arange(1000):
    wrong = np.append(wrong, sample_proportions(200, model).item(0))
np.count_nonzero(wrong <= 106) / 1000
# Output: 1.0
```

**Step 6. (f) Read the cutoff off the picture.** "4.9% of `simulated` is 108 or less" puts the 5% line just above 108. The real 106 is past it, toward the alternative, so at most 4.9% of `simulated` is 106 or less.

``` text
 counts of True in 10,000 fake samples, if 60% of everyone says True

                        ####
                     ##########
                 ##################
 ////######################################
 --+---+-----------------+------------------
  106 108               120
   |   '-- 4.9% of simulated values are at or below 108
   '------ observed, past the line, so the p-value is under 5%
```

``` python
np.count_nonzero(simulated <= 108) / 10000
# Output: near 0.049 (within 0.007)
```

| Choice | Verdict |
|----|----|
| A. Shows it for certain | Wrong. A test gives evidence, never proof. |
| B. The data favor "fewer than 60%" | **Correct.** This is how Data 8 says "reject the null." |
| C. If 60% were true, 106 or fewer would be rare | **Correct.** That's what a small p-value means, said in the story's words. |
| D. 53% of all residents | Wrong. 53% is the **sample's** share. The test is about all residents, and it doesn't estimate their share. |
| E. Switch to a 1% cutoff | Wrong. The cutoff is set **before** looking at the p-value. Changing it afterward is p-hacking. |

**Step 7. (g) Check the sign.** Under the alternative, the count is low, so count - 120 is **negative**. Small (very negative) values favor the alternative, not large positive ones. False.

**Your routine for any one-sample test:**

1.  Draw the two boxes. Hypotheses go in the big box. Cross out choices about the sample.
2.  The null is the one with exact chances. Simulate only that.
3.  Ask "if the alternative is true, is the statistic big or small?" Distances (absolute values, TVD) only fit "different."
4.  Match the tail: small means `<=`, big means `>=`.
5.  Sanity check: a p-value of 1, or near 1, is a sign to recheck units and direction.

**How to spot it:** a claimed percentage for a whole population, one random sample, and a claim that the true share is higher or lower.

## More practice

This problem comes from the Chapter 11 practice set, `data8_ch11_testing_hypotheses_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
