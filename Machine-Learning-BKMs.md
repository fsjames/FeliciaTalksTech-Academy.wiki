## Pandas
Pandas is a library used for computation with tabular data. It allows you to put mixed types of data into a single table.

> In pandas, a vector (1 dimension) is called a ***Series*** and an array (2 dimensions) is called a ***DataFrame***

**Series E.g.**

```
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
>>> d = {'col1': [1, 2], 'col2': [3, 4]}

>>> df = pd.DataFrame(data=d)

>>> df

   col1  col2
0     1     3
1     2     4

```

[DataFrames Documentation](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)

## NumPy
[NumPy Aggregate and Statistical Functions](https://www.pythonprogramming.in/numpy-aggregate-and-statistical-functions.html) 