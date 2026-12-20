# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

```
import numpy as np

n = int(input())
a = np.array([list(map(int, input().split())) for _ in range(n)])
c = np.array(list(map(int, input().split())))

a = np.delete(a, 1, axis=1)
a = np.insert(a, 1, c, axis=1)
print(a)
```
## Output
<img width="1300" height="1170" alt="code_output" src="https://github.com/user-attachments/assets/2b8bf496-d33b-46b4-a227-f02076b31e21" />



## Result
Thus, the NumPy program to delete the second column of a 2D array and insert a new column in its place was written and executed successfully, and the output was verified.
