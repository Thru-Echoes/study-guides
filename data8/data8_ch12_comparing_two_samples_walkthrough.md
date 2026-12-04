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

**How you'd know to start:** two groups of numbers and no model to draw from means an A/B test, so you shuffle labels. Then find the order of the groups before you touch any blank.

**The big idea of Chapter 12.** The null says the group labels don't matter. If that's true, the labels are meaningless stickers: here, "Phone" and "No phone" tell you nothing about sleep. So peel them off, shuffle them, stick them back on at random, and recompute the difference. Do that 10,000 times and you see what gaps chance alone makes. If the real gap is rare in that pile, chance is a poor explanation.

**Picture it.** The hours never move. Only the labels move.

``` text
 real data               shuffled labels           new difference
 Phone     6.1           No phone  6.1
 Phone     6.8    --->   Phone     6.8      --->   one simulated value
 No phone  7.2           Phone     7.2             (maybe +0.2, maybe -0.1)
 ...                     ...
 12 Phone, 10 No phone   still 12 Phone, 10 No phone
```

**Step 1. Blank \[A\]: which row is which?** `group` sorts the labels **alphabetically**. "N" comes before "P", so No phone is row 0 and Phone is row 1.

``` text
 Group     | Hours average
 No phone  | 6.8       <- row 0
 Phone     | 6.375     <- row 1
```

Phone minus No phone is row 1 minus row 0.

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

**Step 2. Blank \[B\]: shuffle the labels.** `sleep.sample(with_replacement=False)` returns all 22 rows in a random order, each row exactly once. `.column('Group')` keeps just the labels, now in shuffled order. Think of a deck of 22 cards, 12 saying "Phone" and 10 saying "No phone". You shuffle the deck and deal one card onto each person's hours.

| Choice for \[B\] | Verdict |
|----|----|
| `sleep.sample(with_replacement=False).column('Group')` | Correct. Same 22 labels, new order. |
| `sleep.sample(with_replacement=True).column('Group')` | Wrong. With replacement could deal 15 Phone and 7 No phone. That's bootstrapping (Chapter 13), not shuffling. |
| `sleep.sample().column('Group')` | Wrong, and sneaky. `sample()` uses replacement unless you say otherwise. |
| `sleep.column('Group')` | Wrong. Nothing is shuffled, so every simulated value is -0.425. |

**Step 3. Blank \[C\]: the same statistic, on the fake labels.** Reuse the same function so the simulated values are computed exactly like the observed one. Group by `'Shuffled'`, the new column.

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

**What the bug looks like:** if you group by `'Group'`, the shuffle does nothing, and every simulated value equals the observed one. The histogram becomes one tall spike.

``` python
wrong_table = sleep.with_column('Shuffled', sleep.sample(with_replacement=False).column('Group'))
phone_minus_no_phone(wrong_table, 'Group') == observed
# Output: True
```

**Step 4. Blank \[D\]: which tail?** Ask "if the alternative is true, what sign does my statistic have?" Phone users sleeping less makes Phone minus No phone **negative**. So values at or below -0.425 are the ones at least as extreme, in the direction of the alternative.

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

**Warning sign:** a p-value near 1 when the data clearly lean toward the alternative almost always means the tail is backwards. Renaming one group can cause this, because it changes the alphabetical order and flips the sign of the statistic.

**Your routine for any A/B test:**

1.  Alphabetize the groups and write down what `item(1) - item(0)` means.
2.  Ask the sign question: if the alternative is true, is the statistic negative or positive?
3.  Shuffle labels **without** replacement and group by the **shuffled** column.
4.  Match the tail to the sign: negative means `<=`, positive means `>=`, and "different" means `abs(...) >=`.
5.  Sanity check: the shuffle histogram is centered at 0. A p-value near 1 means recheck steps 1 and 2.

**How to spot it:** two groups of numbers, a difference of means, and "shuffle" or "permutation" in the question.

## More practice

This problem comes from the Chapter 12 practice set, `data8_ch12_comparing_two_samples_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
