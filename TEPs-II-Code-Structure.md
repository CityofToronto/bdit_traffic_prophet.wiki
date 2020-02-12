All the executable codes are in `codes` folder. When `Calculate Emission` is pushed in `taf_4.mlapp`, `TAF2F.m` is called.  Arguments:
- `year1` - Year of analysis
- `path1` - Working directory
- `pol` - pollutant drop-down
- `sen` - road name edit field (for counterfactual scenarios)
- `reduced` - % change in AADT
- `key1`, `key2`, etc. - road types (key1 = expressway, key2 = major, etc.)
- `CL`, `CM`, ..., `EL`, `EM`, ... - vehicle mix box
- `temp1`, `temp2`, etc. - load emissions factors from heavy commercial truck (= temp1), light commercial truck (temp2), etc.

- `TAF2F.m` - reads `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv` (after it's made by `toronto_sim_EED`), `Emission\ouputs\Avg_speed_{_OR_}_{YEAR}.csv` (after it's made by `ANN_VehSpeed_alone`).  Writes `outputs\emission_{POS_OR_NEG}_{YEAR}{CHEM}_ANN.csv`.  Calls `classification_road`, `createFit`, `remove_senario_cases`, `senario_sites`, `senario_sites_keys`.
- `classification_road.m` - reads `Senario_input4.csv`.
- `createFit.m` - doesn't interact with csvs.
- `remove_senario_cases.m` - doesn't interact with csvs.  Calls `toronto_sim_EED`.
- `senario_sites.m` - reads `Senario_input.csv`.  Calls `toronto_sim_EED`.
- `senario_sites_keys.m`  - reads `Senario_input4.csv`.  Calls `toronto_sim_EED`.
- `toronto_sim_EED.m` - always accessed with `re_ana = 0`, meaning no re-analysis.  Reads `Emission\inputs\input_for_toronto_sim4_{POS_OR_NEG}_{YEAR}.csv`, `Emission\inputs\predictors_200m.csv`, `Emission\inputs\AM_AADT_{YEAR}.csv` (after `ANN_HTC` writes to it).  Writes `Emission\inputs\input_for_ANN1.csv`, `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv`, `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv`.  Calls `make_data_for_ANN_Veh_alone`, `ANN_HTC`, `ANN_VehSpeed_alone`.
- `make_data_for_ANN_Veh_alone.m` - reads `Emission\inputs\emme_200new.csv`, `Emission\inputs\AM.csv`, `Emission\inputs\EVE.csv`, `Emission\inputs\mid.csv`, `Emission\inputs\pm.csv`.  Writes `Emission\outputs\input_new2.csv`, `Emission\outputs\output_new2.csv`.
- `ANN_HTC.m` - always called with `iregen = 0`.  Reads `Emission\inputs\input_new_AM.csv`, `Emission\inputs\output_new_AM.csv`. 
 Writes to `Emission\inputs\input_for_ANN1.csv`, Writes `Emission\inputs\AM_AADT_{YEAR}.csv`
- `ANN_VehSpeed_alone.m` - always called with `iregen = 0`.  reads `Emission\outputs\input_new2.csv`, `Emission\outputs\output_new2.csv`, and `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv`.  Writes to `Emission\outputs\Avg_speed_{POS_OR_NEG}_}{YEAR}.csv`.

TEPs-II therefore requires the following file structure as input:

- `Senario_input.csv`
- `Senario_input4.csv`
- `Emission/`
  - `inputs/`
    - `input_for_toronto_sim4_{POS_OR_NEG}_{YEAR}.csv`
    - `predictors_200m.csv`
    - `emme_200new.csv`
    - `AM.csv`
    - `EVE.csv`
    - `mid.csv`
    - `pm.csv`