# 📝 Worksheet: 06 - Working with Data (Advanced)

Use this worksheet to reinforce Pandas Series/DataFrames and the core data-wrangling workflow: load, explore, select, clean, transform, sort/filter/search, group, and combine. Each section ends with an **🤖 Explain It** prompt — write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🐼 Section 1: Series and DataFrames

1. What's the difference between a Pandas `Series` and a `DataFrame`? How does a list of dictionaries (from Module 03) turn into one?  
   `Answer:` ____A Series is one labeled sequence of values, like a column of grades. A DataFrame is a table with labeled rows and columns. With pd.DataFrame(list_of_dicts), each dictionary becomes one row, and its keys become column names._________________

2. If you add two `Series` together and a label appears in only one of them, what value do you get at that label, and why?  
   `Answer:` ________Adding two Series matches values by their index labels. If a label appears in only one Series, its result is missing, usually NaN, because there is no matching value to add._______________

---

### ✏️ Task: Series Basics

```python
# Create a Series from a dictionary mapping 4 of your classes to your grade in each.
# Print the Series, then print the average of all grades (hint: .mean()).
```import pandas as pd

# Example grades
grades = pd.Series({
    "Programming for Data Science": 90,
    "Discrete Structures": 85,
    "Finance": 88,
    "Marketing": 93
})

print(grades)
print(f"Average grade: {grades.mean():.2f}")

### 🤖 Explain It

In your own words: how is a Pandas `Series` similar to a Python dictionary, and how is it similar to a list? What does it borrow from each?
It: A Series works like a dictionary when I use a label such as grades["Finance"] to find a value. It also works like a list because the values have an order. For example, grades.iloc[0] gives me the first grade.
---

## 📂 Section 2: Loading and Exploring

3. What does `df.info()` tell you that `df.describe()` doesn't?  
   `Answer:` _______df.info() shows the table’s structure, including column names, data types, non-missing counts, and memory usage. df.describe() summarizes the values, such as the mean and range of a numeric column.________________

4. If `df.isnull().sum()` shows `Age: 177`, what does that number mean?  
   `Answer:` ______Age: 177 means that 177 rows have a missing value in the Age column. Those rows can still have values in other columns._________________

5. In `titanic.csv`, what does **one row** represent, and which column identifies each row?  
   `Answer:` _______. Each row in titanic.csv represents one passenger. PassengerId identifies the passenger record.________________

---

### ✏️ Task: First Look at a Dataset

```python
# Load pokemon.csv.
# Print its shape, its columns, and .describe() for just the numeric columns.
# Which column has the most missing values, if any?
poke = pd.read_csv("pokemon.csv")

print("Shape:", poke.shape)
print("Columns:", poke.columns.tolist())
poke.info()

print("\nNumeric summary:")
print(poke.select_dtypes(include="number").describe())

missing = poke.isnull().sum()
if missing.max() > 0:
    print("\nColumn(s) with the most missing values:")
    print(missing[missing == missing.max()])
else:
    print("\nThere are no missing values.")
```

### 🤖 Explain It

In your own words: why is it worth running `.info()` and `.isnull().sum()` on a dataset *before* you start analyzing it, rather than jumping straight to the questions you actually care about?
These checks help me decide which calculations I can trust. For example, .info() can reveal that a price column contains text, and .isnull().sum() tells me how many records would be left out of an average.
---

## 🎯 Section 3: Indexing and Selection

6. Rewrite this using `.loc[]` instead of bracket + `.iloc[]` mixed together — or explain why you can't mix them the way it's written:
```python
df.iloc[df['Age'] < 10]  # this is actually broken — why?
```
   `Answer:` _______Use df.loc[df["Age"] < 10]. The comparison returns a Boolean Series with row labels, which .loc[] can match to the DataFrame’s index.________________

7. What's wrong with `df[df['Age'] < 10 and df['Fare'] > 100]`, and how would you fix it?  
   `Answer:` _______Python’s and expects one True or False value. Here, each comparison produces one value per passenger. Use & to combine the comparisons row by row:________________

8. Rewrite `df[(df['Pclass'] == 1) | (df['Pclass'] == 2)]` with `.isin()`. Why is `.isin()` easier to read when there are five values to match instead of two?  
   `Answer:` _______se df.loc[df["Pclass"].isin([1, 2])]. With five possible classes, I can put all five in one list instead of repeating the column name five times.________________

---

### ✏️ Task: Titanic Slicing

```python
# Using titanic.csv:
# 1. Select passengers in 3rd class (Pclass == 3) who survived (Survived == 1).
# 2. Of those, show only the Name, Age, and Fare columns.
# 3. Sort the result by Fare, descending.
titanic = pd.read_csv("titanic.csv")

third_class_survivors = (
    titanic.loc[
        (titanic["Pclass"] == 3) & (titanic["Survived"] == 1),
        ["Name", "Age", "Fare"]
    ]
    .sort_values("Fare", ascending=False)
)

display(third_class_survivors)
```

### 🤖 Explain It

In your own words: why does `df.iloc[df['Age'] < 10]` not work, when `df.loc[df['Age'] < 10]` and `df[df['Age'] < 10]` both do?
The mask df["Age"] < 10 carries the same row labels as df, so .loc[] and df[...] can use it directly. .iloc[] selects by position. If I want to use that mask with .iloc[], I can pass its Boolean values as an array: df.iloc[(df["Age"] < 10).to_numpy()].
---

## 🧼 Section 4: Cleaning

9. If a column has the values `['25', 'thirty', '35']`, what happens when you run `pd.to_numeric(col, errors='coerce')` on it?  
   `Answer:` _____'25' and '35' become the numbers 25 and 35. 'thirty' becomes a missing value because it cannot be parsed as a number. The result may display as 25.0, NaN, 35.0.__________________

10. When would you choose `.dropna()` over `.fillna()`, and vice versa?  
   `Answer:` _____I use .dropna(subset=[...]) when a field is required for a particular calculation. For example, a sale with no price cannot contribute a known dollar amount to a revenue report. I use .fillna() when a replacement has a clear meaning, such as labeling a missing category "Unknown".__________________

11. A survey stores missing ages as `-1`. Why is that *worse* for analysis than a blank (`NaN`), and what one-line fix turns them into real missing values?  
   `Answer:` ______Pandas includes -1 in the mean as if it were a real age, which pulls the average down. Replace the placeholder before calculating:_________________

12. Two rows share an `order_id` but have different amounts. Will `df.drop_duplicates()` remove one? What argument makes it compare only `order_id`?  
   `Answer:` _____Both rows remain after df.drop_duplicates() because their amounts differ. Use subset=["order_id"] to compare only the IDs. If later rows are confirmed corrections, df.drop_duplicates(subset=["order_id"], keep="last") keeps the last version.__________________

---

### ✏️ Task: Clean a Column

```python
# Using ufo.csv:
# 1. Check .isnull().sum() for the whole dataset.
# 2. Pick the column with the most missing values.
# 3. Decide (and justify in a comment) whether dropping or filling makes more
#    sense for that specific column, then do it.
ufo = pd.read_csv("ufo.csv")
missing = ufo.isnull().sum()

print("Missing values per column:")
print(missing)

if missing.max() > 0:
    column = missing.idxmax()
    print(f"\nCleaning {column}: {missing[column]} missing values")

    # Text placeholders, including whitespace-only entries, represent unknown values.
    if pd.api.types.is_numeric_dtype(ufo[column]):
        # For an analysis of this measurement, keep rows with an observed value.
        # Filling an unknown measurement with zero would change the average.
        ufo_clean = ufo.dropna(subset=[column]).copy()
    else:
        # Keep the sighting even when this descriptive field was not reported.
        ufo_clean = ufo.copy()
        ufo_clean[column] = (
            ufo_clean[column].astype("string")
            .str.strip()
            .replace({"": pd.NA, "Unknown": pd.NA})
            .fillna("Not reported")
        )

    print("Missing values in the cleaned column:", ufo_clean[column].isna().sum())
    print("Rows before and after:", len(ufo), len(ufo_clean))
else:
    ufo_clean = ufo.copy()
    print("No columns have missing values.")
```

### 🤖 Explain It

In your own words: why might dropping rows with missing data be a bad idea if a large fraction of your dataset has at least one missing value somewhere?
Dropping every row with any missing field can discard useful information. A UFO report with an unknown shape may still have a valid date and state. Removing that report would lower the sighting count for its state.
---

## 🧱 Section 5: Column Operations, Sorting, and Filtering

13. What's the difference between `df.rename(columns={'a': 'b'})` and `df.columns = ['b', 'c', 'd']`?  
   `Answer:` _____df.rename(columns={"a": "b"}) changes the specified name and returns a DataFrame, so I can save it with df = df.rename(...). Assigning df.columns = ["b", "c", "d"] replaces every column name in order and requires exactly one name per column.__________________

14. Rewrite this bracket-filter as a `.query()` call:
```python
df[(df['math_score'] >= 80) & (df['science_score'] >= 80)]
```
   `Answer:` _________df.query("math_score >= 80 and science_score >= 80")______________

15. If `status` is a brand-new column, what do the rows with `score >= 70` contain after `df.loc[df['score'] < 70, 'status'] = 'review'`? How do you give every row a default first?  
   `Answer:` _____Rows with score >= 70 get a missing value if status was created only for rows below 70. To give every row a default first:_
   df["status"] = "pass"
df.loc[df["score"] < 70, "status"] = "review"_________________

---

### ✏️ Task: Build a Feature

```python
# Using students.csv:
# 1. Create a "total_score" column (math + science).
# 2. Sort by total_score, descending.
# 3. Print just the top 3 students' first_name and total_score.
students = pd.read_csv("students.csv")
students["total_score"] = students["math_score"] + students["science_score"]

ranked = students.sort_values("total_score", ascending=False)
print(ranked[["first_name", "total_score"]].iloc[:3].to_string(index=False))
```

### ✏️ Task: Loop vs. Vectorized

```python
# Using students.csv:
# 1. Build a list of each student's total score with an .itertuples() loop.
# 2. Compute the same totals with one whole-column expression.
# 3. Confirm they match, then use %timeit to compare the two.
def totals_with_loop(frame):
    totals = []
    for row in frame.itertuples(index=False):
        totals.append(row.math_score + row.science_score)
    return totals


def totals_with_columns(frame):
    return (frame["math_score"] + frame["science_score"]).tolist()


print("Results match:", totals_with_loop(students) == totals_with_columns(students))

%timeit totals_with_loop(students)
%timeit totals_with_columns(students)
```

### 🤖 Explain It

In your own words: what does "feature engineering" mean in the context of `total_score` or `average_score` — why create a new column instead of just computing the value fresh every time you need it?
Feature engineering means using existing data to create a useful new measurement. Once I create total_score, I can use the same definition to rank students, filter results, and calculate group averages.
---

## 🧩 Section 6: Grouping and Combining

16. Describe the three steps of `df.groupby('Pclass')['Survived'].mean()` (split, apply, combine) in plain words. What does the result tell you?  
   `Answer:` ____Pandas splits passengers into groups by Pclass, applies the mean to each group’s Survived values, and combines the answers into one result per class. Since 1 means survived and 0 means did not survive, a mean of 0.60 means 60% of that class survived.___________________

17. What's the difference between `pd.concat()` and `.merge()`, and between a `'left'` and an `'inner'` merge?  
   `Answer:` ____pd.concat() can stack similar tables, such as January and February purchases. .merge() matches records using a shared key, such as student_id. A left join keeps every row from the left table. An inner join keeps only rows whose keys match in both tables.___________________

---

### ✏️ Task: Survival by Group

```python
# Using titanic.csv:
# 1. Find the survival rate by Pclass, then by Pclass AND Sex together.
# 2. Use .agg() to show, per Embarked port: passengers, average Fare, survival rate.
# 3. .reset_index() the result and sort it by survival rate, highest first.
print("Survival rate by passenger class:")
print(titanic.groupby("Pclass")["Survived"].mean().round(3))

print("\nSurvival rate by passenger class and sex:")
print(titanic.groupby(["Pclass", "Sex"])["Survived"].mean().round(3))

port_report = (
    titanic.groupby("Embarked")
    .agg(
        passengers=("PassengerId", "size"),
        average_fare=("Fare", "mean"),
        survival_rate=("Survived", "mean")
    )
    .reset_index()
    .sort_values("survival_rate", ascending=False)
)

print("\nSummary by known boarding port:")
print(port_report.round(3).to_string(index=False))
```

### ✏️ Task: Join Two Tables

```python
# Build a table of 5 students (student_id, name) and a table of 4 grades
# (student_id, grade), where one student has no grade.
# Merge them with how='left' and with how='inner'. How many rows does each give, and why?
student_names = pd.DataFrame([
    {"student_id": 1, "name": "Avery"},
    {"student_id": 2, "name": "Jordan"},
    {"student_id": 3, "name": "Maya"},
    {"student_id": 4, "name": "Riley"},
    {"student_id": 5, "name": "Sam"}
])

student_grades = pd.DataFrame({
    "student_id": [1, 2, 3, 4],
    "grade": [88, 92, 85, 90]
})

left_result = student_names.merge(
    student_grades, on="student_id", how="left", validate="one_to_one"
)
inner_result = student_names.merge(
    student_grades, on="student_id", how="inner", validate="one_to_one"
)

print("Left join rows:", len(left_result))
print(left_result.to_string(index=False))

print("\nInner join rows:", len(inner_result))
print(inner_result.to_string(index=False))
```

### 🤖 Explain It

In your own words: when you merge UFO sightings (state codes like `'tx'`) with populations (codes like `'TX'`), every state fails to match at first. Why, and what does that teach you about checking keys *before* you join?
'tx' and 'TX' refer to the same state, but their capitalization makes them different text keys. Before joining, I would run .str.strip().str.upper() on both state columns. After joining, I would check for missing populations to see whether any states still failed to match.

- [Y ] I created a `Series` and a `DataFrame` from Python containers (a dictionary or a list of dictionaries).
- [ Y] I loaded a local CSV into a DataFrame and inspected it with `.info()` and `.describe()`.
- [Y ] I used both `.loc[]` and `.iloc[]` at least once each.
- [Y ] I filtered a DataFrame using a compound condition (`&` or `|`).
- [ Y] I cleaned at least one column with `.fillna()`, `.dropna()`, or `pd.to_numeric()`.
- [ Y] I created a new column and sorted by it.
- [Y ] I removed duplicate rows or replaced a placeholder value with `NaN`.
- [Y ] I filtered with `.isin()`, `.between()`, or `.str.contains()`.
- [Y ] I used a whole-column (vectorized) calculation instead of a row-by-row loop.
- [Y ] I summarized groups with `groupby()` (and `.agg()`), and combined tables with `pd.concat()` or `.merge()`.
- [Y ] I completed the "Explain It" prompts in my own words.
