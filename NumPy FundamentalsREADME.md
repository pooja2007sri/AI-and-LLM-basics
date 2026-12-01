# NumPy Fundamentals

## What I Did
In this task, I wrote a Python script (`numpy_fundamentals.py`) to practice core NumPy operations on 1D and 2D arrays:
- **Indexing and slicing:** Accessed elements with `arr[0]`, `arr[-1]`, slices like `arr[1:4]`, and 2D coordinates like `matrix[row, col]`.
- **Vectorised maths:** Performed element-wise operations (`arr * 2`, `arr + arr2`) across entire arrays without writing loops.
- **Aggregations with axes:** Computed `sum`, `mean`, `min`, `max`, and `std`, using `axis=0` (down rows / column-wise) and `axis=1` (across columns / row-wise).
- **Broadcasting & boolean masks:** Combined arrays of compatible shapes without loops and filtered elements using `True`/`False` masks.

## What I Learned
- **Vectorisation and broadcasting are faster and cleaner:** Operating on whole arrays or broadcasting compatible shapes avoids slow, verbose Python loops.
- **Axis direction matters in 2D arrays:** `axis=0` aggregates along the first axis (collapsing rows into column results), while `axis=1` aggregates along the second axis (collapsing columns into row results).
- **Boolean masks make filtering intuitive:** Creating a condition like `arr >= 30` produces a boolean array that directly selects matching values.
