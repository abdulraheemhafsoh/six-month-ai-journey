# Day 2 – Data Visualization and Exploratory Data Analysis

**Learning Track:** WorldQuant University – Applied Data Science  
**Month:** 01  
**Topic:** Visualizing Housing Data  
**Dataset:** Mexico Real Estate Dataset

## 1. Introduction

Day 2 focused on understanding data visualization and its importance in Exploratory Data Analysis (EDA).

I learned that summary statistics alone cannot tell the complete story of a dataset. For example, knowing the mean property price does not reveal the distribution, outliers, or how property prices relate to property size and location.

The lesson explored how visualizations help uncover patterns, understand distributions, identify outliers, and investigate relationships between variables.

The main research question was:

*Are property prices in Mexico more influenced by property size or by location?*

## 2. Concepts Learned

### A. Matplotlib and Its Interfaces

I learned about Matplotlib, a Python library used for creating static data visualizations.

Two interfaces were introduced:

- **Implicit (Pyplot) Interface:** Uses functions such as `plt.plot()` and `plt.title()`.
- **Explicit (Object-Oriented) Interface:** Uses Figure and Axes objects.

The lesson emphasized using the object-oriented approach for professional plotting.

Basic structure:

```python
fig, ax = plt.subplots()

ax.hist(df["price_usd"])

ax.set_title("Distribution of Property Prices")
ax.set_xlabel("Price (USD)")
ax.set_ylabel("Frequency")

plt.show()
```

I also learned:
- `Figure` represents the entire canvas.
- `Axes` represents the actual plotting area.
- `figsize` controls figure dimensions.
- `plt.tight_layout()` prevents labels from being cut off.

### B. Univariate Analysis and Histograms

Univariate analysis involves studying one variable at a time.

I learned how histograms help identify:

- Central tendency.
- Spread of data.
- Skewness.
- Modality.
- Potential outliers.

An important concept was right-skewed (positively skewed) distributions.

In the housing dataset:
- Property prices were right-skewed.
- Property sizes were also right-skewed.
- A small number of expensive or unusually large properties pulled the mean above the median.

**Key lesson:** When working with skewed data, the median is often a better representation of a typical observation than the mean.

I also learned that histogram bin selection affects how much detail is visible.

### C. Boxplots

Boxplots were introduced as a way to understand distributions and compare numerical values across categories.

I learned the five-number summary:

1. Minimum
2. First Quartile (Q1)
3. Median (Q2)
4. Third Quartile (Q3)
5. Maximum

Boxplots also help identify potential outliers.

I explored comparing property prices across property types and states.

An important observation was that apartments and houses could have similar total prices while having different values per square metre.

### D. Bivariate Analysis and Scatterplots

Bivariate analysis involves studying the relationship between two variables.

I learned how scatterplots help visualize relationships between numerical variables.

For the housing dataset, I examined:

- Property area (`area_m2`)
- Property price (`price_usd`)

The scatterplot showed a positive relationship: as property size increases, property price generally tends to increase.

However, the points were widely scattered, showing that property size alone cannot completely explain property prices.

### E. Outlier Removal Using Quantiles

I learned how extreme values can compress scatterplots and make relationships difficult to interpret.

The lesson introduced quantile-based outlier removal.

Instead of using fixed price thresholds, the approach uses the distribution of the data itself.

The exercise removed:
- The bottom 5% of observations.
- The top 10% of observations.

The filtering was applied to both the area and price variables.

Results:
- Original dataset: 1,736 rows.
- Cleaned dataset: 1,365 rows.
- Removed: 371 rows.

I also learned why it is important to retain and inspect both raw and cleaned visualizations rather than silently discarding outliers.

### F. Regression Trendlines with Seaborn

I was introduced to Seaborn, a statistical visualization library built on top of Matplotlib.

I learned how to use:

```python
sns.regplot()
```

This function creates a scatterplot with a regression trendline.

Important concepts included:

- Regression line: Shows the general direction of the relationship.
- Slope: Describes the average change in price associated with an additional square metre.
- Confidence band: Shows uncertainty around the estimated regression line.
- Heteroscedasticity: Occurs when the spread of the outcome variable changes across different values of the predictor.

I learned that a wider confidence band indicates greater uncertainty in the estimated relationship.

### G. Grouped Analysis with Pandas

I explored the `.groupby()` method and its split-apply-combine approach.

The three stages are:

1. Split: Divide the dataset into groups.
2. Apply: Perform a calculation on each group.
3. Combine: Bring the results together.

Example:

```python
mean_price_by_state = (
    df.groupby("state")["price_usd"]
    .mean()
    .sort_values(ascending=False)
)
```

I also learned how to use Pandas plotting methods with Matplotlib axes.

### H. Small Multiples

Small multiples are grids of similar plots used to compare relationships across different categories.

I explored comparing property size and price across three Mexican states:

- Estado de México
- Yucatán
- Distrito Federal

The visualizations showed that the relationship between property size and price was not the same across all three locations.

This demonstrated that location affects not only property prices but also how strongly property size explains those prices.

## 3. Tools and Libraries

The lesson involved the following Python tools:

- Pandas – Data manipulation and grouping.
- Matplotlib – Data visualization.
- Seaborn – Statistical visualization.
- Jupyter Notebook – Practical coding and analysis.

## 4. Major Lessons and Takeaways

Some of my most important takeaways from Day 2 were:

1. Summary statistics alone are not enough to understand a dataset.
2. Visualization should come before formal correlation analysis.
3. The median is more reliable than the mean when comparing highly skewed distributions.
4. Outliers can distort visualizations and statistical relationships.
5. Regression trendlines help reveal the direction of relationships.
6. Confidence bands communicate uncertainty.
7. Grouped analysis helps reveal differences between categories.
8. Small multiples can expose patterns that are hidden when the entire dataset is analyzed together.

I also learned that visualizations suggest patterns, but formal statistical analysis is needed to measure relationships and determine their significance.

## 5. What's Next?

The next lesson will focus on **Correlation Analysis**, where I will explore Pearson correlation coefficients, correlation heatmaps, and Simpson's Paradox.

The goal is to move from visually identifying relationships to measuring and interpreting them statistically.

---

**Day 2 Status:** Data Visualization – Completed  
**Learning Approach:** Theory, Code Exercises, and Data Interpretation
