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

# 3. Merge the licenses and biz_owners table on account
licenses_owners = licenses.merge(biz_owners, on='account')

# Group the results by title then count the number of accounts
counted_df = licenses_owners.groupby('title').agg({'account':'count'})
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
| `df.iloc[n:m,x:y]` | fcn | integer-location based indexing for selection by position |
| `dataframe["column"].dt.month` | fcn | you can access the components of a date |

[Tidy Data](https://cran.r-project.org/web/packages/tidyr/vignettes/tidy-data.html)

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

5. Slicing DF by number indexes
# Get 23rd row, 2nd column (index 22, 1)
print(temperatures.iloc[22,1])

# Use slicing to get the first 5 rows
print(temperatures.iloc[:5])

# Use slicing to get columns 3 to 4
print(temperatures.iloc[:,2:5])

# Use slicing in both directions at once
print(temperatures.iloc[:5,2:4])

6. Using pivot tables
# Add a year column to temperatures
temperatures['year'] = temperatures['date'].dt.year

# Pivot avg_temp_c by country and city vs year
temp_by_country_city_vs_year = temperatures.pivot_table(values='avg_temp_c', index=['country', 'city'], columns='year')

"""
year                              2000    2001    2002    2003    2004
country       city                                                    
Afghanistan   Kabul             15.823  15.848  15.715  15.133  16.128
Angola        Luanda            24.410  24.427  24.791  24.867  24.216
Australia     Melbourne         14.320  14.180  14.076  13.986  13.742
"""

# Subset for Egypt to India
temp_by_country_city_vs_year.loc['Egypt':'India']

# Subset for Egypt, Cairo to India, Delhi
temp_by_country_city_vs_year.loc[('Egypt', 'Cairo'):('India', 'Delhi')]

# Subset for Egypt, Cairo to India, Delhi, and 2005 to 2010
temp_by_country_city_vs_year.loc[('Egypt', 'Cairo'):('India', 'Delhi'), '2005':'2010']

# Get the worldwide mean temp by year
mean_temp_by_year = temp_by_country_city_vs_year.mean()

"""
year
2000    19.506
2001    19.679
2002    19.856
2003    19.630
2004    19.672
"""

# Filter for the year that had the highest mean temp
print(mean_temp_by_year[mean_temp_by_year == mean_temp_by_year.max()])

"""
year
2013    20.312
dtype: float64
"""

# Get the mean temp by city
mean_temp_by_city = temp_by_country_city_vs_year.mean(axis="columns")

# Filter for the city that had the lowest mean temp
print(mean_temp_by_city[mean_temp_by_city == mean_temp_by_city.min()])

"""
country  city  
China    Harbin    4.877
dtype: float64
"""
```

# Creating and Visualizing DataFrames
| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df.plot(kind='bar')` | fcn | make plots of Series or DataFrame, by default, matplotlib is used |
| `df.hist(alpha=0.5, bins=20)` | fcn | make a histogram of the DataFrame’s columns |
| `df.isna()` | fcn | return a boolean same-sized object indicating if the values are NA |
| `df.any()` | fcn | return whether any element is True, potentially over an axis |
| `df.dropna()` | fcn | remove missing values |
| `df.fillna(0)` | fcn | fill NA/NaN values using the specified method |
| `df.DataFrame([{...}, {...}])` | fcn | create two-dimensional, size-mutable, potentially heterogeneous tabular data. |
| `df.read_csv('file_path.csv')` <br> `df.read_csv('file_path.csv', index_col=['id'])` | fcn | read a comma-separated values (csv) file into DataFrame |
| `df.to_csv('file_path.csv')` | fcn | write object to a comma-separated values (csv) file |


## examples

### plot

```python
# Import matplotlib.pyplot with alias plt
import matplotlib.pyplot as plt

# Look at the first few rows of data
print(avocados.head())

# Get the total number of avocados sold of each size
nb_sold_by_size = avocados.groupby("size")["nb_sold"].sum()
print(nb_sold_by_size)

# Create a bar plot of the number of avocados sold by size
nb_sold_by_size.plot(kind="bar")

# Show the plot
plt.show()
```
![Screenshot 2023-03-02 at 0 43 23](https://user-images.githubusercontent.com/2422659/222351304-37abf81b-567d-41dc-9977-1a97ccbacb23.png)

### hist

```python
# Modify bins to 20
avocados[avocados["type"] == "conventional"]["avg_price"].hist(alpha=0.5, bins=20)

# Modify bins to 20
avocados[avocados["type"] == "organic"]["avg_price"].hist(alpha=0.5, bins=20)

# Add a legend
plt.legend(["conventional", "organic"])

# Show the plot
plt.show()
```

![Screenshot 2023-03-02 at 0 59 48](https://user-images.githubusercontent.com/2422659/222354438-4a29c628-4602-45e5-a78e-5347deef6e68.png)

### scatter

```python
# Use merge_ordered() to merge inflation, unemployment with inner join
inflation_unemploy = pd.merge_ordered(inflation, unemployment, on='date', how='inner')

# Print inflation_unemploy 
print(inflation_unemploy)

"""
           date      cpi     seriesid                  data_type  unemployment_rate
    0  2014-01-01  235.288  CUSR0000SA0  SEASONALLY ADJUSTED INDEX                6.7
    1  2014-06-01  237.231  CUSR0000SA0  SEASONALLY ADJUSTED INDEX                6.1
    2  2015-01-01  234.718  CUSR0000SA0  SEASONALLY ADJUSTED INDEX                5.6
    3  2015-06-01  237.684  CUSR0000SA0  SEASONALLY ADJUSTED INDEX                5.3
    4  2016-01-01  237.833  CUSR0000SA0  SEASONALLY ADJUSTED INDEX                5.0
    5  2016-06-01  240.167  CUSR0000SA0  SEASONALLY ADJUSTED INDEX                4.9
    6  2017-01-01  243.780  CUSR0000SA0  SEASONALLY ADJUSTED INDEX                4.7
    7  2017-06-01  244.182  CUSR0000SA0  SEASONALLY ADJUSTED INDEX                4.3
    8  2018-01-01  248.884  CUSR0000SA0  SEASONALLY ADJUSTED INDEX                4.1
    9  2018-06-01  251.134  CUSR0000SA0  SEASONALLY ADJUSTED INDEX
"""

# Plot a scatter plot of unemployment_rate vs cpi of inflation_unemploy
inflation_unemploy.plot(kind='scatter', x='unemployment_rate', y='cpi')
plt.show()
```

![Screenshot 2023-03-16 at 1 21 56](https://user-images.githubusercontent.com/2422659/225543551-c4987010-7633-4264-b318-55d1e105d4ff.png)




