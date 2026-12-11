**Name:** Nishan Dhakal  
**University:** MSU Texas

# 📝 Worksheet: 07 - Describing Data

Use this worksheet to reinforce the descriptive workflow: what each column means, what's typical, how much it varies, what's unusual, how groups differ, and which columns move together. Each section ends with an **🤖 Explain It** prompt. Write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🏷️ Section 1: Types of Data

1. Classify each as nominal, ordinal, interval, or ratio: `zip code`, `t-shirt size (S/M/L/XL)`, `year of birth`, `monthly rent`.  
   **Answer:** ZIP code: nominal; T-shirt size: ordinal; birth year: interval; monthly rent: ratio.

2. A column has dtype `int64` and only 4 distinct values. Name two things it might really be, and how you'd decide.  
   **Answer:** It could be category codes or discrete counts. Check the data dictionary and what the values represent.

---

### ✏️ Task: Record the Meaning

```python
# Using titanic.csv:
# 1. Convert Embarked to 'category' and map C/Q/S to 'Cherbourg'/'Queenstown'/'Southampton'.
# 2. Create an ordered 'class' column (3rd < 2nd < 1st).
# 3. Print the share of passengers above 3rd class, using a comparison on 'class'.
```

**Solution:**

```python
import pandas as pd
import numpy as np
titanic = pd.read_csv('titanic.csv')
titanic['Embarked'] = titanic['Embarked'].map({'C':'Cherbourg','Q':'Queenstown','S':'Southampton'}).astype('category')
titanic['class'] = pd.Categorical(titanic['Pclass'].map({1:'1st',2:'2nd',3:'3rd'}), categories=['3rd','2nd','1st'], ordered=True)
print((titanic['class'] > '3rd').mean())
```

**Executed output:**

```text
0.4489337822671156
```

44.89% of passengers were above third class.

### 🤖 Explain It

In your own words: why does it matter whether a variable is nominal or ordinal before you compute anything with it? What could go wrong if you averaged an ordinal column's codes?

**Response:** Nominal categories have no natural order, while ordinal categories do. Averaging ordinal codes assumes equal distances between levels, which may not be meaningful.

---

## 🎯 Section 2: Center and Spread

3. Why is the median usually reported for house prices instead of the mean?  
   **Answer:** The median is less affected by unusually expensive houses.

4. You compute a standard deviation with pandas and get 14.53, and a classmate uses NumPy and gets 14.52. Who's wrong?  
   **Answer:** Neither necessarily; pandas defaults to ddof=1 and NumPy to ddof=0.

---

### ✏️ Task: Compare Center and Spread

```python
# Using pokemon.csv:
# For Attack, print the mean, median, std, and IQR.
# Then do the same for Legendary Pokémon only.
# Which group is more spread out, by std and by IQR? Do the two measures agree?
```

**Solution:**

```python
pokemon = pd.read_csv('pokemon.csv')
def summary(s):
    return pd.Series({'mean':s.mean(),'median':s.median(),'std':s.std(),'IQR':s.quantile(.75)-s.quantile(.25)})
print(pd.DataFrame({'All':summary(pokemon.Attack),'Legendary':summary(pokemon.loc[pokemon.Legendary,'Attack'])}))
```

**Executed output:**

```text
              All   Legendary
mean    79.001250  116.676923
median  75.000000  110.000000
std     32.457366   30.348037
IQR     45.000000   31.000000
```

All Pokémon have greater spread by both standard deviation (32.46 vs 30.35) and IQR (45 vs 31). Both measures agree.

### 🤖 Explain It

In your own words: two classes have the same average exam score, but very different standard deviations. Describe what being a student in each class might be like.

**Response:** In the low-standard-deviation class, most students score close to the average. In the high-standard-deviation class, scores vary much more, with more students far above or below the average.

---

## 📐 Section 3: Shape and Outliers

5. A column has mean 50, median 38, and `.skew()` of 2.1. Describe its shape.  
   **Answer:** Strongly right-skewed, with a long upper tail.

6. Name one situation where you **should** remove an outlier, and one where you shouldn't.  
   **Answer:** Remove a confirmed measurement error; retain a valid extreme observation.

---

### ✏️ Task: Outlier Report

```python
# Using penguins.csv (drop the 2 rows with no measurements first):
# 1. Write or copy iqr_fences(series, k=1.5).
# 2. Count outliers in body_mass_g overall, then within each species.
# 3. Print the flagged rows. Are any of them impossible values?
```

**Solution:**

```python
penguins = pd.read_csv('penguins.csv').dropna(subset=['body_mass_g','bill_length_mm','bill_depth_mm','flipper_length_mm'])
def iqr_fences(series,k=1.5):
    q1,q3=series.quantile([.25,.75])
    return q1-k*(q3-q1),q3+k*(q3-q1)
for name,g in [('Overall',penguins),*penguins.groupby('species')]:
    lo,hi=iqr_fences(g.body_mass_g)
    flagged=g.loc[~g.body_mass_g.between(lo,hi)]
    print(name,len(flagged))
    print(flagged.to_string(index=False))
```

**Executed output:**

```text
Overall 0
Empty DataFrame
Columns: [species, island, bill_length_mm, bill_depth_mm, flipper_length_mm, body_mass_g, sex]
Index: []
Adelie 0
Empty DataFrame
Columns: [species, island, bill_length_mm, bill_depth_mm, flipper_length_mm, body_mass_g, sex]
Index: []
Chinstrap 2
  species island  bill_length_mm  bill_depth_mm  flipper_length_mm  body_mass_g    sex
Chinstrap  Dream            52.0           20.7              210.0       4800.0   MALE
Chinstrap  Dream            46.9           16.6              192.0       2700.0 FEMALE
Gentoo 0
Empty DataFrame
Columns: [species, island, bill_length_mm, bill_depth_mm, flipper_length_mm, body_mass_g, sex]
Index: []
```

There are no overall outliers and two within Chinstrap (2700 and 4800 g). Neither is obviously impossible.

### 🤖 Explain It

In your own words: explain to a classmate why "outlier" and "error" aren't the same thing, using an example from the Titanic fares.

**Response:** A very expensive Titanic ticket could be genuine, for example a premium cabin or a group ticket. An outlier is unusual, not necessarily incorrect.

---

## 👥 Section 4: Comparing Groups

7. When should you compare groups with counts, and when with rates?  
   **Answer:** Use counts for totals and rates for fair comparisons across different group sizes.

8. What's the difference between `normalize='index'` and `normalize='columns'` in `pd.crosstab()`? Write a question each one answers.  
   **Answer:** index normalizes rows (what share of each class is female?); columns normalizes columns (what share of each sex is in each class?).

---

### ✏️ Task: Survival Table

```python
# Using titanic.csv:
# 1. Bin Age into child (0-12), teen (13-18), adult (19-60), senior (61+) with pd.cut().
# 2. Build a pivot_table of survival rate with age group as rows and Sex as columns.
# 3. Add the group sizes (a second pivot_table with aggfunc='size').
# Which cell has the highest rate? Is its group big enough to trust?
```

**Solution:**

```python
titanic['age_group']=pd.cut(titanic.Age, bins=[0,12,18,60,np.inf], labels=['child','teen','adult','senior'],include_lowest=True)
rates=titanic.pivot_table(index='age_group',columns='Sex',values='Survived',aggfunc='mean',observed=True)
sizes=titanic.pivot_table(index='age_group',columns='Sex',aggfunc='size',observed=True)
print(rates)
print(sizes)
print('Highest:',rates.stack().idxmax(),rates.stack().max())
```

**Executed output:**

```text
Sex          female      male
age_group                    
child      0.593750  0.567568
teen       0.750000  0.088235
adult      0.778947  0.184573
senior     1.000000  0.105263
Sex        female  male
age_group              
child          32    37
teen           36    34
adult         190   363
senior          3    19
Highest: ('senior', 'female') 1.0
```

Senior females have the highest rate (100%), but only three passengers were in that group, so the estimate is uncertain.

### 🤖 Explain It

In your own words: what's a confounder? Describe one in the Titanic data, and how you'd check for it with a table.

**Response:** A confounder is a variable associated with both the explanatory variable and outcome. Ticket class may affect the association between embarkation port and survival. Compare survival rates by port within each ticket class.

---

## 🔗 Section 5: Relationships and Correlation

9. When would you use Spearman instead of Pearson?  
   **Answer:** For ordinal data or monotonic nonlinear relationships, or when outliers distort Pearson.

10. A news story says "cities with more ice-cream sales have more drownings." Give a likely confounder.  
    **Answer:** Hot weather increases both ice-cream sales and swimming.

---

### ✏️ Task: Correlation Report

```python
# Using pokemon.csv:
# 1. Compute the Pearson and Spearman correlation matrices of the six stats.
# 2. List the three strongest pairs (use the upper triangle).
# 3. Recompute r(Attack, Defense) for Legendary and non-Legendary separately.
```

**Solution:**

```python
stats=['HP','Attack','Defense','Sp. Atk','Sp. Def','Speed']
for method in ['pearson','spearman']:
    corr=pokemon[stats].corr(method=method)
    print(method,corr)
    pairs=corr.where(np.triu(np.ones(corr.shape,dtype=bool),k=1)).stack()
    print(pairs.loc[pairs.abs().nlargest(3).index])
for name,g in pokemon.groupby('Legendary'):
    print(name,g.Attack.corr(g.Defense))
```

**Executed output:**

```text
pearson                HP    Attack   Defense   Sp. Atk   Sp. Def     Speed
HP       1.000000  0.422386  0.239622  0.362380  0.378718  0.175952
Attack   0.422386  1.000000  0.438687  0.396362  0.263990  0.381240
Defense  0.239622  0.438687  1.000000  0.223549  0.510747  0.015227
Sp. Atk  0.362380  0.396362  0.223549  1.000000  0.506121  0.473018
Sp. Def  0.378718  0.263990  0.510747  0.506121  1.000000  0.259133
Speed    0.175952  0.381240  0.015227  0.473018  0.259133  1.000000
Defense  Sp. Def    0.510747
Sp. Atk  Sp. Def    0.506121
         Speed      0.473018
dtype: float64
spearman                HP    Attack   Defense   Sp. Atk   Sp. Def     Speed
HP       1.000000  0.565734  0.433402  0.470813  0.493280  0.265920
Attack   0.565734  1.000000  0.514995  0.361616  0.320620  0.373443
Defense  0.433402  0.514995  1.000000  0.314217  0.578816  0.092818
Sp. Atk  0.470813  0.361616  0.314217  1.000000  0.571757  0.460220
Sp. Def  0.493280  0.320620  0.578816  0.571757  1.000000  0.320649
Speed    0.265920  0.373443  0.092818  0.460220  0.320649  1.000000
Defense  Sp. Def    0.578816
Sp. Atk  Sp. Def    0.571757
HP       Attack     0.565734
dtype: float64
False 0.43719242045997786
True -0.21097436266302275
```

The strongest pairs are listed above by absolute correlation. Attack and Defense correlate positively among non-Legendary Pokémon (0.437) but negatively among Legendary Pokémon (-0.211).

### 🤖 Explain It

In your own words: Anscombe's four datasets all have r = 0.82. What does that teach you about reporting a correlation without a plot? What's the danger of a single summary number?

**Response:** Identical correlations can hide curves, clusters or influential points. A scatterplot reveals these patterns, so a single number is not enough.

---

## 🧾 Submit Checklist

- [ ] I built a data dictionary that separates dtype from measurement scale.
- [ ] I used an ordered category and computed a proportion from a boolean column.
- [ ] I reported center and spread that fit a column's shape, and explained `ddof`.
- [ ] I flagged outliers with the IQR rule, inspected them, and decided what to do with them.
- [ ] I compared groups with sizes and rates, using a crosstab and a pivot table.
- [ ] I computed Pearson and Spearman correlations and explained a possible confounder.
- [ ] I completed the "Explain It" prompts in my own words.
