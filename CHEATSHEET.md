# Pandas Cheatsheet

## Quick Reference for Common Operations

---

## Creating DataFrames

```python
import pandas as pd
import numpy as np

# From dictionary
df = pd.DataFrame({'A': [1, 2], 'B': [3, 4]})

# From list of lists
df = pd.DataFrame([[1, 2], [3, 4]], columns=['A', 'B'])

# From CSV
df = pd.read_csv('file.csv')

# From Excel
df = pd.read_excel('file.xlsx', sheet_name='Sheet1')
```

---

## Viewing Data

```python
df.head(n)          # First n rows
df.tail(n)          # Last n rows
df.shape            # (rows, columns)
df.columns          # Column names
df.dtypes           # Data types
df.info()           # Summary info
df.describe()       # Statistics
```

---

## Selection

```python
# Column selection
df['A']             # Single column (Series)
df[['A', 'B']]      # Multiple columns (DataFrame)

# Row selection by label
df.loc[0]           # Single row
df.loc[0:5]         # Slice of rows
df.loc[0:5, 'A':'C'] # Rows and columns

# Row selection by position
df.iloc[0]          # First row
df.iloc[0:5]        # First 5 rows
df.iloc[0:5, 0:3]   # Rows and columns

# Single value
df.at[0, 'A']       # By label (fast)
df.iat[0, 0]        # By position (fast)
```

---

## Filtering

```python
# Boolean conditions
df[df['A'] > 5]
df[(df['A'] > 5) & (df['B'] < 10)]
df[(df['A'] > 5) | (df['B'] < 10)]

# Query method
df.query('A > 5 and B < 10')

# isin
df[df['A'].isin([1, 2, 3])]

# between
df[df['A'].between(5, 10)]
```

---

## Adding/Removing Columns

```python
# Add column
df['C'] = df['A'] + df['B']
df.assign(D=lambda x: x['A'] * 2)

# Remove column
df.drop('A', axis=1)
df.drop(['A', 'B'], axis=1)
del df['A']
df.pop('A')
```

---

## Handling Missing Data

```python
# Check for missing
df.isna()
df.isna().sum()

# Drop missing
df.dropna()
df.dropna(subset=['A', 'B'])

# Fill missing
df.fillna(0)
df.fillna({'A': 0, 'B': 1})
df.fillna(method='ffill')
df.fillna(method='bfill')
df['A'].interpolate()
```

---

## Sorting

```python
# Sort by values
df.sort_values('A')
df.sort_values('A', ascending=False)
df.sort_values(['A', 'B'], ascending=[True, False])

# Sort by index
df.sort_index()
```

---

## GroupBy

```python
# Basic groupby
df.groupby('A')['B'].sum()
df.groupby('A')['B'].mean()
df.groupby(['A', 'B'])['C'].sum()

# Multiple aggregations
df.groupby('A').agg({'B': 'sum', 'C': 'mean'})
df.groupby('A').agg(['sum', 'mean', 'count'])

# Transform (keeps original shape)
df.groupby('A')['B'].transform('sum')
```

---

## Merging and Joining

```python
# Merge (SQL-like join)
pd.merge(df1, df2, on='key')
pd.merge(df1, df2, on='key', how='left')
pd.merge(df1, df2, left_on='a', right_on='b')

# Concatenate
pd.concat([df1, df2])                    # Vertical
pd.concat([df1, df2], axis=1)            # Horizontal
pd.concat([df1, df2], ignore_index=True)

# Join (on index)
df1.join(df2)
```

---

## Reshaping

```python
# Melt (wide to long)
pd.melt(df, id_vars=['A'], value_vars=['B', 'C'])

# Pivot (long to wide)
df.pivot(index='A', columns='B', values='C')

# Pivot table (with aggregation)
pd.pivot_table(df, values='C', index='A', columns='B', aggfunc='sum')

# Stack/Unstack
df.stack()
df.unstack()
```

---

## String Operations

```python
df['A'].str.lower()
df['A'].str.upper()
df['A'].str.strip()
df['A'].str.split('-')
df['A'].str.split('-', expand=True)
df['A'].str.contains('pattern')
df['A'].str.replace('old', 'new')
df['A'].str.extract(r'(\d+)')
df['A'].str.len()
```

---

## DateTime Operations

```python
# Parse dates
pd.to_datetime(df['date'])
pd.to_datetime(df['date'], format='%Y-%m-%d')

# Extract components
df['date'].dt.year
df['date'].dt.month
df['date'].dt.day
df['date'].dt.dayofweek
df['date'].dt.day_name()

# Date range
pd.date_range('2024-01-01', periods=10, freq='D')

# Resampling (requires datetime index)
df.resample('M').sum()
df.resample('W').mean()

# Rolling
df['A'].rolling(7).mean()
```

---

## Apply Functions

```python
# Series apply
df['A'].apply(lambda x: x * 2)
df['A'].apply(func)

# DataFrame apply
df.apply(np.sum, axis=0)           # Per column
df.apply(lambda row: row.sum(), axis=1)  # Per row

# Map (Series, with dict)
df['A'].map({'old': 'new'})

# Vectorized (PREFERRED)
df['A'] * 2
np.where(df['A'] > 5, 'high', 'low')
```

---

## Value Counts and Crosstab

```python
df['A'].value_counts()
df['A'].value_counts(normalize=True)

pd.crosstab(df['A'], df['B'])
pd.crosstab(df['A'], df['B'], normalize='index')
```

---

## Performance Tips

```python
# Use categorical for low-cardinality strings
df['A'] = df['A'].astype('category')

# Downcast numeric types
df['A'] = pd.to_numeric(df['A'], downcast='integer')

# Specify dtypes when reading
pd.read_csv('file.csv', dtype={'A': 'int32', 'B': 'category'})

# Read only needed columns
pd.read_csv('file.csv', usecols=['A', 'B'])

# Use vectorized operations over apply
# SLOW: df['A'].apply(lambda x: x*2)
# FAST: df['A'] * 2
```

---

## Exporting Data

```python
df.to_csv('file.csv', index=False)
df.to_excel('file.xlsx', index=False)
df.to_json('file.json')
df.to_parquet('file.parquet')
```
