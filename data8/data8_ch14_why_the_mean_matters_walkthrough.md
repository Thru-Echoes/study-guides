# UC Berkeley Data 8, Chapter 14 (Why the Mean Matters): The Central Limit Theorem: Simulating the Distribution of a Sample Mean, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 14: the mean and the median, the SD, Chebyshev's bounds, standard units, the normal curve, the Central Limit Theorem, and choosing a sample size.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The problem

A ferry line's 20,000 trips last year are the population, in the table `ferry` with one column, `Delay`, in minutes. Most trips are on time or nearly so, and a few are very late: the average delay is about 7.5 minutes, the median about 3.7, and the SD about 8.5.

Fill in the blanks so `one_sample_mean(n)` returns the average delay of a random sample of that many trips, drawn without replacement, and `many_means(n)` returns 2,000 of those averages.

``` python
def one_sample_mean(n):
    sample = ferry.sample(___[A]___, with_replacement=False)
    return ___[B]___

def many_means(n):
    means = make_array()
    for i in np.arange(2000):
        means = ___[C]___
    return means

means_100 = many_means(100)
means_400 = many_means(400)
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

**iv.** About where are `means_100` and `means_400` centered, and about how many times as spread out is `means_100` as `means_400`?

## Step-by-step solution

**Answers:** \[A\] `n` \[B\] `np.mean(sample.column('Delay'))` \[C\] `np.append(means, one_sample_mean(n))`. iv. Both are centered near the population average, 7.5 minutes. `means_100` is about twice as spread out: about 0.85 against 0.43.

**How you'd know to start:** a simulation of a statistic always has the same moves: draw one sample, compute the statistic on **that sample**, save it, repeat. Find the line for each move.

**The big idea of Chapter 14.** One sample's average is just one number, and a different sample would give a different one. To see how much it can vary, pretend you can draw sample after sample from the population and look at all the averages together. The Central Limit Theorem says what you'll see: for a large random sample, the averages pile up in a bell shape around the population average, even when the population itself is skewed. The SD of that bell is the population SD divided by √(sample size), so a sample four times as big gives averages half as spread out.

**Picture it.** The population is skewed. The averages of large samples from it are much less skewed, close to a bell.

``` text
 POPULATION: 20,000 delays            2,000 AVERAGES OF 400 DELAYS
 (skewed, average 7.5, SD 8.5)        (bell-shaped, center 7.5, SD 8.5 / 20)

 #                                                 ###
 ##                                              #######
 ###                                            #########
 #####                                        #############
 ########__________                         #################
 0    10    20    30 minutes             6.5    7.5    8.5 minutes
```

**Step 1. \[A\]: the sample size.** Each sample has `n` trips, the function's input.

| Choice for \[A\] | Verdict |
|----|----|
| `n` | Correct. 100 trips for `many_means(100)`, 400 for `many_means(400)`. |
| `2000` | Wrong. 2,000 is the number of **samples**, not their size. |
| `20000` | Wrong. Without replacement, that's the whole population every time, so every average is 7.5. |

**Step 2. \[B\]: the statistic, on the sample.** Average the `Delay` column of `sample`, not of `ferry`.

| Choice for \[B\] | Verdict |
|----|----|
| `np.mean(sample.column('Delay'))` | Correct |
| `np.mean(ferry.column('Delay'))` | Wrong. That's the population average, the same every time. |
| `sample.column('Delay')` | Wrong. That's `n` numbers, not one average. |

**Step 3. \[C\]: save every average.** Call the function once per pass and save the result by **reassigning** `means`.

| Choice for \[C\] | Verdict |
|----|----|
| `np.append(means, one_sample_mean(n))` | Correct |
| `one_sample_mean(n)` | Wrong. `means` keeps only the last average. |
| `np.append(means, one_sample_mean)` | Wrong. Without `(n)`, the function is never called. |

**Step 4. iv.** Both sets of averages center at the population average. Their SDs are about 8.5 / √100 = 0.85 and 8.5 / √400 = 0.425, and √400 / √100 = 2. The √n rule is exact for draws with replacement. Without replacement it's a close approximation here, since even 400 trips are a small part of 20,000.

``` python
def one_sample_mean(n):
    sample = ferry.sample(n, with_replacement=False)
    return np.mean(sample.column('Delay'))

def many_means(n):
    means = make_array()
    for i in np.arange(2000):
        means = np.append(means, one_sample_mean(n))
    return means

means_100 = many_means(100)
means_400 = many_means(400)
np.mean(means_400)
# Output: near 7.5 (within 0.1)
np.std(means_100) / np.std(means_400)
# Output: near 2 (within 0.2)
```

**What the bug looks like:** each common mistake leaves a mark you can see.

- \[B\] uses `ferry` instead of `sample`: every average is the same, so the SD of the averages is 0.

``` python
round(np.std(make_array(np.mean(ferry.column('Delay')), np.mean(ferry.column('Delay')))), 6)
# Output: 0.0
```

- \[C\] without `np.append`: after the loop, `means` is one number, and `np.std` of it is 0 instead of about 0.85.

**Your routine for simulating any statistic:**

1.  Write a function that draws **one** sample and returns the statistic of that sample.
2.  Loop: call it, and save the result with `x = np.append(x, ...)`.
3.  Look at the histogram of the saved values: its center, its spread and its shape.
4.  For the mean of a large random sample, expect roughly a bell centered at the population average, with SD about population SD / √(sample size) when the sample is a small part of the population.

**How to spot it:** a population table, "a random sample of n," and a question about how the **average** varies, its shape, its center or its SD.

## More practice

This problem comes from the Chapter 14 practice set, `data8_ch14_why_the_mean_matters_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
