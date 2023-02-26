# Transforming DataFrames 

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df.head()` | fcn | return first rows from DataFrame |
| `df.info()` | fcn | return DataFrame's info |
| `df.shape` | attr | return a tuple representing the dimensionality of the DataFrame |
| `df.describe()` | fcn | generate descriptive statistics |
| `df.values` | attr | return a Numpy representation of the DataFrame |
| `df.columns` | attr | return the column labels of the DataFrame |
| `df.index` | attr | the index (**row labels**) of the DataFrame |
| `df.sort_values('prop')` <br/>`df.sort_values(['prop', 'prop2'])` <br/>`df.sort_values(['prop', 'prop2'], ascending=[True, False])` | n/a | order DataFrame by given col or columns |
| `df['col']` <br/>`df[['col', 'col2']]` | n/a | subsetting a DataFrame |
| `df['col'] > 50`  <br>`df[df['col'] > 50]` <br/>`df[df['col1'] == 'something']` | n/a | filtering a DataFrame |
| `df['newcol'] = df['col1'] + df['col2']` | n/a | adding a new column |
| `df['col'].isin(['value1', 'value2'])` | n/a | filter a DataFrame whether each element is contained in values |

## examples

### sort_values
```python
# Sort by many fields and ascending/descending way
dogs_sorted = dogs.sort_values(['breed', 'color'], ascending=[False, True])
```

### subsetting (isin, multiple columns, by filters)
```python
# Subsetting rows by many filters
is_lab = dogs['breed'] == "Labrador"
is_brown = dogs['color'] == "Brown"
dogs[is_lab & is_brown]

is_black_or_brown = dogs['color'].isin(['Black', 'Brown'])
dogs[is_black_or_brown]

dogs[dogs['height'] > 50]

# Subsetting columns by multiple columns
cols_to_subset = ['breed', 'height_cm']
dogs[cols_to_subset]
```

# Aggregating DataFrames

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df['col'].mean()` | fcn | return the mean of the values over the requested column |
| `df['col'].median()` | fcn | return the median of the values over the requested axis |
| `df['col'].max()` | fcn | return the maximum of the values over the requested axis |
| `df['col'].min()` | fcn | return the minimum of the values over the requested axis |
| `df['col'].agr(fcn)` | fcn | aggregate using one or more operations over the specified axis |
| `df['col'].cumsum()` | fcn | return cumulative sum over a DataFrame or Series axis |
| `df['col'].cummax()` | fcn | return cumulative maximum over a DataFrame or Series axis |
* drop_duplicates 
  * subset
* value_counts
  * normalize
  * sort
* groupby
* pivot_table

## examples 
### agg  
```python
# A custom IQR function
def iqr(column):
    return column.quantile(0.75) - column.quantile(0.25)

# 1. Get IQR of temperature_c, fuel_price_usd_per_l, & unemployment
print(sales[["temperature_c", "fuel_price_usd_per_l", "unemployment"]].agg(iqr))

"""
temperature_c           16.583
fuel_price_usd_per_l     0.073
unemployment             0.565
dtype: float64
"""

# 2. Get IQR and median of temperature_c, fuel_price_usd_per_l, & unemployment
print(sales[["temperature_c", "fuel_price_usd_per_l", "unemployment"]].agg([iqr, np.median]))

"""
        temperature_c  fuel_price_usd_per_l  unemployment
iqr            16.583                 0.073         0.565
median         16.967                 0.743         8.099
"""
```
### value_counts
```python
# 3. Get the proportion of departments of each number and sort
dept_props_sorted = store_depts['department'].value_counts(sort=True, normalize=True)
print(dept_props_sorted)

"""
1     0.013
55    0.013
72    0.013
71    0.013
67    0.013
      ...  
37    0.011
48    0.009
50    0.006
39    0.004
43    0.002
Name: department, Length: 80, dtype: float64
"""
```

### groupby
```python
# 1. Calc total weekly sales
sales_all = sales["weekly_sales"].sum()

# Subset for type A stores, calc total weekly sales
sales_A = sales[sales["type"] == "A"]["weekly_sales"].sum()
# Subset for type B stores, calc total weekly sales
sales_B = sales[sales["type"] == "B"]["weekly_sales"].sum()
# Subset for type C stores, calc total weekly sales
sales_C = sales[sales["type"] == "C"]["weekly_sales"].sum()

# Get proportion for each type
sales_propn_by_type = [sales_A, sales_B, sales_C] / sales_all
print(sales_propn_by_type)

"""
[0.9097747 0.0902253 0.       ]
"""

# 2. Group by type; calc total weekly sales
sales_by_type = sales.groupby("type")["weekly_sales"].sum()

# Get proportion for each type
sales_propn_by_type = sales_by_type / sum(sales_by_type)
print(sales_propn_by_type)

"""
type
A    0.91
B    0.09
Name: weekly_sales, dtype: float64
"""

# 3. For each store type, aggregate unemployment and fuel_price_usd_per_l: get min, max, mean, and median
unemp_fuel_stats = sales.groupby('type')[['unemployment', 'fuel_price_usd_per_l']].agg([np.min, np.max, np.mean, np.median])

"""
            amin   amax   mean median                 amin   amax   mean median
type                                                                            
A           3.879  8.992  7.973  8.067                0.664  1.107  0.745  0.735
B           7.170  9.765  9.279  9.199                0.760  1.108  0.806  0.803
"""
```

### pivot_table
```python
# Print the mean weekly_sales by department and type; fill missing values with 0s; sum all rows and cols
print(sales.pivot_table(values="weekly_sales", index="department", columns="type", fill_value=0, margins=True, aggfunc=np.mean))

"""
type                A           B        All
    department                                  
    1           30961.725   44050.627  32052.467
    2           67600.159  112958.527  71380.023
    3           17160.003   30580.655  18278.391
    4           44285.399   51219.654  44863.254
    5           34821.011   63236.875  37189.000
    ...               ...         ...        ...
    96          21367.043    9528.538  20337.608
    97          28471.267    5828.873  26584.401
    98          12875.423     217.428  11820.590
    99            379.124       0.000    379.124
    All         23674.667   25696.678  23843.950
    
    [81 rows x 3 columns]
"""
```

# Slicing and Indexing DataFrames

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df.set_index('col_name')` <br/> `df.set_index(['col, col2'])`| fcn | set the DataFrame index using existing columns. |
| `df.reset_index()` | fcn | reset the index of the DataFrame, and use the default one instead. |
| `df.sort_index()` | fcn | returns a new DataFrame sorted by label |
| `df.loc['index_name']` <br> `df.loc['idx':'idxn'] #slicing DF` <br> `df.loc[('idx','2ndIdx'):('idx','2ndIdx')] #slicing DF` | fcn | access a group of rows and columns by label(s) or a boolean array |

tidy data?

## examples

### groupby
```python
# 1. setting and filtering by one index
dogs.set_index('breed')
dogs.loc['breed']

# 2. setting and filtering by one index
# Index temperatures by country & city
temperatures_ind = temperatures.set_index(['country', 'city'])

# List of tuples: Brazil, Rio De Janeiro & Pakistan, Lahore
rows_to_keep = [('Brazil', 'Rio De Janeiro'), ('Pakistan', 'Lahore')]

# Subset for rows to keep
print(temperatures_ind.loc[rows_to_keep])

"""
                                  date  avg_temp_c
    country  city                                 
    Brazil   Rio De Janeiro 2000-01-01      25.974
             Rio De Janeiro 2000-02-01      26.699
             Rio De Janeiro 2000-03-01      26.270
             Rio De Janeiro 2000-04-01      25.750
             Rio De Janeiro 2000-05-01      24.356
    ...                            ...         ...
    Pakistan Lahore         2013-05-01      33.457
             Lahore         2013-06-01      34.456
             Lahore         2013-07-01      33.279
             Lahore         2013-08-01      31.511
             Lahore         2013-09-01         NaN
"""

3. Sorting by index
# Sort temperatures_ind by index values
print(temperatures_ind.sort_index())

# Sort temperatures_ind by index values at the city level
print(temperatures_ind.sort_index(level='city'))

# Sort temperatures_ind by country then descending city
print(temperatures_ind.sort_index(level=['country', 'city'], ascending=[True, False]))

"""
                           date  avg_temp_c
    country     city                         
    Afghanistan Kabul  2000-01-01       3.326
                Kabul  2000-02-01       3.454
                Kabul  2000-03-01       9.612
                Kabul  2000-04-01      17.925
                Kabul  2000-05-01      24.658
    ...                       ...         ...
    Zimbabwe    Harare 2013-05-01      18.298
                Harare 2013-06-01      17.020
                Harare 2013-07-01      16.299
                Harare 2013-08-01      19.232
                Harare 2013-09-01         NaN
    
    [16500 rows x 2 columns]
"""

4. Slicing DF by labels(indexes) and columns
# Subset rows from India, Hyderabad to Iraq, Baghdad
print(temperatures_srt.loc[('India', 'Hyderabad'):('Iraq', 'Baghdad')])

# Subset columns from date to avg_temp_c
print(temperatures_srt.loc[:,'date': 'avg_temp_c'])

# Subset in both directions at once
print(temperatures_srt.loc[('India', 'Hyderabad'):('Iraq','Baghdad'),'date':'avg_temp_c'])
```
