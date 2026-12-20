# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program

```
import numpy as np

# Example 2D array (3 rows x 3 columns)
arr = np.array([
    [34, 12, 55],
    [8,  91, 23],
    [45, 19, 10]
])

# Sort each column independently in ascending order
sorted_arr = np.sort(arr, axis=0)

print("Original 2D Array:")
print(arr)

print("\nColumn-wise Sorted 2D Array (axis=0):")
print(sorted_arr)
```

## Output
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/d45856c5-d1b3-46d7-8ed0-ca61fc15f409" />


## Result
Thus, the NumPy program to sort the elements in each column of a 2D array in ascending order was written and executed successfully, and the output was verified.
