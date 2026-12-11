# 📝 Worksheet: 08 - Visualizing Data

Name: Nishan Dhakal  
University: MSU Texas

Use this worksheet to reinforce object-oriented Matplotlib, pandas plotting, Seaborn, and chart design. Each section ends with an **🤖 Explain It** prompt. Write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🖼️ Section 1: Matplotlib, Object-Oriented

1. What's the difference between `plt.title('X')` and `ax.set_title('X')`? When does the difference matter?  
   **Answer:** plt.title targets the current axes; ax.set_title targets a specified axes. This matters in multi-panel figures.

2. You're comparing three histograms in a 1 × 3 figure. Name two settings that make the panels fair to compare.  
   **Answer:** Use identical bin edges and shared axis limits.

---

### ✏️ Task: A Reusable Chart Function

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from matplotlib.ticker import PercentFormatter
from pathlib import Path
output = Path('Worksheet-OutputFiles')
output.mkdir(exist_ok=True)
titanic = pd.read_csv('titanic.csv')
pokemon = pd.read_csv('pokemon.csv')
penguins = pd.read_csv('penguins.csv')
def plot_distribution(ax, series, title, unit):
    s = series.dropna()
    if title == 'Fare':
        s = s[s > 0]
        import numpy as np
        bins = np.geomspace(s.min(), s.max(), 20)
        ax.set_xscale('log')
    else:
        bins = 20
    ax.hist(s, bins=bins, alpha=.7)
    ax.axvline(s.mean(), color='red', label='Mean')
    ax.axvline(s.median(), color='black', linestyle='--', label='Median')
    ax.set(title=title, xlabel=unit, ylabel='Count')
    ax.legend()
fig, axes = plt.subplots(2, 2, figsize=(10, 7), sharey=True)
for ax, col, unit in zip(axes.flat, ['Age','Fare','SibSp','Parch'], ['Years','Fare','Siblings/spouses','Parents/children']):
    plot_distribution(ax, titanic[col], col, unit)
fig.tight_layout()
fig.savefig(output/'titanic_distributions.png')
plt.close(fig)
```

### 🤖 Explain It

In your own words: why is a function that takes an `ax` argument more useful than a function that calls `plt.` directly?

**Response:** Passing ax lets me reuse the same function on any panel without changing the current plot.

---

## 🐼 Section 2: Plotting with Pandas

3. When you call `.plot.bar()` on a DataFrame, what does the index become, and what do the columns become?  
   **Answer:** The index becomes the category labels; columns become separate bar series.

4. Give one example of wide data and the same data in long form.  
   **Answer:** Wide: Year, Male, Female with row 2020, 10, 12. Long: Year, Sex, Count with rows (2020, Male, 10) and (2020, Female, 12).

---

### ✏️ Task: Summary Table to Chart

```python
counts = pd.crosstab(pokemon['Generation'], pokemon['Legendary'])
shares = pd.crosstab(pokemon['Generation'], pokemon['Legendary'], normalize='index')
ax = shares.plot.bar(stacked=True, title='Legendary share by generation')
ax.yaxis.set_major_formatter(PercentFormatter(1))
ax.set_ylabel('Share')
ax.figure.tight_layout()
ax.figure.savefig(output/'legendary_share.png')
plt.close(ax.figure)
long = counts.reset_index().melt(id_vars='Generation', var_name='Legendary', value_name='count')
print(long)
```

### 🤖 Explain It

In your own words: when would you plot with pandas `.plot`, and when would you switch to Seaborn?

**Response:** I use pandas when a summary table is already prepared and Seaborn when I need grouping or statistical plots from long-form data.

---

## 🌊 Section 3: Seaborn Distributions

5. Why can a histogram with `hue` and raw counts be misleading when the groups are very different sizes? What's the fix?  
   **Answer:** Larger groups dominate raw counts. Use stat="percent" and common_norm=False to compare within-group distributions.

6. Explain how a box plot's whiskers and dots connect to the 1.5 × IQR rule from Module 07.  
   **Answer:** Whiskers extend to the furthest observed values within Q1 − 1.5 IQR and Q3 + 1.5 IQR; dots are beyond those fences.

---

### ✏️ Task: Compare Distributions Four Ways

```python
order = ['Adelie', 'Chinstrap', 'Gentoo']
palette = dict(zip(order, sns.color_palette('colorblind', 3)))
fig, axes = plt.subplots(2, 2, figsize=(11, 8))
for ax, kind in zip(axes[0], ['hist','kde']):
    for species in order:
        s = penguins.loc[penguins.species == species, 'flipper_length_mm'].dropna()
        if kind == 'hist':
            sns.histplot(s, bins=range(170, 241, 5), stat='percent', element='step', fill=False, color=palette[species], label=f'{species} (n={len(s)})', ax=ax)
        else:
            sns.kdeplot(s, color=palette[species], label=f'{species} (n={len(s)})', ax=ax)
    ax.legend()
    ax.set_xlabel('Flipper length (mm)')
sns.boxplot(data=penguins, x='species', y='flipper_length_mm', order=order, palette=palette, ax=axes[1,0])
sns.violinplot(data=penguins, x='species', y='flipper_length_mm', order=order, palette=palette, cut=0, ax=axes[1,1])
fig.tight_layout()
fig.savefig(output/'flipper_comparison.png')
plt.close(fig)
```

### 🤖 Explain It

In your own words: the overall penguin body-mass histogram looked like one lumpy pile, and its skew was only 0.47. What did coloring by species reveal, and why couldn't the skew statistic reveal it?

**Response:** Species colors reveal overlapping groups with different typical masses. Skew summarizes asymmetry, not the number or identity of groups.

---

## 🔍 Section 4: Seaborn Relationships and Categories

7. What do the error bars on a default `sns.barplot()` mean? How would `errorbar='sd'` change them?  
   **Answer:** Default bars show a 95% confidence interval for the mean; sd shows one standard deviation around the mean.

8. Why should you color a scatter plot by group before adding a trend line?  
   **Answer:** Groups may have different trends, and pooling them can hide or reverse relationships.

---

### ✏️ Task: Reveal the Paradox

```python
fig, axes = plt.subplots(1, 2, figsize=(12, 5), sharex=True, sharey=True)
sns.regplot(data=penguins, x='bill_length_mm', y='bill_depth_mm', ax=axes[0])
axes[0].set_title('Overall bill relationship slopes down')
for species in order:
    group = penguins[penguins.species == species]
    r = group.bill_length_mm.corr(group.bill_depth_mm)
    sns.regplot(data=group, x='bill_length_mm', y='bill_depth_mm', color=palette[species], label=f'{species}: r={r:.2f}', ax=axes[1])
axes[1].set_title('Within each species the relationship slopes up')
axes[1].legend()
fig.tight_layout()
fig.savefig(output/'bill_paradox.png')
plt.close(fig)
```

### 🤖 Explain It

In your own words: explain Simpson's paradox to someone who has never heard of it, using your chart from the task above.

**Response:** The combined data suggest longer bills are associated with shallower bills, but within each species longer bills tend to be deeper. Mixing species with different typical bill measurements reverses the apparent trend.

---

## 🗣️ Section 5: Choosing and Telling

9. Name three things a bar chart's y-axis can do to mislead a reader.  
   **Answer:** Truncating the zero baseline, reversing the axis, or using irregular tick intervals can distort comparisons.

10. What's the difference between a descriptive title and a finding title? Write one of each for the same chart.  
    **Answer:** Descriptive: Median Fare by Port. Finding: Cherbourg has the highest median fare.

---

### ✏️ Task: Makeover

```python
ax = titanic.groupby('Embarked')['Fare'].mean().plot.bar()
ax.figure.tight_layout()
ax.figure.savefig(output/'makeover_before.png')
plt.close(ax.figure)
fares = titanic.groupby('Embarked')['Fare'].median().rename(index={'C':'Cherbourg','Q':'Queenstown','S':'Southampton'}).sort_values()
fig, ax = plt.subplots(figsize=(8,5))
bars = ax.bar(fares.index, fares.values, color=['#aaaaaa']*(len(fares)-1)+['#2878b5'])
ax.bar_label(bars, fmt='%.2f', padding=3)
ax.set_ylim(0, fares.max()*1.2)
ax.set_ylabel('Median fare')
ax.set_title(f'{fares.idxmax()} has the highest median fare')
fig.tight_layout()
fig.savefig(output/'makeover_after.png')
plt.close(fig)
print(fares)
```

### 🤖 Explain It

In your own words: what's the difference between a chart made for exploration and a chart made for communication? Why do they need different amounts of polish?

**Response:** Exploration charts help me quickly find patterns. Communication charts need clear labels, appropriate scales, and a finding title so others can understand the message without extra explanation.

---

## 🧾 Submit Checklist

- [ ] I built a multi-panel Matplotlib figure with `fig, ax`, shared axes, and `fig.savefig()`.
- [ ] I used a log scale, a reference line, and a tick formatter where they helped.
- [ ] I turned a pandas summary table into a chart, and reshaped data between wide and long.
- [ ] I compared distributions across groups fairly (`common_norm=False`, shared axes, sample sizes).
- [ ] I showed a relationship with a scatter plot colored by group, and explained my error bars.
- [ ] I redesigned a default chart using the checklist, with a finding title.
- [ ] I completed the "Explain It" prompts in my own words.


Execution note: All five coding tasks were tested. Fare values of zero are excluded only from the logarithmic histogram. The checklist is left for personal confirmation.
