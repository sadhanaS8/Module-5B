# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
```
import pandas as pd

student_data1 = pd.DataFrame({
    'id': ['S1', 'S2'],
    'name': ['Ravi', 'Kumar'],
    'marks': [85, 90]
})

student_data2 = pd.DataFrame({
    'id': ['S3', 'S4'],
    'name': ['Priya', 'Divya'],
    'marks': [78, 92]
})

new = pd.concat([student_data1, student_data2], axis=0)
print(new)
```

## Output

<img width="732" height="780" alt="Screenshot 2026-12-20 192513" src="https://github.com/user-attachments/assets/d4cf9a2f-7274-43fc-9174-15b85678cb57" />


## Result
Thus, the Pandas program to join two DataFrames along rows and assign the data to a new DataFrame was written and executed successfully, and the output was verified.
