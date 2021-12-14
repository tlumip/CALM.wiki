The University model is a tour-based model representing the travel decisions of university students, faculty, and staff. It also models parking lot choice based on the number and costs of parking spaces allocated to students, staff, and visitors.

## Model Flow

The University model, if the RunUniversityModel setting is enabled, is run (in Java) from the JEMnR R scripts via a batch file, which specifies the model paths and launches the Java executable. [VISUM skims](Model-Outputs#skims-and-demand-matrices) in OMX format are first converted to ZMX format, which the University model can read without modifications, and saved to the `unimodel/emmemat` folder. The model outputs a trips table to `unimodel/outputs` in CSV format, which JEMnR then processes into a matrix and saves as an RData file.  

## Inputs and Parameters

Prior to running the University model, JEMnR splits the model population into two sets: a university population, whose travel decisions are made by the university model, and a general population whose travel decisions are modeled by JEMnR. 

The University model uses its own TAZ data file and several Utility Expression Calculator (UEC) files, which specify how matrix and zonal inputs are used in the model.

Inputs are documented in [memo 4.2](https://github.com/tlumip/CALM/blob/main/_resources/documents/University%20Final%20Tech%20Memo%204.2.pdf) starting on page 73 and on the [Model Inputs](Model-Inputs#university-model-inputs) page.

Skim matrices provided to the University model from VISUM and JEMnR are listed on the [Model Outputs page](Model-Outputs#skims-and-demand-matrices). However, not all skims are actually used by the model. This is dictated by which skims are defined and used in calculations in the UEC files.

For example, while looking into University model errors, we found that bike and walk distance skims were not used in calculating zone-to-zone bike and walk travel time in the University Model.

![](images/University-bike-walk-skim.png)

Instead, the UEC entries above show skimmed auto distance is multiplied by the speed in minutes per mile to calculate travel time in minutes. (20 minutes per mile for a 3mph walk speed, 6 minutes per mile for a 10 mph bike speed)

### UEC Calibration

The University model mode choice was calibrated as part of the migration to VISUM.

This line was added to the University tab in `/unimodel/ctlfiles/UniversityTourModeChoice.xls`:

![](images/University-mode-choice-calib.png)

| Field | Value | Explanation |
|-------|-------|-------------|
| No | 280 | Next integer in sequence, should be unique value |
| Token | (blank) | Not defining a token |
| Description | VISUM calibration adjustment||
| Filter | (blank) | applies to all markets/modes |
| Formula for variable | 1.0 | no variables used |
| DRIVEALONEFREE | 0.1663 | DA calibration adjustment |
| DRIVEALONEPAY | 0.1663 | _same as above_ |
| SHARED2GP | 0.1557 | HOV 2 calibration adjustment |
| SHARED2PAY | 0.1557 | _same as above_ |
| SHARED3GP | 0.0599 | HOV 3 calibration adjustment |
|SHARED3PAY | 0.0599 | _same as above_ |
| WALK | 0.0928 | Walk calibration adjustment |
| BIKE | -0.1810 | Bike calibration adjustment |
| WALK_LOC | -1.5564 | Walk to Local Bus calibration adjustment|
| WALK_PRM | 0.00 | Not used |
| PNR | 0.00 | Not used |
| KNR | 0.00 | Not used |

The calibrated values are the result of an iterative process. Initially, the values on this line are the natural log of the target mode share for University model trips (from the Emme model) divided by the current mode share. After updating the UEC, the model is run again and new adjustments are calculated using current mode shares from the latest run. The number used in the UEC is the sum of the adjustments from each iteration, so that the 2nd iteration uses the sum of adjustments from iterations 1 and 2 and so on.



## Documentation

The original model and updates are documented in 3 technical memos:

- [Tour-Based University Student Travel Model Development and Use (4.2)](https://github.com/tlumip/CALM/blob/main/_resources/documents/University%20Final%20Tech%20Memo%204.2.pdf) (Student market only) contains:
  - Model Description
  - Model Estimation procedures
  - Inputs and Survey Processing
  - A User's Guide describing the input and output files
- [Faculty/Staff Modeling Additions to University Model (4.3)](https://github.com/tlumip/CALM/blob/main/_resources/documents/University%20Final%20Tech%20Memo%204.3.pdf) contains:
  - Faculty/Staff survey processing
  - Descriptions of additional models for faculty/staff travel
  - Changes to the input and output files
- [University Parking Lot Choice Model Development and OSU Model Calibration (4.4)](https://github.com/tlumip/CALM/blob/main/_resources/documents/University%20Final%20Tech%20Memo%204.4.pdf) contains:
  - Input data, model estimation, and calibration of parking lot choice model
  - Instructions for running the model and creating/updating parking scenarios

## Future Enhancements

The University model could be updated to accept OMX matrix inputs directly. Currently, ZMX files are prepared solely for the University model.
