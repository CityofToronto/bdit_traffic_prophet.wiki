# PRTCS

#### `STTC_estimate3.m`:
- 55: `avail` represents the last element before a data gap rather than the first element after, but the subsequent loop assumes it is the first element after in lines 70 - 75, and before in lines 76 - 80.  This leads to a few rows that have data being `NaN` in `temp_counts`.  Eg. `890_17700_2010.txt` has 27072 rows (all with unique timestamps), but `temp_counts` has 26399 non-NaN values.
- 76: a more serious problem is the discrepancy between the `j==1` and `j>1` sections of this loop.  If `j==1`, lines 65-75 write (slightly incorrectly, as noted for 55) from the start of valid data to the first gap in data from `avail`.  If `j==2`, lines 77-79 write from one row after **the second gap** to **the third gap**.  In cases where the amount of valid data from the first to second gap is large this can lead to a significant loss of data, enough to turn `104870_11510_2010.txt` from a permanent to a short-term count!

#### `main_DoM_new_2012.m`:
- 72: `GR2=[GR2;1+GR1]` doesn't account for the fact that `GR1` is the exponential growth rate (the `r` in `exp(rk)`), not a multiplicative factor (the `r` in `(1 + r)^k`).  In practice it doesn't seriously matter since the Taylor expansion of either is the same to 1st order, but it's still sloppy.