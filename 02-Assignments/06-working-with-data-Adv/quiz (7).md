# 📝 Quiz: 06 - Working with Data (Advanced)

47 questions covering Pandas Series/DataFrames, loading/exploring data, indexing/selection, cleaning, column operations, sorting/filtering/searching, grouping and combining tables, and a "going further" bonus. Mix of multiple choice, true/false, code-tracing, and short answer.

Try every question on your own first — the Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Series and DataFrames

**1.** (Short Answer) What's the difference between a Pandas `Series` and a `DataFrame`?
A Series is one labeled sequence of values, like a single column. A DataFrame is a table with labeled rows and columns.
**2.** (Code Tracing) What prints?
```python
s = pd.Series({'a': 1, 'b': 2})
print(s['a'])
```
It prints 1, the value stored under the label 'a'.
**3.** (Short Answer) What does `df.shape` return?
df.shape returns a tuple in the order (number_of_rows, number_of_columns).
**4.** (Short Answer) If you add two `Series` together and one has a label the other doesn't, what happens at that label?
Pandas matches the two Series by label. A label that appears in only one Series gets a missing result, usually NaN.
**5.** (Short Answer) You have a list of dictionaries, one per student (the way you stored records in Module 03b). What does `pd.DataFrame(that_list)` turn each dictionary into?
Each dictionary becomes one row. Its keys become column names, and its values fill that student’s row
**6.** (Code Tracing) What prints?
```python
scores = pd.Series([70, 95, 88])
print(scores[scores > 80].tolist())
```
It prints [95, 88]
---

## Section B — Loading and Exploring Data

**7.** (Multiple Choice) Which method shows summary statistics (mean, std, min/max) for numeric columns?
A) `.head()`  B) `.columns`  C) `.describe()`  D) `.shape`
C — .describe()
**8.** (Short Answer) What's the difference between what `.head()` and `.info()` each tell you about a DataFrame?
df.head() shows the first five rows by default, so I can see actual values. df.info() summarizes the table’s structure, including column names, data types, and non-missing counts.
**9.** (Short Answer) How do you count how many missing values are in *each column* of a DataFrame?
df.isna().sum() gives the number of missing values in each column.
**10.** (Short Answer) What do `df.duplicated().sum()` and `df['col'].value_counts(dropna=False)` each tell you?
df.duplicated().sum() counts extra copies of exact rows, leaving the first occurrence uncounted. df['col'].value_counts(dropna=False) counts how often each value appears in that column, including missing values
**11.** (Short Answer) Titanic's `Age` column holds whole numbers, but its dtype is `float64`. Why?
float64 can store both numeric ages and NaN for unknown ages. The Titanic data also includes fractional ages for some infants
---

## Section C — Indexing and Selection

**12.** (Short Answer) What's the difference between `.loc[]` and `.iloc[]`?
.loc[] selects rows and columns by label. .iloc[] selects them by integer position, starting at zero.
**13.** (Short Answer) Is `df.loc[0:4]` inclusive or exclusive of row `4`? What about `df.iloc[0:4]` and position `4`?
df.loc[0:4] includes label 4. df.iloc[0:4] selects positions 0, 1, 2, and 3.
**14.** (Short Answer) What symbols does Pandas require for combining conditions when filtering a DataFrame (instead of the `and`/`or` keywords)?
Use & for and and | for or. Put each comparison in parentheses. Use ~ to reverse a condition.
**15.** (Short Answer) What does `df[df['Age'] < 10]` return?
It returns all columns for passengers whose known age is below 10.
**16.** (Short Answer) Rewrite `df[(df['Embarked'] == 'C') | (df['Embarked'] == 'Q')]` using `.isin()`. Does `df['Age'].between(13, 19)` include ages 13 and 19?
df[df['Embarked'].isin(['C', 'Q'])]. Yes, .between(13, 19) includes both 13 and 19 by default.
**17.** (Multiple Choice) Which one returns a `DataFrame` rather than a `Series`?
A) `df['Age']`  B) `df[['Age']]`  C) `df.Age`  D) `df.loc[0]`
B — df[['Age']] returns a one-column DataFrame.
**18.** (Short Answer) After `by_id = df.set_index('PassengerId')`, what does `by_id.loc[2]` select, and how is that different from `df.loc[2]`?
by_id.loc[2] selects the passenger whose PassengerId is 2. With the original default index, df.loc[2] selects the third row.
**19.** (Code Tracing) After `by_id = titanic.set_index('PassengerId')`, do `by_id.loc[3]` and `by_id.iloc[3]` select the same passenger? Why or why not?
No. In the original Titanic order, by_id.loc[3] selects passenger ID 3. by_id.iloc[3] selects the fourth row, which has passenger ID 4.
**20.** (Short Answer) Write a filter for passengers who did **not** board at Southampton (`'S'`), using `~` and `.isin()`.
df[~df['Embarked'].isin(['S'])]. This filter also includes missing ports. To select only passengers known to have boarded elsewhere, use df[df['Embarked'].notna() & ~df['Embarked'].isin(['S'])].
**21.** (Short Answer) What's wrong with `df[df['Age'] < 10]['child'] = True`, and what should you write instead?
The expression uses chained assignment, so the value can be assigned to a temporary filtered object. Set the default and update the original DataFrame directly:
---

## Section D — Cleaning

**22.** (Short Answer) What's the difference between `.dropna()` and `.fillna()`?
By default, .dropna() removes rows containing a missing value. .fillna() replaces missing values with a chosen value and keeps the rows.
**23.** (Short Answer) What does `pd.to_numeric(col, errors='coerce')` do to a value like `'ninety'` in that column?
It converts 'ninety' into a missing numeric value, usually NaN. Other valid numbers in the column can still be converted.
**24.** (True/False) `NaN` and an empty string `""` are always treated identically by `.isnull()`.
False. .isnull() recognizes NaN. An empty string already stored in a DataFrame is a text value unless it is converted to a missing-value marker
**25.** (Short Answer) Two rows have the same `order_id` but different `amount`s. Does `df.drop_duplicates()` remove one of them? What would you write to keep only the last row for each `order_id`?
No. The different amounts make the two rows distinct. To keep the last occurrence of each ID in the current row order, use df.drop_duplicates(subset=['order_id'], keep='last').
**26.** (Short Answer) A survey stores missing ages as `-1`. Why is that a problem for `df['age'].mean()`, and how do you fix it?
The mean treats -1 as an actual age, which lowers the result. Use df['age'] = df['age'].replace(-1, float('nan')) before calculating df['age'].mean().
**27.** (Short Answer) A date column holds `'2022-01-01'`, `'2022/03/01'`, and `'April 5, 2022'`. Why can `pd.to_datetime(col, errors='coerce')` turn two perfectly valid dates into `NaT`, and how do you fix it?
Pandas can infer one date format from the first value and apply it to the whole column. With errors='coerce', values that do not match that format become NaT. For these mixed formats, use pd.to_datetime(col, format='mixed', errors='coerce').
**28.** (Short Answer) Why does `.astype('int64')` fail on a column with missing values, while `.astype('Int64')` works?
Standard int64 cannot represent a missing integer. Pandas’ nullable Int64 supports both whole numbers and <NA>.
**29.** (Short Answer) Before deleting rows with a repeated `order_id`, why would you look at `df[df.duplicated(subset=['order_id'], keep=False)]` first?
keep=False shows every row sharing a repeated ID, including the first. I can compare amounts and other details before deciding whether the records are exact copies, corrections, or separate transactions.
---

## Section E — Column Operations, Sorting, Filtering, and Searching

**30.** (Short Answer) How do you create a new column that's the sum of two existing numeric columns?
Add the columns directly: df['total_score'] = df['math_score'] + df['science_score'].
**31.** (Short Answer) What does `.apply()` do that you could also do with a `for` loop over rows — and why is `.apply()` usually preferred?
.apply() runs a function on each value of a Series. df.apply(func, axis=1) runs it on each row. It can make custom logic easier to read and keeps results aligned with the index. For simple arithmetic, a whole-column expression is usually faster.
**32.** (Short Answer) What does `ascending=False` do inside `df.sort_values(by='score', ascending=False)`?
ascending=False sorts scores from highest to lowest.
**33.** (Short Answer) What's the main advantage of `.query()` over bracket-based boolean filtering (`df[df['col'] > 5]`)?
.query() lets me write a filter as one readable expression. For example, df.query('math_score >= 90 and science_score >= 80') makes both conditions easy to see together.
**34.** (Code Tracing) `bonus` is a brand-new column. What value do the rows with `score >= 80` get in it?
```python
df.loc[df['score'] < 80, 'bonus'] = 5
```
Rows with score >= 80 receive NaN because the new column was assigned a value only where score < 80.
**35.** (Short Answer) To compute `price * qty` for every row, why should you write `df['price'] * df['qty']` instead of looping with `.iterrows()`? When *is* a loop (preferably `.itertuples()`) the right tool?
df['price'] * df['qty'] multiplies corresponding values across the two columns directly and avoids the overhead of .iterrows(). A loop using .itertuples() is appropriate when each row requires a separate action, such as writing one file per student.
**36.** (Short Answer) What do `case=False` and `na=False` each do in `df['name'].str.contains('an', case=False, na=False)`?
case=False ignores capitalization, so 'an' can match 'An'. na=False treats a missing name as a non-match.
**37.** (Code Tracing) A student has `math = 95` and `average = 91`. What is their `award` after these three lines, and what would it be if the last two lines were swapped?
```python
df['award'] = 'None'
df.loc[df['average'] >= 85, 'award'] = 'Honor Roll'
df.loc[df['math'] >= 90, 'award'] = 'Math Star'
```
The final award is 'Math Star'. If the last two lines are swapped, it becomes 'Honor Roll'. The student meets both conditions, so the last assignment wins.
**38.** (Short Answer) What does `pd.cut(df['score'], bins=[0, 70, 90, 101], labels=['Low', 'Mid', 'High'], right=False)` do, and why is it usually better than `.apply()` with an `if`/`elif` function for the same job?
pd.cut() assigns Low for 0 <= score < 70, Mid for 70 <= score < 90, and High for 90 <= score < 101. Values outside those intervals receive a missing category. The bin edges make the boundaries explicit and apply them across the whole Series.
**39.** (Short Answer) What's the difference between `df.query('math_score >= minimum')` and `df.query('math_score >= @minimum')`?
Without @, .query() looks for a column named minimum and raises an error if it cannot resolve that name. With @minimum, it uses the Python variable named minimum.
**40.** (Code Tracing) What does each line return, and why are they different?
```python
books = pd.Series(['C++ Primer', 'C Programming'])
books.str.contains('C++').tolist()
books.str.contains('C++', regex=False).tolist()
```
On your Python 3.14 setup, the first line returns [True, True]. In a regular expression, C++ can match a C without literal plus signs, and both titles contain C. The second returns [True, False] because regex=False searches for the literal text C++.
---

## Section F — Grouping and Combining

**41.** (Code Tracing) What does this return?
```python
df = pd.DataFrame({'team': ['A', 'B', 'A', 'B'], 'points': [10, 4, 20, 6]})
df.groupby('team')['points'].mean()
```
It returns a Series indexed by team. Team A has a mean of 15.0 because (10 + 20) / 2 = 15. Team B has a mean of 5.0 because (4 + 6) / 2 = 5.
**42.** (Short Answer) Write a `groupby` with `.agg()` that gives, for each `team`, the number of rows and the total `points`, as columns named `games` and `total`.
df.groupby('team', as_index=False).agg(
    games=('points', 'size'),
    total=('points', 'sum')
)
**43.** (Short Answer) When would you use `pd.concat()` instead of `.merge()`? What does `ignore_index=True` do?
Use pd.concat() to stack tables containing the same kind of records, such as January and February purchases. When stacking rows, ignore_index=True gives the result new row labels starting at 0. Use .merge() to match related records through a shared key.
**44.** (Short Answer) In `orders.merge(prices, on='product_id', how='left')`, what happens to an order whose `product_id` isn't in `prices`? What would `how='inner'` do instead? And why does a merge on state codes fail when one table uses `'tx'` and the other uses `'TX'`?
A left join keeps the unmatched order and fills its price-table fields with missing values. An inner join drops that order. 'tx' and 'TX' are different strings, so standardize both state columns with .str.strip().str.upper() before merging.
**45.** (Short Answer) In Titanic, `groupby('Pclass').size()` gives 216 for 1st class, but `groupby('Pclass')['Age'].count()` gives 186. Why are they different?
.size() counts all 216 first-class passenger rows. ['Age'].count() counts only the 186 recorded ages. Therefore, 30 first-class passengers have a missing age.
**46.** (Short Answer) `purchases` has 6 rows. After `purchases.merge(buyers, on='buyer_id', how='left')`, it has 8. What probably happened, and how can `validate=` protect you?
A buyer_id likely appears more than once in buyers, causing some purchases to match multiple buyer records. Use validate='many_to_one' to require one buyer record per ID while allowing multiple purchases by the same buyer:
---

## Section G — Going Further (Bonus)

**47.** (Short Answer) What do the `usecols` and `nrows` arguments to `pd.read_csv()` do, and when would you reach for them?
usecols selects which columns to load. nrows limits how many data rows to read. Both help when previewing a large file or when an analysis needs only a few columns. For example, pd.read_csv('ufo.csv', usecols=['state', 'country'], nrows=500) loads those two columns for the first 500 data rows.
