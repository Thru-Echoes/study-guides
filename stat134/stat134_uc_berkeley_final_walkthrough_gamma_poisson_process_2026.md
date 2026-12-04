# UC Berkeley Stat 134 Final Review: The Gamma Distribution, Chi-Square, and the Poisson Process, Step by Step

UC Berkeley Stat 134, Fall 2026. The final is Wednesday, December 16, 7 to 10 PM. Practice on every likely question type, from simpler versions to exam-sized ones. Every problem is original.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The problem

$`X`$ has the gamma distribution with shape 3 and rate 2. Let $`Y = 4X`$.

**(a)** Name the distribution of $`Y`$ and give its parameters.

**(b)** $`Z_1, \ldots, Z_6`$ are independent standard normals. Show that $`Z_1^2 + \cdots + Z_6^2`$ has the same distribution as $`Y`$.

**(c)** Find $`P(Y > 6)`$. Don't leave an integral in your answer.

## Step-by-step solution

**Answers:** (a) gamma, shape 3, rate $`\frac12`$. (b) Both are chi-square with 6 degrees of freedom. (c) $`e^{-3}\left(1 + 3 + \frac92\right) = 8.5e^{-3} \approx 0.423`$.

**How you'd know to start:** "Name the distribution of $`4X`$" is a linear change of scale. Multiplying a gamma by a constant keeps the shape and divides the rate.

**The big idea.** A gamma with integer shape $`r`$ and rate $`\lambda`$ has a story: it's the waiting time until the $`r`$th arrival when arrivals come at rate $`\lambda`$. Hold onto the story and parts (a) and (c) each become a sentence. Part (b) needs a different fact, because the story only works for whole-number shapes and a squared normal has shape $`\frac12`$: independent gammas with the **same rate** add their shapes. Stretching time by 4 makes arrivals 4 times slower. And "the 3rd arrival is late" is the same event as "at most 2 arrivals so far," which is a Poisson count with no integral.

**Picture it.** A Poisson process with rate $`\frac12`$, and the event $`Y > 6`$.

``` text
 arrivals at rate 1/2 per unit of time (about 3 expected by time 6)

 0         2         4         6         8        10
 |---------|----*----|---------|--*------|----*----|-->
                1st                 2nd       3rd
                                    ^ time 6: only 1 arrival so far

 Y = time of the 3rd arrival.   Y > 6  is the same as  N(6) <= 2,
 where N(6), the number of arrivals by time 6, is Poisson(6 x 1/2 = 3).
```

**Step 1. (a), the reason.** $`P(Y \le y) = P(X \le y/4)`$. Differentiate: $`f_Y(y) = \frac14 f_X(y/4) = \frac14 \cdot \frac{2^3}{\Gamma(3)} (y/4)^2 e^{-2y/4}`$.

**Step 2. (a), the answer.** Collect the constants: $`\frac{(1/2)^3}{\Gamma(3)} y^2 e^{-y/2}`$. That's gamma with shape 3 and rate $`\frac12`$. The rule: if $`X`$ is gamma $`(r, \lambda)`$, then $`cX`$ is gamma $`(r, \lambda/c)`$. In the story: if every wait is 4 times longer, arrivals come at a quarter of the rate, and you're still waiting for the 3rd one.

| Choice for (a) | Verdict |
|----|----|
| gamma $`(3, \frac12)`$ | Correct. Same shape, rate divided by 4. |
| gamma $`(3, 8)`$ | Wrong. Multiplying the rate makes arrivals **faster**, so the waits would get shorter, not 4 times longer. |
| gamma $`(12, 2)`$ | Wrong. Multiplying the shape means waiting for the 12th arrival. That's a sum of 4 independent copies of $`X`$, not $`4X`$. |
| gamma $`(3, 2)`$ | Wrong. That's $`X`$ itself. Scaling must change something. |

**Unit check:** $`E(X) = \frac{3}{2}`$, so $`E(Y)`$ must be $`4 \times \frac32 = 6`$. Gamma $`(3, \frac12)`$ has mean $`\frac{3}{1/2} = 6`$. Only one choice passes.

**Step 3. (b)** Each $`Z_i^2`$ is chi-square $`(1)`$, which is gamma $`(\frac12, \frac12)`$. Independent gammas with the same rate add their shapes: $`6 \times \frac12 = 3`$, so the sum is gamma $`(3, \frac12)`$, which is the chi-square distribution with 6 degrees of freedom.

| Claim for (b) | Verdict |
|----|----|
| The sum is gamma $`(3, \frac12)`$, chi-square $`(6)`$ | Correct |
| The sum is normal $`(0, 6)`$ | Wrong. That's the sum of the $`Z_i`$, not of their squares. A sum of squares can't be negative. |
| The sum is gamma $`(6, \frac12)`$ | Wrong. Each square has shape $`\frac12`$, not 1, so six of them add to shape 3. |

**Step 4. (c), the idea.** A gamma with integer shape $`r`$ and rate $`\lambda`$ is the time of the $`r`$th arrival in a Poisson process of rate $`\lambda`$. So $`Y > 6`$ means the 3rd arrival comes after time 6, which means at most 2 arrivals by time 6.

**Step 5. (c), the numbers.** The number of arrivals by time 6 is Poisson with parameter $`6 \times \frac12 = 3`$. So $`P(Y > 6) = e^{-3}\left(1 + 3 + \frac{3^2}{2}\right) = 8.5e^{-3} \approx 0.423`$.

| Choice for (c) | Value | Verdict |
|----|----|----|
| $`P(N(6) \le 2)`$, Poisson $`(3)`$ | about 0.423 | Correct. "3rd arrival late" means "at most 2 so far." |
| $`P(N(6) \le 3)`$ | about 0.647 | Wrong. Off by one: with 3 arrivals by time 6, the 3rd **has** happened. |
| $`P(N(6) \ge 3)`$ | about 0.577 | Wrong. That's $`P(Y \le 6)`$, the complement. |
| $`P(N(6) \le 2)`$ with Poisson $`(12)`$ | about 0.0005 | Wrong rate. It used rate 2 (the rate of $`X`$) instead of $`\frac12`$. |

**What the bug looks like:** a rate/scale mix-up gives a number that's off by a lot, not a little. Some books write the gamma with a scale parameter $`1/\lambda`$ instead of the rate $`\lambda`$. Here the rate is $`\frac12`$, so the scale is 2. Say which one you mean. A quick check is the mean: shape over rate must equal the mean you expect (here 6).

**Your routine for gamma questions:**

1.  Say the story: gamma $`(r, \lambda)`$ is the wait for the $`r`$th arrival at rate $`\lambda`$.
2.  Scaling by $`c`$: same shape, rate divided by $`c`$. Check with the mean.
3.  Sums of independent gammas with the **same rate**: add the shapes.
4.  Tail chances with integer shape: "$`r`$th arrival after $`t`$" is "at most $`r - 1`$ arrivals by $`t`$," Poisson with parameter $`\lambda t`$.

**How to spot it:** a gamma with integer shape and a question about $`P(\text{gamma} > t)`$, or a sum of squared standard normals.

## More practice

This problem comes from the Stat 134 final practice guide, `stat134_uc_berkeley_final_practice_2026.pdf`, which has practice on every topic of the course.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
