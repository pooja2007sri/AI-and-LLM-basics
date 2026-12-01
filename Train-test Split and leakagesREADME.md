# Train/Test Split and Leakage

## What I Did
In this task, I practiced preparing a dataset for machine learning in Python (`scikit-learn` and `pandas`) by cleaning data, encoding categories, scaling features, splitting into train/validation/test sets, and avoiding data leakage[span_1](start_span)[span_1](end_span).

### Sample Code
```python
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import OneHotEncoder, StandardScaler

df = pd.DataFrame({
    "city": ["Chennai", "Vellore", "Madurai", "Chennai", "Coimbatore", "Vellore"],
    "age": [21, 22, 20, 23, 22, 21],
    "study_hours": [3.5, 4.0, 2.5, 5.0, 3.0, 4.5],
    "passed": [1, 1, 0, 1, 0, 1],
})

# Remove duplicates and separate features (X) from target (y)
df = df.drop_duplicates().reset_index(drop=True)
X = df.drop(columns=["passed"])
y = df["passed"]

# Split BEFORE fitting encoders or scalers to prevent test leakage
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.33, random_state=42
)

preprocessor = ColumnTransformer(
    transformers=[
        ("cat", OneHotEncoder(handle_unknown="ignore"), ["city"]),
        ("num", StandardScaler(), ["age", "study_hours"]),
    ]
)

# Fit only on training data; transform test data
X_train_ready = preprocessor.fit_transform(X_train)
X_test_ready = preprocessor.transform(X_test)
print("Train shape:", X_train_ready.shape, "| Test shape:", X_test_ready.shape)
