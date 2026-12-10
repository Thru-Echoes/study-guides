# UC Berkeley Data 8, Chapter 9 (Randomness): Probability Without Replacement: Add, Multiply, and the Complement Rule, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 9: conditionals, iteration, simulation, a game where switching pays, and finding probabilities.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The problem

A coffee shop's raffle jar holds 15 folded tickets: 6 say "free drink," 5 say "pastry," 3 say "try again," and 1 says "grand prize." The tickets look the same from outside, so each ticket left in the jar is equally likely to be drawn next. A drawn ticket is not put back. You can leave answers as unsimplified expressions.

**(a)** What is the chance that the first ticket drawn is a free drink or the grand prize?

**(b)** What is the chance that the first ticket is a pastry and the second is a free drink?

**(c)** The shop draws 4 tickets. What is the chance that at least one of them says "try again"?

**(d)** Three classmates answered (c):

- Ana wrote `1 - (12/15) ** 4`.
- Ben wrote `4 * 3/15`.
- Cal wrote `1 - (12/15 * 11/14 * 10/13 * 9/12)`.

Who is right? For each of the others, say what question their expression **does** answer, if any.

**(e)** What is the chance that all 4 tickets drawn say "free drink"?

## Step-by-step solution

**Answers:** (a) 6/15 + 1/15 (b) 5/15 × 6/14 (c) 1 - (12/15 × 11/14 × 10/13 × 9/12), about 0.637 (d) Cal. Ana's is the answer if each ticket were put back, about 0.590. Ben's isn't a chance at all: 4 × 3/15 = 0.8 is the average number of "try again" tickets in four draws. It adds chances of events that can happen together. (e) 6/15 × 5/14 × 4/13 × 3/12, about 0.011

**How you'd know to start:** read each question for its connecting word. "Or" (and the two can't both happen) means add. "And then" means multiply. "At least one" means flip to "none" and subtract from 1. Then ask whether tickets are put back, because that decides whether the chances change from one draw to the next.

**The idea behind this problem.** Almost every probability question is built from three moves. **Add** chances when only one of the outcomes can happen. **Multiply** chances when one thing happens and then another, using the chance of the second **given** the first. **Flip** "at least one" into "none," which is one easy product, and subtract from 1. The only other question is whether the draws change the jar.

**Picture it.** Without replacement, the jar shrinks after every ticket, and both the top and the bottom of the next fraction can change.

``` text
 start: 15 tickets       after 1 other drawn     after 2 others drawn    after 3 others drawn
 [try] [try] [try]       [try] [try] [try]       [try] [try] [try]       [try] [try] [try]
 + 12 other tickets      + 11 other tickets      + 10 other tickets      + 9 other tickets
 not try: 12/15          not try: 11/14          not try: 10/13          not try: 9/12
```

**Step 1. (a) "Or," and only one ticket.** One ticket can't be both a free drink and the grand prize, so add: 6/15 + 1/15 = 7/15.

**Step 2. (b) "And then," without putting back.** The first is a pastry with chance 5/15. Now 14 tickets are left, and 6 are free drinks, so the second is a free drink with chance 6/14. Multiply. The free-drink count stays 6 because the first ticket was a pastry, but the bottom drops to 14.

**Step 3. (c) "At least one" means flip to "no try again."** Listing every way to get at least one (first ticket, second ticket, two of them, ...) is slow and easy to get wrong. "None" is one path: not "try again" four times in a row. Multiply 12/15, 11/14, 10/13, and 9/12, then subtract from 1.

``` python
1 - (12/15 * 11/14 * 10/13 * 9/12)
# Output: about 0.637
```

**Step 4. (d) Check each classmate.**

| Choice for (c) | What it really computes | Verdict |
|----|----|----|
| Ana: 1 - (12/15) \*\* 4 | At least one "try again," if every ticket were put back | Wrong here. It keeps 12/15 for every draw, but the jar shrinks. |
| Ben: 4 \* 3/15 | Not this question | Wrong. Adding the four draws' chances counts draws with two "try again" tickets twice. With 6 draws it would pass 1. |
| Cal: 1 - (12/15 \* 11/14 \* 10/13 \* 9/12) | At least one "try again," without putting back | **Correct** |

**Step 5. Check (c) by drawing from the jar 10,000 times.** `sample(4, with_replacement=False)` draws 4 tickets without putting any back.

``` python
jar = Table().with_column('Ticket', np.repeat(make_array('drink', 'pastry', 'try again', 'grand'), make_array(6, 5, 3, 1)))
try_found = make_array()
for i in np.arange(10000):
    drawn = jar.sample(4, with_replacement=False)
    try_found = np.append(try_found, drawn.where('Ticket', 'try again').num_rows >= 1)
np.average(try_found)
# Output: near 0.637 (within 0.015)
```

**What the bug looks like:** `jar.sample(4)` without `with_replacement=False` puts every ticket back before the next draw. The simulation then quietly answers Ana's question and lands near 0.590 instead of 0.637.

``` python
try_found_wrong = make_array()
for i in np.arange(10000):
    drawn = jar.sample(4)
    try_found_wrong = np.append(try_found_wrong, drawn.where('Ticket', 'try again').num_rows >= 1)
np.average(try_found_wrong)
# Output: near 0.590 (within 0.015)
```

**Why is Ana's answer smaller?** In the jar, every other ticket drawn makes the "try again" tickets a bigger share of what's left (3/15, then 3/14, then 3/13). With replacement the chance stays 3/15, so finding one is a little less likely.

**Step 6. (e) Four free drinks in a row.** 6/15, then 5/14, then 4/13, then 3/12. Multiply.

``` python
6/15 * 5/14 * 4/13 * 3/12
# Output: about 0.011
```

**Your routine for any "chance of" question:**

1.  Underline the connecting word: "or" adds, "and then" multiplies, "at least one" flips to "none."
2.  Ask "put back or not?" Not put back means each fraction's bottom drops by one. The top drops only if the ticket just drawn was the kind you're counting.
3.  Write the one-path product for "none," then subtract from 1.
4.  Sanity check: every answer is between 0 and 1, and a with-replacement answer to a without-replacement question is the classic trap.

**How to spot it:** in every "without replacement" product, both the top and the bottom of each fraction go down by one.

## More practice

This problem comes from the Chapter 9 practice set, `data8_ch09_randomness_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
