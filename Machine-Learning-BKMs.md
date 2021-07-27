## Pandas
Pandas is a library used for computation with tabular data. It allows you to put mixed types of data into a single table.

> In pandas, a vector (1 dimension) is called a ***Series*** and an array (2 dimensions) is called a ***DataFrame***

**Series E.g.**

```
import pandas as pd

>>> d = {'a': 1, 'b': 2, 'c': 3}

>>> ser = pd.Series(data=d, index=['a', 'b', 'c'])

>>> ser

a   1
b   2
c   3

dtype: int64
```

**DataFrame E.g.**

```
import pandas as pd

>>> d = {'col1': [1, 2], 'col2': [3, 4]}

>>> df = pd.DataFrame(data=d)

>>> df

   col1  col2
0     1     3
1     2     4

```

You can use pandas to read data from a csv file and store the data into a dataframe

```
import pandas as pd

>>> df = pd.read_csv("data/cereal.csv", skiprows = 1)

>>> print(df.head(5))


                        name      mfr     type  calories protein      fat    sodium    fiber    carbo  sugars   potass vitamins shelf   weight  cups
0                  100% Bran        N        C        70       4        1        .      10.0  no info       6      280       25     3        1  0.33   
1          100% Natural Bran        Q  no info       120       3        5        15      2.0        8       8      135        0     .        1  1.00     
2                   All-Bran  no info        C        70       4        1        260     9.0        7       5  no info       25     3        1  0.33     
3  All-Bran with Extra Fiber        K        C        50       4  no info        140    14.0        8       0      330       25     3  no info  0.50           
4             Almond Delight        R        C       110       2        2        200     1.0       14       8       -1        .     3        1  0.75    

```

You can also perform statistical data analysis on a dataframe using the describe() method

```
# importing pandas module 

>>> import pandas as pd 
  
# importing regex module

>>> import re
    
# making data frame 

>>> data = pd.read_csv("https://media.geeksforgeeks.org/wp-content/uploads/nba.csv") 

>>> print(data)

![data_readcsv](https://media.geeksforgeeks.org/wp-content/uploads/nba-1-1.png)
    
# removing null values to avoid errors 

>>> data.dropna(inplace = True) 
  
# percentile list

>>> perc =[.20, .40, .60, .80]
  
# list of dtypes to include

>>> include =['object', 'float', 'int']
  
# calling describe method

>>> desc = data.describe(percentiles = perc, include = include)
  
# display

>>> desc

![describe_dataframe](https://media.geeksforgeeks.org/wp-content/uploads/Screenshot-from-2018-09-30-16-02-22.png)

```

[DataFrames Documentation](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)

## NumPy
[NumPy Aggregate and Statistical Functions](https://www.pythonprogramming.in/numpy-aggregate-and-statistical-functions.html) 