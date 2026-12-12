# CS 61A Study Guide (UC Berkeley): Free Practice Problems with Solutions

Free practice for UC Berkeley CS 61A, Structure and Interpretation of Computer Programs. These guides were written for Data C88C (CS C88C), which uses the same *Composing Programs* textbook as CS 61A and covers many of the same topics. So most of the Python and SQL practice here works for CS 61A too. Every problem is original, and all the data is made up.

These guides are my own and aren't affiliated with or endorsed by either course.

## Where each CS 61A topic is covered

| CS 61A topic | Practice it here |
|---|---|
| Lists, mutation, and "what would Python display" | [Final Practice](../datac88c/datac88c_uc_berkeley_final_practice_2026.pdf), Part 1, and [Tips and Pitfalls](../datac88c/datac88c_uc_berkeley_final_tips_and_pitfalls_2026.pdf), Parts 2 and 3 |
| Names vs. objects, `print` vs. `return`, recursion bugs | [Midterm 1 Last-Minute Review](../datac88c/datac88c_uc_berkeley_midterm1_last_minute_review_2026.pdf) |
| Classes, inheritance, and attributes | Final Practice, Part 2, and Tips and Pitfalls, Part 4 |
| Linked lists (`Link`) | Final Practice, Part 3, and Tips and Pitfalls, Part 5 |
| Trees (`Tree`, `t.branches`) | Final Practice, Part 4, and Tips and Pitfalls, Part 6 |
| Iterators: `iter`, `next`, and functions that take only the items they need | Final Practice, Part 5, Tips and Pitfalls, Part 7, and the [Iterators and SQL guide](../datac88c/datac88c_uc_berkeley_final_iterators_sql_2026.pdf), Parts 1 and 2, with a [full iterator walkthrough](../datac88c/datac88c_uc_berkeley_final_walkthrough_iterators_2026.md) |
| `map`, `filter`, and `zip` as lazy iterators | [Iterators and SQL guide](../datac88c/datac88c_uc_berkeley_final_iterators_sql_2026.pdf), Part 1 |
| SQL: the order a query runs in, joins, `GROUP BY` and `HAVING`, and self-joins | The [SQL study guide](../datac88c/datac88c_uc_berkeley_sql_study_guide_2026.pdf) (22 problems, with a [full self-join walkthrough](../datac88c/datac88c_uc_berkeley_sql_walkthrough_self_joins_2026.md) and a [worked example on the blog](https://www.olivertutor.me/blog-posts/sql-study-guide-data-c88c-cs-61a)), Final Practice, Part 6, Tips and Pitfalls, Part 8, and the Iterators and SQL guide, Part 3 |

**Not covered here:** Scheme, interpreters, tail calls, macros, generators, writing iterator classes, and order of growth. Those are CS 61A topics that Data C88C doesn't teach this term.

## Sample problem: lazy `map` and `filter`

Fill in the blanks so `big_squares(t, f)` returns an iterator over `x * x` for each item `x` of `t` for which `f(x)` is true. Nothing may be taken from `t` until an item of the result is needed. Then say what Python displays.

```python
def big_squares(t, f):
    """
    >>> list(big_squares(iter([3, 0, 2]), lambda x: x > 0))
    [9, 4]
    """
    return map(___[A]___, filter(___[B]___, t))
```

```python
>>> def took(x):
...     print('took', x)
...     return x
>>> s = big_squares(map(took, [0, 2, 0, 3, 1]), lambda x: x > 0)
>>> next(s)
______
>>> def both(u):
...     return [len(list(u)), len(list(u))]
>>> both(s)
______
```

<details>
<summary><strong>Step-by-step solution</strong></summary>

**How you'd know to start:** "for each item for which `f(x)` is true" is a `filter`, and "`x * x` for each" is a `map`. "Nothing may be taken until an item is needed" means don't call `list`: `map` and `filter` already wait.

1. **[A]** `lambda x: x * x`. **[B]** `f`, the test itself (`lambda x: f(x)` does the same thing).
2. **`next(s)`.** `map` asks `filter` for one item. `filter` takes 0 (`took 0`), which fails, then 2 (`took 2`), which passes, so `map` hands back `4`. Nothing behind the 2 has been taken.
3. **`both(s)`.** The first `list(u)` takes the rest: `took 0`, `took 3`, `took 1`, and keeps `[9, 1]`, length 2. That used `s` up, so the second `list(u)` is `[]`. The result is `[2, 0]`.

**Trap:** a function that reads its argument all the way through twice works on a list but not on an iterator. The first full read uses the iterator up.

</details>

More worked problems, including trees, linked lists, and SQL, are in the [Data C88C folder](../datac88c/).

## Want 1:1 help?

I tutor CS 61A and Data C88C one on one. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring).

Studying with classmates? Book together and you each get 50% off a one-hour session, for up to 5 discounted hours per person, through December 18, 2026.
