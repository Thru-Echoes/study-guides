# UC Berkeley Data 8, Chapter 9 (Randomness): Probability Without Replacement: Add, Multiply, and the Complement Rule, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 9: conditionals, iteration, simulation, Monty Hall, and finding probabilities.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The problem

A club buys a box of 12 wrapped sticker packs: 5 bears, 4 foxes, 2 owls, and 1 otter. The packs look the same from outside, so each unopened pack is equally likely to be opened next. Once a pack is opened, it is not put back. You can leave answers as unsimplified expressions.

**(a)** What is the chance that the first pack opened is a bear or an owl?

**(b)** What is the chance that the first pack is a bear and the second is a fox?

**(c)** The club opens 3 packs. What is the chance that at least one of them is an owl? Choose one.

- A. (2/12) \*\* 3
- B. 1 - (2/12) \*\* 3
- C. (10/12) \*\* 3
- D. 1 - (10/12) \*\* 3
- E. 10/12 \* 9/11 \* 8/10
- F. 1 - (10/12 \* 9/11 \* 8/10)

**(d)** A second club buys 3 packs online instead. Each pack it gets is an owl with chance 2/12, independently of the others. Which choice in (c) is the chance that at least one of its 3 packs is an owl?

**(e)** Back to the box. What is the chance that all 3 packs the club opens are bears?

## Step-by-step solution

**Answers:** (a) 5/12 + 2/12 (b) 5/12 × 4/11 (c) F, about 0.455 (d) D, about 0.421 (e) 5/12 × 4/11 × 3/10, about 0.045

**How you'd know to start:** read each question for its connecting word. "Or" (and the two can't both happen) means add. "And then" means multiply. "At least one" means flip to "none" and subtract from 1. Then ask whether packs are put back, because that decides whether the chances change from one draw to the next.

**The idea behind this problem.** Almost every probability question is built from three moves. **Add** chances when only one of the outcomes can happen. **Multiply** chances when one thing happens and then another, using the chance of the second **given** the first. **Flip** "at least one" into "none," which is one easy product, and subtract from 1. The only other question is whether the draws change the box.

**Picture it.** Without replacement, the box shrinks after every pack, and both the top and the bottom of the next fraction can change.

``` text
 start: 12 packs        after 1 non-owl         after 2 non-owls
 [B B B B B]            [B B B B ]              [B B B   ]
 [F F F F  ]   --->     [F F F F ]     --->     [F F F F ]
 [O O      ]            [O O     ]              [O O     ]
 [T        ]            [T       ]              [T       ]
 not owl: 10/12         not owl: 9/11           not owl: 8/10
```

**Step 1. (a) "Or," and only one pack.** One pack can't be both a bear and an owl, so add: 5/12 + 2/12 = 7/12.

**Step 2. (b) "And then," without putting back.** The first is a bear with chance 5/12. Now 11 packs are left, and 4 are foxes, so the second is a fox with chance 4/11. Multiply. The fox count stays 4 because the first pack was a bear, but the bottom drops to 11.

**Step 3. (c) "At least one" means flip to "no owls."** Listing every way to get at least one owl (owl first, owl second, two owls, ...) is slow and easy to get wrong. "No owls" is one path: not an owl, then not an owl, then not an owl. Multiply 10/12, 9/11 and 8/10, then subtract from 1.

``` python
1 - (10/12 * 9/11 * 8/10)
# Output: about 0.455
```

| Choice for (c) | What it really computes | Verdict |
|----|----|----|
| A. (2/12) \*\* 3 | Three owls, with the pack put back each time | Wrong. That's "all owls," and the box has only 2 owls. |
| B. 1 - (2/12) \*\* 3 | Not all three are owls | Wrong. It's the flip of the wrong event. |
| C. (10/12) \*\* 3 | No owls, if packs were put back | Wrong. That's "none," and with replacement. |
| D. 1 - (10/12) \*\* 3 | At least one owl, if packs were put back | Wrong here, but it's the answer to (d). The tempting choice. |
| E. 10/12 \* 9/11 \* 8/10 | No owls, without putting back | Wrong. It forgot to subtract from 1. |
| F. 1 - (10/12 \* 9/11 \* 8/10) | At least one owl, without putting back | **Correct** |

**Step 4. Check (c) by opening the box 10,000 times.** `sample(3, with_replacement=False)` opens 3 packs without putting any back.

``` python
packs = Table().with_column('Animal', np.repeat(make_array('bear', 'fox', 'owl', 'otter'), make_array(5, 4, 2, 1)))
owl_found = make_array()
for i in np.arange(10000):
    opened = packs.sample(3, with_replacement=False)
    owl_found = np.append(owl_found, opened.where('Animal', 'owl').num_rows >= 1)
np.average(owl_found)
# Output: near 0.455 (within 0.015)
```

**What the bug looks like:** `packs.sample(3)` without `with_replacement=False` puts every pack back before the next draw. The simulation then quietly answers a different question, and lands on D's 0.421 instead of F's 0.455.

``` python
owl_found_wrong = make_array()
for i in np.arange(10000):
    opened = packs.sample(3)
    owl_found_wrong = np.append(owl_found_wrong, opened.where('Animal', 'owl').num_rows >= 1)
np.average(owl_found_wrong)
# Output: near 0.421 (within 0.015)
```

**Step 5. (d) Independent packs.** Now each pack is "not an owl" with chance 10/12 every time, so the chance of no owls is (10/12) \*\* 3, and the answer is D. The box never shrinks, so every fraction is the same.

``` python
1 - (10/12) ** 3
# Output: about 0.421
```

**Why is (d) smaller than (c)?** In the box, every non-owl you open makes the owls a bigger share of what's left (2/12, then 2/11, then 2/10). Online, the owl chance stays 2/12. So the box gives a slightly higher chance of finding an owl.

**Step 6. (e) Three bears in a row.** 5/12, then 4/11, then 3/10. Multiply.

``` python
5/12 * 4/11 * 3/10
# Output: about 0.045
```

**Your routine for any "chance of" question:**

1.  Underline the connecting word: "or" adds, "and then" multiplies, "at least one" flips to "none."
2.  Ask "put back or not?" Not put back means each fraction's bottom drops by one.
3.  Write the one-path product for "none," then subtract from 1.
4.  Sanity check: every answer is between 0 and 1, and a with-replacement answer to a without-replacement question is the classic trap.

**How to spot it:** in every "without replacement" product, both the top and the bottom of each fraction go down by one.

## More practice

This problem comes from the Chapter 9 practice set, `data8_ch09_randomness_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
