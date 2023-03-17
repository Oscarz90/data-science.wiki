# Data Merging Basics

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df.merge(data_frame, on='col', suffixes('_a', '_b')` <br> `df.merge(data_frame, on='col', how='left')` <br> `df.merge(data_frame, how='right', left_on='id', right_on='movie_id')` <br> `df.merge(data_frame, how='right', suffixes=('_fam', '_com'))`  | fcn | merge DataFrame or named Series objects with a database-style join (type of join) |

## examples

### merge

```python
1. Merge the licenses and biz_owners table on account
licenses_owners = licenses.merge(biz_owners, on='account')

# Group the results by title then count the number of accounts
counted_df = licenses_owners.groupby('title').agg({'account':'count'})

# Sort the counted_df in desending order
sorted_df = counted_df.sort_values('account', ascending=False)

# Use .head() method to print the first few rows of sorted_df
print(sorted_df.head())

"""
                 account
title                   
PRESIDENT           6259
SECRETARY           5205
SOLE PROPRIETOR     1658
OTHER               1200
VICE PRESIDENT       970
"""

# 2. Merging multiple tables

# Merge the ridership, cal, and stations tables
ridership_cal_stations = ridership.merge(cal, on=['year','month','day']) \
							.merge(stations, on='station_id')

# Create a filter to filter ridership_cal_stations
filter_criteria = ((ridership_cal_stations['month'] == 7) 
                   & (ridership_cal_stations['day_type'] == 'Weekday') 
                   & (ridership_cal_stations['station_name'] == 'Wilson'))

# Use .loc and the filter to select for rides
print(ridership_cal_stations.loc[filter_criteria, 'rides'].sum())

"""
140005
"""
```

# Merging tables with different join types

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df.merge(data_frame, on='col', how='left')` | fcn | merge DataFrame or named Series objects with a database-style join (type of join)|

# Advanced merging and concatenating

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df.merge(data_frame, on='col', how='left', indicator=True)` <br> `df.merge(data_frame, on='col', validate='one_to_one')` | fcn | merge DataFrame or named Series objects with a database-style join (horizontally)|
| `pd.concat([df, df2, df3])` <br> `pd.concat([df, df2, df3], verify_integrity=True)` <br> `pd.concat([df, df2, df3], sort=True)` <br> `pd.concat([df, df2, df3], sort=True, ignore_index=True)` <br> `pd.concat([df, df2, df3], sort=True, ignore_index=True, keys=['label', 'label2', 'label3'])` <br> `pd.concat([df, df2, df3], sort=True, join='inner')` | fcn | Concatenate pandas objects along a particular axis (vertically) |

## examples

### semi join

```python
# 1. Merge the non_mus_tck and top_invoices tables on tid
tracks_invoices = non_mus_tcks.merge(top_invoices, on='tid')

# Use .isin() to subset non_mus_tcks to rows with tid in tracks_invoices
top_tracks = non_mus_tcks[non_mus_tcks['tid'].isin(tracks_invoices['tid'])]

# Group the top_tracks by gid and count the tid rows
cnt_by_gid = top_tracks.groupby(['gid'], as_index=False).agg({'tid': 'count' })

# Merge the genres table to cnt_by_gid on gid and print
print(cnt_by_gid.merge(genres, on='gid'))

"""
   gid    tid      name
0   19  12495  TV Shows
1   21   6073     Drama
2   22   3214    Comedy
"""
```

### anti join

```python
# 1. Merge employees and top_cust
empl_cust = employees.merge(top_cust, on='srid', 
                                 how='left', indicator=True)
# Select the srid column where _merge is left_only
srid_list = empl_cust.loc[empl_cust['_merge'] == 'left_only', 'srid']

# Get employees not working with top customers
print(employees[employees['srid'].isin(srid_list)])

"""
srid     lname    fname            title  hire_date                    email
0     1     Adams   Andrew  General Manager 2002-08-14   andrew@chinookcorp.com
1     2   Edwards    Nancy    Sales Manager 2002-05-01    nancy@chinookcorp.com
5     6  Mitchell  Michael       IT Manager 2003-10-17  michael@chinookcorp.com
"""
```

# Merging Ordered and Time-Series Data

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `pd.merge_ordered(df, df2, on='col', how='left', fill_method='ffill')` | fcn | perform a merge for ordered data with optional filling/interpolation. (horizontally)|
| `pd.merge_asof(df, df2, on='col', suffixes=('_suff', '_suff_2')` | fcn | perform a merge by key distance, this is similar to a left-join except that we match on the nearest key rather than equal keys. (horizontally)|
| `df.diff()` | fcn | calculates the difference of a DataFrame element compared with another element in the DataFrame (default is element in previous row) |
| `df.query('field >= 100')` | fcn | query the columns of a DataFrame with a boolean expression |
| `d.mfelt(id_vars=['col','col2'], var_name='year', value_name='annual')` | fcn | unpivot a DataFrame from wide to long format, optionally leaving identifiers set. |

## examples

### merge_ordered

```python
# 1. # Use merge_ordered() to merge gdp and sp500, interpolate missing value
gdp_sp500 = pd.merge_ordered(gdp, sp500, left_on='year', right_on='date', how='left', fill_method='ffill')

# Print gdp_sp500
print (gdp_sp500)

"""
      country code  year        gdp  date  returns
    0          USA  2010  1.499e+13  2010    12.78
    1          USA  2011  1.554e+13  2011     0.00
    2          USA  2012  1.620e+13  2012    13.41
    3          USA  2012  1.620e+13  2012    13.41
    4          USA  2013  1.678e+13  2013    29.60
    5          USA  2014  1.752e+13  2014    11.39
    6          USA  2015  1.822e+13  2015    -0.73
    7          USA  2016  1.871e+13  2016     9.54
    8          USA  2017  1.949e+13  2017    19.42
    9          USA  2018  2.049e+13  2017    19.42 # this is filled with previous year value
"""
```

### merge_asof
### diff

```python
# Use merge_asof() to merge jpm and wells
jpm_wells = pd.merge_asof(jpm, wells, on='date_time', 
                          suffixes=('', '_wells'), direction='nearest')

# Use merge_asof() to merge jpm_wells and bac
jpm_wells_bac = pd.merge_asof(jpm_wells, bac, on='date_time', 
                              suffixes=('_jpm', '_bac'), direction='nearest')

# Compute price diff
price_diffs = jpm_wells_bac.diff()
print(price_diffs.head())

"""
   date_time  close_jpm  close_wells  close_bac
0             NaT        NaN          NaN        NaN
1 0 days 00:04:47      0.060       -0.003      0.000
2 0 days 00:04:57     -0.449       -0.130     -0.164
3 0 days 00:05:54      0.009       -0.020     -0.010
4 0 days 00:04:05      0.075        0.014      0.005
"""

# Plot the price diff of the close of jpm, wells and bac only
price_diffs.plot(y=['close_jpm','close_wells','close_bac'])
plt.show()
```

![image](https://user-images.githubusercontent.com/2422659/225824583-7bd8cce4-9849-4021-af96-cc7ebaccc330.png)

### query

```python
# Merge gdp and pop on date and country with fill
gdp_pop = pd.merge_ordered(gdp, pop, on=['country','date'], fill_method='ffill')

# Add a column named gdp_per_capita to gdp_pop that divides the gdp by pop
gdp_pop['gdp_per_capita'] = gdp_pop['gdp'] / gdp_pop['pop']

# Pivot data so gdp_per_capita, where index is date and columns is country
gdp_pivot = gdp_pop.pivot_table('gdp_per_capita', 'date', 'country')

# Select dates equal to or greater than 1991-01-01
recent_gdp_pop = gdp_pivot.query('date >= "1991-01-01"')

# Plot recent_gdp_pop
recent_gdp_pop.plot(rot=90)
plt.show()
```

![image](https://user-images.githubusercontent.com/2422659/225837715-3f89e0b8-24cd-4db6-b45f-7014064e6928.png)

### melt

```python
# unpivot everything besides the year column
ur_tall = ur_wide.melt(id_vars=['year'], var_name='month', value_name='unempl_rate')

# Create a date column using the month and year columns of ur_tall
ur_tall['date'] = pd.to_datetime(ur_tall['year'] + '-' + ur_tall['month'])

# Sort ur_tall by date in ascending order
ur_sorted = ur_tall.sort_values('date', ascending=True)
print(ur_sorted.head())
# Plot the unempl_rate by date
ur_sorted.plot(x='date', y='unempl_rate')
plt.show()
```

![image](https://user-images.githubusercontent.com/2422659/225844381-16fbe05c-1a40-4f3f-8139-575aaccf65f7.png)

```python
# Use melt on ten_yr, unpivot everything besides the metric column
bond_perc = ten_yr.melt(id_vars='metric', var_name='date', value_name='close')

# Use query on bond_perc to select only the rows where metric=close
bond_perc_close = bond_perc.query('metric == "close"')

# Merge (ordered) dji and bond_perc_close on date with an inner join
dow_bond = pd.merge_ordered(dji, bond_perc_close, on='date',  how='inner', suffixes=('_dow', '_bond'))

# Plot only the close_dow and close_bond columns
dow_bond.plot(y=['close_dow', 'close_bond'], x='date', rot=90)
plt.show()
```

![image](https://user-images.githubusercontent.com/2422659/225845642-fcb845b2-4a2b-41e5-b9a6-941888f87fb2.png)
