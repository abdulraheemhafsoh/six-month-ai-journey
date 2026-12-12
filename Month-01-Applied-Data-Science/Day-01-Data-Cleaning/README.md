# Day 1: Data Cleaning and Preparation with Pandas

## 1. Learning objectives
By the end of this lesson, I should be able to:
- Explain the concept of tidy data.
- Inspect a dataset using Pandas.
- Identify and handle missing values.
- Clean columns and convert data types.
- Combine multiple DataFrames.
- Generate descriptive statistics using `.describe()`.

## 2. What is tidy data?
Tidy data is a way of organising data that makes it easier to analyse.

The three rules of tidy data are:
1. Each variable should have its own column.
2. Each observation should have its own row.
3. Each value should occupy one cell.

## 3. Understanding a DataFrame
A DataFrame is a two-dimensional tabular structure in Pandas, consisting of rows and columns.

A Series is a one-dimensional labelled array, such as a single column in a DataFrame.

## 4. The five-method inspection ritual

| Code | Purpose |
|---|---|
| `df.head()` | Displays the first five rows |
| `df.shape` | Returns the number of rows and columns |
| `df.info()` | Shows column information and non-null counts |
| `df.dtypes` | Shows the data type of each column |
| `df.isnull().sum()` | Counts missing values in each column |

**Attributes vs Methods**

- Attributes provide information about an object and usually do not require parentheses.
- Methods perform operations and usually require parentheses.

Examples:
- Attributes: `.shape`, `.dtypes`
- Methods: `.head()`, `.info()`, `.isnull()`, `.sum()`

## 5. Reading a CSV file

```python
import pandas as pd

df = pd.read_csv("file_path.csv")
```

`pd.read_csv()` loads a CSV file into a Pandas DataFrame.

## 6. Handling missing values

```python
df.dropna()
```

`dropna()` removes rows containing missing values by default.

## 7. Cleaning data and changing data types

Example:

```python
df["price_usd"] = (
    df["price_usd"]
    .str.replace("$", "", regex=False)
    .str.replace(",", "", regex=False)
    .astype(float)
)
```

This removes currency symbols and commas, then converts the column into a numerical data type.

## 8. Creating and transforming columns

- `.assign()` creates new columns or modifies existing ones.
- `lambda x` refers to the DataFrame being passed through the operation.
- `.div(19)` divides values by 19.

## 9. Splitting columns

The `.str.split()` method separates text using a specified separator.

For example:
- Split `lat-lon` using a comma.
- Split `place_with_parent_names` using `|`.

The resulting parts can be used to create separate columns.

## 10. Combining DataFrames

```python
pd.concat([df1, df2, df3], ignore_index=True)
```

`pd.concat()` combines DataFrames.

`ignore_index=True` creates a new continuous index for the combined DataFrame.

## 11. Saving a cleaned dataset

```python
df.to_csv("cleaned_data.csv", index=False)
```

`index=False` prevents Pandas from saving the DataFrame index as an extra column.

## 12. Descriptive statistics

```python
df.describe()
```

This provides numerical summaries:

- Count: number of non-missing values.
- Mean: average.
- Std: standard deviation.
- Min: minimum value.
- 25%: first quartile.
- 50%: median.
- 75%: third quartile.
- Max: maximum value.

**Mean and median:** Comparing them can help identify possible skewness. When the mean is greater than the median, the distribution may be right-skewed.

## 13. Limitations of `.describe()`

It does not tell us:
- The full shape of a distribution.
- Where individual outliers are located.
- Relationships between variables.
- Geographic patterns in the data.

## 14. My key takeaways


## 15. Questions and concepts I need to revisit
