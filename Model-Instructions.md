## Installation

This model requires a dependencies folder that should be unzipped in the top-level directory. PTV VISUM 2020 software is also required.

## Settings

Model settings are defined mostly in `inputs/settings.csv` as in the original CALM implementation of JEMNR. Other settings that may need to be adjusted include:
- The maximum number of model iterations allowed in the feedback loop is set in `RunModel.bat` with a default of 3
- The names of input and output VISUM version and procedure sequence files are in `VISUM_Runner.py` as relative paths
- The full path to the referenceRun in [settings.csv](https://github.com/RSGInc/CALM/blob/main/inputs/settings.csv#L19) should be updated to a valid local path in order to allow the Reporting script to run. This may also be set to NA, but Reporting will not run. 

## Running the Model

- To run the model, double-click `RunModel.bat`

## Model Outputs

- JEMNR demand matrices are saved in OMX format to `outputs/matrices`
- Results of VISUM assignment are saved to `outputs/networks`

## RunModel.bat Batch Script

Like SOABM, the RunModel.bat script uses entry tokens to run different processes in either the modelRunner.R or VISUM_Runner.py script.

| File | Token | Process |
|----|-------|-----------|
| VISUM_Runner.py | auto_skim | Initial auto skim without assignment |
| VISUM_Runner.py | transit_skim | Initial transit skim without assignment |
| VISUM_Runner.py | bike_skim | Initial bike skim |
| VISUM_Runner.py | walk_skim | Initial walk skim |
| modelRunner.R   | jemnr     | Demand model, including University, CVM, Externals |
| modelRunner.R   | buildmat  | Write demand matrices to OMX |
| VISUM_Runner.py | auto_assign | Assign Auto and update skims |
| VISUM_Runner.py | transit_assign | Assign transit and update skims |
| modelRunner.R   | convergence | Check for convergence |
| modelRunner.R   | reporting | Run model reporting script |


## Model Flow

1. `RunModel.bat` controls the model flow and contains the feedback loop. The batch script sets up the dependencies and calls components of the `modelRunner.R` and `VISUM_Runner.py` scripts.
2. `VISUM_Runner.py` runs VISUM procedure sequences to generate the inital auto, transit, walk, and bike skims.
3. Inside the feedback loop, the batch script calls the **jemnr** module of `modelRunner.r`, which initializes settings and functions and runs the demand model in the `modelModules.r` script.
4. The batch script calls the **buildmat** module of `modelRunner.r`, which writes the demand matrices to OMX.
5. The batch script runs auto and transit assignment via the Python runner. These modules read in the demand OMX matrices to VISUM and run assignment procedure sequences.
6. The batch script checks for convergence. If convergence is reached before the last iteration, the script exits the feedback loop and runs the reporting script. Otherwise, iterations continue.
7. After convergence is reached or the final iteration is complete, the R model reporting script is run to produce the HTML model report.

## Errors

- If non-existent modules are called via the `modelRunner.r` script, there is an R error, or a VISUM error caught by the Python runner, the command line will show a "Model Failed" error, along with any error messages passed from other scripts.
- These R scripts should only be run using the version of R software in the dependencies package, which is currently 3.4.1. Running in R versions 3.5 or later may cause new format RData files to be written that are not backwards-compatible. This may cause issues when trying to run the model later via batch script with R version 3.4.1. Output RData files can still be read in later versions of R.

## Adjustments/Calibration

- Emme VDFs and transit perception factors were transferred to VISUM.
- In VISUM, walking between zones on transit links is not permitted for PuT trips. However, the separate Walk mode is allowed on transit connectors.
- In VISUM there is a global setting for connector speed. The default is 31mph for auto connectors and 2mph walking speed. The walking speed was increased to 3mph to match Emme settings, but the variable auto connector speeds could not be implemented.
- In VISUM, there is an additional 5min time penalty for each transfer in a transit journey. This is to reduce the total unlinked trips assigned by discouraging unneccessary transfers.
- When running with peak/off-peak transit disabled, peak/off-peak skims and networks will still be saved, but no demand will be assigned. This is to generate peak/off-peak skims for the Park and Ride mode.

