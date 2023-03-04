# Data Merging Basics

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df.merge(data_frame, on='col', suffixes('_a', '_b')` | fcn | merge DataFrame or named Series objects with a database-style join |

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
```