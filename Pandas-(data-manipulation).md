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

## examples
~~~python
# Sort by many fields and ascending/descending way
dogs_sorted = dogs.sort_values(['breed', 'color'], ascending=[False, True])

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
~~~

# Aggregating DataFrames

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df['col'].mean()` | fcn | return the mean of the values over the requested column |
| `df['col'].median()` | fcn | return the median of the values over the requested axis |
| `df['col'].max()` | fcn | return the maximum of the values over the requested axis |
| `df['col'].min()` | fcn | return the minimum of the values over the requested axis |