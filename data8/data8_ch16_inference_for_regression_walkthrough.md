# UC Berkeley Data 8, Chapter 16 (Inference for Regression): Bootstrapping the Regression Slope and Testing for No Association, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 16: the regression model, bootstrapping the slope, testing whether the true slope is 0, and intervals for predictions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

A cafe records the high temperature and the number of iced drinks it sold on each of 40 days. It builds the made-up table `shop`.

``` python
spot = (np.arange(40) * 0.6180339887 + 0.3) % 1
temp = np.round(55 + 40 * spot)
drinks = np.round(2.5 * temp - 60 + 18 * np.sin(np.arange(40) * 1.7))
shop = Table().with_columns('Temp', temp, 'Drinks', drinks)

def su(arr):
    return (arr - np.mean(arr)) / np.std(arr)
```

`shop` has one row per day, with columns `Temp` (float) and `Drinks` (float).

| Temp | Drinks |
|------|--------|
| 67   | 108    |
| 92   | 188    |
| 76   | 125    |

*... (37 rows omitted)*

## The problem

Fill in the blanks to bootstrap the slope 1000 times and build a 95% interval.

``` python
slopes = make_array()
for i in np.arange(1000):
    resample = ___[A]___
    slopes = ___[B]___
left = ___[C]___
right = percentile(97.5, slopes)
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

## Step-by-step solution

**Answers:** \[A\] `shop.sample()` \[B\] `np.append(slopes, slope(resample))` \[C\] `percentile(2.5, slopes)`. The interval comes out near (2.3, 3.0), and 0 is far outside it. Your numbers will differ a little, because the resamples are random.

**How you'd know to start:** every bootstrap loop has the same three moves: **resample**, compute the statistic on the resample, **append**.

**The big idea of Chapter 16.** Behind the scatter plot there is a **true line**, and each day's drink count is that line plus random noise. The slope you compute from 40 days is one noisy estimate of the true slope, and another 40 days would give a slightly different one. The question is whether the true slope could be 0, meaning no linear association at all. The tool is the Chapter 13 bootstrap, applied to **rows** so each temperature stays with its drink count: refit the line on each resample, and the middle 95% of those slopes is the interval for the true slope.

**Picture it.** Resampling rows keeps every (Temp, Drinks) pair together. Some days show up twice, some not at all, and the line tilts a little.

``` text
 shop (40 days)            one resample (40 rows, with replacement)
 Temp  Drinks              Temp  Drinks
 67    108                 92    188     <- day 2
 92    188       --->      67    108     <- day 1
 76    125                 92    188     <- day 2 again
 ...                       ...           (day 3 left out this time)
 slope 2.69                slope 2.61 (for example), then 2.77, ... x1,000
```

The loop calls `slope`, a function that takes a **table**, so it works on every resample:

``` python
def slope(tbl):
    t = tbl.column('Temp')
    d = tbl.column('Drinks')
    r = np.mean(su(t) * su(d))
    return r * np.std(d) / np.std(t)
```

**Step 1. Blank \[A\]: the resample.** It must be the **same size** as the original (40 rows) and drawn **with replacement**. `shop.sample()` does both by default.

| Choice for \[A\] | Verdict |
|----|----|
| `shop.sample()` | Correct. 40 rows, with replacement. |
| `shop.sample(shop.num_rows)` | Also correct. The same thing, written out. |
| `shop` | Wrong. No resampling, so every slope is 2.69 and the interval has width 0. |
| `shop.sample(with_replacement=False)` | Wrong. It's the same 40 rows reshuffled, so the slope never changes. |
| `shop.sample(1000)` | Wrong. 1,000 rows is far more than 40, so the slopes barely vary and the interval comes out too narrow. |
| `shop.sample(40, with_replacement=True).column('Temp')` | Wrong. `slope` needs a table with both columns, not one array. |

**Step 2. Blank \[B\]: compute on the resample, and save.**

| Choice for \[B\] | Verdict |
|----|----|
| `np.append(slopes, slope(resample))` | Correct |
| `np.append(slopes, slope(shop))` | Wrong. It refits the original data every time, so all 1,000 slopes are 2.69. |
| `slope(resample)` | Wrong. `slopes` becomes one number, and only the last slope survives. |
| `np.append(slope(resample))` | Error. `np.append` needs the array and the new value. |

**Step 3. Blank \[C\]: the left end.** A 95% interval leaves 5% out, 2.5% in each tail. Data 8's `percentile` takes a number from 0 to 100, so 2.5.

``` python
slopes = make_array()
for i in np.arange(1000):
    resample = shop.sample()
    slopes = np.append(slopes, slope(resample))
left = percentile(2.5, slopes)
right = percentile(97.5, slopes)
left
# Output: near 2.33 (within 0.1)
right
# Output: near 3.0 (within 0.15)
```

``` text
 1,000 bootstrapped slopes
               #######
            #############
         ###################
 0    ///#####################///
 |------+-----------------------+-----
 0     2.33                    3.0
 0 is far to the left of the interval, so reject "true slope = 0"
```

**What the bug looks like:**

- No resampling (\[A\] is `shop`, or no replacement): every slope is identical, so the "interval" is one number.

``` python
round(slope(shop.sample(with_replacement=False)), 6) == round(slope(shop), 6)
# Output: True
```

- `percentile(0.025, slopes)` instead of 2.5: no error, but it returns the very smallest slope, the 0.025th percentile, so the interval comes out too wide on the left.

``` python
percentile(0.025, slopes) == min(slopes)
# Output: True
```

**Step 4. Use the interval as a test.** The null says the true slope is 0 (no linear association). The levels match (95% goes with a 5% cutoff), and 0 is outside (2.33, 3.0), so reject. Warmer days go with more iced drinks. If the interval had been a 90% interval, you could only test at a 10% cutoff.

**Your routine for bootstrapping a slope (or any statistic of a table):**

1.  Write the statistic as a function of a **table**.
2.  Resample the **rows**, same size, with replacement: `tbl.sample()`.
3.  Compute on the resample and save with `x = np.append(x, ...)`.
4.  Percentiles (100 - level) / 2 and 100 minus that, on a 0 to 100 scale.
5.  Check that the level matches the cutoff, then ask whether 0 is in the interval.

**How to spot it:** "bootstrap," a regression slope, and "is there a linear association?" or "is the true slope 0?"

## More practice

This problem comes from the Chapter 16 practice set, `data8_ch16_inference_for_regression_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
