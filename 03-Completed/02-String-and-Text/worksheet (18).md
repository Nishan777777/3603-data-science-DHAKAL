# 📝 Worksheet: 03 - Strings and Text

Use this worksheet to reinforce your understanding of strings — creating them, slicing them, cleaning them up, and formatting them. Each section ends with an **🤖 Explain It** prompt — write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🧠 Section 1: String Basics

1. Why doesn't Python care whether you use `'...'` or `"..."`?  
   `Answer:` _________Python treats single quotes and double quotes the same way because both are used to create strings. They produce the same result as long as the opening and closing quotes match.______________

2. What's the output of this code?

```python
word = 'science'
print(word[0:3])
```

   `Answer:` ________sci_______________

3. Rewrite this string so it could be written with single quotes on the outside instead of double:

```python
message = "She said \"don't stop\""
```

   `Answer:` ___________message = 'She said "don\'t stop"'
print(message)____________

---

### ✏️ Task: Slicing Practice

```python
# Given: course = "Programming for Data Science"
# Print just the word "Data" using slicing.
# Print the string reversed.
course = "Programming for Data Science"

print(course[16:20])
print(course[::-1])
```

### ✏️ Task: Multi-Line String

```python
# Write a triple-quoted string containing a 3-line "About Me" bio.
# Print it.
bio = """My name is Nishan.
I am a college student.
I enjoy learning Python and data analysis."""

print(bio)
```

### 🤖 Explain It

In your own words: why are strings immutable, and what do you actually have to do if you want a "modified" version of a string?
Strings are immutable because Python does not allow us to change individual characters after a string is created. If we want to modify a string, we must create a new string using slicing, concatenation, or string methods and assign it to a variable.
---

## 🔁 Section 2: String Methods

4. What's the difference between `.strip()` and `.replace(' ', '')`?  
   `Answer:` ____The .strip() method removes whitespace from the beginning and end of a string, while .replace(' ', '') removes all regular spaces from the string, including spaces between words.___________________

5. What will this print?

```python
name = "  ADA lovelace  "
print(name.strip().title())
```

   `Answer:` _________Ada Lovelace______________

6. If `words = "red,green,blue".split(',')`, what is `words`, and what type is it?  
   `Answer:` _______the variable words contains a list of three strings, and its data type is list.________________

---

### ✏️ Task: Clean and Validate

```python
# Given: raw_input = "  YES  "
# Clean it up (strip + lowercase) and check if it equals "yes".
# Print True or False.
True
```

### ✏️ Task: Build a Sentence

```python
# Given: words = ['data', 'science', 'is', 'fun']
# Use .join() to turn this into the sentence "data science is fun".
# Then use .replace() to change "fun" to "powerful" in the result.
words = ['data', 'science', 'is', 'fun']

sentence = " ".join(words)
print(sentence)

sentence = sentence.replace("fun", "powerful")
print(sentence)
```

### 🤖 Explain It

In your own words: what's the difference between a method like `.upper()` that returns a new string, versus a list method like `.append()` that changes the list in place? Why do strings only work the first way?
The .upper() method returns a new string without changing the original string. However, the .append() method adds an element directly to an existing list. Strings are immutable, while lists are mutable. Therefore, string methods must create new strings instead of modifying the original ones.

---

## 🎯 Section 3: Formatted Strings

7. What does the format spec `:.2f` do?  
   `Answer:` _________The format specifier :.2f displays a number with exactly two decimal places and rounds it when necessary.______________

8. What will this print?

```python
item = "eraser"
qty = 5
print(f"You bought {qty} {item}(s)")
```

   `Answer:` ___________You bought 5 eraser(s)____________

9. Why might you use an f-string instead of `+` to build a string out of variables?  
   `Answer:` _______F-strings make code easier to read and write because they allow variables and expressions to be placed directly inside a string. Unlike string concatenation using +, f-strings do not require us to manually convert numbers into strings.________________

---

### ✏️ Task: Formatted Receipt

```python
# Given: item = "Backpack", price = 45.999, qty = 2
# Print a line like: "2x Backpack @ $46.00 = $92.00"
# (Notice price needs rounding — that's what :.2f is for.)
item = "Backpack"
price = 45.999
qty = 2

total = price * qty

print(f"{qty}x {item} @ ${price:.2f} = ${total:.2f}")
```

### ✏️ Task: Aligned Table

```python
# Given: names = ["Ana", "Bartholomew", "Cy"]
# Print each name right-aligned in a 15-character field, one per line,
# so they all line up on the right edge.
names = ["Ana", "Bartholomew", "Cy"]

for name in names:
    print(f"{name:>15}")
```

### 🤖 Explain It

In your own words: what's the practical difference between `f'{price}'` and `f'{price:.2f}'` when `price = 19.999999`? When would the difference actually matter in real code?
When price = 19.999999, f'{price}' displays the number as 19.999999, while f'{price:.2f}' displays it as 20.00. This difference matters when displaying prices, financial reports, receipts, or other values that require a specific number of decimal places.
---

## 🚀 Section 4: Going Further (Optional)

These pair with the "🔥 Challenge" sections in the notebooks — skip if you haven't gotten there yet.

### ✏️ Task: Raw String

```python
# Write the Windows path C:\Users\you\Desktop\notes.txt as a raw string.
# Print it, and explain in a comment why the plain (non-raw) version would be risky.
path = r"C:\Users\you\Desktop\notes.txt"

print(path)

# A regular string is risky because Python may interpret
# backslashes as escape sequences, such as \n or \U.
# A raw string treats these backslashes as literal characters.
```

### ✏️ Task: Debug Format Spec

```python
# Given: width = 10, height = 4
# Use the f'{expr=}' debug spec to print both "width" and "width * height"
# with their values, without writing separate print() calls for each.
```
width=10, width * height=40
---

## 🧾 Submit Checklist

- [ Y] I created strings with single quotes, double quotes, and triple quotes.
- [Y ] I indexed and sliced a string.
- [ Y] I used at least three different string methods (`.strip()`, `.split()`, `.join()`, `.replace()`, etc.).
- [Y ] I built an f-string with more than one embedded expression.
- [ Y] I used a format spec to control decimal places or alignment.
- [Y ] I completed the "Explain It" prompts in my own words.
