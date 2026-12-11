# 📝 Worksheet: 03b - Containers → Functions

Do this worksheet **on paper, without a computer**. The point is to practice being the computer. Each section ends with an **🤖 Explain It** prompt: write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: Trace a Loop

Fill in the table for this code:

```python
temps = [31, 45, 28, 52]
total = 0
count = 0
for t in temps:
    total += t
    if t <= 32:
        count += 1
```

pass	t	total	count
start	—	0	0
1	31	31	1
2	45	76	1
3	28	104	2
4	52	156	2
Which **two** patterns are mixed together in this loop?  
`Answer:` _______Think of a basket of apples. Accumulate adds their weights. Count tells how many are ripe. Filter puts the ripe apples in a separate basket._____________________

> 🤖 **Explain It:** Explain the difference between Accumulate, Count, and Filter as if you were talking to someone who has never programmed.

---

## 🧠 Section 2: Pick Your Weapon
cenario	Container	Why?
Daily step counts for a month	List	One entry per day keeps the counts in date order.
A playing card (rank, suit)	Tuple	Rank and suit are two fixed parts of one card.
Username → password hash	Dictionary	A username lets you look up its password hash.
Every distinct IP address in a log file	Set	Repeated addresses count only once.
Your class schedule, in order	List	Classes stay in the order you attend them.
> 🤖 **Explain It:** Pick the scenario you were *least* sure about and argue for a different container than the one you chose.
For a class schedule, a dictionary keyed by weekday would let me look up Monday directly. Each day could hold a list of classes in time order.
---

## 🧠 Section 3: Take It Apart

```python
course = {
    "title": "CMPS 3603",
    "students": [
        {"name": "Ana", "scores": [88, 92]},
        {"name": "Ben", "scores": [75, 81]}
    ]
}
```

Write the value after **each** step:

course["students"] → [{"name": "Ana", "scores": [88, 92]}, {"name": "Ben", "scores": [75, 81]}]
course["students"][1] → {"name": "Ben", "scores": [75, 81]}
course["students"][1]["scores"] → [75, 81]
course["students"][1]["scores"][0] → 75

Write the expression that gets Ana's second score:  
`Answer:` __________course["students"][0]["scores"][1] gives 92.__________________

---

## 🧠 Section 4: Functions

1. What prints?

```python
def f(x):
    return x + 1

print(f(f(f(0))))
```

   `Answer:` _______The three calls take 0 to 1, then 2, then 3_____________________

2. What prints? Explain why.

```python
def shout(word):
    print(word.upper())

x = shout("hi")
print(x)
```

   `Answer:` ______________t prints HI first and None on the next line. The function displays the uppercase word and returns None, which gets stored in x.______________

3. Circle the **parameters** and underline the **arguments**:

```python
def greet(name, greeting):
    return greeting + ", " + name

greet("Ada", "Hello")
```

> 🤖 **Explain It:** In your own words, explain `print()` vs. `return`. Then explain why getting it wrong breaks a pipeline.
n your own words, explain print() vs. return. Then explain why getting it wrong breaks a pipeline.
---

## 🧠 Section 5: Contracts and Tests

Write a contract for a function `longest_word(words)`:

```text
IN:
OUT:
DOES:
```

Write one test of each kind:

- Normal: longest_word(["dog", "rabbit", "cat"]) → "rabbit"
- Boundary: longest_word(["cat", "dog"]) → "cat" (tied lengths)
- Weird: longest_word([]) → None
---

## 🧠 Section 6: Draw the Pipeline

> "Given a list of prices, drop any that are `0` or less, add 8.25% tax to each, then find the total."

1. Name each function you'd need.
2. For each one, write what goes **in** and what comes **out** (shape, not just "data").
3. Draw the pipeline with arrows, labeling each arrow with the data's shape.
Function	Input	Output
positive_prices	List of numbers	List of prices greater than zero
add_tax	List of positive prices	List of taxed prices, each multiplied by 1.0825
total_prices	List of taxed prices	One number, their sum

> 🤖 **Explain It:** Why is a pipeline of small functions easier to fix than one big block of code?
I can test each step separately. If the positive prices are right but the taxed prices are wrong, I know to check the tax function.