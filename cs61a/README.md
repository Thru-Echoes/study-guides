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
| Iterators and iterator classes | Final Practice, Part 5, Tips and Pitfalls, Part 7, and the [Iterators and SQL guide](../datac88c/datac88c_uc_berkeley_final_iterators_sql_2026.pdf), Parts 1 and 2, with a [full iterator walkthrough](../datac88c/datac88c_uc_berkeley_final_walkthrough_iterators_2026.md) |
| `map`, `filter`, and `zip` as lazy iterators | [Iterators and SQL guide](../datac88c/datac88c_uc_berkeley_final_iterators_sql_2026.pdf), Part 1 |
| SQL: joins, `GROUP BY`, and `HAVING` | Final Practice, Part 6, Tips and Pitfalls, Part 8, and the Iterators and SQL guide, Part 3 |

**Not covered here:** Scheme, interpreters, tail calls, macros, generators, and order of growth. Those are CS 61A topics that Data C88C doesn't teach this term.

## Sample problem: an iterator class

`Matchups` is an iterator over every pair of players on different teams. Each pair appears once, in list order: the first player with each later player, then the second player with each later player, and so on.

```python
>>> players = [('Ana', 'red'), ('Bo', 'blue'), ('Cy', 'red'), ('Di', 'blue')]
>>> m = Matchups(players)
>>> next(m)
'Ana vs Bo'
>>> next(m)
'Ana vs Di'
>>> next(m)
'Bo vs Cy'
>>> list(m)
['Cy vs Di']
```

Fill in `__next__`:

```python
class Matchups:
    def __init__(self, players):
        self.players = players
        self.i = 0
        self.j = 1

    def __iter__(self):
        return self

    def __next__(self):
        while ___[A]___:
            while self.j < len(self.players):
                name1, team1 = self.players[self.i]
                name2, team2 = self.players[self.j]
                self.j += 1
                if ___[B]___:
                    return ___[C]___
            self.i += 1
            self.j = ___[D]___
        raise StopIteration
```

<details>
<summary><strong>Step-by-step solution</strong></summary>

**How you'd know to start:** "every pair, each once, in order" is two indices, `i` for the first player and `j` for a later one. Because `next` gives one pair and must pick up where it left off, both indices live on `self`, not in local variables.

**Build it up.** As a plain function that prints every pair, this is two nested loops, `for i in range(len(s))` and `for j in range(i + 1, len(s))`. The iterator is the same loops, with `i` and `j` saved on `self` so that a `return` can pause them.

1. **[A]** The first player can be anyone except the last, who has nobody after them: `self.i < len(self.players) - 1`.
2. **[B]** Only different teams count: `team1 != team2`.
3. **[C]** Hand back one string with `return`: `name1 + ' vs ' + name2`. With `print`, `next` would hand back `None`.
4. **[D]** When `j` runs off the end, the next first player starts with the player right after them: `self.i + 1`. Using `0` would repeat pairs in the other order, and using `self.i` would pair a player with themselves.

**Trap:** if `self.j += 1` moved below the `if` block, the `return` would leave before `j` moves, and `next(m)` would return `'Ana vs Bo'` every time, forever.

</details>

More worked problems, including trees, linked lists, and SQL, are in the [Data C88C folder](../datac88c/).

## Want 1:1 help?

I tutor CS 61A and Data C88C one on one. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring).

Studying with classmates? Book together and you each get 50% off a one-hour session, for up to 5 discounted hours per person, through December 18, 2026.
