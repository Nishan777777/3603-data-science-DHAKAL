# 📝 Worksheet: 06 - Foundations

Name: Nishan Dhakal  
University: MSU Texas

Use this worksheet to reinforce the Jupyter/IPython tooling skills from this module. There's one section per notebook, in order. Each section ends with an **🤖 Explain It** prompt. Write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧙 Section 1: Magic Commands (01)

1. What magic command lists every variable currently in memory, along with its type?  
   `Answer:` `%whos`

2. What's the difference between a line magic (`%pwd`), a cell magic (`%%writefile`), and a shell command (`!ls`)?  
   `Answer:` Line magic applies to one line, cell magic to a whole cell, and `!` runs a shell command.

3. Why does `%cd ..  # go up` fail, and how do you fix it?  
   `Answer:` The comment is interpreted as part of the path. Use `%cd ..` alone.

---

### ✏️ Task: Write, Run, and Reload

```python
# Use %%writefile to create tools.py containing a function shout(text)
# that returns text in uppercase with "!" on the end.
# Turn on %load_ext autoreload and %autoreload 2, then import tools and call shout().
# Rewrite tools.py so shout() adds "!!!" instead, and call it again WITHOUT restarting.
```

**Solution:**

```python
%%writefile tools.py
def shout(text):
    return text.upper() + "!"
```
```python
%load_ext autoreload
%autoreload 2
import tools
print(tools.shout("hello"))
```
```python
%%writefile tools.py
def shout(text):
    return text.upper() + "!!!"
```
```python
print(tools.shout("hello"))
```

### 🤖 Explain It

In your own words: why can `!pip install` "succeed" while `import` still fails with `ModuleNotFoundError`? Why does `%pip` avoid the problem?

**Answer:** A shell pip may point to a different Python installation. The kernel cannot import packages installed elsewhere. %pip targets the kernel environment.

---

## ⚡ Section 2: Jupyter Workflow (02)

4. What are the two Jupyter cell modes, and what key switches to each?  
   `Answer:` Command mode: Esc; Edit mode: Enter.

5. What do the numbers in `[3]`, `[4]`, `[12]` next to code cells tell you, and what *don't* they tell you?  
   `Answer:` They show execution order, not cell position or whether the code is correct.

6. A cell's code ends with three expressions on three lines. How many of their values are displayed?  
   `Answer:` One, the last expression by default.

---

### ✏️ Task: Shortcut Drill

```
Using only the keyboard (no mouse):
- Insert 2 new cells below this one.
- Turn one into a Markdown cell and the other into a Code cell.
- Move the Code cell above the Markdown cell.
- Delete the Markdown cell, then undo the deletion.
- Run the Code cell.
```

**Solution:**

Esc, B, B; select one cell with arrow keys and press M; select the other and press Y. Use the move-cell keyboard shortcut configured in the editor, then D D to delete, Z to undo, and Shift+Enter to run. Manual drill not verified.

### ✏️ Task: Break It, Then Fix It

```python
# In three separate cells, IN THIS ORDER, type:
#   print(area)
#   width, height = 4, 5
#   area = width * height
# Get it to work by running cells out of order. Then Restart & Run All,
# watch it fail, and fix the ORDER so it runs top to bottom.
```

**Solution:**

```python
width, height = 4, 5
area = width * height
print(area) # 20
```

### 🤖 Explain It

In your own words, using the "recipe and kitchen" idea: why can a notebook look correct on your screen and still fail for your grader?

**Answer:** The notebook is the recipe and the kernel is the kitchen. Ingredients left in memory can hide missing steps. A fresh kernel follows the recipe from the beginning.

---

## 📚 Section 3: Getting Help (03)

7. What's the difference between `help(len)` and `len?`? Which one also works in a plain `.py` script?  
   `Answer:` Both show documentation; `help(len)` also works in a plain Python script.

8. In the signature `round(number, ndigits=None)`, which argument is required and which is optional? What's the optional one's default?  
   `Answer:` `number` is required; `ndigits` is optional and defaults to None.

9. Name the error type for each: `'5' + 5`, `int('hello')`, `[1, 2][5]`, `{'a': 1}['b']`.  
   `Answer:` TypeError, ValueError, IndexError, KeyError.

---

### ✏️ Task: Investigate Without Searching

```python
# Using only ?, Tab/IntelliSense, dir(), and help() (no web searching):
# 1. Find a string method that checks whether a string contains only digits.
# 2. Use a wildcard search (np.*sum*?) to list NumPy functions with "sum" in the name.
# 3. Find out whether np.random.randint's upper limit is included. Prove it with code.
```

**Solution:**

```python
import numpy as np
print("123".isdigit())
print([x for x in dir(np) if "sum" in x])
print(np.random.randint(0, 1, size=20)) # all zero; upper bound excluded
```

### 🤖 Explain It

In your own words: when would you reach for `?` versus `??` versus `help()` versus `dir()` versus the official docs? Is there a natural order you'd try them in?

**Answer:** I would try ? for quick help, ?? for source, help() for portable documentation, dir() for available names, and official docs for detailed examples.

---

## 📝 Section 4: Markdown (04)

10. What's the difference between `*italic*` and `**bold**` in Markdown?  
    `Answer:` Single asterisks italicize; double asterisks make text bold.

11. Write the Markdown for a 2-item bulleted list where the second item has its own sub-bullet.  
    `Answer:` `- First item` followed by `- Second item` and an indented `  - Sub-item`.

12. How do you show a literal price like `$5` in Markdown without it turning into math?  
    `Answer:` Escape the dollar sign: `\$5`.

---

### ✏️ Task: Mini Report

```markdown
# Write a Markdown cell with:
# - a level-2 heading
# - a short paragraph with a line break in the middle
# - a 3-item list
# - one inline LaTeX expression (try the mean, \bar{x})
# - a small table with a right-aligned number column
```

**Solution:**

```markdown
## Study Report
I study at MSU Texas.  
I practice Python.

- Python
- SQL
- Excel

Mean: $\bar{x}$

| Subject | Hours |
|---|---:|
| Python | 5 |
```

### 🤖 Explain It

In your own words: what's lost if you write an entire notebook as code + comments only, with no Markdown cells at all? When would *generating* Markdown from code (`display(Markdown(...))`) be better than typing it?

**Answer:** Markdown adds structure and context for readers. Generated Markdown is useful when report values change with the data.

---

## 📂 Section 5: Files and Paths (05)

13. What does the `with` keyword do when you open a file, and why is it preferred over a plain `open()`/`.close()` pair?  
    `Answer:` It automatically closes the file even if an exception occurs.

14. What's the difference between modes `'w'`, `'a'`, and `'x'`?  
    `Answer:` w overwrites or creates; a appends or creates; x creates only if absent.

15. For `Path('reports') / 'final.pdf'`, what are the `.name`, `.stem`, `.suffix`, and `.parent`?  
    `Answer:` `final.pdf`, `final`, `.pdf`, `reports`.

---

### ✏️ Task: Build, Save, Reload

```python
# Create a dictionary describing yourself (name, major, hobbies as a list).
# Save it to a JSON file with indent=2 (use pathlib to build the path).
# Read it back into a NEW variable and confirm it matches the original with ==.
# Then add a tuple to the dictionary and repeat. Does it still match? Why not?
```

**Solution:**

```python
from pathlib import Path
import json
folder=Path("worksheet-output"); folder.mkdir(exist_ok=True)
profile={"name":"Nishan Dhakal","major":"Business Analytics","hobbies":["football","hiking"]}
path=folder/"profile.json"
path.write_text(json.dumps(profile,indent=2))
print(json.loads(path.read_text())==profile)
profile["point"]=(3,4)
path.write_text(json.dumps(profile,indent=2))
print(json.loads(path.read_text())==profile) # False: tuple becomes list
```

### ✏️ Task: Find Files

```python
# Write three small .txt files into a folder using a loop.
# Use glob('*.txt') to find them WITHOUT typing their names, and print each
# file's name and size in bytes.
```

**Solution:**

```python
for i in range(3):
    (folder/f"note{i}.txt").write_text(f"Note {i}")
for path in sorted(folder.glob("*.txt")):
    print(path.name,path.stat().st_size)
```

### 🤖 Explain It

In your own words: why does `csv.reader` give you `'90'` instead of `90`, and why does splitting a CSV line on `','` break on a value like `"Smith, John"`?

**Answer:** CSV stores text, so numeric conversion is explicit. A quoted comma belongs to one field, which csv.reader handles correctly.

---

## 📊 Section 6: Data Input and Output (06)

16. Name three things `.info()` tells you about a DataFrame that `.head()` doesn't.  
    `Answer:` Column types, non-null counts, and memory usage.

17. What does `index=False` do in `df.to_csv(...)`, and what happens if you forget it?  
    `Answer:` It prevents saving the index as an extra column.

18. When would you use `pd.json_normalize()` instead of `pd.read_json()`?  
    `Answer:` Use json_normalize to flatten nested records.

---

### ✏️ Task: CSV Round Trip

```python
# Create a small DataFrame from a dictionary of lists (use pd.DataFrame(your_dict)).
# Save it to a CSV, then read that CSV back into a new DataFrame.
# Use .equals() to confirm the reloaded DataFrame matches the original.
```

**Solution:**

```python
import pandas as pd
df=pd.DataFrame({"subject":["Math","Science","History"],"hours":[5,8,3]})
df.to_csv(folder/"study.csv",index=False)
print(pd.read_csv(folder/"study.csv").equals(df))
```

### ✏️ Task: Convert Between Formats

```python
# Take the same DataFrame and save it as JSON (orient='records') and as Excel.
# Read the Excel file back and convert it to a CSV.
# Print the raw text of the JSON and CSV files and compare them.
```

**Solution:**

```python
df.to_json(folder/"study.json",orient="records")
df.to_excel(folder/"study.xlsx",index=False)
pd.read_excel(folder/"study.xlsx").to_csv(folder/"converted.csv",index=False)
print((folder/"study.json").read_text())
print((folder/"converted.csv").read_text())
# JSON uses named objects; CSV uses a header and rows.
```

### 🤖 Explain It

In your own words: what information can get lost or changed when converting Excel → CSV, or CSV → DataFrame? Give two examples.

**Answer:** Excel formulas and formatting can be lost in CSV. ZIP codes can lose leading zeros when pandas infers numeric types.

---

## 📈 Section 7: Plotting with NumPy (07)

19. What's the difference between `[1, 2, 3] * 2` and `np.array([1, 2, 3]) * 2`?  
    `Answer:` The list repeats; the array multiplies each element.

20. What does `plt.legend()` require in order to show meaningful labels (hint: think about the `plot()` calls before it)?  
    `Answer:` Supply label arguments to the plotted series.

21. Which chart would you use for: comparing categories, change over time, a relationship between two numbers, and the distribution of one number?  
    `Answer:` Bar, line, scatter, histogram, respectively.

---

### ✏️ Task: Compare Three Categories

```python
# Given: subjects = ["Math", "Science", "History"]
#        hours_studied = [5, 8, 3]
# Build a bar plot with a title and axis labels (with units).
# Save it to a PNG file, then display it.
```

**Solution:**

```python
import matplotlib.pyplot as plt
plt.bar(["Math","Science","History"],[5,8,3])
plt.title("Study Hours"); plt.xlabel("Subject"); plt.ylabel("Hours")
plt.savefig(folder/"study.png"); plt.show()
```

### ✏️ Task: Distribution

```python
# Generate 200 test scores with np.random.normal(75, 10, size=200).
# Plot a histogram and mark the mean with a vertical dashed line and a legend.
# Then show the same data as a box plot side by side, using subplots.
```

**Solution:**

```python
np.random.seed(42)
scores=np.random.normal(75,10,size=200)
fig,ax=plt.subplots(1,2)
ax[0].hist(scores); ax[0].axvline(scores.mean(),linestyle="--",label="Mean"); ax[0].legend()
ax[1].boxplot(scores); plt.show()
```

### 🤖 Explain It

In your own words: why does a line plot make sense for `sin(x)` or monthly revenue but not for the categories `"Math"`, `"Science"`, `"History"`? What's different about the two kinds of data?

**Answer:** Lines connect ordered numerical or time values. Categories have no natural continuous path, so bars are clearer.

---

## ⏱️ Section 8: Timing and Performance (08)

22. What's the difference between `%time`, `%timeit`, `%%time`, and `%%timeit`?  
    `Answer:` %time and %%time run once; %timeit and %%timeit repeat. Single percent times a line; double percent times a cell.

23. Name two things that make a timing comparison **unfair**.  
    `Answer:` Different input sizes and including setup in only one measurement.

24. What does `%prun` tell you that `%timeit` doesn't?  
    `Answer:` It identifies time spent in individual functions and call counts.

---

### ✏️ Task: Timing Comparison

```python
# Build a list of the first 500,000 integers, and a NumPy array of the same.
# Use %timeit -o to compare squaring the list with a comprehension
# vs. squaring the array (numbers ** 2).
# Confirm both give the same values, then print how many times faster NumPy is.
```

**Solution:**

```python
values=list(range(500000)); numbers=np.arange(500000,dtype=np.int64)
assert np.array_equal([v**2 for v in values],numbers**2)
a=%timeit -o -n 1 -r 3 [v**2 for v in values]
b=%timeit -o -n 1 -r 3 numbers**2
print(a.average/b.average)
```

### ✏️ Task: Find the Repeated Work

```python
# This function is slow. Time it, find the repeated work, fix it, and time it again:
def above_average(values):
    return [v for v in values if v > sum(values) / len(values)]
```

**Solution:**

```python
def above_average(values):
    return [v for v in values if v>sum(values)/len(values)]
def above_average_fast(values):
    avg=sum(values)/len(values)
    return [v for v in values if v>avg]
values=list(range(1000))
assert above_average(values)==above_average_fast(values)
%timeit -n 1 -r 3 above_average(values)
%timeit -n 1 -r 3 above_average_fast(values)
```

### 🤖 Explain It

In your own words: why does `%timeit` run your code many times instead of just once like `%time`? And why should you "measure first" instead of rewriting code that just *looks* slow?

**Answer:** Repeated measurements reduce noise. Measuring first identifies actual bottlenecks and avoids wasting time optimizing fast code.

---

## 🧾 Submit Checklist

- [ ] I used at least 3 different magic commands, including one cell magic and one `!` shell command.
- [ ] I fixed a notebook that only worked when run out of order, and I can explain why it failed.
- [ ] I ran **Restart & Run All** on my notebooks before submitting.
- [ ] I used `?`, `help()`, or `dir()` to look something up instead of guessing.
- [ ] I wrote a Markdown cell with a heading, a list, a table, and LaTeX math.
- [ ] I wrote and read back a text file, a JSON file, and a CSV file using `pathlib` paths.
- [ ] I loaded data with Pandas and converted it between at least two formats.
- [ ] I built at least one plot with a title, axis labels, and (if applicable) a legend, and saved it to a file.
- [ ] I timed two approaches fairly with `%timeit`.
- [ ] I uploaded each notebook's `NN-OutputFiles` folder along with the notebook.
- [ ] I completed the "Explain It" prompts in my own words.
