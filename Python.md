Look at first 5 rows

    data_set.sample(5)

Find missing data

    # null value Series object
    missing_data_summary = data_set.isnull().sum()
    # The total number of missing data cells
    missing_data_summary.sum()

Find the size of data set

    data_set.shape #tuple

Product of a tuple

    import numpy as np
    tup = (3,5)
    np.product(tup) # 15

Remove all columns with at least one missing value
    
    columns_with_na_dropped = data_set.dropna(axis=1)

Replace all NA's the value that comes directly after it in the same column, then replace all the remaining na's with 0
    
    data_set.fillna(method = 'bfill', axis=0).fillna(0)