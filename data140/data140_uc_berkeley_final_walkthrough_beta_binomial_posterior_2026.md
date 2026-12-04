# UC Berkeley Data 140 Final Review: A Beta Prior, Binomial Data, and the Posterior, Step by Step

UC Berkeley Data 140, Fall 2026. The final is Tuesday, December 15, 8 to 11 AM. Practice on every likely question type, from simpler versions to exam-sized ones. Every problem is original.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The problem

A new ad's click-through rate $`Q`$ has a beta $`(2, 8)`$ prior. The ad is shown to 30 users, each of whom clicks with chance $`Q`$, independently given $`Q`$. Exactly 9 click.

**(a)** Given the data, what's the posterior of $`Q`$? Name it and give its parameters.

**(b)** Find the posterior mean and the MAP estimate of $`Q`$.

**(c)** Given the data, find the chance that the 31st user clicks.

**(d)** The prior mean was 0.2. Which way did the data move it, and why?

## Step-by-step solution

**Answers:** (a) beta $`(11, 29)`$. (b) mean $`\frac{11}{40} = 0.275`$, MAP $`\frac{10}{38} = \frac{5}{19} \approx 0.263`$. (c) $`\frac{11}{40}`$. (d) Up, because the sample rate $`\frac{9}{30} = 0.3`$ is above the prior mean.

**How you'd know to start:** a beta prior plus binomial data is the conjugate pair. The posterior is beta again, and you only update the two parameters.

**The big idea.** A beta $`(r, s)`$ prior acts like $`r`$ imaginary successes and $`s`$ imaginary failures you've "seen" before the data. Bayes' rule then just adds the real successes and failures to those counts. Every answer in this problem is a statement about the new counts: the posterior mean is successes over total, the MAP is the peak of the curve, and the next user's chance of clicking is the posterior mean.

**Picture it.** The prior and the data as two piles of counts, merged.

``` text
                 clicks   no clicks   total   rate
 prior beta(2,8)    2         8         10     0.20
 data              9        21         30     0.30
 ----------------------------------------------------
 posterior         11        29         40     0.275  <- beta(11, 29)

 0.20 ------------------ 0.275 ------- 0.30
 prior mean        posterior mean     data rate
 (weight 10)                          (weight 30)
 The posterior mean sits 3/4 of the way toward the data, because the data
 have 3 times the weight.
```

**Step 1. (a), why.** The posterior is proportional to prior times likelihood: $`q^{2-1}(1-q)^{8-1} \times q^9(1-q)^{21} = q^{11-1}(1-q)^{29-1}`$, where $`q`$ is a possible value of $`Q`$.

**Step 2. (a), the rule.** That's beta $`(11, 29)`$: add the clicks to the first parameter and the non-clicks to the second, so beta $`(2 + 9, 8 + 21)`$.

| Choice for the posterior | Verdict |
|----|----|
| beta $`(11, 29)`$ | Correct. Prior counts plus data counts. |
| beta $`(11, 38)`$ | Wrong. It added all 30 users to the second parameter. Only the 21 **non-clicks** go there. |
| beta $`(9, 21)`$ | Wrong. It throws away the prior and keeps only the data. |
| binomial $`(30, 0.3)`$ | Wrong family. That's the distribution of the **data** given $`Q = 0.3`$, not of $`Q`$ given the data. |

**Step 3. (b), the mean.** A beta $`(r, s)`$ has mean $`\frac{r}{r+s} = \frac{11}{40}`$.

**Step 4. (b), the MAP.** The MAP is where the posterior density peaks. For a beta $`(r, s)`$ with $`r, s > 1`$ that's the mode, $`\frac{r - 1}{r + s - 2} = \frac{10}{38}`$.

| Choice for the estimates | What it is | Verdict |
|----|----|----|
| $`\frac{11}{40}`$ | posterior mean | Correct for "posterior mean" |
| $`\frac{10}{38}`$ | posterior mode | Correct for "MAP" |
| $`\frac{9}{30}`$ | the data's rate (the MLE) | Wrong for both. It ignores the prior. |
| $`\frac{2}{10}`$ | the prior mean | Wrong for both. It ignores the data. |

**Step 5. (c)** Condition on $`Q`$. Given $`Q`$, the 31st user clicks with chance $`Q`$, so the answer is $`E(Q \mid \text{data})`$, the posterior mean, $`\frac{11}{40}`$.

| Choice for (c) | Verdict |
|----|----|
| $`\frac{11}{40}`$ | Correct. Average the click chance $`Q`$ over the posterior. |
| $`\frac{10}{38}`$ | Wrong. That's the single most likely $`Q`$, not the average over all of them. |
| $`\frac{9}{30}`$ | Wrong. It treats the sample rate as the true rate and forgets the prior. |

**Step 6. (d)** The posterior mean $`\frac{11}{40}`$ sits between the prior mean $`\frac{2}{10}`$ and the data's $`\frac{9}{30}`$. It's a weighted average, and the data, with 30 users, carry 3 times the weight of the prior, whose parameters add to 10: $`\frac{11}{40} = \frac{10}{40} \cdot \frac{2}{10} + \frac{30}{40} \cdot \frac{9}{30}`$.

**What the bug looks like:** two answers that look fine but aren't.

- A posterior mean of exactly $`0.3`$ means the prior was dropped. With any real prior, the answer moves toward the prior mean.
- Check the weights. Here the posterior mean must sit $`\frac34`$ of the way from the prior mean to the data's rate. Beta $`(11, 38)`$ gives $`\frac{11}{49} \approx 0.224`$, only about a quarter of the way, so a count went to the wrong parameter.

**Your routine for any beta-binomial question:**

1.  Read the prior as counts: beta $`(r, s)`$ is $`r`$ successes and $`s`$ failures.
2.  Add the data's successes to $`r`$ and failures to $`s`$.
3.  Mean $`\frac{r}{r+s}`$, MAP $`\frac{r-1}{r+s-2}`$. Answer the one that's asked.
4.  "Chance the next one succeeds" is the posterior mean.
5.  Sanity check: the posterior mean lies between the prior mean and the sample rate, closer to whichever has more weight.

**How to spot it:** a beta prior on a chance, then a number of independent yes/no trials with that chance.

## More practice

This problem comes from the Data 140 final practice guide, `data140_uc_berkeley_final_practice_2026.pdf`, which has practice on every topic of the course, from conditioning to Markov chains.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
