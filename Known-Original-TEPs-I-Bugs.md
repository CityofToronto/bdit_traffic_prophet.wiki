# PRTCS

#### `STTC_estimate3.m`:
- 55: `avail` represents the last element before a data gap rather than the first element after, but the subsequent loop assumes it is the first element after in lines 70 - 75, and before in lines 76 - 80.  This leads to a few rows that have data being `NaN` in `temp_counts`.  Eg. `890_17700_2010.txt` has 27072 rows (all with unique timestamps), but `temp_counts` has 26399 non-NaN values.
- 