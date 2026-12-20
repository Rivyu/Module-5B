# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
```
import pandas as pd

data = {
    'Name': ['Arun', 'Bala', 'Charan', 'David'],
    'Age': [20, 21, 22, 23],
    'Marks': [85, 90, 78, 95]
}

df = pd.DataFrame(data, index=['A', 'B', 'C', 'D'])

print("DataFrame:")
print(df)
```
## Output
```
DataFrame:
     Name  Age  Marks
A    Arun   20     85
B    Bala   21     90
C  Charan   22     78
D   David   23     95
```
## Result
The Python program to create and display a DataFrame using the Pandas library from a dictionary with specific row index labels was executed successfully.
