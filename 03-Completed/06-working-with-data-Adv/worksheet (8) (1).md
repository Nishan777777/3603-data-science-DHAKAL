# Worksheet 03 - Strings and Text
**Name: Nishan Dhakal**

## Section 1: String Basics
**1.** Single and double quotes both create strings. The opening and closing quotes must match.

**2.** The output is `sci` because the ending index is excluded.

```python
word = 'science'
print(word[0:3])
```

**Output:**
```text
sci
```

**3.** Use a backslash to escape the apostrophe.

```python
message = 'She said "don\'t stop"'
print(message)
```

**Output:**
```text
She said "don't stop"
```

### Slicing Practice

```python
course = "Programming for Data Science"
print(course[16:20])
print(course[::-1])
```

**Output:**
```text
Data
ecneicS ataD rof gnimmargorP
```

### Multi-Line String

```python
bio = """My name is Nishan Dhakal.
I am a college student.
I am learning Python and data analysis."""
print(bio)
```

**Output:**
```text
My name is Nishan Dhakal.
I am a college student.
I am learning Python and data analysis.
```

### Explain It
Strings are immutable, so individual characters cannot be changed in place. To modify a string, I need to create a new string using slicing, concatenation, or string methods and assign the result to a variable.

## Section 2: String Methods
**4.** `.strip()` removes whitespace from both ends, while `.replace(' ', '')` removes every regular space, including spaces between words.

**5.** The output is `Ada Lovelace`.

```python
name = "  ADA lovelace  "
print(name.strip().title())
```

**Output:**
```text
Ada Lovelace
```

**6.** The result is `['red', 'green', 'blue']`, and its type is `list`.

```python
words = "red,green,blue".split(',')
print(words)
print(type(words))
```

**Output:**
```text
['red', 'green', 'blue']
<class 'list'>
```

### Clean and Validate

```python
raw_input = "  YES  "
clean_input = raw_input.strip().lower()
print(clean_input == "yes")
```

**Output:**
```text
True
```

### Build a Sentence

```python
words = ['data', 'science', 'is', 'fun']
sentence = " ".join(words)
print(sentence)
sentence = sentence.replace("fun", "powerful")
print(sentence)
```

**Output:**
```text
data science is fun
data science is powerful
```

### Explain It
The `.upper()` method returns a string without changing the original. The `.append()` method changes an existing list directly. Strings are immutable, but lists are mutable.

## Section 3: Formatted Strings
**7.** `:.2f` displays a number rounded to exactly two decimal places.

**8.** The output is `You bought 5 eraser(s)`.

```python
item = "eraser"
qty = 5
print(f"You bought {qty} {item}(s)")
```

**Output:**
```text
You bought 5 eraser(s)
```

**9.** F-strings make code easier to read because variables and expressions can be inserted directly without manually converting numbers to strings.

### Formatted Receipt

```python
item = "Backpack"
price = 45.999
qty = 2
total = price * qty
print(f"{qty}x {item} @ ${price:.2f} = ${total:.2f}")
```

**Output:**
```text
2x Backpack @ $46.00 = $92.00
```

### Aligned Table

```python
names = ["Ana", "Bartholomew", "Cy"]
for name in names:
    print(f"{name:>15}")
```

**Output:**
```text
            Ana
    Bartholomew
             Cy
```

### Explain It
When price is 19.999999, `f'{price}'` displays 19.999999, while `f'{price:.2f}'` displays 20.00. This matters for receipts and financial reports where two decimal places are expected. Formatting does not change the original number.

## Section 4: Going Further (Optional)
### Raw String

```python
path = r"C:\Users\you\Desktop\notes.txt"
print(path)
# A regular string may interpret backslashes as escape sequences.
# A raw string preserves the backslashes in this path.
```

**Output:**
```text
C:\Users\you\Desktop\notes.txt
```

### Debug Format Spec

```python
width = 10
height = 4
print(f"{width=}, {width * height=}")
```

**Output:**
```text
width=10, width * height=40
```
