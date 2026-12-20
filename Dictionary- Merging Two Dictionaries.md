## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
Name: Bavana G

Reg no:26018123
```py
dict1 = {'a': 1, 'b': 2}
dict2 = {'b': 3, 'c': 4}


def merge():
    return {**dict1, **dict2}


merged_dict = merge()
print("Merged dictionary:", merged_dict)
```
## Output
<img width="952" height="65" alt="image" src="https://github.com/user-attachments/assets/9c9dc013-eb63-4fbc-8894-d876607a8ff0" />


## Result
Successfully wrote a Python program that merges **two dictionaries** and combines their key-value pairs.
