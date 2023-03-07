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
