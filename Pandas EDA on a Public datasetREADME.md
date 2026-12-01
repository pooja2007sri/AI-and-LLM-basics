#  Pandas EDA on a Public Dataset

## What I Did
In this task, I performed Exploratory Data Analysis (EDA) on a sample sales dataset using **Python** and **Pandas** to inspect, clean, and summarize tabular data.

### Key Steps & Code
```python
import io
import pandas as pd

data = """order_id,region,category,units_sold,unit_price,rating
1001,South,Electronics,2,450.0,4.5
1002,North,Home,5,30.0,4.2
1003,South,Home,3,45.0,
1004,West,Electronics,1,1200.0,4.8
1005,East,Books,10,15.0,4.1
"""

df = pd.read_csv(io.StringIO(data))

# 1. Inspect structure and missing values
print(df.shape)
print(df.isna().sum())

# 2. Clean missing values and create a derived revenue column
df["rating"] = df["rating"].fillna(df["rating"].median())
df["revenue"] = df["units_sold"] * df["unit_price"]

# 3. Summary stats and category-wise grouping
print(df.describe().round(2))
print(df.groupby("category")["revenue"].sum())
