# My Mistakes Diary (Python, AI, Unix)

I write one entry a day: what went wrong, what I learned, and what to revise.

## Day 1 - Dec 11: Python basics, Colab, Google Sheet, Codespaces
**Mistakes / confusion**
- Named a variable `Is_student` with a capital I. It works, but Python names use lowercase (`is_student`), and names are case-sensitive.
- Google Sheet headers: typed "data read" instead of "Date read", and forgot the "Method" column.
- Exercise 5 (average of marks): confused about the brackets in `(m1 + m2 + m3) / 3` and about showing 2 decimal places.
- Mixed up `/` and `//`.
- Did not know what the folder in the GitHub file path was for (`day01/...`).

**Learned**
- A variable is a name pointing at a value, and Python needs no type written.
- `input()` always gives text, so numbers need `int(...)` or `float(...)`.
- `/` gives a decimal, `//` gives a whole number. f-strings look like `f"Hello {name}"`.
- Python has no curly brackets and no semicolons. It uses indentation.
- Brackets control what happens first in a calculation.

**Revise:** Python Day 1 exercises again on Dec 18.
------------------------------------------------------------------------------------------------
## Day 2 - Dec 12: Operators, conditions, loops, Unix, types of ML
**Mistakes / confusion**
- Wanted to print values on separate lines. Ways: one `print` per line, `\n`, or `sep="\n"`.
- Deleted my codespace. That is fine, because my files are safe in the repo.
- Python Day 2 mistakes:an infinite loop in while loop
  

**Learned**
- Operators: `//`, `%`, `**`, `and`, `or`, `not`. No `x++`, so I write `x += 1`.
- `if`, `elif`, `else` need a colon and indentation.
- `range(1, 6)` gives 1 to 5, and the end value is not included.
- Unix: `mkdir`, `touch`, `cp`, `mv`, `rm`. `rm` has no undo.
- Supervised learning (classification and regression), unsupervised (clustering), reinforcement (reward).

**Revise:** loops and FizzBuzz again on Dec 19.
-------------------------------------------------------------------------------------------------------
## Rules to remember
1. Python names use lowercase with underscores.
2. `input()` gives text, so convert it.
3. A block needs a colon and indentation.
4. `rm` has no undo. Check with `pwd` first.
6. Stop or delete my codespace when I finish.
