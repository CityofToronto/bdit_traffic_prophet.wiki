All the executable codes are in `codes` folder. When `Calculate Emission` is pushed in `taf_4.mlapp`, `TAF2F.m` is called.  Arguments:
- `year1` - Year of analysis
- `path1` - Working directory
- `pol` - pollutant drop-down
- `sen` - road name edit field (for counterfactual scenarios)
- `reduced` - % change in AADT
- `key1`, `key2`, etc. - road types (key1 = expressway, key2 = major, etc.)
- `CL`, `CM`, ..., `EL`, `EM`, ... - vehicle mix box
- `temp1`, `temp2`, etc. - load emissions factors from heavy commercial truck (= temp1), light commercial truck (temp2), etc.

### `TAF2F.m`
1. Combines vehicle mix information into a matrix `weights_rd_car`.
2. Read in `06-25GHGEF_new2.mat` and other files from the root directory, populating emissions factor data.  Uses `lsqcurvefit` or `createFit` to generate functions of emissions vs. speed.
3. Handle counterfactuals using `toronto_sim_EED`:
    1. If `sen` (road name edit field) is non-zero and `key1`, etc. are zero, run `senario_sites`
    2. If `sen` is zero but `key1`, etc. are non-zero, run `senario_sites_keys`.
    3. Otherwise run `remove_senario_cases`.
4. Read `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv` (made by `toronto_sim_EED`).
5. Determine road types and vehicle class ratios (like ratio between cars and trucks) for centreline IDs from `input_for_AAN2{YEAR}{POS_OR_NEG}.csv` using `classification_road`.  This is where `weights_rd_car` gets used.
6. Read `Emission\outputs\Avg_speed_{POS_OR_NEG}_{YEAR}.csv` (made by `ANN_VehSpeed_alone`).
7. In a loop with the average speed (the second colum of `Avg_speed_{POS_OR_NEG}_{YEAR}.csv` is the AM to daily speed ratio, and isn't used), determine the emissions from each gas using the fitted functions from before.
8. Use the other columns in `input_for_AAN2{YEAR}{POS_OR_NEG}.csv`, along with the vehicle class ratios, to determine emissions from each type of vehicle for each road and direction.
9. Save to `Emission\outputs\emission_{POS_OR_NEG}_{YEAR}_{POLLUTION}_{SENARIO}_ANN.csv`.

### `createFit.m`
Uses `perpareCurveData` to preprocess x and y before fitting using `fit`.

### `senario_sites.m`
Reads `Senario_input.csv`, a list of road IDs and their corresponding names.  Determines which IDs correspond to what's written in `sen`.  Calls `toronto_sim_EED`.

### `senario_sites_keys.m`
Reads `Senario_input4.csv`, a list of road IDs and their corresponding classes.  Determines which IDs correspond to the checked road types `key1`, `key2`, etc.  Calls `toronto_sim_EED`.

### `remove_senario_cases.m`
Calls `toronto_sim_EED` to generate `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv`.  Returns empty string for scenario name, and no IDs for scenario sites where `reduced` scales the emission (`TAF2F.m` lines 361 and 427-428).

### `toronto_sim_EED.m`
1. Read `Emission\inputs\input_for_toronto_sim4_{POS_OR_NEG}_{YEAR}.csv`.  Columns are centreline ID, length (m), number of lanes, road classification, AADT and speed limit.  Match these with VDF ID codes.
2. For scenario site IDs specified, change their AADTs by `reduced`, the user-defined %change in AADT.
3. Read `Emission\inputs\predictors_200m.csv`.  Columns are ID, population, residential, commercial, employment, government, industrial.
4. Write centreline ID, AADT, length (km), number of lanes, VDF, residential, population, industrial, government, commercial, employment, a column of 1s to `Emission\inputs\input_for_ANN1.csv`.
5. Call `make_data_for_ANN_Veh_alone`.
6. Call `ANN_HTC`, which writes `Emission\inputs\AM_AADT_{YEAR}.csv`.
7. Read `Emission\inputs\AM_AADT_{YEAR}.csv` (produced by `ANN_HTC`), and extract AM_AADT.  Write centreline ID, AADT, number of lanes, road VDF, AM_AADT, road type number, residential, population, industrial , government, commercial, employment, speed limit, length (m) to `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv`.
8. Call `ANN_VehSpeed_alone`, which writes `Emission\outputs\Avg_speed_{POS_OR_NEG}_}{YEAR}.csv`.  Columns are centreline ID, predicted ratio between AM and average speed, and average daily speed.

### `make_data_for_ANN_Veh_alone.m`
1. Read `Emission\inputs\emme_200new.csv`, extracting land use data.
2. Read speed patterns from AM, midday, PM and evening (`Emission\inputs\AM.csv`, `Emission\inputs\mid.csv`, `Emission\inputs\pm.csv` and `Emission\inputs\EVE.csv`).
3. Extract `LENGTH`, (number of) `LANES`, `VDF`, `AM_VOL` and `ROADTYP` columns from `AM.csv`.  Extract `pop`, `ind`, `gov`, `com`, `emp` from `emme_200new.csv`.  Combine these to make `Emission\outputs\input_new2.csv`.
4. Determine the ratio of AM speed to speed throughout the day from the EMME model.  Write ratio and average daily speed to `Emission\outputs\output_new2.csv`.

### `ANN_HTC.m`
1. Read `Emission\inputs\input_new_AM.csv`, `Emission\inputs\output_new_AM.csv`.  Combine them together and perform standardization (mean subtraction and normalization) by stdev.  This is not used if we don't retrain, but the reading in of data happens regardless.
2. If retraining:
    1. Using columns in `input_new_AM.csv` as features, `output_new_AM.csv` as targets, perform a train test split and prepare data for ingestion.
    2. Train the ANN.  Save results as `Emission\inputs\gregnet1`.
    3. Read in `Emission\inputs\input_for_ANN1.csv` (from `toronto_sim_EED.m`), standardize it, and predict AM AADTs.  Write them to `Emission\inputs\AM_AADT_{YEAR}.csv`.
3. If not retraining:
    1. Read in `Emission\inputs\input_for_ANN1.csv` (from `toronto_sim_EED.m`).
    2. Load `Emission\inputs\gregnet1`, and use it to predict AM AADTs from the input data.  Write them to `Emission\inputs\AM_AADT_{YEAR}.csv`.

### `ANN_VehSpeed_alone.m`
1. Read in `Emission\outputs\input_new2.csv` and `Emission\outputs\output_new2.csv` (made by `make_data_for_ANN_Veh_alone.m`).  Like for the AM AADT data, combine the two sets and standardize.  These are not used (but still read in) if we're only predicting.
2. If retraining:
    1. Using columns in `input_new2.csv` as features, `output_new2.csv` as targets (both the ratio and average speed are targets, for some reason), perform a train test split and prepare data for ingestion.
    2. Train the ANN.  Save results as `Emission\inputs\gregnet2b`.
    3. Read in `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv` (made by `toronto_sim_EED`), standardize it, and predict daily average speeds.  Write them to `Emission\outputs\Avg_speed_{POS_OR_NEG}_{YEAR}.csv`.  Columns are centreline ID, predicted ratio between AM and average speed, and average daily speed.
3. If not retraining:
    1. Read in `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv` (made by `toronto_sim_EED`).
    2. Call `loading.m` to load `Emission\inputs\gregnet2b`, and use it to predict AM AADTs from the input data.  Write them to `Emission\outputs\Avg_speed_{POS_OR_NEG}_{YEAR}.csv`.  Columns are centreline ID, predicted ratio between AM and average speed, and average daily speed.

### `loading.m`
Called from `ANN_VehSpeed_alone.m`, which feeds it `Emission\inputs\input_for_AAN2{YEAR}{POS_OR_NEG}.csv` (made by `toronto_sim_EED`) as independent variables.
1. Load `Emission\inputs\gregnet2b`.
2. Use it to predict on input independent variables.

### `classification_road.m`
Reads `Senario_input4.csv` to determine road classification (expressway, major arterial, minor arterial, etc.).

TEPs-II therefore only requires the following file structure as input (if the ANN has already been run):

- `06-25PMNOxEF_new2.mat`
- `06-25GHGEF_new2.mat`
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
    - `input_new_AM.csv`
    - `output_new_AM.csv`
    - `gregnet1`
    - `gregnet2b`

If the ANN has not been run I think we need the same file structure, just without `gregnet` weight files.  TEPs-II is hardcoded to use pre-trained weights, however.