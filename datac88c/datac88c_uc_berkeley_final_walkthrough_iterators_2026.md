# UC Berkeley Data C88C Final Review: How Iterators Work, with a Fill-in-the-Function Problem, Step by Step

UC Berkeley Data C88C, Fall 2026. The final is Wednesday, December 16, 11:30am to 2:30pm. Practice on iterators, the lazy built-ins `map`, `filter`, and `zip`, and SQL, written the way this term's lab and homework ask about them. Every problem is original.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## Before you start

This term's lab and homework ask for functions that take an **iterator** `t`. The doctests then call `next(t)` to check that the function took exactly the items it needed and left the rest. Two habits help:

- `for x in t:` takes items one at a time, and stops on its own when `t` runs out. A `return` inside it stops taking items right away.
- The iterators `iter`, `map`, and `filter` make can't be indexed, sliced, or measured with `len`. Read them with `for`, `next`, or a lazy built-in.

## The problem

Fill in the blanks.

``` python
def gaps(t):
    """Return a list of each item of t minus the item just before it.

    >>> gaps(iter([3, 5, 9, 10]))
    [2, 4, 1]
    >>> gaps(map(abs, [-1, 4, -2]))
    [3, -2]
    >>> gaps(iter([7]))
    []
    >>> gaps(iter([]))
    []
    """
    result = []
    for prev in t:
        for ___[A]___:
            result.append(___[B]___)
            ___[C]___
    return result
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

- **iii.** Fill in blank \[C\].

**iv.** For a list, `[b - a for a, b in zip(s, s[1:])]` gives the gaps. Why can't `gaps` do that with `t`?

## Step-by-step solution

**Answers:** \[A\] `x in t` (`x in list(t)` also works, but it copies the rest of `t` first), \[B\] `x - prev`, \[C\] `prev = x`. **iv.** `t` is an iterator from `iter` or `map`, and those can't be sliced: `t[1:]` is a `TypeError`.

**How you'd know to start:** "the item just before it" means you have to remember one item while you read the next. With an iterator, you can't look back, so you keep the previous item in a variable.

**The big idea of iterators.** An iterator is a **bookmark** in a sequence that only moves forward. Every `next(t)`, and every pass of a `for` loop over `t`, moves the same bookmark one step. Nothing can move it back, and every piece of code that reads `t` shares that one bookmark. So two loops over the same iterator don't each see all the items. Together, they split the items between them.

**Picture it.** One bookmark, two loops sharing it, on `iter([3, 5, 9, 10])`.

``` text
 items:      3      5      9      10
             ^
 outer loop takes 3        -> prev = 3       bookmark moves past 3
                    ^
 inner loop takes 5        -> gap 5 - 3 = 2, then prev = 5
                           ^
 inner loop takes 9        -> gap 9 - 5 = 4, then prev = 9
                                  ^
 inner loop takes 10       -> gap 10 - 9 = 1, then prev = 10
                                         ^ (end)
 inner loop finds nothing left and stops. The outer loop asks for the
 next item, finds nothing left, and stops too. Result: [2, 4, 1]
```

**Step 1. The outer loop.** `for prev in t` takes the first item and names it `prev`. If `t` is empty, the loop body never runs, and the result is `[]`.

**Step 2. The inner loop, \[A\].** The inner loop reads the *same* iterator, so it starts at the second item and takes all the rest.

| Choice for \[A\] | Verdict |
|----|----|
| `x in t` | Correct. It shares the bookmark, so it starts right after `prev`. |
| `x in t[1:]` | Error. An iterator from `iter` or `map` can't be sliced. |
| `x in range(len(t))` | Error. An iterator has no `len`. And `x` would be an index, not an item. |
| `x in list(t)` | Gives the right list here, because `list(t)` takes everything after `prev`. But it copies the rest of `t` first, so it can't work on a very long or endless iterator. |

**Step 3. \[B\] and \[C\].** Record the gap, then slide forward: the current item becomes the previous one.

| Choice for \[B\] | Verdict |
|----|----|
| `x - prev` | Correct. Each item minus the one just before it. |
| `prev - x` | Wrong sign: `[-2, -4, -1]`. |
| `next(t) - prev` | Wrong. `next(t)` moves the bookmark again, skipping an item, and fails at the end (see below). |

| Choice for \[C\] | Verdict |
|----|----|
| `prev = x` | Correct. Slide the "previous" item forward. |
| nothing | Wrong. Every gap is measured from the first item: `[2, 6, 7]`. |
| `x = prev` | Wrong. It changes the loop variable, which the next pass overwrites, so `prev` never moves. Same output as nothing. |

**Step 4. Why the outer loop runs only once.** When the inner loop ends, `t` is used up. The outer loop asks `t` for another item, gets none, and stops. The outer loop is really just a safe way to take the first item, one that does nothing when `t` is empty.

``` python
def gaps(t):
    result = []
    for prev in t:
        for x in t:
            result.append(x - prev)
            prev = x
    return result


def gaps_no_slide(t):
    result = []
    for prev in t:
        for x in t:
            result.append(x - prev)
    return result


def gaps_next(t):
    result = []
    for prev in t:
        for x in t:
            result.append(next(t) - prev)
            prev = x
    return result
```

``` python
>>> gaps(iter([3, 5, 9, 10]))
[2, 4, 1]
>>> gaps(map(abs, [-1, 4, -2]))
[3, -2]
>>> gaps(iter([7]))
[]
>>> gaps(iter([]))
[]
>>> gaps_no_slide(iter([3, 5, 9, 10]))
[2, 6, 7]
>>> t = iter([3, 5, 9])
>>> t[1:]
Traceback (most recent call last):
  ...
TypeError: 'list_iterator' object is not subscriptable
```

**What the bug looks like:** the wrong answers look like this.

- No slide (\[C\] left out): the gaps grow, `[2, 6, 7]`, because each one is measured from 3.
- An extra `next(t)`: the bookmark moves twice per pass. The loop runs out of items in the middle of a pass, and `next` raises `StopIteration`.

``` python
>>> gaps_next(iter([3, 5, 9, 10]))
Traceback (most recent call last):
  ...
StopIteration
```

**Your routine for any "fill in the function that takes an iterator" problem:**

1.  Draw the bookmark. Every `next`, `for`, `list`, `sum`, `map` or `zip` that reads `t` moves it.
2.  Never index, slice or `len` an iterator. Read it with `for` or `next`.
3.  To compare neighbors, keep the previous item in a variable and slide it forward each step.
4.  Trace the empty and one-item doctests by hand. They catch most bugs.

**How to spot it:** a function whose argument is an iterator (the doctests call `iter(...)` or `map(...)`), and a question about neighbors, running totals, or "the item before."

## More practice

This problem comes from the Data C88C final guide on iterators and SQL, `datac88c_uc_berkeley_final_iterators_sql_2026.pdf`, which has more practice on iterators, `map`, `filter`, `zip`, and SQL.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
