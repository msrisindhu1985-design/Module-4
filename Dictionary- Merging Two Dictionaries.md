## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program
```
# Define two dictionaries
dict1 = {'a': 10, 'b': 20}
dict2 = {'b': 30, 'c': 40}

# Function to merge two dictionaries using the ** unpacking operator
def merge(d1, d2):
    merged_dict = {**d1, **d2}
    return merged_dict

# Call the merge() function and print the result
dict3 = merge(dict1, dict2)
print("Merged Dictionary:", dict3)

```
## Output
Merged Dictionary: {'a': 10, 'b': 30, 'c': 40}

## Result
Thus, the Python program to merge two dictionaries using the ** unpacking operator inside a merge() function has been executed successfully, and the output was verified.

