# 📝 Worksheet: 04 - More Functions & Loops

Do this worksheet **on paper, without a computer**. Each section ends with an **🤖 Explain It** prompt: write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: Defaults and Keywords

```python
def price(amount, tax=0.0825, discount=0):
    return round(amount * (1 + tax) - discount, 2)
```

What does each call return?

1. price(100) → 108.25
2.price(100, discount=10) → 98.25
3.price(100, 0) → 100
4.price(discount=5, amount=20) → 16.65

> 🤖 **Explain It:** Why are keyword arguments easier to read than positional ones in a call like `price(100, 0, 10)`?
For example, price(100, tax=0, discount=10) shows that 0 means zero tax and 10 is the discount. With positional arguments, I have to remember the parameter order.
---

## 🧠 Section 2: Scope

What prints? Explain why.

```python
count = 0

def add_one(count):
    count = count + 1
    return count

result = add_one(count)
print(count, result)
```

`Answer:` __________The parameter count starts at 0. Adding 1 assigns a new value to that local name. The function returns 1 into result, and the outer count stays 0.__________________

> 🤖 **Explain It:** Describe the "room with two doors" model of a function in your own words.
The parameters are the door where values enter. Inside the function, local names hold the values it works with. The return statement sends the result back to the caller.
---

## 🧠 Section 3: Trace a While Loop

```python
balance = 100
years = 0
while balance < 150:
    balance = balance + 20
    years += 1
```

pass	balance at the start	balance < 150?	balance after	years after
1	100	True	120	1
2	120	True	140	2
3	140	True	160	3
4 (condition check only)	160	False	160	3

Final `years`: _____3_______  Final `balance`: _____160_______

What single change would make this an **infinite** loop?  
`Answer:` __________Remove balance = balance + 20. The balance stays at 100, so the condition stays true even as years increases.__________________

---

## 🧠 Section 4: `for` or `while`?

Task	for or while?	Why?
Print each line of a file	for	Visit each line once.
Keep asking for a password until it's correct	while	The number of attempts depends on when the correct password is entered.
Find the average of a list of prices	for	Visit each price once to calculate the average.
Double a number until it's over one million	while	Keep doubling while the number is at most one million.

---

## 🧠 Section 5: Files

Given the file `pets.txt`:

```text
name,species
Rex,dog

# rescued in May
Tom,cat
```

1. How many times does for line in f: run? 5 times, including the blank line.
2.Which lines should your code skip, and how would you detect each one?
After line = line.strip(), skip the header if line == "name,species", the blank line if line == "", and the comment if line.startswith("#").
3.Write the list of dictionaries a read_pets function should return:
[{"name": "Rex", "species": "dog"}, {"name": "Tom", "species": "cat"}]
> 🤖 **Explain It:** When is `try` / `except` a good idea, and when does it just hide bugs?
Use it when you expect a specific error and know how to handle it. For example, catch FileNotFoundError to ask for another filename. A bare except: that silently ignores every error can hide a mistake and leave you with incomplete results.