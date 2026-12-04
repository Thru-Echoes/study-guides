# UC Berkeley Data 8, Chapter 12 (Comparing Two Samples): A/B Testing with a Permutation Test (Shuffling Labels), Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 12: A/B testing, the difference of means, shuffling labels (permutation tests), and randomized controlled experiments and causality.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

The table `sleep` has hours of sleep for 12 people who used a phone in bed and 10 who didn't. The alternative is that **people who use a phone in bed sleep less**.

``` python
phone_hours = make_array(6.1, 6.8, 5.9, 7.0, 6.4, 5.5, 6.9, 6.2, 7.3, 5.8, 6.6, 6.0)
no_phone_hours = make_array(7.2, 6.9, 7.3, 6.5, 7.1, 6.4, 6.3, 7.4, 6.7, 6.2)
sleep = Table().with_columns(
    'Group', np.append(np.repeat('Phone', 12), np.repeat('No phone', 10)),
    'Hours', np.append(phone_hours, no_phone_hours))
```

`sleep` has one row per person:

- `Group` (string): `'Phone'` or `'No phone'`.
- `Hours` (float): hours of sleep.

The 12 `Phone` rows come first, then the 10 `No phone` rows:

| Group | Hours |
|-------|-------|
| Phone | 6.1   |
| Phone | 6.8   |
| Phone | 5.9   |

*... (19 rows omitted)*

## The problem

Fill in the blanks. The statistic is the Phone average minus the No phone average.

``` python
def phone_minus_no_phone(table, label):
    means = table.group(label, np.average).column('Hours average')
    return ___[A]___

observed = phone_minus_no_phone(sleep, 'Group')

def one_simulated_difference():
    shuffled_labels = ___[B]___
    shuffled_table = sleep.with_column('Shuffled', shuffled_labels)
    return ___[C]___

differences = make_array()
for i in np.arange(10000):
    differences = np.append(differences, one_simulated_difference())

p_value = np.count_nonzero(___[D]___) / 10000
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

- **iv.** Fill in blank \[D\].

**v.** What is `observed`, about what is `p_value`, and what do you conclude at a 5% cutoff?

## Step-by-step solution

**Answers:** \[A\] `means.item(1) - means.item(0)` \[B\] `sleep.sample(with_replacement=False).column('Group')` \[C\] `phone_minus_no_phone(shuffled_table, 'Shuffled')` \[D\] `differences <= observed`. For v, `observed` is about -0.425 hours, the p-value is about 0.03, and you reject the null at 5%.

**How you'd know to start:** two groups of numbers and no model to draw from means an A/B test, so you shuffle labels. Before you touch a blank, find the three pieces every A/B test has, and say which line of the skeleton makes each one.

**The big idea of Chapter 12.** The null says the group labels don't matter. If that's true, the labels are meaningless stickers: here, "Phone" and "No phone" tell you nothing about sleep. So peel them off, shuffle them, stick them back on at random, and recompute the difference. Do that 10,000 times and you see what gaps chance alone makes. If the real gap is rare in that pile, chance is a poor explanation.

**Picture it.** Every A/B test is three pieces: **one real number, a pile of fake numbers, and a comparison.** The hours never move. Only the labels move.

``` text
 1. ONE REAL NUMBER (computed once, before the loop)
    real labels + real hours   --->   observed = -0.425

 2. A PILE OF FAKE NUMBERS (inside the loop, 10,000 times)
    shuffle the labels, keep the hours   --->   one simulated difference
    Phone     6.1        No phone  6.1
    Phone     6.8  --->  Phone     6.8   --->   maybe +0.2, maybe -0.1
    No phone  7.2        Phone     7.2
    still 12 Phone and 10 No phone, just dealt out differently

 3. THE COMPARISON (one line, after the loop)
    what fraction of the pile is at least as extreme as -0.425?
    that fraction is the p-value
```

Most people who get stuck can write the loop. They stall on piece 1 ("where did `observed` come from?") or piece 3 ("how do I turn 10,000 numbers into a p-value?"). Keep this picture next to the skeleton.

**Step 1. Piece 1, blank \[A\]: the one real number.** `observed` is made **once**, from the real table and the real `Group` column, by the same function the loop will use. You need it before the loop, because piece 3 compares the pile against it. If a question doesn't give you `observed`, compute it yourself in one line, exactly like this.

The only catch in \[A\] is the order of the rows. `group` sorts the labels **alphabetically**, and "N" comes before "P", so No phone is row 0 and Phone is row 1.

``` text
 Group     | Hours average
 No phone  | 6.8       <- row 0
 Phone     | 6.375     <- row 1
```

``` python
def phone_minus_no_phone(table, label):
    means = table.group(label, np.average).column('Hours average')
    return means.item(1) - means.item(0)

observed = phone_minus_no_phone(sleep, 'Group')
observed
# Output: about -0.425
```

| Choice for \[A\] | What it computes | Verdict |
|----|----|----|
| `means.item(1) - means.item(0)` | Phone minus No phone, -0.425 | Correct |
| `means.item(0) - means.item(1)` | No phone minus Phone, +0.425 | Wrong sign. That's the opposite of the stated statistic. |
| Anything that assumes Phone is row 0 because it's first in the table | The wrong difference | `group` ignores the table's order. Only the alphabet counts. |

**Step 2. Piece 2, blank \[B\]: shuffle the labels.** `sleep.sample(with_replacement=False)` returns all 22 rows in a random order, each row exactly once. `.column('Group')` keeps just the labels, now in shuffled order. Think of a deck of 22 cards, 12 saying "Phone" and 10 saying "No phone". You shuffle the deck and deal one card onto each person's hours.

| Choice for \[B\] | Verdict |
|----|----|
| `sleep.sample(with_replacement=False).column('Group')` | Correct. Same 22 labels, new order. |
| `sleep.sample(with_replacement=True).column('Group')` | Wrong. With replacement could deal 15 Phone and 7 No phone. That's bootstrapping (Chapter 13), not shuffling. |
| `sleep.sample().column('Group')` | Wrong, and sneaky. `sample()` uses replacement unless you say otherwise. |
| `sleep.column('Group')` | Wrong. Nothing is shuffled, so every simulated value is -0.425. |

**Step 3. Piece 2, blank \[C\]: the same statistic, on the shuffled labels.** The skeleton **adds** the shuffled labels as a new column called `Shuffled`. The real `Group` column is still there. So group by `'Shuffled'`, and reuse the same function so each fake number is computed exactly like the real one.

``` python
def one_simulated_difference():
    shuffled_labels = sleep.sample(with_replacement=False).column('Group')
    shuffled_table = sleep.with_column('Shuffled', shuffled_labels)
    return phone_minus_no_phone(shuffled_table, 'Shuffled')

differences = make_array()
for i in np.arange(10000):
    differences = np.append(differences, one_simulated_difference())
```

| Choice for \[C\] | Verdict |
|----|----|
| `phone_minus_no_phone(shuffled_table, 'Shuffled')` | Correct |
| `phone_minus_no_phone(shuffled_table, 'Group')` | Wrong, and the most common bug. `shuffled_table` still has the real `Group` column, so this gives -0.425 every time. |
| `phone_minus_no_phone(sleep, 'Shuffled')` | Error. `sleep` has no `Shuffled` column. |

**"Can't I just replace the `Group` column?"** You can. `sleep.with_column('Group', shuffled_labels)` overwrites the real labels, and then grouping by `'Group'` works. On your own code, either way is fine. On an exam, follow the skeleton: here it already named the new column `'Shuffled'`, so the blank must group by `'Shuffled'`.

``` python
replaced = sleep.with_column('Group', sleep.sample(with_replacement=False).column('Group'))
added = sleep.with_column('Shuffled', replaced.column('Group'))
phone_minus_no_phone(replaced, 'Group') == phone_minus_no_phone(added, 'Shuffled')
# Output: True
```

**Step 4. Piece 3, blank \[D\]: turn the pile into a p-value.** Read the last line out loud: "count the fake differences that are at least as extreme as the real one, then divide by how many fakes there are." That fraction is the p-value: **if the labels really don't matter, how often does shuffling alone make a gap this big, in this direction?**

"At least as extreme" depends on the alternative. Ask "if the alternative is true, what sign does my statistic have?" Phone users sleeping less makes Phone minus No phone **negative**. So the extreme values are the ones at or below -0.425.

``` text
 shuffle histogram of (Phone - No phone), centered at 0

                      ##
                   ########
               ##############
   ////##########################
 --------+-----------0---------------
       -0.425
   //// = p-value, the left tail, about 0.03
```

``` python
p_value = np.count_nonzero(differences <= observed) / 10000
p_value
# Output: near 0.029 (within 0.008)
np.count_nonzero(differences >= observed) / 10000
# Output: near 0.97 (within 0.01)
```

| Choice for \[D\] | p-value | Verdict |
|----|----|----|
| `differences <= observed` | about 0.03 | Correct, the left tail |
| `differences >= observed` | about 0.97 | Wrong tail. It counts the values on the "Phone sleeps **more**" side. |
| `differences == observed` | tiny | Wrong. It counts only exact matches, not "at least as extreme". |
| `abs(differences) >= abs(observed)` | about 0.07 | Two tails. Right only if the alternative said "a **different** amount". |

**Computer note:** some shuffles give a difference exactly equal to -0.425, but floating-point rounding stores a few of them a hair above the observed value, so `<=` skips them. This code gives about 0.029. Counting those ties gives about 0.035. Either way it's about 0.03.

**Step 5. Decide (part v).** The p-value is about 0.03, below 0.05, so reject the null. The data favor "phone users sleep less." This was not an experiment, since people chose whether to use a phone, so it's an **association**, not proof that phones cause less sleep.

**What the bug looks like:** each piece has its own.

- Piece 1 missing: `NameError: name 'observed' is not defined` on the last line. Compute it before the loop.
- Piece 2 grouped by the real labels: the shuffle does nothing, every fake number equals the real one, and the histogram is one tall spike.
- Piece 3 backwards: a p-value near 1 when the data clearly lean toward the alternative almost always means the tail is flipped.

``` python
wrong_table = sleep.with_column('Shuffled', sleep.sample(with_replacement=False).column('Group'))
phone_minus_no_phone(wrong_table, 'Group') == observed
# Output: True
```

**Your routine for any A/B test:**

1.  Name the three pieces: one real number, a pile of fake numbers, and a comparison. Point to the line that makes each.
2.  Real number: the statistic on the real labels, computed once before the loop. Check the alphabetical order of the groups.
3.  Fake numbers: shuffle the labels **without** replacement and group by the **shuffled** labels, with the same function.
4.  Comparison: count the fakes at least as extreme as the real one and divide by the number of fakes. The sign of the statistic under the alternative picks `<=` or `>=`.
5.  Sanity check: the pile is centered at 0, and a p-value near 1 means recheck the sign.

**How to spot it:** two groups of numbers, a difference of means, and "shuffle" or "permutation" in the question.

## More practice

This problem comes from the Chapter 12 practice set, `data8_ch12_comparing_two_samples_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
