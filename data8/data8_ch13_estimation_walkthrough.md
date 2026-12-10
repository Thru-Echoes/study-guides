# UC Berkeley Data 8, Chapter 13 (Estimation): A Bootstrap Confidence Interval for the Median, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 13: percentiles, the bootstrap, confidence intervals, and using an interval to test a hypothesis.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

A scooter company takes a random sample of 120 rides in Berkeley and records how long each lasted.

`rides` has one row per ride and one column, `Minutes` (float). Most rides are short and a few are long, so the median is a better summary than the average:

| Minutes |
|---------|
| 4.1     |
| 25.8    |
| 9.4     |

*... (117 rows omitted)*

## The problem

Fill in the blanks so `bootstrap_medians` returns 2,000 bootstrapped medians of `rides`, using Data 8's `percentile(50, ...)` for each median. Then fill in the last two lines to make a **90%** confidence interval for the median ride time of all rides.

``` python
def one_resampled_median():
    resample = rides.___[A]___
    return ___[B]___

def bootstrap_medians():
    medians = make_array()
    for i in np.arange(2000):
        medians = ___[C]___
    return medians

medians = bootstrap_medians()
lower = percentile(___[D]___, medians)
upper = percentile(___[E]___, medians)
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

- **iv.** Fill in blank \[D\].

- **v.** Fill in blank \[E\].

## Step-by-step solution

**Answers:** \[A\] `sample()` \[B\] `percentile(50, resample.column('Minutes'))` \[C\] `np.append(medians, one_resampled_median())` \[D\] `5` \[E\] `95`. The 90% interval comes out about 6.2 to 10.4 minutes.

**How you'd know to start:** every bootstrap has the same moves: resample, compute the statistic on the **resample**, save it, repeat. Then take percentiles. Find the line for each move.

**The big idea of Chapter 13.** You want to know how much the median would change if you took a new sample of rides, but you only have one sample and can't go back to the population. So you let the sample **stand in for the population**. Drawing from it with replacement, the same number of times, makes new samples that look like ones you might have gotten. The spread of their medians shows how far off one sample's median tends to be, and the middle 90% of them is the interval.

**Picture it.** The real world on the left can't be repeated. The bootstrap world on the right can.

``` text
 REAL WORLD (once)                    BOOTSTRAP WORLD (2,000 times)
 all rides in Berkeley                the 120 rides in `rides`
        |                                    |
        |  one random sample of 120          |  draw 120 WITH replacement
        v                                    v
 `rides`, median 8.0                  a resample, median 7.6 (say)
                                      another,    median 8.4
                                      another,    median 8.0  ... x2,000
                                             |
                                             v
                                   middle 90% of the medians = the interval
```

**Step 1. \[A\]: the resample.** The same size as the sample, drawn with replacement. `sample()` with nothing inside does exactly that: as many rows as the table has, with replacement by default.

| Choice for \[A\] | Verdict |
|----|----|
| `sample()` | Correct. 120 rows, with replacement. `sample(120)` is the same thing. |
| `sample(120, with_replacement=False)` | Wrong. It draws all 120 rides exactly once, so every "resample" is the original sample reshuffled, with the same median every time. |
| `sample(2000)` | Wrong. 2,000 is the number of **resamples**, not their size. Bigger resamples make the medians vary too little, so the interval comes out too narrow. |
| `sample(12)` | Wrong. Smaller resamples make the medians vary too much, so the interval comes out too wide. |

**Step 2. \[B\]: the statistic, on the resample.** The median is the 50th percentile. It must use `resample`, not `rides`.

| Choice for \[B\] | Verdict |
|----|----|
| `percentile(50, resample.column('Minutes'))` | Correct |
| `percentile(50, rides.column('Minutes'))` | Wrong. It's the sample's median, 8.0, every time. |
| `resample.column('Minutes')` | Wrong. That's 120 numbers, not one median. |

**Step 3. \[C\]: save every median.** Call the function once per pass and save the result by **reassigning** `medians`.

| Choice for \[C\] | Verdict |
|----|----|
| `np.append(medians, one_resampled_median())` | Correct. Builds the array one median at a time. |
| `one_resampled_median()` | Wrong. `medians` holds only the last median. |
| `np.append(medians, one_resampled_median)` | Wrong. Without `()` the function is never called. |

**Step 4. \[D\] and \[E\]: which percentiles.** A 90% interval keeps the middle 90% and leaves 10% out, so 5% in each tail.

``` text
 2,000 bootstrapped medians
          ##########
       ################
    ######################
 ///########################///
 ---+--------------------+-----
    5th                 95th
  5% out              5% out     middle 90% = the interval
```

| Choice for \[D\] and \[E\] | Verdict                                   |
|----------------------------|-------------------------------------------|
| 5 and 95                   | Correct. 5% left out on each side.        |
| 10 and 90                  | Wrong. That's an 80% interval.            |
| 0 and 90                   | Wrong. It puts the whole 10% in one tail. |
| 2.5 and 97.5               | Wrong. That's a 95% interval.             |

``` python
def one_resampled_median():
    resample = rides.sample()
    return percentile(50, resample.column('Minutes'))

def bootstrap_medians():
    medians = make_array()
    for i in np.arange(2000):
        medians = np.append(medians, one_resampled_median())
    return medians

medians = bootstrap_medians()
lower = percentile(5, medians)
upper = percentile(95, medians)
lower
# Output: near 6.2 (within 0.4)
upper
# Output: near 10.4 (within 0.5)
```

**What the bug looks like:** each common mistake leaves a mark you can see.

- \[C\] without `np.append`: each pass replaces `medians` with one new median, so after the loop it's a single number, and `percentile` fails.

``` python
percentile(5, one_resampled_median())
# Error: TypeError: object of type 'numpy.float64' has no len()
```

- `with_replacement=False` in \[A\]: every resample has the sample's median, so the interval collapses to one number, from 8.0 to 8.0.

``` python
no_replacement = rides.sample(120, with_replacement=False)
percentile(50, no_replacement.column('Minutes'))
# Output: 8.0
```

**Gotcha:** `percentile(50, ...)` and `np.median(...)` can disagree. The sample has 120 rides, an even number, so `np.median` averages the two middle rides.

``` python
percentile(50, rides.column('Minutes'))
# Output: 8.0
np.median(rides.column('Minutes'))
# Output: about 8.1
```

**Your routine for any bootstrap:**

1.  Resample: same size as the sample, **with** replacement. `tbl.sample()` does both.
2.  Compute the statistic on the **resample**.
3.  Save it with `stats = np.append(stats, ...)`, inside a loop that runs once per resample.
4.  Percentiles: 50 - level / 2 and 50 + level / 2.
5.  Sanity check: an interval of zero width usually means no replacement, and an error from `percentile` often means the loop kept one number instead of building an array.

**How to spot it:** one random sample, a population number you can't compute (a median, a mean, a proportion), and "confidence interval."

## More practice

This problem comes from the Chapter 13 practice set, `data8_ch13_estimation_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
