# PRTCS

#### `STTC_estimate3.m`:
- 55: `avail` represents the last element before a data gap rather than the first element after, but the subsequent loop assumes it is the first element after in lines 70 - 75, and before in lines 76 - 80.  This leads to a few rows that have data being `NaN` in `temp_counts`.  Eg. `890_17700_2010.txt` has 27072 rows (all with unique timestamps), but `temp_counts` has 26399 non-NaN values.
- 76: a more serious problem is the discrepancy between the `j==1` and `j>1` sections of this loop.  If `j==1`, lines 65-75 write (slightly incorrectly, as noted for 55) from the start of valid data to the first gap in data from `avail`.  If `j==2`, lines 77-79 write from one row after **the second gap** to **the third gap**.  In cases where the amount of valid data from the first to second gap is large this can lead to a significant loss of data, enough to turn `104870_11510_2010.txt` from a permanent to a short-term count!

#### `DoMSTTC.m`:
(Also applies to `DoMPTC.m`)
- 95: this improperly sums up all short term counts for the location and year, regardless of whether it's the correct day of week.  Meanwhile, `base_year` is the year we're interested in calculating annual patterns, and `sel_year` is the closest year we have PTC data (`year_ttc` is the year we have STTC data).  Preliminary AADT is calculated using `GR_STTC^(base_year-sel_year)`, but it would be more reasonable to use `GR_STTC^(base_year-ttc_year)` since it's the absolute value counts from 2006 that need to be scaled by the multi-year growth rate, not the day-to-year pattern.  Not sure if this is truly a bug or a deliberate choice I disagree with.

#### `main_DoM_new_2012.m`:
- 72: `GR2=[GR2;1+GR1]` doesn't account for the fact that `GR1` is the exponential growth rate (the `r` in `exp(rk)`), not a multiplicative factor (the `r` in `(1 + r)^k`).  In practice it doesn't seriously matter since the Taylor expansion of either is the same to 1st order, but it's still sloppy.

#### `data_prepar_locals.m`:
- 24-26: `Landuse_pop_lane_speed.xlsx`'s AADT column is not empty - it's usually zeros but sometimes it contains values from an unknown origin.  This loop only replaces values that exist in `all_AADT_{YEAR}.txt`; if they don't exist, whatever's in `Landuse_pop_lane_speed.xlsx` is used instead.  Thankfully this is almost always zeros, but this loop doesn't guarantee that it's always zero when not in `all_AADT_{YEAR}.txt`.

#### `data_prep_kriging.m`:
- 73-82, 89-98: these lines assume `ref_id_start_point` is a unique identifier for each centreline ID, but in the `shortest_path.zip` the reference IDs double back to 1 around file 13000 of 19000, leading to repeats for about 30% of all `ref_id`s.  This could lead to significant data shortages or errors in `preProcDist_new.m`, though I have yet to quantify the severity of the error.