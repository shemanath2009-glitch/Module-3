# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program

import re

l1 = []

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print(l1)

## Output

<img width="1837" height="78" alt="image" src="https://github.com/user-attachments/assets/183ee2ae-9aef-4e50-8eed-b5c44e7db49e" />


## Result

"The Python program filtering a list to keep only the words that do not contain the letter 'e', using re.search() for the check, was executed successfully. From the list ['goal', 'new', 'user', 'sit', 'eat', 'dinner'], the output was ['goal', 'sit']."
