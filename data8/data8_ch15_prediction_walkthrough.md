# UC Berkeley Data 8, Chapter 15 (Prediction): The Regression Line: Correlation, Slope, and Intercept, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 15: correlation, the regression line, least squares, `minimize`, and reading residuals.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

A tutor records how many hours each of 60 students studied for an exam and their score.

`study` has one row per student, with columns `Hours` (float) and `Score` (float).

| Hours | Score |
|-------|-------|
| 2.8   | 56.2  |
| 8.4   | 83.1  |
| 4.9   | 58.6  |

*... (57 rows omitted)*

## The problem

**IMPORTANT:** This tests the same idea as a question on the Spring 2026 final.

`get_line` takes two arrays, `x` and `y`, and returns an array with the slope and the intercept of the regression line predicting `y` from `x`. `su` converts an array to standard units. Fill in the blanks.

``` python
def get_line(x, y):
    r = ___[A]___
    slope = ___[B]___
    intercept = ___[C]___
    return make_array(slope, intercept)

line = get_line(study.column('Hours'), study.column('Score'))
slope = line.item(0)
intercept = line.item(1)
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

**iv.** Describe what `get_line(study.column('Score'), study.column('Hours'))` returns. No numbers are needed.

## Step-by-step solution

**Answers:** \[A\] `np.mean(su(x) * su(y))` \[B\] `r * np.std(y) / np.std(x)` \[C\] `np.mean(y) - slope * np.mean(x)`. Running the code on the 60 rows of `study` gives r about 0.92, a slope of about 3.93 points per hour, and an intercept of about 45.39 points. These numbers come from the computer, not from you: parts i to iii ask only for code. iv: the slope and intercept of the line predicting **Hours** from Score, a different line.

**How you'd know to start:** inside the function, `y` is always the thing being predicted and `x` the thing you predict from. Write every formula in terms of `x` and `y`, never `Hours` or `Score`.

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
| `np.mean(su(x) * su(y))` | Correct |
| `np.mean(x * y)` | Wrong. Without standard units, the answer depends on the units (hours, points) and isn't between -1 and 1. |
| `np.mean(su(x)) * np.mean(su(y))` | Wrong. Each average of standard units is 0, so this is always 0. Multiply first, then average. |
| `np.sum(su(x) * su(y))` | Wrong. That's 60 times r. |

**Step 2. Blank \[B\]: the slope.** In standard units, 1 SD of Hours predicts r SDs of Score. Converting to original units: r × SD of Score points per SD of Hours hours, so r × SD(y) / SD(x). For `study`, y is `Score`, the thing being predicted.

| Choice for \[B\] | What it gives | Verdict |
|----|----|----|
| `r * np.std(y) / np.std(x)` | slope about 3.93 points per hour | Correct |
| `r * np.std(x) / np.std(y)` | slope about 0.22 | Wrong. Upside down: hours per point, the wrong units. |
| `r * np.mean(y) / np.mean(x)` | slope about 11.3 | Wrong. Averages decide where the line sits, not how steep it is. |
| `r` | slope about 0.92 | Wrong outside standard units. That's only the slope after converting both to standard units. |

**Unit check:** for `study` the slope must be in points per hour. `np.std(y)` is in points and `np.std(x)` is in hours, so y over x has the right units and x over y doesn't. Units can't rule out the means ratio, though: it's also points per hour. What rules it out is the idea itself: SDs set how steep the line is, and means set where it sits.

**Step 3. Blank \[C\]: the intercept.** The regression line always passes through the point of averages, (mean of x, mean of y). Plug that point into y = slope × x + intercept and solve for the intercept.

| Choice for \[C\] | Verdict |
|----|----|
| `np.mean(y) - slope * np.mean(x)` | Correct. About 45.39. |
| `np.mean(y) + slope * np.mean(x)` | Wrong sign. About 88.5, so the line misses the point of averages. |
| `np.mean(y) - slope * np.mean(y)` | Wrong. It puts y's mean in the x spot, giving about -196. |
| `np.mean(x) - slope * np.mean(y)` | Wrong. That has the roles of x and y swapped. |

``` python
def get_line(x, y):
    r = np.mean(su(x) * su(y))
    slope = r * np.std(y) / np.std(x)
    intercept = np.mean(y) - slope * np.mean(x)
    return make_array(slope, intercept)

x = study.column('Hours')
y = study.column('Score')
np.mean(su(x) * su(y))
# Output: about 0.92
line = get_line(x, y)
slope = line.item(0)
intercept = line.item(1)
slope
# Output: about 3.93
intercept
# Output: about 45.39
```

**Step 4. iv: swap the arguments, get a different line.** Now `x` is Score and `y` is Hours, so the function builds the line predicting Hours from Score. r is the same, but the slope becomes r × SD(Hours) / SD(Score), which is **not** 1 / 3.93.

``` python
other = get_line(study.column('Score'), study.column('Hours'))
round(other.item(0), 3)
# Output: 0.217
round(1 / slope, 3)
# Output: 0.254
```

**What the bug looks like:** the fastest check is that the line passes through the point of averages. Plug in the mean of `Hours`. If you don't get the mean of `Score` back, \[C\] is wrong. This check can't catch a wrong \[B\], because \[C\] builds the intercept from whatever slope \[B\] gives, and that line still passes through the point of averages.

``` python
round(slope * np.mean(x) + intercept, 2) == round(np.mean(y), 2)
# Output: True
```

A second check: r is always between -1 and 1. For these data, an average of raw products lands far outside that range, so a value outside it means \[A\] is wrong, most often because it skipped standard units.

**Regression to the mean, in one line.** A student who studied 2 SDs more than average is predicted to score only r × 2, about 1.85 SDs, above average. Unless r is 1 or -1, every prediction is closer to average than its input, except an input right at the average, which predicts the average. That's also why predicting Hours from Score needs its own line, with SD(Hours) / SD(Score), instead of solving this line for Hours.

**Your routine for any regression line:**

1.  Name y, the thing being predicted, and x.
2.  r = average of su(x) × su(y).
3.  slope = r × SD(y) / SD(x). Check the units: y units per x unit.
4.  intercept = mean(y) - slope × mean(x).
5.  Sanity check: r is between -1 and 1, and the line passes through (mean of x, mean of y).

**How to spot it:** two numerical columns, "predict" one from the other, and code with r, slope, and intercept to fill in.

## More practice

This problem comes from the Chapter 15 practice set, `data8_ch15_prediction_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
