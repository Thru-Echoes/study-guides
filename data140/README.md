# Data 140 Study Guides (UC Berkeley, Fall 2026)

Free final and midterm practice for UC Berkeley Data 140 (Data140), Probability for Data Science, also listed as Data C140 and Stat C140. The guides follow *Probability for Data Science* by Ani Adhikari and Jim Pitman. Every problem is original, and all the data is made up.

## Final exam: Tuesday, December 15, 8 to 11 AM

| PDF | What it is |
|---|---|
| [Final Practice](data140_uc_berkeley_final_practice_2026.pdf) | What four past finals by this term's instructor ask about, then 25 problems in 9 parts, from Warm-up to Challenge. Step-by-step solutions for 5. 12 pages. |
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
