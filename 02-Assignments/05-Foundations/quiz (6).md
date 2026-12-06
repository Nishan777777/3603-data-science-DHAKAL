# 📝 Quiz: 05 - Foundations

45 questions covering all 8 Foundations notebooks, in order: magic commands, Jupyter workflow, getting help, Markdown, files and paths, data I/O, plotting with NumPy, and timing. Mix of multiple choice, true/false, code-tracing, and short answer.

This is a conceptual self-check. For hands-on practice writing and running real code, see `Foundations_Quiz.ipynb` in this folder.

Try every question on your own first. The Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Magic Commands (01)

**1.** (Multiple Choice) Which magic command shows your current working directory?
A) `%pwd`  B) `%cd`  C) `%ls`  D) `%dir`
A — %pwd displays the current working directory.
**2.** (Short Answer) What's the difference between a line magic (`%pwd`), a cell magic (`%%writefile`), and a shell command (`!ls`)?
A line magic (%) acts on one line. A cell magic (%%) uses the whole cell. A shell command (!) runs a command through the operating system.
**3.** (Code Tracing) A folder contains only `a.csv` and `b.txt`. What kind of value is stored in `files`, and what does it contain?
```python
files = !lsfiles is a list-like IPython object containing two filenames as strings: ['a.csv', 'b.txt'].
```

**4.** (True/False) `%cd ..  # go up one folder` moves you to the parent folder.
False. %cd treats the inline comment as part of the path. Put the comment on its own line and run %cd .. by itself.
**5.** (Short Answer) Inside a notebook, why should you install packages with `%pip install` instead of `!pip install`?
%pip install installs the package in the environment used by the current notebook kernel. !pip install can use a different Python environment.
**6.** (True/False) `%who` only shows variable *names*, while `%whos` also shows their types and a value summary.
True. %who lists variable names. %whos also shows their types and a summary of their values.
---

## Section B — Jupyter Workflow (02)

**7.** (Multiple Choice) In Command mode, which keyboard shortcut inserts a new cell *below* the current one?
A) `A`  B) `B`  C) `D D`  D) `M`
B — B inserts a cell below the selected cell in Command mode.
**8.** (Short Answer) What's the practical difference between Command mode and Edit mode? You press `B` and the letter "b" appears in your code. What happened, and what should you press?
Command mode lets me work with whole cells. Edit mode lets me type inside a cell. If b appears in my code, I’m in Edit mode. I can erase the b, press Esc, then press B to insert a cell below.
**9.** (Code Tracing) What does this cell display when it runs?
```python
x = 5
x * 2
x * 3
```
The cell displays 15. Jupyter automatically displays the result of the last expression, x * 3.
**10.** (Short Answer) A cell near the bottom of a notebook shows `[7]`, and the cell above it shows `[9]`. What does that tell you?
The lower cell, [7], ran before the upper cell, [9]. Execution counts show the order in which cells ran.
**11.** (True/False) If you delete the cell that created the variable `message`, `message` is removed from memory immediately.
False. Deleting the cell leaves message in the kernel’s memory until the variable is removed or the kernel restarts.
**12.** (Short Answer) Why should you **Restart & Run All** before submitting a notebook?
Restart & Run All clears old variables and runs the notebook from top to bottom. This catches missing definitions and cells that only worked because I ran something earlier.
---

## Section C — Getting Help (03)

**13.** (Short Answer) `?` shows a docstring. What does `??` sometimes show that `?` doesn't, and why doesn't it always work?
?? can show a function’s Python source code. Some built-in functions are implemented in compiled code, so Python source may be unavailable.
**14.** (Multiple Choice) The signature is `sorted(iterable, /, *, key=None, reverse=False)`. Which call is valid?
A) `sorted(iterable=nums)`  B) `sorted(nums, None, True)`  C) `sorted(nums, reverse=True)`  D) `sorted()`
C — sorted(nums, reverse=True). The iterable is passed by position, and reverse is passed by name.
**15.** (Code Tracing) What error does this raise, and what does it mean?
```python
numbers = [1, 2, 3]
numbers.mean()
```
It raises AttributeError: 'list' object has no attribute 'mean'. A Python list has no .mean() method.

**16.** (Short Answer) A long traceback fills the screen. Which line should you read first, and why?
Read the last line first because it gives the error type and message. Then look above it to find the line of code that caused the error.
**17.** (Short Answer) What does `dir(obj)` give you that Tab completion doesn't?
dir(obj) returns a Python list of names associated with the object. I can store, search, or filter that list in code.
---

## Section D — Markdown (04)

**18.** (Short Answer) What's the Markdown syntax for a level-2 heading (like `## Section 2`)?
Use two # symbols followed by a space and the heading text: ## Section 2.
**19.** (Short Answer) How do you write **inline** LaTeX math in a Markdown cell, versus a **block** equation on its own line(s)?
Use one dollar sign on each side for inline math, such as $x^2$. For block math, put $$ on its own line above and below the equation.
**20.** (Short Answer) The Markdown text `The item costs $5 and the tax is $2.` renders strangely. Why, and how do you fix it?
Jupyter can interpret the dollar signs as math delimiters. Escape each price’s dollar sign with a backslash: The item costs \$5 and the tax is \$2.
**21.** (Short Answer) You typed two lines directly under each other in a Markdown cell, but they render as **one** line. Name two ways to fix it.
Leave a blank line to start a new paragraph, or insert <br> where you want a line break within the same paragraph.
**22.** (Short Answer) Why might you add narrative Markdown cells between code cells instead of just writing code comments?
Markdown cells let me explain the purpose of an analysis and what the output means. They can display headings, lists, links, and equations that readers can follow alongside the code.
---

## Section E — Files and Paths (05)

**23.** (Code Tracing) What does this print?
```python
with open('x.txt', 'w', encoding='utf-8') as f:
    f.write('hi')

with open('x.txt', 'r', encoding='utf-8') as f:
    print(f.read())
```
It prints hi.
**24.** (Multiple Choice) Which file mode adds to the end of an existing file **without** erasing it?
A) `'r'`  B) `'w'`  C) `'a'`  D) `'x'`
C — 'a' opens the file in append mode.
**25.** (Code Tracing) What does this print?
```python
from pathlib import Path
p = Path('data') / 'sales_2026.csv'
print(p.name, p.stem, p.suffix)
```
It prints sales_2026.csv sales_2026 .csv.
**26.** (Short Answer) Why is it good practice to use a relative path (like `'data/file.csv'`) instead of an absolute path (like `'C:/Users/yourname/...'`) in a notebook you'll share or submit?
A relative path works on another computer when the project keeps the same folder structure and runs from the expected directory. An absolute path containing my username may point to a folder that exists only on my computer.
**27.** (Code Tracing) `scores.csv` contains the two lines `Name,Score` and `Alice,90`. What does this print, and why might that cause a problem?
```python
import csv
with open('scores.csv', newline='', encoding='utf-8') as f:
    rows = list(csv.reader(f))
print(rows[1])
it prints ['Alice', '90']. The score is a string, so I need to convert it with int() or float() before doing arithmetic.``

**28.** (True/False) After saving `{'point': (3, 4)}` with `json.dump` and reading it back with `json.load`, you get back exactly the same dictionary.
False. The dictionary comes back as {'point': [3, 4]} because JSON stores the tuple as an array, which Python reads back as a list.
---

## Section F — Data Input and Output (06)

**29.** (Short Answer) What does `pd.read_csv('file.csv')` return?
pd.read_csv('file.csv') returns a Pandas DataFrame containing the file’s rows and columns.
**30.** (Multiple Choice) Which DataFrame method shows summary statistics (mean, standard deviation, min/max, etc.)?
A) `.head()`  B) `.info()`  C) `.describe()`  D) `.columns()`
C — .describe() shows summary statistics.
**31.** (Short Answer) You save a DataFrame with `df.to_csv('out.csv')`, read it back, and find an extra `Unnamed: 0` column. What caused it, and how do you prevent it?
to_csv() wrote the DataFrame’s index into the file. When Pandas read it back, the unnamed index became Unnamed: 0. Prevent this with df.to_csv('out.csv', index=False).
**32.** (Short Answer) What does JSON written with `orient='records'` look like, and why is it usually the layout you want?
orient='records' produces a JSON array with one object per row, such as [{"Name": "Alice", "Score": 90}]. Each object groups one record’s fields together, making it easy to read or share.
**33.** (Short Answer) After `pd.read_csv`, the ZIP code `02108` shows up as `2108`. Why, and how do you fix it?
Pandas interpreted 02108 as an integer, which drops the leading zero. Preserve it when reading the original CSV with pd.read_csv('file.csv', dtype={'Zip': str}), using the exact column name in the file.
**34.** (Short Answer) What does `pd.read_excel('file.xlsx', sheet_name=None)` return?
It returns a dictionary whose keys are sheet names and whose values are the corresponding DataFrames.
---

## Section G — Plotting with NumPy and Matplotlib (07)

**35.** (Code Tracing) What do these two lines print?
```python
print([1, 2] * 2)
print(np.array([1, 2]) * 2)
```
The first line prints [1, 2, 1, 2] because multiplying a list repeats it. The second prints [2 4] because NumPy multiplies each element by 2.
**36.** (Matching) Choose the best chart (line, bar, scatter, or histogram) for each question:
a) Which department sold the most?
b) How did daily website visits change over a month?
c) Is there a relationship between price and units sold?
d) What is the distribution of customer order values?
a) Bar chart for sales by department. b) Line chart for daily visits over time. c) Scatter plot for price versus units sold. d) Histogram for the distribution of order values.
**37.** (Short Answer) A histogram and a bar chart both draw rectangles. What's the difference in what they show?
A histogram groups numerical observations into ranges and shows the frequency in each range. A bar chart compares values across separate categories.
**38.** (Short Answer) You call `plt.show()` and then `plt.savefig('chart.png')`, and the saved image is blank. Why?
plt.show() can close the current figure, so a later plt.savefig() may save an empty one. Save first with plt.savefig('chart.png'), then call plt.show().
**39.** (Short Answer) On a box plot, what does the line **inside** the box represent, and what do the dots **beyond** the whiskers represent?
The line inside the box represents the median. Dots beyond the whiskers represent possible outliers.
---

## Section H — Timing and Performance (08)

**40.** (Short Answer) What's the difference between `%time` and `%timeit`, and why is `%timeit` more trustworthy for comparisons?
%time measures one execution. %timeit repeats the operation across multiple runs and reports a typical time and its variation, reducing the influence of one unusually fast or slow run.
**41.** (Short Answer) Why is a NumPy vectorized operation like `arr ** 2` usually much faster than a Python `for` loop doing the same calculation element by element?
NumPy performs the element-by-element calculation in compiled code. A Python for loop adds interpreter overhead on each iteration.
**42.** (True/False) A variable created inside a `%%timeit` cell is available in the cells after it.
False. A variable assigned inside a %%timeit cell stays in the timing scope and is unavailable in later cells.
**43.** (Short Answer) What's unfair about comparing `%timeit np.array(my_list) ** 2` against `%timeit arr ** 2` to decide whether squaring is fast?
np.array(my_list) ** 2 measures both array creation and squaring. arr ** 2 measures only squaring. To measure the squaring operation alone, create the input array before timing..
**44.** (Short Answer) Why is `[s / max(scores) for s in scores]` slow for large lists? How would you fix it, and roughly what happens to its runtime when the list doubles in size?
max(scores) scans the entire list for every score. Calculate top = max(scores) once, then use [s / top for s in scores]. Doubling the list makes the original version take roughly four times as long because it is quadratic. The improved version takes roughly twice as long because it is linear.
**45.** (Multiple Choice) What does `%prun` show you?
A) Only the total time of the cell  B) How much time was spent in each function called  C) How much memory each variable uses  D) The source code of a function
B — %prun shows how much time was spent in each function called.
