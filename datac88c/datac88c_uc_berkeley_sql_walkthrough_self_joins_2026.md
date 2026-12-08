# UC Berkeley Data C88C Final Review: SQL Self-Joins, Comparing a Table with Itself, Step by Step

UC Berkeley Data C88C, Fall 2026. The final is Wednesday, December 16, 11:30am to 2:30pm. A study guide for the SQL on the final: the order a query runs in, what the table looks like after every step, joins, groups, comparing a table with itself, and where SQL differs from Data 8's tables. Every problem is original.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.

## Why you'd join a table with itself

Some questions are about **pairs of rows from the same table**: two pets of the same kind, two walkers who walked the same pet, a pet that is older than another. A row can only see its own values. To compare two rows of `pets`, you need them **side by side in one row**, and a join is how SQL puts rows side by side.

## Two copies, with two names

Make two copies of the table and give them nicknames with `AS`. The names must differ, or `name` would be ambiguous, just like `pid` was in Part 2.

``` sql
SELECT a.name, b.name
FROM pets AS a JOIN pets AS b ON a.kind = b.kind;
```

``` text
      copy a                          copy b
  Biscuit  dog   ---- same kind ---->  Biscuit  dog
  Mochi    cat                         Mochi    cat
  Pip      dog                         Pip      dog
  Luna     cat                         Luna     cat
  Rex      dog                         Rex      dog
```

The loop goes down copy `a`. For each pet, it scans all of copy `b` and keeps every pet of the same kind. Copy `a` doesn't know copy `b` is the same table. So two kinds of rows show up that you usually don't want:

- **A pet paired with itself**, like Biscuit and Biscuit. It has the same kind as itself.
- **Every pair twice**, like Biscuit and Pip, and later Pip and Biscuit.

``` sql
SELECT a.name, b.name FROM pets AS a JOIN pets AS b ON a.kind = b.kind;
```

| name    | name    |
|---------|---------|
| Biscuit | Biscuit |
| Biscuit | Pip     |
| Biscuit | Rex     |
| Mochi   | Luna    |
| Mochi   | Mochi   |
| Pip     | Biscuit |
| Pip     | Pip     |
| Pip     | Rex     |
| Luna    | Luna    |
| Luna    | Mochi   |
| Rex     | Biscuit |
| Rex     | Pip     |
| Rex     | Rex     |

## Counting the rows

A group of k rows that all match each other gives k times k rows. The 2 cats give 4, and the 3 dogs give 9, for 13 in all.

| Condition | What it removes | cats (k = 2) | dogs (k = 3) | total |
|----|----|----|----|----|
| none | nothing | 4 | 9 | 13 |
| `a.name != b.name` | the k self-pairs | 2 | 6 | 8 |
| `a.name < b.name` | self-pairs and the flipped copy of each pair | 1 | 3 | 4 |

`<` on text means "comes earlier in the alphabet." `Biscuit < Biscuit` is false, so the self-pair goes. Of `Biscuit, Pip` and `Pip, Biscuit`, only the first has the earlier name on the left, so each pair is kept once.

## When the comparison does the work for you

If the question compares values, the comparison often removes the unwanted rows by itself. "Which pet is older than another pet of the same kind?" uses `a.age > b.age`. No pet is older than itself, and only one order of a pair can be true. So no `<` on names is needed.

``` sql
SELECT a.name || ' is older than ' || b.name AS fact FROM pets AS a JOIN pets AS b ON a.kind = b.kind AND a.age > b.age ORDER BY a.name, b.name;
```

| fact                      |
|---------------------------|
| Biscuit is older than Pip |
| Mochi is older than Luna  |
| Rex is older than Biscuit |
| Rex is older than Pip     |

This `ON` has two conditions joined by `AND`. That is allowed, and it's common in self-joins.

## The problem

Fill in the blanks so the query returns every pair of walkers who walked the same pet, with that pet's `pid`. List each pair once for each pet they share, with the alphabetically earlier walker on the left.

``` sql
SELECT a.walker, b.walker, a.pid
FROM walks AS a JOIN walks AS b ON ___[A]___
WHERE ___[B]___
ORDER BY a.walker, b.walker;
```

- **i.** Fill in blank \[A\].

- **ii.** Fill in blank \[B\].

**iii.** With no `WHERE`, how many rows come back? **iv.** With `WHERE a.walker != b.walker`?

## Step-by-step solution

**Answers:** \[A\] `a.pid = b.pid`, \[B\] `a.walker < b.walker`. **iii.** 15. **iv.** 8.

**The idea behind this problem.** The question is about two walks at once: two walkers, one pet. A row of `walks` only knows about one walk. To compare two walks, you put two rows of `walks` side by side, which is a join of `walks` with itself.

**How you'd know to start:** "pair of walkers" plus "the same pet." The pair tells you it's a self-join. What the two walks have in common, the pet, goes in `ON`.

**Picture it.** Two copies of `walks`, called `a` and `b`. For each walk in `a`, scan every walk in `b` and keep the ones on the same pet.

``` text
  copy a             copy b                     rows made
  Ana  p1   ---->    Ana p1, Ben p1, Cal p1     Ana-Ana, Ana-Ben, Ana-Cal
  Ana  p2   ---->    Ana p2, Cal p2             Ana-Ana, Ana-Cal
  Ben  p1   ---->    Ana p1, Ben p1, Cal p1     Ben-Ana, Ben-Ben, Ben-Cal
  Ben  p3   ---->    Ben p3                     Ben-Ben
  Cal  p2   ---->    Ana p2, Cal p2             Cal-Ana, Cal-Cal
  Cal  p1   ---->    Ana p1, Ben p1, Cal p1     Cal-Ana, Cal-Ben, Cal-Cal
  Dee  p5   ---->    Dee p5                     Dee-Dee
```

**Step 1. \[A\], with no WHERE.** That's 15 rows. Biscuit (`p1`) has 3 walks, so 3 times 3 = 9 rows. Mochi (`p2`) has 2, so 4 rows. Pip and Rex have 1 each, so 1 row each.

``` sql
SELECT a.walker, b.walker, a.pid FROM walks AS a JOIN walks AS b ON a.pid = b.pid;
```

| walker | walker | pid |
|--------|--------|-----|
| Ana    | Ana    | p1  |
| Ana    | Ben    | p1  |
| Ana    | Cal    | p1  |
| Ana    | Ana    | p2  |
| Ana    | Cal    | p2  |
| Ben    | Ana    | p1  |
| Ben    | Ben    | p1  |
| Ben    | Cal    | p1  |
| Ben    | Ben    | p3  |
| Cal    | Ana    | p2  |
| Cal    | Cal    | p2  |
| Cal    | Ana    | p1  |
| Cal    | Ben    | p1  |
| Cal    | Cal    | p1  |
| Dee    | Dee    | p5  |

**Step 2. \[B\].** Cross out the 7 rows where a walk met itself, and keep one order of each pair. `a.walker < b.walker` does both.

| Choice for \[B\] | Rows | What goes wrong |
|----|----|----|
| (no `WHERE`) | 15 | Every walk is paired with itself, and every pair appears twice. |
| `a.walker != b.walker` | 8 | The self-pairs are gone, but Ana and Ben also shows up as Ben and Ana. |
| `a.walker = b.walker` | 7 | Keeps *only* the walks paired with themselves, the opposite of what's asked. |
| `a.walker < b.walker` | 4 | Correct. No self-pairs, and each pair once. |

``` sql
SELECT a.walker, b.walker, a.pid FROM walks AS a JOIN walks AS b ON a.pid = b.pid WHERE a.walker < b.walker ORDER BY a.walker, b.walker;
```

| walker | walker | pid |
|--------|--------|-----|
| Ana    | Ben    | p1  |
| Ana    | Cal    | p1  |
| Ana    | Cal    | p2  |
| Ben    | Cal    | p1  |

``` sql
SELECT COUNT(*) FROM walks AS a JOIN walks AS b ON a.pid = b.pid WHERE a.walker != b.walker;
```

| COUNT(\*) |
|-----------|
| 8         |

**What the bug looks like.** You forget the `WHERE` and every walker shows up next to themselves, like `Dee, Dee, p5`. Or you use `!=` and get twice the rows you expected, each pair once in each order.

**Your routine:**

1.  Name two copies with `AS a` and `AS b`.
2.  Put what the pair shares in `ON`.
3.  Add `a.x < b.x` on a column that tells the rows apart, unless your comparison already removes self-pairs and flipped pairs.
4.  Check the count: a group of k matching rows gives k times k rows with no `WHERE`. `!=` takes away the k self-pairs, and `<` keeps half of what's left.

**How to spot it:** the question says "pair," "two different," "both," "same \_\_\_ as another," or "older than another." Any time the answer needs two rows of one table at once, it's a self-join.

## More practice

This problem comes from the Data C88C SQL study guide, `datac88c_uc_berkeley_sql_study_guide_2026.pdf`, which shows the table after every step of a query and has more practice on joins, groups, and self-joins.

**Bring a classmate.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026.

**Book a session at OliverTutor.me**, or email omuellerklein@berkeley.edu to book directly.
