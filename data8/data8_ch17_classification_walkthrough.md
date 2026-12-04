# UC Berkeley Data 8, Chapter 17 (Classification): Writing a k-Nearest-Neighbor Classifier, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 17: nearest neighbors, training and test sets, distance between rows, writing a classifier, accuracy, and classifying text.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

A café records the sugar (grams) and caffeine (milligrams) of 40 drinks, and whether each is a Coffee or a Tea. It builds the made-up table `drinks`.

``` python
i = np.arange(40)
kind = np.where((i * 0.6180339887 + 0.1) % 1 < 0.5, 'Coffee', 'Tea')
mix = (i * 0.41421356 + 0.3) % 1
caffeine = np.round(np.where(kind == 'Coffee', 55 + 140 * mix, 10 + 80 * mix))
sugar = np.round(40 * ((i * 0.7320508 + 0.5) % 1))
drinks = Table().with_columns('Sugar', sugar, 'Caffeine', caffeine, 'Kind', kind)
```

| Sugar | Caffeine | Kind   |
|-------|----------|--------|
| 20    | 97       | Coffee |
| 9     | 67       | Tea    |
| 39    | 73       | Coffee |

*... (37 rows omitted)*

The features are converted to standard units, then the first 30 rows become the training set and the last 10 the test set:

``` python
def su(arr):
    return (arr - np.mean(arr)) / np.std(arr)

drinks_su = Table().with_columns('Sugar', su(drinks.column('Sugar')), 'Caffeine', su(drinks.column('Caffeine')), 'Kind', drinks.column('Kind'))
train = drinks_su.take(np.arange(30))
test = drinks_su.take(np.arange(30, 40))
```

## The problem

**IMPORTANT:** This is very similar to a question on the Spring 2025 final.

Fill in the blanks so `classify` returns the majority `Kind` among the k nearest training drinks.

``` python
def classify(new_row, k):
    d = distance(train.column('Sugar'), train.column('Caffeine'), new_row)
    with_dist = train.with_column('Distance', d)
    nearest = with_dist.___[A]___(___[B]___).___[C]___(___[D]___)
    votes = nearest.___[E]___(___[F]___).sort(___[G]___)
    return votes.column('Kind').item(0)
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

- **iv.** Fill in blank \[D\].

- **v.** Fill in blank \[E\].

- **vi.** Fill in blank \[F\].

- **vii.** Fill in blank \[G\].

## Step-by-step solution

**Answers:** \[A\] `sort` \[B\] `'Distance'` \[C\] `take` \[D\] `np.arange(k)` \[E\] `group` \[F\] `'Kind'` \[G\] `'count', descending=True`. For the first test drink with k = 5, `classify` returns `'Coffee'`.

**How you'd know to start:** say the algorithm in words, then match each word to a method: **sort** by distance, **take** the top k, **group** to count votes, **sort** so the winner is first.

**The big idea of Chapter 17.** A nearest-neighbor classifier has no formula. To label a new drink, it finds the k training drinks most like it (closest in standard units) and lets them vote. Everything in the code is bookkeeping for those two words, **nearest** and **vote**. The features are in standard units so that sugar (grams) and caffeine (milligrams) count equally in the distance.

**Picture it.** One new drink, the table after each step, for k = 5.

``` text
 with_dist (30 rows)          after .sort('Distance')     after .take(np.arange(5))
 Kind    Distance             Kind    Distance            the 5 nearest:
 Coffee  1.92                 Coffee  0.21  <- closest    Coffee, Tea, Tea, Coffee, Coffee
 Tea     0.35                 Tea     0.35                      |
 Tea     2.40                 Tea     0.48                      | .group('Kind')
 ...                          ...                               v
                                                         Kind    count
                                                         Coffee  3     <- .sort('count', descending=True)
                                                         Tea     2        puts the winner in row 0
```

(The distances are made up for the picture. The five labels are the real five nearest to `test.row(0)`.)

The vote calls `distance`, which returns the distance from the new row to every training row at once:

``` python
def distance(p1, p2, new_row):
    v1 = new_row.item(0)
    v2 = new_row.item(1)
    return np.sqrt((p1 - v1) ** 2 + (p2 - v2) ** 2)
```

**Step 1. \[A\] and \[B\]: sort by distance.** Ascending is the default, so the closest rows come first.

| Choice for \[A\] and \[B\] | Verdict |
|----|----|
| `sort('Distance')` | Correct. Closest first. |
| `sort('Distance', descending=True)` | Wrong. Farthest first, so the vote is among the k **least** similar drinks. |
| `sort('Kind')` | Wrong. Alphabetical by label, which has nothing to do with closeness. |

**Step 2. \[C\] and \[D\]: keep the top k.** `take(np.arange(k))` keeps rows 0, 1, ..., k - 1.

| Choice for \[C\] and \[D\] | Verdict |
|----|----|
| `take(np.arange(k))` | Correct. k rows. |
| `take(k)` | Wrong. That's the single row at index k, the (k+1)th closest. |
| `take(np.arange(1, k))` | Wrong. It skips the closest drink and keeps only k - 1. |
| `where('Distance', are.below(k))` | Wrong. It keeps drinks closer than k units, which could be any number of them. |

**Step 3. \[E\] and \[F\]: count the votes.** `group('Kind')` makes one row per kind with a `count` column.

**Step 4. \[G\]: the winner first.** Sort by `count`, biggest first, so `item(0)` is the majority.

| Choice for \[G\] | Verdict |
|----|----|
| `'count', descending=True` | Correct. The majority is in row 0. |
| `'count'` | Wrong. Ascending puts the **smallest** count first, so it returns the losing kind. |
| `'Kind', descending=True` | Wrong. Reverse alphabetical: it always says Tea when both kinds get votes. |

``` python
def classify(new_row, k):
    d = distance(train.column('Sugar'), train.column('Caffeine'), new_row)
    with_dist = train.with_column('Distance', d)
    nearest = with_dist.sort('Distance').take(np.arange(k))
    votes = nearest.group('Kind').sort('count', descending=True)
    return votes.column('Kind').item(0)

classify(test.row(0), 5)
# Output: 'Coffee'
```

**What the bug looks like:** the `sort('count')` bug hides. When all 5 neighbors agree, there's only one row after `group`, so the wrong sort still gives the right answer. It only shows up on close votes, where it picks the loser.

``` python
def classify_ascending(new_row, k):
    d = distance(train.column('Sugar'), train.column('Caffeine'), new_row)
    nearest = train.with_column('Distance', d).sort('Distance').take(np.arange(k))
    return nearest.group('Kind').sort('count').column('Kind').item(0)

classify_ascending(test.row(0), 5)
# Output: 'Tea'
classify_ascending(test.row(3), 5) == classify(test.row(3), 5)
# Output: True
```

The first test drink's vote is 3 to 2, so the bug flips it. The fourth test drink's five neighbors are all Coffee, so the bug can't be seen there. Always test a classifier on a close vote.

**Why k should be odd here:** with two kinds, an odd k can't tie. With k = 4, a 2 to 2 vote would be settled by whichever row `sort` happens to put first.

**Your routine for any k-nearest-neighbor code:**

1.  Distance from the new row to **every** training row, in standard units, with no label in it.
2.  Sort ascending by distance, then `take(np.arange(k))`.
3.  `group` the label, then sort `'count'` with `descending=True`, then `item(0)`.
4.  Sanity check on a close vote, not a unanimous one.

**How to spot it:** a training table with a label column, a new row to label, and "the k nearest" or "majority."

## More practice

This problem comes from the Chapter 17 practice set, `data8_ch17_classification_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
