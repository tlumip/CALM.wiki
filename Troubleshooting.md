## Error Messages

The command line will show a "Model Failed" error, along with any error messages passed from other scripts, if an R or Python error is caught. Reasons for these errors may include:

- **An R script encountered an error.** This is the most common issue, likely caused by a missing input or intermediary file. The error message from R will pass through to the command line window.
- **An invalid model component is called in the Batch file.** If the batch file is modified, ensure that the model runner and Visum runner [tokens](RunModel-batch-file#model-tokens) used in the batch file are valid.
- **Visum is not licensed or there is not a compatible license available.** In this situation, a Visum window may open but the software does not allow saving version files. To resolve, make sure the selected license(s) is appropriate for the CALM network size and available to use.


## Troubleshooting

| Issue | Resolution Steps |
|-------|------------|
| Model does not run | Check the location of the dependencies<br /> Check the batch file for valid tokens<br/> Check Visum license<br/> Look for any error messages  |
| There is an R error | Check the command line window for the error details. An input file may be missing or in the wrong format.<br/> Additionally, check that the University model has produced outputs. |
| The University model fails | Check that ZMX files are written to `unimodel/emmemat`. If there are no files here, check the Settings file for the path to 7-Zip.<br/>Check the error log (`/unimodel/rpt/universityModel.log`) for detailed errors. If there are errors with a particular model, check the UEC and any input files and skims for that model.|
| Visum throws an error or behaves unexpectedly | Check for unnecessary matrices or procedure sequence items in the input version file<br/> Check Visum license<br/> Check for skim and demand matrices in `outputs/matrices` |
| The model run ends earlier than expected | Check max. iterations in the batch file |
| The reporting component fails | Check that [referenceRun](Properties#model-reporting) has been set |
| Visum Transit Assignment produces a "No Time Series Allocated" Warning | This issue can crop up when importing in net files that might change the model "Demand data" structure in Visum. To correct -<br /> Go to Demand -> Demand data -> Demand segments<br/> Then review the "Demand time series" column<br/> Each of the non-auto values should be "1 Default"<br/> Click in the Demand time series blank window/field and choose "Default"<br/><br/>This should correct the issue and allow transit assignment to complete. |

## Warnings

### Use R 3.4.1

These R scripts should only be run using the version of R software in the dependencies package, which is currently 3.4.1. Running in R versions 3.5 or later may cause new format RData files to be written that are not backwards-compatible. This may cause issues when trying to run the model later via batch script with R version 3.4.1. Output RData files can still be read in later versions of R.
