# Data C88C (CS C88C) Study Guides: UC Berkeley Final and Midterm Practice

Free final and midterm review for UC Berkeley Data C88C (C88C), Computational Structures in Data Science, also listed as CS C88C and formerly CS 88. Every problem is original, and all the data is made up.

**Taking CS 61A?** Data C88C and CS 61A both use the *Composing Programs* textbook, so most of this practice applies to CS 61A as well. See the [CS 61A page](../cs61a/) for a topic-by-topic map. These guides are my own and aren't affiliated with or endorsed by either course.

## Final exam: Wednesday, December 16, 11:30am to 2:30pm

| PDF | What it is |
|---|---|
| [Final Study Plan](datac88c_final_study_plan_2026.pdf) | How to study every topic on the final, in ten steps. For each topic: a question from this term's practice final or a past exam to try first, my step-by-step questions that build the same skills, and more practice. It also covers the long questions that mix topics and which past exam questions to skip. Every question is linked. 4 pages. |
| [Final Practice](datac88c_uc_berkeley_final_practice_2026.pdf) | 18 problems in 7 parts, from Warm-up to Challenge, ending with two long Exam Style Questions: one that chains a shared iterator, recursion, and `filter`, and one that asks about the same data first as classes and then as SQL tables. Also a multi-part tree question where later parts call earlier ones. Part 5 practices the iterator forms this term taught: `iter` and `next`, lazy `map` and `filter`, and functions that take only the items they need. Part 6 shows the order SQL runs its clauses in and the table after each step. Step-by-step solutions for 4. 25 pages. |
| [Final: Iterators, map, filter, zip, and SQL](datac88c_uc_berkeley_final_iterators_sql_2026.pdf) | Deeper practice on iterators, the lazy built-ins, and SQL, written the way this term's lab and homework ask about them. 25 problems. Part 1 is "what would Python display," with tables that trace each `next` call. Part 2 is fill-in-the-blank functions that take an iterator, including `map` and `filter` with a `lambda`. Part 3 is SQL, with the table after each step, `WHERE` vs. `HAVING`, and self-joins. Step-by-step solutions for 6. 31 pages. |
| [SQL: How a Query Runs, Step by Step](datac88c_uc_berkeley_sql_study_guide_2026.pdf) | 22 problems in 5 parts: the order a query runs in, joins, groups, comparing a table with itself, and where SQL differs from Data 8's tables. Step-by-step solutions for 5. 26 pages. Also fits the SQL in CS 61A. A [blog post](https://www.olivertutor.me/blog-posts/sql-study-guide-data-c88c-cs-61a) walks through one query step by step. |
| [Walkthrough: how iterators work](datac88c_uc_berkeley_final_walkthrough_iterators_2026.md) | Problem 2.3 from the iterators guide worked in full as a readable page: the bookmark picture, why each option is right or wrong, and what the common bug looks like. |
| [Walkthrough: SQL self-joins](datac88c_uc_berkeley_sql_walkthrough_self_joins_2026.md) | Comparing a table with itself as a readable page: why you'd join a table with itself, two copies with two names, and how to drop a row paired with itself and pairs that show up twice. |
| [Final Tips and Pitfalls](datac88c_uc_berkeley_final_tips_and_pitfalls_2026.pdf) | The traps recent finals set, each as a short Python or SQL transcript, why it happens, and the rule. Part 1 covers how the exam asks questions, and Parts 2 to 8 go topic by topic. |

### What the final practice covers

- **Lists and mutation.** `and` and `or`, copies that share, and changing a list while you loop over it.
- **Classes and inheritance.** Attribute lookup, ids, and a class list shared by every instance.
- **Linked lists.** Building, filtering, and changing `Link` objects.
- **Trees.** `t.branches` vs. `t[0]`, filling nodes, leaves, and size.
- **Iterators.** `map` waits, `next` past the end, and each `iter` keeps its own place.
- **SQL.** Filtering, sorting, joins, `GROUP BY`, `HAVING`, and why `SUM(price) / COUNT(*)` can drop the decimals.
- **Exam style questions.** Long questions in the shape of this term's practice final, where later parts call earlier ones.

### Five traps that cost the most

- **`append` and `extend` hand back `None`.** So `s.append(s.extend([4, 5]))` adds `None` to the end of `s`, and `s = s.append(x)` leaves you with `None`.
- **`and` and `or` hand back one of their values as it is, not a new `True` or `False`.** `0 or "hi"` is `"hi"`.
- **A child `__init__` replaces the parent's.** If the child doesn't call `super().__init__`, the parent's attributes never get set.
- **Check for empty before you touch `.rest`.** Put `link is Link.empty` on the left of `or`.
- **`WHERE` is for rows, and `HAVING` is for groups.** A condition with `SUM`, `COUNT`, `MAX`, or `AVG` goes in `HAVING`.

A sample from the Tips and Pitfalls guide. Cover the output and predict it first:

```python
>>> s = [1, 2]
>>> t = s.append(3)
>>> print(t)
None
>>> s.append(s.extend([4, 5]))
>>> s
[1, 2, 3, 4, 5, None]
```

`extend` changes `s`, then hands back `None`, and that `None` gets appended. List-changing methods return `None`.

### Sample problems with step-by-step solutions

**A tree problem (Final Practice 4.2).** Mutate `t` (in which no node appears twice) so that every node with fewer than `k` branches gets new leaves labeled `v` until it has exactly `k`. Return how many leaves were added. New leaves shouldn't get leaves of their own.

```python
def fill_to(t, k, v):
    """
    >>> t = Tree(1, [Tree(2), Tree(3, [Tree(4), Tree(5)])])
    >>> fill_to(t, 2, 0)
    6
    >>> [b.label for b in t.branches[0].branches]
    [0, 0]
    """
    added = 0
    for b in t.branches:
        added += ___[A]___
    while ___[B]___:
        t.branches.append(___[C]___)
        added += 1
    return added
```

<details>
<summary><strong>Step-by-step solution</strong></summary>

**How you'd know to start:** "mutate" plus "return how many" means doing both in one pass. Recurse into each branch and add up what it reports, then fix this node and count what you added.

1. **[A]** Each branch fills itself and reports its count: `fill_to(b, k, v)`.
2. **[B] and [C]** While this node is short of `k`, append a new leaf: `len(t.branches) < k` and `Tree(v)`. Append a new `Tree` each time.
3. **Check the example.** Nodes 2, 4, and 5 each get two leaves, and the root and node 3 already have two. That's 6.

**Why the order matters:** the `for` loop visits whatever is in `t.branches` at that moment. If you add the leaves first, the loop visits the new leaves too, fills them, then fills their new leaves, forever, and you get a `RecursionError`.

**Trap:** `t.branches.append(v)` puts a number where a tree should be. Append `Tree(v)`.

</details>

**A SQL problem (Final Practice 6.3).** The `trails` table has one row per trail, and `hikes` has one row per hike.

| name | park | miles | climb |
|---|---|---|---|
| Ridge Loop | Tilden | 4.2 | 900 |
| Lake Path | Tilden | 2.0 | 100 |
| Redwood Run | Joaquin | 5.5 | 1200 |
| Fern Walk | Joaquin | 1.5 | 150 |
| Summit Trail | Diablo | 7.0 | 2500 |
| Creek Trail | Diablo | 3.0 | 400 |

| hiker | trail | hours |
|---|---|---|
| Ana | Ridge Loop | 2.0 |
| Ana | Summit Trail | 4.5 |
| Bo | Lake Path | 1.0 |
| Bo | Fern Walk | 0.5 |
| Cy | Redwood Run | 3.0 |
| Cy | Ridge Loop | 2.5 |
| Di | Summit Trail | 5.0 |
| Di | Creek Trail | 1.5 |
| Ana | Fern Walk | 0.5 |
| Di | Fern Walk | 1.0 |

Fill in the blanks so the query returns each hiker's total miles as `total`, only for hikers with more than 8 total miles, biggest first.

```sql
SELECT hiker, ___[A]___
FROM hikes JOIN trails ON trail = name
___[B]___
___[C]___
ORDER BY total DESC;
```

<details>
<summary><strong>Step-by-step solution</strong></summary>

**How you'd know to start:** "each hiker's total" means one output row per hiker, so `GROUP BY hiker` with `SUM`. "Only hikers with more than 8 total" is a condition on the group's total, and conditions on groups go in `HAVING`.

1. **Picture the join first.** Each hike row gets its trail's miles. Ana has three hikes: 4.2, 7.0, and 1.5.
2. **[A]** Add the miles in each group and name the column: `SUM(miles) AS total`. The name matters because `ORDER BY total` uses it.
3. **[B]** One group per hiker: `GROUP BY hiker`.
4. **[C]** Filter whole groups by their sum: `HAVING SUM(miles) > 8`. `WHERE miles > 8` can't do this. `WHERE` runs before grouping and looks at one hike at a time, and no single trail is over 8 miles.

```sql
SELECT hiker, SUM(miles) AS total
FROM hikes JOIN trails ON trail = name
GROUP BY hiker
HAVING SUM(miles) > 8
ORDER BY total DESC;
```

| hiker | total |
|---|---|
| Ana | 12.7 |
| Di | 11.5 |
| Cy | 9.7 |

**Check Bo.** Lake Path (2.0) plus Fern Walk (1.5) is 3.5, so `HAVING` drops him.

</details>

## Midterm 1

| PDF | What it is |
|---|---|
| [Last-Minute Review: Python Surprises and How to Build Up a Solution](datac88c_uc_berkeley_midterm1_last_minute_review_2026.pdf) | 18 short "What would Python display?" surprises with the rule behind each one, covering names and objects, functions, dictionaries, recursion, linked lists, and objects. Then two hard problems built up from easier versions, one step at a time. |

### What's inside

- **Names vs. objects.** Why a linked list looks like it goes empty inside a function while the caller's list is squared. Why `b = a` isn't a copy, and why `nums = nums.append(3)` leaves you with `None`.
- **Functions.** `print` vs. `return`, and a `return` inside the loop.
- **Dictionaries.** Loops give keys, missing keys fail, two names share one dictionary, and a list can't be a key.
- **Recursion.** A forgotten `return` that gives `None` one level up and a crash two levels up, the empty-list base case, and prints on the way back up.
- **Linked lists.** Why you can't use a `for` loop on a `Link`, shared boxes, and "new list" vs. "change the list".
- **Objects.** Instance attributes vs. class attributes, and a local name used where `self.count` was meant.
- **Build it up.** Linked list to dictionary, starting from counting letters in a string. Tree recursion ("can you make the target?"), starting from "is it in there?".

### How to use it

Cover each answer box and fill in the blanks first. Then read the rule. On exam day, ask two questions about every line: does it **move a name** or **change an object**, and is it a **copy** or the **same object**?

## Want 1:1 help?

I tutor Data C88C one on one. **Bring a classmate, and you each get 50% off a session.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring), or email omuellerklein@berkeley.edu to book directly.
