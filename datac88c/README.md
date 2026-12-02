# Data C88C Midterm 1 (UC Berkeley, Fall 2026)

Free review for UC Berkeley Data C88C (C88C), Computational Structures in Data Science, also listed as CS C88C and formerly CS 88. Every example is original.

**Taking CS 61A?** Data C88C and CS 61A both use the *Composing Programs* textbook, so most of this review (names and objects, functions, recursion, linked lists, and objects) applies to CS 61A as well. This guide is my own and isn't affiliated with or endorsed by either course.

| PDF | What it is |
|---|---|
| [Last-Minute Review: Python Surprises and How to Build Up a Solution](datac88c_uc_berkeley_midterm1_last_minute_review_2026.pdf) | 18 short "What would Python display?" surprises with the rule behind each one, covering names and objects, functions, dictionaries, recursion, linked lists, and objects. Then two hard problems built up from easier versions, one step at a time. |

## What's inside

- **Names vs. objects.** Why a linked list looks like it goes empty inside a function while the caller's list is squared. Why `b = a` isn't a copy, and why `nums = nums.append(3)` leaves you with `None`.
- **Functions.** `print` vs. `return`, and a `return` inside the loop.
- **Dictionaries.** Loops give keys, missing keys fail, two names share one dictionary, and a list can't be a key.
- **Recursion.** A forgotten `return` that gives `None` one level up and a crash two levels up, the empty-list base case, and prints on the way back up.
- **Linked lists.** Why you can't use a `for` loop on a `Link`, shared boxes, and "new list" vs. "change the list".
- **Objects.** Instance attributes vs. class attributes, and a local name used where `self.count` was meant.
- **Build it up.** Linked list to dictionary, starting from counting letters in a string. Tree recursion ("can you make the target?"), starting from "is it in there?".

## How to use it

Cover each answer box and fill in the blanks first. Then read the rule. On exam day, ask two questions about every line: does it **move a name** or **change an object**, and is it a **copy** or the **same object**?

## Want 1:1 help?

I tutor Data C88C one on one. **Bring a classmate, and you each get 50% off a session.** When a friend you refer books a session with me, you each get 50% off a one-hour session. Limit: 5 discounted hours per person. Offer ends December 18, 2026. [Book a session at OliverTutor.me](https://www.olivertutor.me/book-tutoring), or email omuellerklein@berkeley.edu to book directly.
