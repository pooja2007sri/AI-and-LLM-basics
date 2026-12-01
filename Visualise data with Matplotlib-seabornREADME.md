# Visualise Data with Matplotlib and Seaborn

## What I Did
In this task, I practiced using Python along with NumPy, pandas, Matplotlib, and Seaborn to prepare data, create charts, and organize a clean project setup.

### Sample Code
```python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import seaborn as sns

sns.set_theme(style="whitegrid")

months = ["Jan", "Feb", "Mar", "Apr"]
sales = np.array([120, 150, 140, 190])
targets = [round(x * 1.1, 1) for x in sales]

df = pd.DataFrame({
    "Month": months,
    "Sales": sales,
    "Target": targets,
})

plt.figure(figsize=(8, 4))
sns.barplot(data=df, x="Month", y="Sales")
plt.title("Monthly Sales Overview")
plt.tight_layout()
plt.savefig("monthly_sales.png", dpi=150)
