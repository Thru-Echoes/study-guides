# UC Berkeley Data 8, Chapter 17 (Classification): Writing a k-Nearest-Neighbor Classifier, Step by Step

UC Berkeley Data 8, Fall 2026. Practice for textbook Chapter 17: nearest neighbors, training and test sets, distance between rows, writing a classifier, accuracy, and classifying text.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## The data

A café records the sugar (grams) and caffeine (milligrams) of 40 drinks, and whether each is a Coffee or a Tea.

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

**IMPORTANT:** This tests the same idea as a question on the Spring 2025 final.

`classify` votes among the k nearest training drinks. With only two kinds, it counts the Coffee votes and checks whether they're more than half. `distance`, from the setup, returns one distance per training drink, in the same order as `train`. Fill in the blanks.

``` python
def classify(new_row, k):
    d = distance(train.column('Sugar'), train.column('Caffeine'), new_row)
    nearest = train.with_column('Distance', d).___[A]___
    coffee_votes = ___[B]___
    if ___[C]___:
        return 'Coffee'
    return 'Tea'
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

**iv.** Someone calls `classify` with k = 4, and the four nearest drinks split 2 Coffee to 2 Tea. What does `classify` return?

## Step-by-step solution

**Answers:** \[A\] `sort('Distance').take(np.arange(k))` \[B\] `np.count_nonzero(nearest.column('Kind') == 'Coffee')` \[C\] `coffee_votes > k / 2`. For the first test drink with k = 5, `classify` returns `'Coffee'`. iv: `'Tea'`.

**How you'd know to start:** say the algorithm in words, then match each word to a line: **sort** by distance and **keep** the top k, **count** the Coffee votes, **compare** the count with half of k.

**The big idea of Chapter 17.** A nearest-neighbor classifier has no formula. To label a new drink, it finds the k training drinks most like it (closest in standard units) and lets them vote. Everything in the code is bookkeeping for those two words, **nearest** and **vote**. The features are in standard units so that sugar (grams) and caffeine (milligrams) count equally in the distance.

**Picture it.** One new drink, step by step, for k = 5.

``` text
 with Distance (30 rows)     after .sort('Distance')      after .take(np.arange(5))
 Kind    Distance            Kind    Distance             the 5 nearest:
 Coffee  1.92                Coffee  0.21  <- closest     Coffee, Tea, Tea, Coffee, Coffee
 Tea     0.35                Tea     0.35                        |
 Tea     2.40                Tea     0.48                        | == 'Coffee', then count
 ...                         ...                                 v
                                                          coffee_votes = 3
                                                          3 > 5 / 2, so 'Coffee'
```

(The distances are made up for the picture. The five labels are the real five nearest to `test.row(0)`.)

The vote calls `distance`, which returns the distance from the new row to every training row at once:

``` python
def distance(p1, p2, new_row):
    v1 = new_row.item(0)
    v2 = new_row.item(1)
    return np.sqrt((p1 - v1) ** 2 + (p2 - v2) ** 2)
```

**Step 1. \[A\]: the k nearest.** Sort so the closest rows come first (ascending is the default), **then** keep the first k.

| Choice for \[A\] | Verdict |
|----|----|
| `sort('Distance').take(np.arange(k))` | Correct. The k closest rows. |
| `sort('Distance', descending=True).take(np.arange(k))` | Wrong. The k **farthest** drinks, the least similar ones. |
| `take(np.arange(k)).sort('Distance')` | Wrong. It keeps the first k rows of `train`, then sorts them. Order matters. |
| `sort('Distance').take(k)` | Wrong. That's the single row at index k, the (k+1)th closest. |

**Step 2. \[B\]: count the Coffee votes.** `==` gives an array of True and False, one per neighbor, and `np.count_nonzero` counts the Trues.

| Choice for \[B\] | Verdict |
|----|----|
| `np.count_nonzero(nearest.column('Kind') == 'Coffee')` | Correct. A number from 0 to k. |
| `nearest.column('Kind') == 'Coffee'` | Wrong. That's k True/False values, not a count, and `if` can't decide whether an array of more than one element is true. |
| `nearest.where('Kind', 'Coffee')` | Wrong. That's a table of the Coffee neighbors. Add `.num_rows` and it works. |

**Step 3. \[C\]: a majority.** More than half of k votes wins.

| Choice for \[C\] | Verdict |
|----|----|
| `coffee_votes > k / 2` | Correct. |
| `coffee_votes > k` | Wrong. The count can never pass k, so it always says Tea. |
| `coffee_votes >= 1` | Wrong. One Coffee vote is enough, even if it loses 1 to 4. |

``` python
def classify(new_row, k):
    d = distance(train.column('Sugar'), train.column('Caffeine'), new_row)
    nearest = train.with_column('Distance', d).sort('Distance').take(np.arange(k))
    coffee_votes = np.count_nonzero(nearest.column('Kind') == 'Coffee')
    if coffee_votes > k / 2:
        return 'Coffee'
    return 'Tea'

classify(test.row(0), 5)
# Output: 'Coffee'
```

**Step 4. iv: an even k.** 2 \> 4 / 2 is False, so a 2 to 2 tie falls through to `return 'Tea'`. The code quietly breaks every tie in Tea's favor. With two kinds, an odd k can't tie, which is why k is usually odd.

**What the bug looks like:** with k more than 1, the \[B\] bug with no count crashes the moment `if` sees an array. (With k = 1 it doesn't crash: a one-element array is allowed in an `if`.)

``` python
if make_array(True, False, True):
    print('Coffee')
# Error: ValueError: The truth value of an array with more than one element is ambiguous. Use a.any() or a.all()
```

The `take(np.arange(k)).sort('Distance')` bug doesn't crash. It just votes with the wrong drinks, so check a classifier against one new row you can work out by hand.

**Your routine for any k-nearest-neighbor code:**

1.  Distance from the new row to **every** training row, with no label in it. Use standard units when the features are on different scales.
2.  Sort ascending by distance, **then** `take(np.arange(k))`.
3.  Count the votes for one class, and compare with k / 2. With more than two classes, `group` the label and sort by `count` instead.
4.  Sanity check: an odd k, and one new row you can check by hand.

**How to spot it:** a training table with a label column, a new row to label, and "the k nearest" or "majority."

## More practice

This problem comes from the Chapter 17 practice set, `data8_ch17_classification_practice.pdf`, which has more problems from warm-ups to full final questions.

**Bring a classmate, and you each get 50% off.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
