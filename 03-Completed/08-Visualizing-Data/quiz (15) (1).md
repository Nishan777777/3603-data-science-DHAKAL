# 📝 Quiz: 08 - Visualizing Data

Name: Nishan Dhakal  
University: MSU Texas

36 questions covering object-oriented Matplotlib, plotting with pandas, Seaborn distributions, Seaborn relationships and categories, and choosing and designing charts. Mix of multiple choice, true/false, code-tracing, and short answer.

Try every question on your own first. The Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Matplotlib, Object-Oriented

**1.** (Short Answer) In `fig, ax = plt.subplots()`, what's the difference between `fig` and `ax`?

**Answer:** fig is the entire figure; ax is an individual plotting area.

**2.** (Short Answer) Why does the object-oriented style scale better than `plt.title()`/`plt.xlabel()` calls when a figure has several charts?

**Answer:** Each Axes is addressed explicitly, so labels and settings go to the intended panel.

**3.** (Code Tracing) How many axes does this create, and how do you reach the bottom-right one?
```python
fig, axes = plt.subplots(2, 3)
```

**Answer:** Six axes; axes[1, 2].

**4.** (Short Answer) What does `sharey=True` do, and why does it matter when comparing panels?

**Answer:** It shares the y-axis limits and scale, making comparisons fair.

**5.** (Short Answer) When is a log-scale axis a good idea? What value can't it show?

**Answer:** For positive values spanning orders of magnitude; zero and negative values cannot appear on a standard log axis.

**6.** (Multiple Choice) Which formatter displays `0.25` on an axis as `25%`?
A) `StrMethodFormatter('{x:.0%}')`  B) `PercentFormatter(xmax=1)`  C) `PercentFormatter(xmax=100)`  D) `ax.set(percent=True)`

**Answer:** B (PercentFormatter(xmax=1)). A also works, so the question has two valid choices.

**7.** (Short Answer) Why should you call `fig.savefig()` before `plt.show()`, and why `plt.close(fig)` inside a loop?

**Answer:** Saving first avoids a potentially cleared figure after show; closing releases memory in loops.

**8.** (Short Answer) In `ax.annotate('Peak', xy=(5, 10), xytext=(7, 12), arrowprops=...)`, what do `xy` and `xytext` each mean?

**Answer:** xy is the point being annotated; xytext is the position of the annotation text.

---

## Section B — Plotting with Pandas

**9.** (Short Answer) When pandas plots a DataFrame, what becomes the x-axis, and what becomes each line or set of bars?

**Answer:** The index becomes x by default; each numeric column becomes a series.

**10.** (Code Tracing) What kind of chart does this draw, and what are the bar labels?
```python
titanic['Embarked'].value_counts().plot.barh()
```

**Answer:** A horizontal bar chart of counts, labeled by embarkation codes.

**11.** (Short Answer) You plot a `pivot_table` with classes as the index and sexes as the columns. How do you switch the chart to group by sex instead?

**Answer:** Transpose the pivot table with .T before plotting.

**12.** (Short Answer) What does a 100% stacked bar chart show, and which `crosstab` argument produces the right table for it?

**Answer:** It shows proportions within each group totaling 100%; normalize="index" when groups are rows.

**13.** (Short Answer) What's the difference between wide and long data? Which does pandas `.plot` expect, and which does Seaborn expect?

**Answer:** Wide data has separate columns for series; long data has one observation per row and variables in columns. Pandas plotting commonly uses wide data; Seaborn commonly uses long data.

**14.** (Short Answer) Should you sort the bars of an ordinal category (like ticket class) by value? Why or why not?

**Answer:** Usually no; preserve the meaningful ordinal order.

---

## Section C — Seaborn: Distributions

**15.** (Short Answer) What's the difference between an axes-level and a figure-level Seaborn function? Give one example of each.

**Answer:** Axes-level functions draw on an Axes (histplot); figure-level functions manage their own figure (displot).

**16.** (Short Answer) What does `hue='species'` do in `sns.histplot()`?

**Answer:** It separates observations by species using colors.

**17.** (Multiple Choice) Two groups have 500 and 50 rows. To compare the **shapes** of their distributions, use:
A) `stat='count'`  B) `multiple='stack'`  C) `stat='percent', common_norm=False`  D) `binwidth=1`

**Answer:** C.

**18.** (Short Answer) Explain each part of a box plot: the box, the line inside it, the whiskers, and the dots.

**Answer:** The box spans Q1 to Q3; the line is the median; whiskers reach the most extreme observations within 1.5 IQR fences; dots mark observations beyond them.

**19.** (Short Answer) Name one thing a violin plot shows that a box plot hides, and one thing a strip plot shows that a violin hides.

**Answer:** A violin shows estimated density and possible modes; a strip plot shows individual observations.

**20.** (Short Answer) How do you read a group's median from an ECDF plot?

**Answer:** Find y=0.5 and read the corresponding x value.

**21.** (True/False) A KDE curve always stays within the actual range of the data.

**Answer:** False; smoothing can extend beyond observed values.

**22.** (Short Answer) Why does `showfliers=False` make sense when you draw a strip plot on top of a box plot?

**Answer:** The strip already displays individual observations, so hiding boxplot fliers avoids duplicate markers.

---

## Section D — Seaborn: Relationships and Categories

**23.** (Short Answer) Name two ways to reduce overplotting in a scatter plot.

**Answer:** Use transparency and smaller markers.

**24.** (Short Answer) In the penguins data, one `regplot` line through all the points slopes down, but one line per species slopes up. What's this called, and what's the lesson for fitting trend lines?

**Answer:** Simpson’s paradox; inspect group-specific relationships before interpreting a pooled trend.

**25.** (Short Answer) Why did the four Anscombe datasets get identical lines from `lmplot`?

**Answer:** They have essentially identical regression coefficients despite very different point patterns.

**26.** (Short Answer) What's the difference between `countplot` and `barplot`?

**Answer:** Countplot counts observations; barplot estimates a numeric statistic, usually the mean, by category.

**27.** (Multiple Choice) `sns.barplot(..., errorbar='sd')` draws error bars showing:
A) the 95% confidence interval  B) the standard error  C) one standard deviation of the individual values  D) the IQR

**Answer:** C.

**28.** (Short Answer) What does Seaborn's default error bar on a `barplot` represent?

**Answer:** A bootstrapped 95% confidence interval for the estimated mean by default.

**29.** (Short Answer) What does a `pointplot` with crossing or diverging lines tell you?

**Answer:** The effect of one variable may differ across levels of the other; this suggests an interaction.

**30.** (Short Answer) Should a correlation heatmap use a diverging or a sequential color map? What about a heatmap of survival rates? Why?

**Answer:** Diverging for correlations centered at zero; sequential for survival rates from zero to one.

---

## Section E — Choosing and Telling

**31.** (Short Answer) Why must bar charts start at zero, when line charts don't have to?

**Answer:** Bar length encodes magnitude from a baseline; line charts encode position and change, so a clearly labeled nonzero baseline can be appropriate.

**32.** (Short Answer) Name the chart you'd choose for each: (a) the distribution of one numeric column, (b) the mix of categories within each group, (c) the relationship between two numeric columns.

**Answer:** (a) Histogram; (b) 100% stacked bar chart; (c) scatter plot.

**33.** (Short Answer) What's a palette dictionary, and why use one across a whole report?

**Answer:** A mapping from categories to colors; it keeps category colors consistent across charts.

**34.** (Short Answer) Rewrite this descriptive title as a finding title: "Mean Body Mass by Species."

**Answer:** Gentoo penguins have the highest mean body mass.

**35.** (True/False) Every bar in a bar chart should have its own distinct color.

**Answer:** False.

**36.** (Short Answer) Give two reasons to look at a chart **and** the matching numbers, rather than just one of them.

**Answer:** Charts reveal patterns and outliers; numbers provide precise values and sample sizes.

