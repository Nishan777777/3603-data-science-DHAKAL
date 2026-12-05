# 📝 Worksheet: 02 - Scalar Types and Control Flow

Use this worksheet to reinforce your understanding of variables, arithmetic, comparisons, and decision logic. Each section ends with an **🤖 Explain It** prompt — write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: Scalar Types and Casting

1. What is the output of the following code?

```python
x = 10
print(type(x))
```

   `Answer:` ___<class 'int'>____________________

2. What scalar type would best represent:
   - A person's name: _	str______
   - Their age: ____int___
   - Whether they passed a test: ___bool____

3. Why does `int('21')` work, but `int('twenty-one')` raise an error?  
   `Answer:` _int('21') works because the string contains a valid integer. However, int('twenty-one') raises a ValueError because Python cannot directly convert written words into an integer.

---

### ✏️ Task: Type Practice

```python
# Create a variable for each type and print its value and type.
# Example: an int, float, str, and bool.
```
age = 21
price = 15.50
name = "John"
passed = True

print(age, type(age))
print(price, type(price))
print(name, type(name))
print(passed, type(passed))
### ✏️ Task: Arithmetic

```python
# Given: hours_worked = 37, hourly_rate = 15.50
# Print the total pay.
# Print the total pay rounded to 2 decimal places (hint: round()).
```
hours_worked = 37
hourly_rate = 15.50

total_pay = hours_worked * hourly_rate
print(total_pay)
print(round(total_pay, 2))
### ✏️ Task: Casting Round Trip

```python
# Given: user_input = "3.14159"
# Convert it to a float, then print it rounded to 2 decimal places.
```
user_input = "3.14159"
number = float(user_input)
print(round(number, 2))
### 🤖 Explain It

In your own words: why does `input()` always return a string, and why does that matter when you want to do math with what the user typed?
Python's input() function always returns a string because it treats everything the user enters as text. If we want to perform mathematical calculations, we must convert that string into an integer or float.
---

## 🔁 Section 2: Comparison Operators

4. What does the `!=` operator mean?

   `Answer:` ___The != operator means not equal to. It returns True if two values are different and False if they are equal.

5. What will the following code print?

```python
a = 5
b = 3
print(a < b or b < 10)
```

   `Answer:` ____True___________________

6. What does `0 <= score <= 100` check, and how would you write the same thing *without* chaining?  
   `Answer:` ________0 <= score <= 100 checks whether the score is between 0 and 100, including both 0 and 100._______________

---

### ✏️ Task: Comparison Practice

```python
# Given: temperature = 98.6
# Print True if it's within normal human body temperature range (97.0 to 99.0), else False.
# Try it both as a chained comparison and as two separate comparisons joined with "and".
temperature = 98.6

# Chained comparison
print(97.0 <= temperature <= 99.0)

# Separate comparisons
print(temperature >= 97.0 and temperature <= 99.0)
```

### 🤖 Explain It

In your own words: what's the difference between `=` and `==` in Python? Why does mixing them up cause errors (or worse, silently wrong code)?

**If you've written C++:** explain why `0 <= score <= 100` is safe to write in Python but dangerous to write in C++. What does the C++ version actually evaluate to, and how would you fix it?
The = operator is used to assign a value to a variable, while == is used to compare two values. Using = instead of == inside a normal Python conditional causes a syntax error. Using == when we intend to assign a value may leave the variable unchanged, causing incorrect results.
---

## 🔀 Section 3: Control Flow

7. Write a conditional that prints "Pass" if a grade is >= 70, and "Fail" otherwise.

```python
# Your code: grade = 85

if grade >= 70:
    print("Pass")
else:
    print("Fail")
```

8. What does `elif` allow you to do that separate `if` statements don't?  
   `Answer:` _____The elif statement allows us to check another condition only if the previous condition is False. It ensures that only one branch in an if-elif-else structure executes. Separate if statements can execute multiple branches if multiple conditions are True.__________________

9. What will this print?

```python
age = 16
has_ticket = False
print(age >= 13 and has_ticket)
```

   `Answer:` ______False_________________

---

### ✏️ Task: Multi-Branch Logic

```python
# Given: bmi = 22.5
# Print the BMI category:
# "Underweight" (< 18.5), "Normal" (18.5-24.9), "Overweight" (25-29.9), "Obese" (30+)
bmi = 22.5

if bmi < 18.5:
    print("Underweight")
elif bmi < 25:
    print("Normal")
elif bmi < 30:
    print("Overweight")
else:
    print("Obese")
```

### ✏️ Task: Multi-Line Branches

```python
# Given: cart_items = 3, member_since_days = 400
# In the if-branch (member_since_days >= 365): compute a "loyalty discount" of 15%,
#   print the discount amount, and print the final price.
# In the else-branch: print that there's no discount yet, and print the full price.
# Use item_price = 20.00 per item as the starting subtotal.
# Each branch should have at least 3 lines — this is the same shape as the
# "One Branch, Many Lines" example in the notebook.
cart_items = 3
member_since_days = 400
item_price = 20.00

subtotal = cart_items * item_price

if member_since_days >= 365:
    discount = subtotal * 0.15
    final_price = subtotal - discount
    print("Loyalty discount:", discount)
    print("Final price:", final_price)
else:
    discount = 0
    final_price = subtotal
    print("No discount yet")
    print("Full price:", final_price)
```

### ✏️ Task: Your Turn

Write a program that asks for the weather and prints:
- "Bring sunscreen" if it's sunny
- "Take an umbrella" if it's raining
- "Check the forecast" otherwise
weather = input("Enter the weather: ").lower()

if weather == "sunny":
    print("Bring sunscreen")
elif weather == "raining":
    print("Take an umbrella")
else:
    print("Check the forecast")

### 🤖 Explain It

In your own words: what's the difference between using `and` versus writing nested `if` statements to check two conditions? Do they always produce the same result?
The and operator combines two conditions into a single statement, and both conditions must be True for the code to execute. Nested if statements check one condition first and then check another condition inside it. They can produce the same result when both conditions are required, but nested statements allow additional instructions and separate else branches, so they do not always behave the same way.
Section 4: Going Further (Optional)
Task 1: Conditional Expression
temperature = 98.6comfort = "too hot" if temperature > 90 else "fine"print(comfort)
Output:
too hot
Task 2: Float Precision
print(0.1 + 0.1 + 0.1 == 0.3)
Output:
False
This happens because computers cannot represent certain decimal numbers exactly using binary floating-point numbers.

Close enough check:
import mathprint(math.isclose(0.1 + 0.1 + 0.1, 0.3))
Output:
True
You can also solve it without importing a library:
print(abs((0.1 + 0.1 + 0.1) - 0.3) < 0.000001)
Output:
True
Task 3: Match Statement
grade_letter = "B"match grade_letter:    case "A":        print("Excellent")    case "B" | "C":        print("Good")    case _:        print("Needs improvement")
Output:
Good
Note: match and case require Python 3.10 or newer.
Explain It: Python vs. C++
Python's match statement is similar to the C++ switch statement because both allow a program to choose between multiple cases based on a value. However, Python's match can directly compare strings and combine multiple alternatives using the | operator. A plain C++ switch does not directly support strings and requires separate case labels for multiple values. Python also does not require a break statement after each case.
Additional Practice: Floor Division and Modulus
Your submission checklist requires // and %, but the original coding tasks do not specifically require them. Therefore, add this extra code cell.
a = 17b = 5print("Addition:", a + b)print("Subtraction:", a - b)print("Multiplication:", a * b)print("Division:", a / b)print("Floor division:", a // b)print("Remainder:", a % b)
Output:
Addition: 22
Subtraction: 12
Multiplication: 85
Division: 3.4
Floor division: 3
Remainder: 2
Final revision cheat sheet
Operator	Meaning	Example	Result
=	Assignment	x = 5	Assigns 5
==	Equal to	5 == 5	True
!=	Not equal to	5 != 3	True
>	Greater than	5 > 3	True
<	Less than	5 < 3	False
>=	Greater than or equal	5 >= 5	True
<=	Less than or equal	3 <= 5	True
and	Both must be True	True and False	False
or	At least one is True	True or False	True
not	Reverses Boolean value	not True	False
//	Floor division	17 // 5	3
%	Remainder	17 % 5	2
**	Exponent	2 ** 3	8
Submit Checklist
Submission progress
0/6 completed
[Y ] I practiced creating and casting each scalar type.
[Y ] I used arithmetic operators, including // and %.
[Y ] I wrote conditionals using comparison and logical operators.
[Y ] I used a chained comparison at least once.
[Y ] I wrote at least one branch with multiple lines inside it.
[ Y] I completed the Explain It prompts in my own words.
All nine questions, ten coding tasks, optional challenges, and Explain It prompts are covered. Run the code cells in Jupyter Notebook and review the explanations in your own words before submitting.
---

## 🚀 Section 4: Going Further (Optional)

These pair with the "🔥 Challenge" sections in the notebooks — skip if you haven't gotten there yet.

### ✏️ Task: Conditional Expression

```python
# Rewrite this as a one-line conditional expression:
# if temperature > 90:
#     comfort = "too hot"
# else:
#     comfort = "fine"
temperature = 98.6

comfort = "too hot" if temperature > 90 else "fine"

print(comfort)
```

### ✏️ Task: Float Precision

```python
# Predict, then check: does 0.1 + 0.1 + 0.1 == 0.3 evaluate to True or False in Python?
# Write a "close enough" check instead of using == directly.
print(0.1 + 0.1 + 0.1 == 0.3)
```

### ✏️ Task: Match Statement

```python
# Given: grade_letter = 'B'
# Use match/case to print:
#   "Excellent" for 'A'
#   "Good" for 'B' or 'C'
#   "Needs improvement" for anything else (use the "_" wildcard case)
import math

print(math.isclose(0.1 + 0.1 + 0.1, 0.3))
```

### 🤖 Explain It

**If you've written C++:** how is Python's `match`/`case` similar to a C++ `switch`? What can `match` do (strings, multiple values per case with `|`) that a plain C++ `switch` can't?
Python's match statement is similar to the C++ switch statement because both allow a program to choose between multiple cases based on a value. However, Python's match can directly compare strings and combine multiple alternatives using the | operator. A plain C++ switch does not directly support strings and requires separate case labels for multiple values. Python also does not require a break statement after each case.
---

## 🧾 Submit Checklist

- [ Y] I practiced creating and casting each scalar type.
- [ Y] I used arithmetic operators, including `//` and `%`.
- [Y ] I wrote conditionals using comparison and logical operators.
- [ Y] I used a chained comparison at least once.
- [Y ] I wrote at least one branch with multiple lines inside it.
- [Y ] I completed the "Explain It" prompts in my own words.
