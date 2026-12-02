# Data C88C Study Guides (UC Berkeley, Fall 2026)

Free final and midterm review for UC Berkeley Data C88C (C88C), Computational Structures in Data Science, also listed as CS C88C and formerly CS 88. Every problem is original, and all the data is made up.

**Taking CS 61A?** Data C88C and CS 61A both use the *Composing Programs* textbook, so most of this review (names and objects, functions, recursion, linked lists, and objects) applies to CS 61A as well. This guide is my own and isn't affiliated with or endorsed by either course.

## Final exam: Wednesday, December 16, 11:30am to 2:30pm

| PDF | What it is |
|---|---|
| [Final Practice](datac88c_uc_berkeley_final_practice_2026.pdf) | Where the points went on the last 4 finals, then 16 problems in 6 parts, from Warm-up to Challenge, including a multi-part tree question where later parts call earlier ones. Step-by-step solutions for 4. 20 pages. |
| [Final Tips and Pitfalls](datac88c_uc_berkeley_final_tips_and_pitfalls_2026.pdf) | The traps recent finals set, each as a short Python or SQL transcript, why it happens, and the rule. Part 1 covers how the exam asks questions, and Parts 2 to 8 go topic by topic. |

### What the final practice covers

- **Lists and mutation.** `and` and `or`, copies that share, and changing a list while you loop over it.
- **Classes and inheritance.** Attribute lookup, ids, and a shared default list.
- **Linked lists.** Building, filtering, and changing `Link` objects.
- **Trees.** `t.branches` vs. `t[0]`, filling nodes, leaves, and size.
- **Iterators.** `map` waits, `next` past the end, and each `iter` keeps its own place.
- **SQL.** Filtering, sorting, joins, `GROUP BY`, and `HAVING`.

### Five traps that cost the most

- **`append` and `extend` hand back `None`.** So `s.append(s.extend([4, 5]))` adds `None` to the end of `s`, and `s = s.append(x)` leaves you with `None`.
- **`and` and `or` hand back a value, not `True` or `False`.** `0 or "hi"` is `"hi"`.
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
