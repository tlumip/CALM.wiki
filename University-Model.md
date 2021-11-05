The University model is a tour-based model representing the travel decisions of university students, faculty, and staff. It also models parking lot choice based on the number and costs of parking spaces allocated to students, staff, and visitors.

## Inputs and Parameters

The University model uses its own TAZ data file and several Utility Expression Calculator (UEC) files, which specify how matrix and zonal inputs are used in the model.

Inputs are documented in [memo 4.2](https://github.com/RSGInc/CALM/blob/main/_resources/documents/University%20Final%20Tech%20Memo%204.2.pdf) starting on page 73 and on the [Model Inputs](Model-Inputs#university-model-inputs) page.

### UEC Calibration

The University model mode choice was calibrated as part of the migration to VISUM. TODO

## Model Flow

The University model, if enabled, is run from the JEMnR R scripts via a batch file, which specifies the model paths and launches the Java executable. [VISUM skims](Model-Outputs#skims-and-demand-matrices) in OMX format are first converted to ZMX format, which the University model can read without modifications, and saved to the `unimodel/emmemat` folder. The model outputs a trip table in CSV format, which is processed into a matrix and saved as an RData file.

See the [model flow diagram](System-Design#model-flow) for the full model flow.  

## Documentation

The original model and updates are documented in 3 technical memos:

- [Tour-Based University Student Travel Model Development and Use (4.2)](https://github.com/RSGInc/CALM/blob/main/_resources/documents/University%20Final%20Tech%20Memo%204.2.pdf) (Student market only) contains:
  - Model Description
  - Model Estimation procedures
  - Inputs and Survey Processing
  - A User's Guide describing the input and output files
- [Faculty/Staff Modeling Additions to University Model (4.3)](https://github.com/RSGInc/CALM/blob/main/_resources/documents/University%20Final%20Tech%20Memo%204.3.pdf) contains:
  - Faculty/Staff survey processing
  - Descriptions of additional models for faculty/staff travel
  - Changes to the input and output files
- [University Parking Lot Choice Model Development and OSU Model Calibration (4.4)](https://github.com/RSGInc/CALM/blob/main/_resources/documents/University%20Final%20Tech%20Memo%204.4.pdf) contains:
  - Input data, model estimation, and calibration of parking lot choice model
  - Instructions for running the model and creating/updating parking scenarios

## Future Enhancements

The University model could be updated to accept OMX matrix inputs directly. Currently, ZMX files are prepared solely for the University model.
