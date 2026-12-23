# My Mistakes Diary (Python, Unix)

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
## Day 3 - Dec 13: Functions, Kaggle first look
**Mistakes / confusion**
- Everything in Python Day 3 went fine, except returning two values at once. My function printed `(8, 12)` and I did not understand why.
- Kaggle: first looked at "Your Datasets" instead of the public Datasets page. The new layout has Datasets under Data Hub.
- Kaggle: the side panel hid the output path, so I closed the panel to read it.

**Learned**
- A function starts with `def` and ends its first line with a colon.
- `return` sends a value back. Without it, the function gives back `None`.
- A function can return more than one value. Python packs them into a tuple like `(8, 12)`, and I unpack them with `area, perimeter = rectangle(4, 2)`.
- A variable made inside a function (local) cannot be used outside it.
- pandas: `pd.read_csv()` loads a table. `df.head()`, `df.shape`, `df.columns` and `df.info()` show what is inside before I build a model.
- Titanic data: `Survived` is the label (classification), `Age` is a float with missing values.

**Revise:** functions and multiple return values again on Dec 20.
--------------------------------------------------------------------------------------
## Day 4 - Dec 14: Lists, tuples, sets, dictionaries
**Mistakes / confusion**
- Wondered where arrays are in Python. A list does the job of a Java array, and NumPy arrays come later for maths and AI.

**Learned**
- List `[ ]` (ordered, can change), tuple `( )` (ordered, cannot change), set `{ }` (unique, no order), dictionary `{key: value}` (look up by key).
- Slicing is `[start:stop:step]` and the stop is not included. `[::-1]` reverses.
- `b = a` does not copy a list. Use `a.copy()`.
- `x = x.sort()` makes `x` equal to `None`. `sort()` changes the list in place.
- `d.get(key, 0)` counts without a KeyError. A set removes duplicates and checks "have I seen this?" fast.
- Python collections match Java: list = ArrayList, set = HashSet, dictionary = HashMap.

**Revise:** exercises 4, 5 and 10 again on Dec 21.

----------------------------------------------------------------------------------------
## Day 5 - Dec 15: Strings and file handling
**Mistakes / confusion**
- that " " and ' '  doesn't matter in python

**Learned**
- Strings are immutable, and their methods return new strings.
- `split()` makes a list, and `join()` makes a string.
- File modes: `'r'` read, `'w'` write (erases first), `'a'` append. I use `with open(...)` so the file closes itself.

**Revise:** exercises 4, 6 and 8 on Dec 22.
-------------------------------------------------------------------------------------------
## Day 6 - Dec 16: Errors, modules, pip
**Mistakes / confusion**
- importing own module confused me.

**Learned**
- try / except / else / finally. Catch the specific error. The last line of an error message says what went wrong.
- import, from ... import, and as. pip installs packages from PyPI.

**Revise:** exercises 2 and 3 again on Dec 23.
--------------------------------------------------------------------------------------------
# Day 7 - Dec 17: Classes and objects
**Mistakes / confusion**
- __init__, __eq__, __str__ confused me

**Learned**
- A class is a blueprint, an object is one thing made from it. `__init__` is the constructor, and `self` is the object.
- `class Child(Parent)` inherits, and `super()` reaches the parent.
- A name starting with `_` means 'do not touch directly'.

**Revise:** exercises 3 and 4 again on Dec 24.
------------------------------------------------------------------------------------------
# Day 8 - Dec 18: NumPy
**Mistakes / confusion**
- the standardisation, scaling formula

**Learned**
- A NumPy array does maths on all its numbers at once (vectorisation). A list `* 2` repeats instead.
- `shape`, slicing with `m[row, col]`, `m[:, 0]` for a column, masks to filter, `axis=0` for columns and `axis=1` for rows.
- standardisation = (x - x.mean())/x.std()
- scaling = (x - x.min()) / (x.max() - x.min())
- Broadcasting stretches a smaller array to fit.

**Revise:** exercises 2 and 5 again on Dec 25
----------------------------------------------------------------------------------------------
## Day 9 - Dec 19: pandas and Matplotlib 
**Mistakes / confusion**
- evrything was fine but i shd do exercises again .

**Learned**
- A DataFrame is a table, and one column is a Series.
- Filter with `df[(df['a'] > 1) & (df['b'] == 'x')]`: use `&` or `|`, and put each condition in brackets.
- `isnull().sum()` finds gaps, `fillna()` fills them, `groupby()` compares groups, `value_counts()` counts values.
- Charts: line for change, bar for groups, histogram for spread, scatter for two numbers. Always add a title and labels. 

**Revise:** pandas steps 5 to 8 again on Dec 26.
------------------------------------------------------------------------------------------
## Day 10 - Dec 21: The everyday tools
**Mistakes / confusion**
- zip(), enumerate() confused me

**Learned**
- `enumerate(list, start=1)` gives a counter and the item. `zip(a, b)` pairs two lists side by side. `dict(zip(keys, values))` builds a dictionary.
- Comprehensions build a collection in one line: `[x * x for x in range(5) if x % 2 == 0]`.
- `lambda s: s[1]` is a tiny nameless function. I use it as a sorting key: `sorted(students, key=lambda s: s[1])`.
- `*args` collects extra inputs into a tuple, and `**kwargs` collects named ones into a dictionary. `first, *rest = [1, 2, 3]` unpacks a list.

**Revise:** exercises 2 and 4 again on Dec 28.

-------------------------------------------------------------------------------------------
## Day 11 - Dec 22: JSON and APIs

**Mistakes / confusion**

- Confused Python dictionaries with JSON format.
- Needed clarification on how API responses are accessed.
- Confused handling API errors and HTTP status codes.

**Learned**

- JSON (JavaScript Object Notation) is a format used to store and exchange data.
- "json.dump()" writes Python data into a JSON file; "json.load()" reads it.
- APIs allow different applications to communicate and exchange data.
- "requests.get()" sends a GET request to an API.
- "response.json()" converts the JSON response into Python data.
- "response.status_code" gives the HTTP status code.
- "raise_for_status()" raises an error for unsuccessful HTTP responses.
- "try" and "except" help handle errors without crashing the program.

**Revise:**

Practise saving and reading JSON files, fetching GitHub API data, and handling API errors.
----------------------------------------------------------------------------------
## Day 12 - Dec 23: Seaborn

**Mistakes / confusion**

- "barplot()" and "countplot()" difference.
- "histplot()" and "boxplot()" difference.

**Learned**

- Seaborn is built on Matplotlib and is used for data visualization.
- "scatterplot()" shows relationships between two numerical variables.
- "lineplot()" shows trends and changes.
- "barplot()" compares numerical values across categories; "countplot()" counts categories.
- "histplot()" shows data distribution; "boxplot()" helps identify potential outliers.
- "heatmap()" visualizes correlations; "pairplot()" compares multiple numerical variables.
- "hue" separates categories using different colours.

**Revise:**

Practise identifying which Seaborn plot to use for different datasets.
-----------------------------------------------------------------------------------------


## Rules to remember
1. Python names use lowercase with underscores.
2. `input()` gives text, so convert it.
3. A block needs a colon and indentation.
4. `rm` has no undo. Check with `pwd` first.
6. Stop or delete my codespace when I finish.
