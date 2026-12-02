# Data 8 (Data C8, CS C8, Stat C8, Info C8) Study Guide: UC Berkeley Practice Problems with Solutions

Free practice for UC Berkeley Data 8 (Data8), Foundations of Data Science, also listed as Data C8, CS C8, Stat C8, and Info C8. The guides follow *Computational and Inferential Thinking* by Ani Adhikari, John DeNero, and David Wagner. These guides are my own and aren't affiliated with or endorsed by the course.

| PDF | What it is |
|---|---|
| [Data 8 Study Guide (2025)](data8_uc_berkeley_study_guide_2025.pdf) | Practice problems with solutions on the questions students most often find tricky. |

## What's inside

- Python programming with tables and arrays
- Probability
- Standard units and data transformations
- Correlation and linear regression
- Hypothesis testing and p-values
- Confidence intervals

## Sample problem with a step-by-step solution

A table `video_insights` has one row per video, with columns `Views` (views in the first 24 hours) and `Trend Rank` (the highest trending position, where 1 is the top).

1. Fill in the last line so `calc_su` returns its input array in standard units.
2. Use it to find the correlation between `Views` and `Trend Rank`.

```python
def calc_su(array):
    mean_a = np.mean(array)
    sd = np.std(array)
    ...

views_in_su = calc_su(...)
trends_in_su = calc_su(...)
corr_value = ...
```

<details>
<summary><strong>Step-by-step solution</strong></summary>

**Standard units** means subtract the mean, then divide by the standard deviation. After that, the array has mean 0 and SD 1.

```python
def calc_su(array):
    mean_a = np.mean(array)
    sd = np.std(array)
    return (array - mean_a) / sd

views_in_su = calc_su(video_insights.column("Views"))
trends_in_su = calc_su(video_insights.column("Trend Rank"))
corr_value = np.mean(views_in_su * trends_in_su)
```

**Why the last line works:** once both variables are in standard units, the correlation $r$ is the average of their products. Each SD is already 1, so there's nothing left to divide by.

**Tips:**
- Make sure the column is numeric. You can't do math on a string column like `Title`.
- Use `np.std`, the SD Data 8 uses, so the result has SD exactly 1.
- Data 8 uses the `datascience` library, so you write `table.column("Views")`. In pandas, you'd write `df["Views"]`. The idea is the same.

</details>

## How to use it

Try each problem on paper before you look at the solution. If you get stuck, write down where you got stuck. That's the idea to review.

## Want 1:1 help?

I tutor Data 8 one on one. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring).

Studying with classmates? Book together and you each get 50% off a one-hour session, for up to 5 discounted hours per person, through December 18, 2026.
