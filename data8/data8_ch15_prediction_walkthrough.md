# UC Berkeley Data 8, Chapter 15 (Prediction): The Regression Line: Correlation, Slope, and Intercept, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 15: correlation, the regression line, least squares, `minimize`, and reading residuals.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

A tutor records how many hours each of 60 students studied for an exam and their score. It builds the made-up table `study`.

``` python
spot = (np.arange(60) * 0.6180339887 + 0.2) % 1
hours = np.round(1 + 9 * spot, 1)
score = np.round(45 + 4 * hours + 6 * np.sin(np.arange(60) * 2.3), 1)
study = Table().with_columns('Hours', hours, 'Score', score)
```

`study` has one row per student, with columns `Hours` (float) and `Score` (float).

| Hours | Score |
|-------|-------|
| 2.8   | 56.2  |
| 8.4   | 83.1  |
| 4.9   | 58.6  |

*... (57 rows omitted)*

## The problem

**IMPORTANT:** This is very similar to a question on the Spring 2026 final.

Fill in the blanks to compute the regression line predicting `Score` from `Hours`. You may use `su` (which converts an array to standard units), `np.mean`, `np.std`, `h`, and `s`, but no other functions, and you may not refer to `study`.

``` python
h = study.column('Hours')
s = study.column('Score')
r = ___[A]___
slope = r * ___[B]___
intercept = ___[C]___
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

## Step-by-step solution

**Answers:** \[A\] `np.mean(su(h) * su(s))` \[B\] `np.std(s) / np.std(h)` \[C\] `np.mean(s) - slope * np.mean(h)`. Here r is about 0.92, the slope about 3.93 points per hour, and the intercept about 45.39 points.

**How you'd know to start:** the list of allowed tools is the hint. `su` is there for r, and `np.std` is there for the slope.

**The big idea of the regression line.** In standard units, the regression line is as simple as a line can be: predicted y = r × x. Everything else is translation. The slope turns "r SDs of y per SD of x" back into the original units, and the intercept slides the line so it passes through the point of averages. If you remember those two sentences, you can rebuild the slope and intercept formulas.

**Picture it.** Two views of the same line.

``` text
 STANDARD UNITS                      ORIGINAL UNITS
 y_su                                Score
  |        /  slope r                 |          /  slope = r * SD(Score) / SD(Hours)
  |      /                            |        /
  |    /                         66.96+------*      <- the point of averages
  |  /                                |    / |         (5.49 hours, 66.96 points)
 -+/------- x_su                      |  /   |
  0 (the point of averages)           +------+------ Hours
                                            5.49
```

`su` turns an array into standard units:

``` python
def su(arr):
    return (arr - np.mean(arr)) / np.std(arr)
```

**Step 1. Blank \[A\]: r.** r is the average of the products of the two variables in standard units. When both are above average together, or below together, the product is positive and pushes r up.

| Choice for \[A\] | Verdict |
|----|----|
| `np.mean(su(h) * su(s))` | Correct |
| `np.mean(h * s)` | Wrong. Without standard units, the answer depends on the units (hours, points) and isn't between -1 and 1. |
| `np.mean(su(h)) * np.mean(su(s))` | Wrong. Each average of standard units is 0, so this is always 0. Multiply first, then average. |
| `np.sum(su(h) * su(s))` | Wrong. That's 60 times r. |

**Step 2. Blank \[B\]: the slope.** In standard units, 1 SD of Hours predicts r SDs of Score. Converting to original units: r × SD of Score points per SD of Hours hours, so r × SD(y) / SD(x). Here y is `Score`, the thing being predicted.

| Choice for \[B\] | What it gives | Verdict |
|----|----|----|
| `np.std(s) / np.std(h)` | slope about 3.93 points per hour | Correct |
| `np.std(h) / np.std(s)` | slope about 0.22 | Wrong. Upside down: hours per point, the wrong units. |
| `np.mean(s) / np.mean(h)` | slope about 12.2 | Wrong. Averages decide where the line sits, not how steep it is. |
| nothing (slope = r) | slope about 0.92 | Wrong outside standard units. That's only the slope after converting both to standard units. |

**Unit check:** the slope must be in points per hour. `np.std(s)` is in points and `np.std(h)` is in hours, so only s over h gives points per hour.

**Step 3. Blank \[C\]: the intercept.** The regression line always passes through the point of averages, (mean of x, mean of y). Plug that point into y = slope × x + intercept and solve for the intercept.

| Choice for \[C\] | Verdict |
|----|----|
| `np.mean(s) - slope * np.mean(h)` | Correct. About 45.39. |
| `np.mean(s) + slope * np.mean(h)` | Wrong sign. About 88.5, so the line misses the point of averages. |
| `np.mean(s) - slope * np.mean(s)` | Wrong. It mixes Score into the x spot, giving about -196. |
| `np.mean(h) - slope * np.mean(s)` | Wrong. That has the roles of x and y swapped. |

``` python
h = study.column('Hours')
s = study.column('Score')
r = np.mean(su(h) * su(s))
slope = r * np.std(s) / np.std(h)
intercept = np.mean(s) - slope * np.mean(h)
r
# Output: about 0.92
slope
# Output: about 3.93
intercept
# Output: about 45.39
```

**What the bug looks like:** the fastest check is that the line passes through the point of averages. Plug in the mean of `Hours`. If you don't get the mean of `Score` back, \[C\] (or \[B\]) is wrong.

``` python
round(slope * np.mean(h) + intercept, 2) == round(np.mean(s), 2)
# Output: True
```

A second check: r is always between -1 and 1. A value in the hundreds means \[A\] skipped standard units.

**Regression to the mean, in one line.** A student who studied 2 SDs more than average is predicted to score only r × 2, about 1.85 SDs, above average. Unless r is 1 or -1, predictions are always less extreme than the input. That's also why predicting Hours from Score needs its own line, with SD(Hours) / SD(Score), instead of solving this line for Hours.

**Your routine for any regression line:**

1.  Name y, the thing being predicted, and x.
2.  r = average of su(x) × su(y).
3.  slope = r × SD(y) / SD(x). Check the units: y units per x unit.
4.  intercept = mean(y) - slope × mean(x).
5.  Sanity check: r is between -1 and 1, and the line passes through (mean of x, mean of y).

**How to spot it:** two numerical columns, "predict" one from the other, and a list of allowed tools that includes standard units or SDs.

## More practice

This problem comes from the Chapter 15 practice set, `data8_ch15_prediction_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
