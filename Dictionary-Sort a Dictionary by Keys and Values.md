# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪 Program

```python
d = {'c': 'Apple', 'a': 'Mango', 'b': 'Banana'}

a = dict(sorted(d.items()))
b = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original Dictionary:", d)
print("Sorted by Keys:", a)
print("Sorted by Values:", b)
```

## Sample Output

```
Original Dictionary: {'c': 'Apple', 'a': 'Mango', 'b': 'Banana'}
Sorted by Keys: {'a': 'Mango', 'b': 'Banana', 'c': 'Apple'}
Sorted by Values: {'c': 'Apple', 'b': 'Banana', 'a': 'Mango'}
```

## Result

Thus, the Python program to sort a dictionary alphabetically by keys and values was executed successfully.
