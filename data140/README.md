# Data 140 (Stat C140) Study Guides: UC Berkeley Final and Midterm Practice

Free final and midterm practice for UC Berkeley Data 140 (Data140), Probability for Data Science, also listed as Data C140 and Stat C140. The guides follow *Probability for Data Science* by Ani Adhikari and Jim Pitman. Every problem is original, and all the data is made up.

## Final exam: Tuesday, December 15, 8 to 11 AM

| PDF | What it is |
|---|---|
| [Final Practice](data140_uc_berkeley_final_practice_2026.pdf) | 25 problems in 9 parts, from Warm-up to Challenge. Step-by-step solutions for 5, one of them (7.2, a beta prior with binomial data and the posterior) a full walkthrough. 12 pages. |
| [Walkthrough: a beta prior, binomial data, and the posterior](data140_uc_berkeley_final_walkthrough_beta_binomial_posterior_2026.md) | Problem 7.2 worked in full as a readable page: the big idea, a picture, why each option is right or wrong, and what the common bug looks like. |
| [Final Tips and Pitfalls](data140_uc_berkeley_final_tips_and_pitfalls_2026.pdf) | 25 traps, each with a checked example and the rule. Part 1 covers reading the exam, and Parts 2 to 7 go topic by topic. 6 pages. |

### What the final practice covers

- Discrete families, counting, and naming the distribution
- Expectation, variance, and covariance of sums
- Conditioning and the variance decomposition
- Joint densities, transformations, and the gamma and normal families
- The CLT, tail bounds, and reading simulation code
- MLE, beta priors and posteriors, and order statistics
- Prediction, regression, and the multivariate normal

### Five traps that cost the most

- **"Name it" means the family and the parameters.** Write "gamma with shape 3 and rate 2," not just "gamma."
- **Variances of differences add.** Var(B &minus; A) = Var(B) + Var(A) &minus; 2 Cov(A, B). With SDs 8 and 10 and correlation 0.5, that's 64 + 100 &minus; 80 = 84.
- **The variance decomposition has two terms.** Var(Y) = E(Var(Y | X)) + Var(E(Y | X)).
- **Draw the region before you integrate.** The limits come from the picture.
- **Update a beta by adding counts.** A beta (2, 8) prior and 9 successes in 30 trials give a beta (11, 29) posterior. Its mean is 11/40, and its mode (the MAP) is 10/38, so give the one that's asked for.

### Sample problems with step-by-step solutions

**Conditioning (Final Practice 3.2).** A recruiter emails 40 candidates. Each candidate replies with chance 0.5, independently of the others. Each candidate who replies is offered an interview with chance 0.3, independently of everything else. Let $R$ be the number who reply and $I$ the number interviewed.

- a. Find $E(I \mid R)$.
- b. Find $E(I)$.
- c. Use conditioning to find $\text{Var}(I)$.
- d. Name the distribution of $I$ and give its parameters, then use it to check (c).

<details>
<summary><strong>Step-by-step solution</strong></summary>

**Answers:** (a) $0.3R$. (b) 6. (c) 5.1. (d) Binomial $(40, 0.15)$, with variance $40 \times 0.15 \times 0.85 = 5.1$.

**How you'd know to start:** $I$ happens in two stages, and the second stage is easy once you know the first. "Given $R$" is the move: condition on the first stage.

1. **(a)** Given $R = r$, each of the $r$ repliers is interviewed with chance 0.3, so $I$ given $R = r$ is binomial $(r, 0.3)$. Its mean is $0.3r$, so $E(I \mid R) = 0.3R$. It's a random variable, a function of $R$.
2. **(b)** $R$ is binomial $(40, 0.5)$ with mean 20. By iterated expectation, $E(I) = E(0.3R) = 0.3 \times 20 = 6$.
3. **(c), the first term.** $\text{Var}(I \mid R) = R(0.3)(0.7) = 0.21R$, so $E(\text{Var}(I \mid R)) = 0.21 \times 20 = 4.2$.
4. **(c), the second term.** $\text{Var}(E(I \mid R)) = \text{Var}(0.3R) = 0.09 \times \text{Var}(R) = 0.09 \times 10 = 0.9$.
5. **(c), add them.** $\text{Var}(I) = 4.2 + 0.9 = 5.1$.
6. **(d)** Look at one candidate. Being interviewed means "replied and then was offered," with chance $0.5 \times 0.3 = 0.15$, independently across the 40 candidates. So $I$ is binomial $(40, 0.15)$, and its variance $40 \times 0.15 \times 0.85 = 5.1$ matches.

**Trap:** $\text{Var}(0.3R)$ is $0.09\,\text{Var}(R)$, not $0.3\,\text{Var}(R)$. Constants come out of a variance squared.

</details>

**Joint densities (Final Practice 4.2).** The pair $(X, Y)$ is spread over the triangle $0 < x < y < 1$ with joint density $f(x, y) = 6x$ there.

- a. Find the marginal density of $Y$, then name its distribution with parameters.
- b. Find the marginal density of $X$, then name its distribution with parameters.
- c. Is $X$ independent of $Y$? Give a reason.
- d. Find $P(Y > 2X)$.
- e. Find $E(Y - X)$.

<details>
<summary><strong>Step-by-step solution</strong></summary>

**Answers:** (a) $3y^2$ on $(0, 1)$, beta $(3, 1)$. (b) $6x(1 - x)$ on $(0, 1)$, beta $(2, 2)$. (c) No. (d) $1/4$. (e) $1/4$.

**How you'd know to start:** every joint-density question starts with a picture. Draw the unit square, shade the triangle above the diagonal, and read the limits off the picture.

1. **(a)** Fix $y$ and integrate out $x$, which runs from 0 to $y$: $f_Y(y) = \int_0^y 6x\,dx = 3y^2$ for $0 < y < 1$. That's proportional to $y^{3-1}(1-y)^{1-1}$, so it's beta $(3, 1)$.
2. **(b)** Fix $x$ and integrate out $y$, which runs from $x$ to 1: $f_X(x) = \int_x^1 6x\,dy = 6x(1 - x)$. That's proportional to $x^{2-1}(1-x)^{2-1}$, so it's beta $(2, 2)$.
3. **(c)** No. The product $f_X(x) f_Y(y)$ is positive at $(0.8, 0.2)$, but the joint density is 0 there because $x > y$. A support that isn't a rectangle rules out independence, whatever the formula looks like.
4. **(d)** $Y > 2X$ means $x < y/2$: $\int_0^1 \int_0^{y/2} 6x\,dx\,dy = \int_0^1 \frac{3y^2}{4}\,dy = \frac{1}{4}$.
5. **(e)** No integral needed. Use the means of the two betas: $E(Y) = \frac{3}{4}$ and $E(X) = \frac{1}{2}$, so $E(Y - X) = \frac{1}{4}$.

**Trap:** the formula $6x$ has no $y$ in it, which tempts people to say "it factors, so they're independent." Independence needs the product form and a rectangular region.

</details>

## Midterm 1: six PDFs covering Chapters 1 through 9


**The night before or the day of the exam?** Open the [Last-Minute Review](data140_uc_berkeley_midterm1_last_minute_review_2026.pdf): the distribution cheat sheet, Chapter 9 and the algebra moves in plain English, the trap list, and an exam-day plan.

### Part 1: everything on the midterm

| PDF | What it is |
|---|---|
| [Study Guide](data140_uc_berkeley_midterm1_study_guide_2026.pdf) | The math toolkit, the distribution cheat sheet, every distribution (with charts) and every solution move in plain English, and 12 worked problems that name the move at each step. |
| [Practice Midterm](data140_uc_berkeley_midterm1_practice_midterm_2026.pdf) | 10 questions in the real exam format, plus six final-style problems. Questions only. |
| [Step-by-Step Solutions](data140_uc_berkeley_midterm1_practice_solutions_2026.pdf) | Every practice question solved one numbered step at a time, naming the move each step uses. |
| [Last-Minute Review](data140_uc_berkeley_midterm1_last_minute_review_2026.pdf) | The cheat sheet, Chapter 9 and the algebra moves in plain English, the trap list, and the exam-day plan. |

### Part 2: deeper on Chapter 9 and the geometric, hypergeometric, and Poisson distributions

| PDF | What it is |
|---|---|
| [Part 2 Practice Midterm](data140_uc_berkeley_midterm1_part2_practice_midterm_2026.pdf) | 12 more questions in the real exam format, with a one-line hint for each. |
| [Part 2 Step-by-Step Solutions](data140_uc_berkeley_midterm1_part2_practice_solutions_2026.pdf) | A primer on Chapter 9 and the algebra moves, then every solution: what you need to know, how you'd know where to start, and every move named. |

### How to use them

1. Read the Study Guide's big ideas first. If a word problem leaves you unsure where to begin, that's the section to reread.
2. Take a practice midterm cold, with a timer, then check it against its step-by-step solutions.
3. Use Part 2 if Chapter 9 or the geometric, hypergeometric, and Poisson problems still feel shaky.
4. On exam day, switch to the Last-Minute Review.

### Move labels

Every solution move has a label that says where it comes from. `ch2.move1` is the first Chapter 2 move (flip to the complement), and `alg.move5` is the fifth algebra move (rename the index). The Study Guide's Section 5.2 lists the chapter moves, and the Last-Minute Review lists the Chapter 9 and algebra moves.

## Want 1:1 help?

I tutor Data 140 one on one. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring).

Studying with classmates? Book together and you each get 50% off a one-hour session, for up to 5 discounted hours per person, through December 18, 2026.
