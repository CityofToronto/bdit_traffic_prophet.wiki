All the executable codes are in `KCOUNT/codes` (not sure why, maybe this is an oversight). When `Estimate AADTs` is pushed 
 in App2.mlapp, main_combined_2.m is called.

- `KCOUNT/codes/main_combined_2.m` - function `main_combined_2`, which calls
on PRTCS, KCOUNT, LocalSVR and Emission.
- `PRTCS/codes/`:
  - `DoM_STTC.m`: 
  - `main_DoM_new_2012.m`: main script for PRTCS.
  - `nearestneighbour.m`: for each point in `P`, determine closest point in `X`
 using [Delauney triangulation](https://en.wikipedia.org/wiki/Delaunay_triangulation).
  - `PTCWEEK.m`: calls `trend.m`.
  - `PTCYEAR.m`: calls `nanmean` addon function.
  - `STTC_estimate3.m`: read daily traffic counts from permanent traffic count
 sites.  Then take the monthly average and estimate the day-to-month (DoM)
 conversion factor.  Returns `DoM`, a matrix `M` of dates and corresponding
 counts, link IDs and AADT for all permanent count stations.
- `KCOUNT/codes/`:
- `LocalSVR/codes/`:
