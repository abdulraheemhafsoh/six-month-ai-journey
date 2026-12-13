# Day 3: Correlation and Variable Relationships

## Overview

Day 3 focused on understanding relationships between numerical variables using correlation analysis. I learned how to quantify relationships that were previously identified through visualizations and how to investigate whether those relationships remain consistent across different groups.

The practical analysis used a Mexico real estate dataset to investigate the relationship between property size and property price.

## 1. Pearson Correlation Coefficient

The Pearson correlation coefficient (r) measures the strength and direction of a linear relationship between two numerical variables.

Its value ranges from **-1 to +1**:

| Correlation (r) | Interpretation |
|---|---|
| +1.0 | Perfect positive correlation |
| 0.7 to 1.0 | Strong positive correlation |
| 0.4 to 0.7 | Moderate positive correlation |
| 0.1 to 0.4 | Weak positive correlation |
| -0.1 to 0.1 | No meaningful linear relationship |
| -0.4 to -0.1 | Weak negative correlation |
| -1.0 | Perfect negative correlation |

### Important concepts
- Positive correlation: Both variables tend to increase together.
- Negative correlation: As one variable increases, the other tends to decrease.
- Correlation does not imply causation.
- Pearson correlation measures linear relationships and can be affected by outliers and small sample sizes.

### Python implementation

```python
corr_price_area = data["area_m2"].corr(data["price_usd"])

print(corr_price_area)
```

**Finding:** The national correlation between property area and price was approximately **0.5855**, indicating a moderate positive relationship.

The squared correlation (r²) was approximately 0.35, meaning that area alone accounts for about 35% of the variation in price in a simple linear relationship.

## 2. Correlation Matrix and Heatmaps

A correlation matrix displays the correlation coefficients between all pairs of numerical variables in a dataset.

I learned to use:
- `DataFrame.corr()` to calculate pairwise correlations.
- `seaborn.heatmap()` to visualize correlation matrices.
- `annot=True` to display correlation values.
- `cmap="coolwarm"` to distinguish positive and negative correlations.

### Python implementation

```python
corr_matrix = data[["lat", "lon", "area_m2", "price_usd"]].corr()

fig, ax = plt.subplots()

sns.heatmap(
    corr_matrix,
    annot=True,
    cmap="coolwarm",
    ax=ax
)

ax.set_title("Correlation Matrix of Real Estate Data")
plt.show()
```

**Key findings:**
- Property area had the strongest positive correlation with price among the numerical variables.
- Latitude and longitude had relatively weak correlations with property price.
- Latitude and longitude had a negative correlation of approximately -0.48, which was attributed to Mexico's geographical shape.

## 3. Segmented Correlation Analysis

I learned that calculating correlation across an entire dataset can hide important differences between groups.

Using `groupby()` and `.corr()`, I calculated the relationship between property area and price for individual states.

### Python techniques learned

- `groupby()` – divides data into groups.
- `.corr()` – calculates correlation matrices.
- `.iloc[:, 1]` – selects a column by its integer position.
- `.xs()` – extracts values from a particular level of a MultiIndex.
- `.sort_values(ascending=False)` – ranks correlation values from highest to lowest.

### Python implementation

```python
correlations_by_state = (
    data
    .groupby("state")
    [["area_m2", "price_usd"]]
    .corr()
    .iloc[:, 1]
    .xs("area_m2", level=1)
    .sort_values(ascending=False)
)
```

**Key findings:**

The relationship between property area and price varied considerably across states.

Some states showed strong positive correlations, while others had weak or negative correlations.

This demonstrated why aggregate statistics should not always be used to describe individual groups.

### Simpson's Paradox

Simpson's Paradox occurs when a relationship observed in aggregated data differs from the relationships observed within individual subgroups.

An important lesson from this analysis is to examine both national and group-level statistics before drawing conclusions.

I also learned that subgroup sample sizes matter. Very high or low correlations from groups with few observations may be misleading.

## 4. Correlation by Property Type

I extended the grouped correlation analysis to compare houses and apartments.

**Results:**

| Property Type | Correlation |
|---|---:|
| Apartments | 0.5190 |
| Houses | 0.7193 |

**Interpretation:**

- Houses showed a stronger positive relationship between area and price.
- Apartments showed a moderate positive relationship.
- Property size may compete with other factors such as location, building amenities and floor level when determining apartment prices.

## 5. Feature Engineering: Price per Square Meter

Feature engineering involves creating new variables from existing data to capture useful information and improve analysis.

I created a new feature called `price_per_m2` to measure the price of a property per square meter.

### Python implementation

```python
df = (
    data
    .assign(
        price_per_m2=lambda x: x["price_usd"] / x["area_m2"]
    )
)
```

This feature makes it easier to compare properties of different sizes.

A property with a higher total price is not necessarily more expensive per square meter.

### Visualizing the relationship

I used a scatter plot to investigate the relationship between property area and price per square meter.

```python
fig, ax = plt.subplots()

ax.scatter(
    x=df["area_m2"],
    y=df["price_per_m2"]
)

ax.set_title("Are Larger Properties Cheaper Per Unit?")
ax.set_xlabel("Area [sq meters]")
ax.set_ylabel("Price per m² [USD/m²]")

plt.show()
```

**Finding:** The scatter plot showed a downward curved pattern, suggesting that larger properties generally have a lower price per square meter.

This introduced the concept of diminishing returns and demonstrated that Pearson correlation may not fully capture non-linear relationships.

## Key Lessons Learned

1. Correlation helps quantify the strength and direction of relationships between numerical variables.
2. Pearson correlation measures linear relationships, not all possible relationships.
3. Correlation does not establish causation.
4. Correlation matrices provide a systematic way to examine relationships between multiple numerical variables.
5. Heatmaps make correlation matrices easier to interpret.
6. Grouped analysis reveals differences that national averages may conceal.
7. Simpson's Paradox highlights the importance of examining subgroup relationships.
8. Feature engineering helps create more meaningful variables for analysis.
9. Sample size should always be considered when interpreting correlation values.

## Python Libraries Used

- Pandas
- Matplotlib
- Seaborn

## Personal Reflection

Day 3 helped me understand that identifying a relationship through visualization is only the beginning of data analysis. I learned how to quantify relationships using Pearson correlation, examine multiple variables through correlation matrices, and investigate differences across groups.

One important takeaway was that an overall statistical result may not accurately represent what happens within individual groups. I also learned how feature engineering can reveal patterns that are not immediately obvious from the original variables.

**My biggest takeaway:** Good data analysis goes beyond calculating numbers. It requires understanding what those numbers represent, their limitations, and the context behind the data.
