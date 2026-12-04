# UC Berkeley Data 8, Chapter 13 (Estimation): A Bootstrap Confidence Interval for the Median, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 13: percentiles, the bootstrap, confidence intervals, and using an interval to test a hypothesis.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

A scooter company takes a random sample of 120 rides in Berkeley and records how long each lasted. You don't need to follow it. It just builds the made-up sample, `rides`.

``` python
spot = (np.arange(120) * 0.6180339887 + 0.31) % 1
rides = Table().with_column('Minutes', np.round(2 + 28 * spot ** 2.2, 1))
```

`rides` has one row per ride and one column, `Minutes` (float). Most rides are short and a few are long, so the median is a better summary than the average:

| Minutes |
|---------|
| 4.1     |
| 25.8    |
| 9.4     |

*... (117 rows omitted)*

## The problem

Fill in the blanks so `bootstrap_medians` returns 2,000 bootstrapped medians of `rides`. Then fill in the last two lines to make an **80%** confidence interval for the median ride time of all rides.

``` python
def bootstrap_medians():
    stats = ___[A]___
    for i in np.arange(___[B]___):
        new_sample = rides.sample(k=___[C]___, with_replacement=___[D]___)
        new_median = percentile(___[E]___, new_sample.column('Minutes'))
        ___[F]___
    return stats

medians = bootstrap_medians()
lower = percentile(___[G]___, medians)
upper = percentile(___[H]___, medians)
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

- **iv.** Fill in blank \[D\].

- **v.** Fill in blank \[E\].

- **vi.** Fill in blank \[F\].

- **vii.** Fill in blank \[G\].

- **viii.** Fill in blank \[H\].

## Step-by-step solution

**Answers:** \[A\] `make_array()` \[B\] `2000` \[C\] `120` \[D\] `True` \[E\] `50` \[F\] `stats = np.append(stats, new_median)` \[G\] `10` \[H\] `90`. The 80% interval comes out about 6.5 to 9.5 minutes.

**How you'd know to start:** every bootstrap has the same four moves: start an empty array, resample, compute the statistic on the **resample**, save it. Then take percentiles.

**The big idea of Chapter 13.** You want to know how much the median would change if you took a new sample of rides, but you only have one sample and can't go back to the population. So you let the sample **stand in for the population**. Drawing from it with replacement, the same number of times, makes new samples that look like ones you might have gotten. The spread of their medians shows how far off one sample's median tends to be, and the middle 80% of them is the interval.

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
                                   middle 80% of the medians = the interval
```

**Step 1. \[A\] and \[F\]: start empty, then save every median.** Start with `make_array()`. Save each new median by **reassigning** `stats`. `np.append` makes a new array and leaves `stats` alone.

| Choice for \[F\] | Verdict |
|----|----|
| `stats = np.append(stats, new_median)` | Correct. Builds the array one median at a time. |
| `np.append(stats, new_median)` | Wrong. It runs without an error, but the result is thrown away, so `stats` stays empty. |
| `stats = new_median` | Wrong. It keeps only the last median. |

**Step 2. \[B\]: how many resamples.** 2,000, the number the question asks for. More resamples make the histogram smoother, but they don't make the interval narrower.

**Step 3. \[C\] and \[D\]: the resample.** The same size as the sample, drawn with replacement.

| Choice for \[C\] and \[D\] | Verdict |
|----|----|
| `k=120, with_replacement=True` | Correct. Same size as the sample, so the medians vary as much as real samples of 120 would. |
| `k=120, with_replacement=False` | Wrong. It draws all 120 rides exactly once, so every "resample" is the original sample reshuffled, with the same median every time. |
| `k=2000, with_replacement=True` | Wrong. 2,000 is the number of **resamples**, not their size. Bigger resamples make the medians vary too little, so the interval comes out too narrow. |
| `k=12, with_replacement=True` | Wrong. Smaller resamples make the medians vary too much, so the interval comes out too wide. |

**Step 4. \[E\]: the statistic.** The median is the 50th percentile, so `percentile(50, ...)`. It must be computed on `new_sample`, the resample, not on `rides`.

**Step 5. \[G\] and \[H\]: which percentiles.** An 80% interval keeps the middle 80% and leaves 20% out, so 10% in each tail.

``` text
 2,000 bootstrapped medians
          ##########
       ################
    ######################
 ///########################///
 ---+--------------------+-----
   10th                 90th
  10% out             10% out    middle 80% = the interval
```

| Choice for \[G\] and \[H\] | Verdict                                   |
|----------------------------|-------------------------------------------|
| 10 and 90                  | Correct. 10% left out on each side.       |
| 20 and 80                  | Wrong. That keeps only the middle 60%.    |
| 0 and 80                   | Wrong. It puts the whole 20% in one tail. |
| 5 and 95                   | Wrong. That's a 90% interval.             |

``` python
def bootstrap_medians():
    stats = make_array()
    for i in np.arange(2000):
        new_sample = rides.sample(k=120, with_replacement=True)
        new_median = percentile(50, new_sample.column('Minutes'))
        stats = np.append(stats, new_median)
    return stats

medians = bootstrap_medians()
lower = percentile(10, medians)
upper = percentile(90, medians)
lower
# Output: near 6.5 (within 0.4)
upper
# Output: near 9.5 (within 0.4)
```

**What the bug looks like:** each common mistake leaves a mark you can see.

- Forgot to reassign in \[F\]: `stats` stays empty, and `percentile` fails.

``` python
percentile(10, make_array())
# Error: IndexError: list index out of range
```

- `with_replacement=False` in \[D\]: every resample has the sample's median, so the interval collapses to one number, from 8.0 to 8.0.

``` python
no_replacement = rides.sample(k=120, with_replacement=False)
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

1.  Empty array, then a loop for the number of resamples.
2.  Resample: same size as the sample, **with** replacement.
3.  Compute the statistic on the **resample**, and save it with `stats = np.append(stats, ...)`.
4.  Percentiles: (100 - level) / 2 and 100 minus that.
5.  Sanity check: an interval of zero width means no replacement, and an error from `percentile` means nothing was saved.

**How to spot it:** one random sample, a population number you can't compute (a median, a mean, a proportion), and "confidence interval."

## More practice

This problem comes from the Chapter 13 practice set, `data8_ch13_estimation_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
