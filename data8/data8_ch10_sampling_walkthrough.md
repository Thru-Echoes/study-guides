# UC Berkeley Data 8, Chapter 10 (Sampling and Empirical Distributions): Simulating a Sample Count with sample_proportions, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 10: probability and empirical distributions, the law of averages, sampling with and without replacement, parameters and statistics, and simulating a statistic.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The problem

A huge bag of candy is 30% red and 70% green, so drawing 100 candies at random is like drawing with replacement. You want the chance that the sample has **20 or fewer** red ones. Fill in the blanks.

``` python
model = make_array(0.3, 0.7)
red_counts = make_array()
for i in np.arange(10000):
    proportions = ___[A]___
    red_counts = np.append(red_counts, ___[B]___)

np.count_nonzero(___[C]___) / 10000
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

**iv.** In one run of the finished code, 163 of the 10,000 simulated counts were 20 or fewer. Which is closest to the answer?

- A. 0.20
- B. 0.10
- C. 0.01
- D. 0

## Step-by-step solution

**Answers:** \[A\] `sample_proportions(100, model)` \[B\] `np.round(proportions.item(0) * 100)` \[C\] `red_counts <= 20`. For iv, C, about 0.016.

**How you'd know to start:** a model with chances for each category ("30% red, 70% green") means `sample_proportions`. "20 or fewer" means `<= 20`.

**The big idea of Chapter 10.** A statistic (here, the number of red candies in a sample) can come out different each time you draw a new sample. To see how it behaves, you draw thousands of samples from a population you know, compute the statistic for each one, and look at the pile of results. That pile, the **empirical distribution of the statistic**, answers "how often would I see 20 or fewer red?"

**Picture it.** One loop pass makes one sample and keeps one number. The loop builds the pile.

``` text
 model: 30% red, 70% green
        |
        |  sample_proportions(100, model)          [A]
        v
 array([0.27, 0.73])     one sample, as proportions
        |
        |  np.round(proportions.item(0) * 100)     [B]
        v
 27.0                    one red count, appended to red_counts
        |
        |  repeat 10,000 times, then ask:          [C]
        v
 what share of the 10,000 counts are 20 or fewer?
```

**Step 1. Blank \[A\]: one sample of 100.** `sample_proportions(100, model)` draws 100 candies from the 30/70 model and returns the share of each color, in the model's order.

``` python
model = make_array(0.3, 0.7)
proportions = sample_proportions(100, model)
```

| Choice for \[A\] | Verdict |
|----|----|
| `sample_proportions(100, model)` | Correct. One sample of 100 candies. |
| `sample_proportions(10000, model)` | Wrong. That's one huge sample, not a sample of 100. 10,000 is the number of **repetitions**, which the loop already handles. |
| `np.random.choice(model, 100)` | Wrong. It draws the numbers 0.3 and 0.7 themselves, not colors with those chances. |

**Step 2. Blank \[B\]: turn the proportions into one red count.** `.item(0)` is red because red is first in the model. Times 100 makes it a count. `np.round` cleans the decimal dust, since some counts come back as numbers like 28.999999999999996, which never equals 29.

``` python
one_count = np.round(proportions.item(0) * 100)
0 <= one_count <= 100
# Output: True
```

| Choice for \[B\] | Verdict |
|----|----|
| `np.round(proportions.item(0) * 100)` | Correct. The red count. |
| `proportions.item(0)` | Wrong units. A proportion like 0.27, but \[C\] compares with the count 20. |
| `np.round(proportions.item(1) * 100)` | Wrong color. Item 1 is green. |
| `proportions * 100` | Wrong. That's both colors' counts, two numbers, not one. |

**Step 3. Blank \[C\]: the chance.** "20 or fewer" includes 20, so `<= 20`. Count the matches and divide by the repetitions.

``` python
red_counts = make_array()
for i in np.arange(10000):
    proportions = sample_proportions(100, model)
    red_counts = np.append(red_counts, np.round(proportions.item(0) * 100))

np.count_nonzero(red_counts <= 20) / 10000
# Output: near 0.0165 (within 0.004)
```

| Choice for \[C\]   | Verdict                                               |
|--------------------|-------------------------------------------------------|
| `red_counts <= 20` | Correct                                               |
| `red_counts < 20`  | Wrong. It leaves out samples with exactly 20 red.     |
| `red_counts == 20` | Wrong. Only exactly 20, not "or fewer."               |
| `red_counts >= 20` | Wrong side. That's "20 or more," almost every sample. |

**What the bug looks like:** a units mistake doesn't crash. It gives an answer that's too clean. If \[B\] keeps the proportion, every value is at most 1, so every one is "20 or fewer" and the answer is exactly 1. If \[B\] takes green, the counts sit near 70, so the answer is 0 or almost exactly 0.

``` python
proportion_bug = make_array()
green_bug = make_array()
for i in np.arange(1000):
    proportions = sample_proportions(100, model)
    proportion_bug = np.append(proportion_bug, proportions.item(0))
    green_bug = np.append(green_bug, np.round(proportions.item(1) * 100))
np.count_nonzero(proportion_bug <= 20) / 1000
# Output: 1.0
np.count_nonzero(green_bug <= 20) / 1000
# Output: 0.0
```

**Step 4. Check it makes sense (iv).** You expect about 30 red. 20 or fewer is far below that, so it's rare, about 1 sample in 60. It's not 0, because chance can still give 20.

``` text
 red counts in 10,000 samples of 100

                 ######
              ############
          ####################
 ////##############################
 ---+-----------+-----------------
   20          30
  //// = 20 or fewer, about 1.6% of samples
```

| Choice for iv | Verdict |
|----|----|
| A. 0.20 | Too big. It mixes up the share of red you asked about (20 out of 100) with how often it happens. |
| B. 0.10 | Too big. 20 is well below the usual range of about 21 to 39. |
| C. 0.01 | **Correct.** Rare but possible. |
| D. 0 | Too small. Chance can give 20 or fewer, just rarely. |

**Your routine for any "simulate a statistic" question:**

1.  Name one simulated value in words (here, "the red count in one sample of 100").
2.  Write the line that makes **one sample**, then the line that turns it into **one number**.
3.  Check units: count against count, proportion against proportion.
4.  Loop, append, then count with the comparison that matches the words ("or fewer" is `<=`).
5.  Sanity check: an answer of exactly 0 or exactly 1 usually means the wrong units or the wrong category.

**How to spot it:** a population given as percentages for each category, a sample size, and "what's the chance the sample has ... or fewer."

## More practice

This problem comes from the Chapter 10 practice set, `data8_ch10_sampling_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
