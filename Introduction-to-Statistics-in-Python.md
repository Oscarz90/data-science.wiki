# Summary Statistics

## Measures of center

### Mean
The mean is the average of a data set
* The mean s more sensitive to extreme values (outlier values) than the median (see **Trimmed mean**)

### Median. 
The median is the middle value when a data set is ordered from least to greatest

### Mode
The mode is the most common number in a data set

* skew
  * left-skewed
  * right-skewed

### examples

#### mean  
#### median  

```python
# Subset for food_category equals rice
rice_consumption = food_consumption[food_consumption['food_category'] == 'rice']

# Calculate mean and median of co2_emission with .agg()
print(rice_consumption["co2_emission"].agg([np.mean, np.median]))

"""
    mean      37.592
    median    15.200
    Name: co2_emission, dtype: float64
"""

"""
Given the skew of this data, what measure of central tendency best summarizes the kilograms of CO2 emissions per person per year for rice?
-> Median
"""
```

## Measures of spread

### Variance
Average distance from each data point to the data's **mean**

### Standard deviation

* Standard deviation squares distances, penalizing longer distances more than shorter ones
* SD is more common than MAD

### Mean absolute deviation

* Mean absolute deviation penalizes each distance equally
* SD is more common than MAD


### Quantiles 

* 0.5 quantile = median

### Quartile

### Interquartile range (IQR)
boxplot, 25th and 75th percentile
* good to find outlier values

### Percentiles

### examples

#### quartiles

```python
# Calculate the quartiles of co2_emission
print(np.quantile(food_consumption["co2_emission"], [0, 0.25, 0.5, 0.75, 1]))

"""
[   0.        5.21     16.53     62.5975 1712.    ]
"""
```

#### quintiles

```python
# Calculate the quintiles of co2_emission
print(np.quantile(food_consumption["co2_emission"], [0, 0.2, 0.4, 0.6, 0.8, 1]))

"""
[   0.       3.54    11.026   25.59    99.978 1712.   ]
"""
```

#### deciles

```python
# Calculate the deciles of co2_emission
print(np.quantile(food_consumption["co2_emission"], [0, 0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1]))

"""
[0.00000e+00 6.68000e-01 3.54000e+00 7.04000e+00 1.10260e+01 1.65300e+01
 2.55900e+01 4.42710e+01 9.99780e+01 2.03629e+02 1.71200e+03]
"""
```

#### standard deviation
#### variance

```python
# Print variance and sd of co2_emission for each food_category
print(food_consumption.groupby("food_category")["co2_emission"].agg([np.var, np.std]))

"""
  var      std
food_category                    
beef           88748.408  297.907
dairy          17671.892  132.936
eggs              21.372    4.623
fish             921.637   30.358
lamb_goat      16475.518  128.357
nuts              35.640    5.970
pork            3094.964   55.632
poultry          245.027   15.653
rice            2281.376   47.764
soybeans           0.880    0.938
wheat             71.024    8.428
"""

# Import matplotlib.pyplot with alias plt
import matplotlib.pyplot as plt

# Create histogram of co2_emission for food_category 'beef'
food_consumption[food_consumption["food_category"]=="beef"]["co2_emission"].hist()
# Show plot
plt.show()
```

![Screenshot 2023-03-20 at 2 09 06](https://user-images.githubusercontent.com/2422659/226281591-3633e2e3-0a2e-47ae-a12e-96fa98efb6a3.png)

#### IQR

```python
# Calculate total co2_emission per country: emissions_by_country
emissions_by_country = food_consumption.groupby('country')['co2_emission'].sum()

# Compute the first and third quantiles and IQR of emissions_by_country
q1 = np.quantile(emissions_by_country, 0.25)
q3 = np.quantile(emissions_by_country, 0.75)
iqr = q3 - q1

# Calculate the lower and upper cutoffs for outliers
lower = q1 - 1.5 * iqr
upper = q3 + 1.5 * iqr

# Subset emissions_by_country to find outliers
outliers = emissions_by_country[(emissions_by_country < lower) | (emissions_by_country > upper)]
print(outliers)

"""
    country
    Argentina    2172.4
    Name: co2_emission, dtype: float64
"""
```





