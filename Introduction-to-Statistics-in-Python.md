# Summary Statistics

## Data Types

| Type | Subtype | desc | e.g. |
| :--: | :---: | :--- | :--- |
| numeric | **continuous** | Data that can take on any value in an interval |Sensor Temperature Readings|
| numeric | **discrete** | Data that can take on only integer values | Population |
| categorical | **binary** | A special case of categorical data with just two categories of values | A medical test has two possible outcomes: positive or negative |
| categorical | **ordinal** | Categorical data that has an explicit ordering | Describe pain from 1 to 10 |

## Estimates of Location (measures of center)

| Type | desc |
| :---: | :--- |
| **mean** | The mean is the average of a data set, the mean is more sensitive to extreme values (outlier values) than the median |
| **trimmed mean** | The average of all values after dropping a fixed number of extreme values |
| weighted mean | The sum of all values times a weight divided by the sum of the weights, useful when a data set has a weight value |
| **median** | The median is the middle value when a data set is ordered from least to greatest |
| Weighted Median | The value such that one-half of the sum of the weights lies above and below the sorted data |
| **percentile (data/100) <br> quartile (data/4)** <br> quantile (n quantiles for a data set) | The value such that P percent of the data lies below |
| robust | Not sensitive to extreme values e.g. _trimmed mean_, _weighted median_ |
| outlier | A data value that is very different from most of the data |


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

## Estimates of Variability (measures of spread)

| Type | desc |
| :---: | :--- |
| deviation | The difference between the observed values and the estimate of location |
| **variance** | It's a measure of dispersion |
| **standard deviation** | the dispersion of a dataset relative to its mean |
| mean absolute deviation | The mean of the absolute values of the deviations from the mean |
| median absolute deviation from the median | The median of the absolute values of the deviations from the median. |
| range | The difference between the largest and the smallest value in a data set |
| order statistics | Metrics based on the data values sorted from smallest to biggest |
| **percentile (data/100) <br> quartile (data/4)** <br> quantile (n quantiles for a data set) | The value such that P percent of the data lies below |
| interquartile range | The difference between the 75th percentile and the 25th percentile |

> Variance: It's a measure of dispersion. That means it's meant to capture how close the data is to the mean. The variance helps determine the data's spread size when compared to the mean value. As the variance gets bigger, more variation in data values occurs, and there may be a larger gap between one data value and another. If the data values are all close together, the variance will be smaller.

> Standard deviation: it's a statistic that measures the dispersion of a dataset relative to its mean and is calculated as the square root of the variance.

> More robust metrics include mean absolute deviation, median absolute deviation from the median, and percentiles (quantiles).

[Variance and Standard Deviation](https://www.disfrutalasmatematicas.com/datos/desviacion-estandar.html)
[What sense does variance have as a concept?](https://www.questionpro.com/blog/es/varianza/#:~:text=Ejemplo%20de%20varianza&text=Las%20diferencias%20entre%20cada%20rendimiento,total%20del%206%2C5%25.)
[Standard Deviaton vs Variance](https://www.investopedia.com/terms/s/standarddeviation.asp)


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

# Random Numbers and Probability

| name | attr/fcn | description |
| :--- | :---: | :--- |
| `df.sample()` <br> `df.sample(5, replace = True)`| fcn | return a random sample of items from an axis of object. |





