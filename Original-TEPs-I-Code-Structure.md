All the executable codes are in `KCOUNT/codes` (not sure why, maybe this is an oversight). When `Estimate AADTs` is pushed 
 in App2.mlapp, main_combined_2.m is called.

- `KCOUNT/codes/main_combined_2.m` - function `main_combined_2`, which sequentially calls PRTCS, KCOUNT, and LocalSVR.  Will also call Emission if the user requires vehicle speeds.
- `PRTCS/codes/`:
  - `DoM_STTC.m`: 
  - `main_DoM_new_2012.m`: main script for PRTCS.  Calls `STTC_estimate3` to determine day-to-month conversion factor and AADT for permanent count stations.  Calls `
  - `nearestneighbour.m`: for each point in `P`, determine closest point in `X`
 using [Delauney triangulation](https://en.wikipedia.org/wiki/Delaunay_triangulation).
  - `PTCWEEK.m`: uses a linear best fit to determine the weekly rate of growth in traffic counts.
  - `PTCYEAR.m`: for multi-year counts, estimates the rate of growth in traffic counts under the assumption of an exponential growth rate (see [World Bank methodology](https://datahelpdesk.worldbank.org/knowledgebase/articles/906531-methodologies)).
  - `STTC_estimate3.m`: read daily traffic counts from permanent traffic count
 sites.  Then take the monthly average and estimate the day-to-month (DoM)
 conversion factor.  Returns `DoM`, a matrix `M` of dates and corresponding
 counts, link IDs and AADT for all permanent count stations.
- `KCOUNT/codes/`:
- `LocalSVR/codes/`:
