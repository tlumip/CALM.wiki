This page lists input files and their data dictionaries (if applicable) for the following inputs:

- [TAZs](#taz-inputs)
- [Additional Land Use Inputs](#additional-land-use-inputs)
- [Networks](#networks)
- [JEMnR Inputs](#jemnr-inputs)
- [University Model Inputs](#university-model-inputs)
- [Commercial Vehicle Model Inputs](#commercial-vehicle-model-inputs)
- [External Model Inputs](#external-model-inputs)
- [Skims](#skims)


## TAZ Inputs

Traffic Analysis Zone (TAZ) data is stored in 3 CSV files:

| File Name              | Description              | Folder Location | File Type | Data Dictionary |
|:----------------------:|:------------------------:|:---------------:|:---------:|:---------------:|
|taz.csv                 |JEMnR TAZs                | inputs/         | CSV       | [Link](#taz-data-dictionary) |
|taz_census.csv          |JEMnR TAZs                | inputs/         | CSV       | [Link](#taz-data-dictionary) |
|tazData.csv             |University model TAZs     | unimodel/       | CSV       | [Link](#university-taz-data-dictionary) |

To update TAZ data for a scenario run, all 3 files must be updated and any existing copies of `SynPop_StdLst.RData` and `SynPop_StdFacLst.RData` in the `inputs` folder need to be deleted before running. Not doing this can result in TAZ data being overwritten by older data.

### Zone IDs

| Type     | TAZ ID / Node ID range | Number of Zones |
|----------|------------------------|-----------------|
| External | 1 - 23                 | 23              |
| Internal | 100 - 1293             | 930             |


## Additional Land Use Inputs

| File Name              | Description              | Folder Location | File Type | Data Dictionary |
|:----------------------:|:------------------------:|:---------------:|:---------:|:---------------:|
|sqft.csv                | Shopping center square footage | inputs/     | CSV       | [Link](#sqft-data-dictionary) |
|districts.csv           | School Enrollment              | inputs/     | CSV       | [Link](#school-districts-data-dictionary) |
|lodging.csv             | Lodging/Hotel Rooms            | inputs/     | CSV       | [Link](#lodging-data-dictionary) |

## Networks

The [highway network](Auto-Network) and [transit routes](Transit-Network) are stored in the input VISUM version file (`visum/CALM.ver`).

## JEMnR Inputs

| File Name              | Description              | Folder Location | File Type | Data Dictionary |
|:----------------------:|:------------------------:|:---------------:|:---------:|:---------------:|
|settings.csv            | Model Settings           | inputs/         | CSV       | See [Properties](Properties#jemnr-settings-file) |
|ModeCalib.csv           | Mode Choice constants    | inputs/         | CSV       | [Link](#jemnr-mode-choice-constants) |
|pandrBusPeriodFactors.csv| Park-n-Ride Bus Period Factors| inputs/   | CSV       | [Link](#jemnr-pnr-bus-factors) |
|pandrVehiclePeriodFactors.csv| Park-n-Ride Vehicle Period Factors| inputs/   | CSV       | [Link](#jemnr-pnr-vehicle-factors) |


## University Model Inputs

| File Name              | Description              | Folder Location | File Type | Data Dictionary |
|:----------------------:|:------------------------:|:---------------:|:---------:|:---------------:|
|ss11pRVMPOwithzeros.csv |2011 ACS PUMS Person File | unimodel/       | CSV       | Link            |
|ss11hRVMPOwithzeros.csv |2011 ACS PUMS Household File | unimodel/       | CSV       | Link            |
|persons.csv             |Synthetic population person file | unimodel/       | CSV       | [Link](#university-person-file)            |
|households.csv          |Synthetic population household file | unimodel/       | CSV       | [Link](#university-household-file)             |
|tazData.csv             |University model TAZs | unimodel/       | CSV       | [Link](#university-taz-data-dictionary)    |
|Parking_Capacity.csv    |Parking Capacity data file | unimodel/       | CSV       | [Link](#university-parking-capacity-data-dictionary) |

## Commercial Vehicle Model Inputs

| File Name              | Description              | Folder Location | File Type | Data Dictionary |
|:----------------------:|:------------------------:|:---------------:|:---------:|:---------------:|
| nonWorkAttr.csv        |Non-work Trip Attraction Rates | inputs/cvm/      | CSV       | [Link](#commercial-vehicle-trip-production-and-attraction-rates)   |
| nonWorkFriction.csv    |Non-work Friction Factors | inputs/cvm/       | CSV       | [Link](#commercial-vehicle-friction-factors)            |
| nonWorkProd_IntraTrips.csv |Non-work Trip Production Rates | inputs/cvm/      | CSV       | [Link](#commercial-vehicle-trip-production-and-attraction-rates)            |
| TOD_Car.csv |Car Time-of-Day distribution | inputs/cvm/       | CSV       | [Link](#commercial-vehicle-tod-distribution)            |
| TOD_MUTruck.csv |MUT Time-of-Day distribution | inputs/cvm/       | CSV       | [Link](#commercial-vehicle-tod-distribution)          |
| TOD_SUTruck.csv |SUT Time-of-Day distribution | inputs/cvm/       | CSV       | [Link](#commercial-vehicle-tod-distribution)          |
| workAttr.csv        |Work Trip Attraction Rates | inputs/cvm/      | CSV       | [Link](#commercial-vehicle-trip-production-and-attraction-rates)          |
| workFriction.csv    |Work Friction Factors | inputs/cvm/       | CSV       | [Link](#commercial-vehicle-friction-factors)             |
| workProd_IntraTrips.csv |Work Trip Production Rates  | inputs/cvm/       | CSV       | [Link](#commercial-vehicle-trip-production-and-attraction-rates)    |

## External Model Inputs

| File Name              | Description              | Folder Location | File Type | Data Dictionary |
|:----------------------:|:------------------------:|:---------------:|:---------:|:---------------:|
| TOD_Periods.csv        | Time of Day period definitions | inputs/   | CSV       | Link     |
| selectLinks.csv        | External Station traffic counts | inputs/externalModel/   | CSV       | [Link](#external-model-traffic-counts)     |
| SWIM_JEMnR_TAZ_CW.csv  | SWIM zone to TAZ crosswalk | inputs/externalModel/ | CSV | [Link](#external-model-zone-crosswalk) |
| InternalZones.txt | SWIM zones in JEMnR subarea | inputs/externalModel/ | Text | One zone per line (no header) |


## Skims

Skimmed network distances and travel times from VISUM are an input to the demand model. Skim matrices are stored in `outputs/matrices` in files named by mode and time of day. See the [Model Outputs](Model-Outputs#skims-and-demand-matrices) page for details.

## Input File Data Dictionaries

### TAZ Data Dictionary

| Attribute | Definition |
|-----------|------------|
| TAZ | TAZ ID |
| HHBASE | Households |
| POPBASE | [Total Population](#total-population) |
| GQPOPBASE| Group Quarters Population |
| AHHSBASE | Average Household Size |
| BGBASE | Block Group Number (12 digits) |
| HHS1BASE| Proportion of Households of Size 1 |
| HHS2BASE| Proportion of Households of Size 2 |
| HHS3BASE| Proportion of Households of Size 3 |
| HHS4BASE| Proportion of Households of Size 4 |
| HHI1BASE| Proportion of Households of Income 1 |
| HHI2BASE| Proportion of Households of Income 2|
| HHI3BASE| Proportion of Households of Income 3|
| HHI4BASE| Proportion of Households of Income4 |
| AGE1BASE| Proportion of Households with Head of Household in Age class 1 |
| AGE2BASE| Proportion of Households with Head of Household in Age class 2|
| AGE3BASE| Proportion of Households with Head of Household in Age class 3|
| AGE4BASE| Proportion of Households with Head of Household in Age class 4|
| EMPBASE| Total Employment |
| AFREMP| Agriculture and Forestry (NAICS 000000 - 119999) |
| MINEMP| Mining (NAICS 210000 - 219999) |
| CONEMP| Construction (NAICS 230000 - 239999) |
| MFGEMP| Manufacturing (NAICS 310000 - 339999, 511000 - 512999) |
| TCPEMP| Transportation, Communication, and Public Utilities (NAICS 220000 - 229999, 480000 - 499999 ) |
| WSTEMP| Wholesale (NAICS 420000 - 430000) |
| RETEMP| Retail (NAICS 440000 - 459999) |
| FINEMP| Financial, Insurance, and Real Estate (NAICS 520000 - 531999, 550000 - 559999 ) | |
| GVTEMP| Government (NAICS 920000 - 929999 ) |
| SVCEMP| Service (NAICS 515000 - 519999, 532000 - 549999, 560000 - 819999) |
| SCHEBASE | Total School Enrollment |
| COLEBASE | [College Vehicle Trips](#college-vehicle-trips)  |
| UGB | Urban Growth Boundary |
| IN1995MODL| |
| percentSingleFamilyDetached| |
| intersections | Number of Intersections within a half mile |
| parkAcres| |
| autoWalkTime| out-of-vehicle walk time |
| LOTZONE| TAZ ID for park-and-ride lot used by travelers from this zone |
| shortTermParkingCost| Short-term parking cost |
| longTermParkingCost| Long-term parking cost |
| peakHhCov | % of Households w/in a quarter mile of transit service (peak) |
| offPeakHhCov | % of Households w/in a quarter mile of transit service (off-peak) |
| peakEmpCov | % of Employment w/in a quarter mile of transit service (peak) |
| offPeakEmpCov | % of Employment w/in a quarter mile of transit service (off-peak) |

### Calculations for Zonal Attributes

#### Total Population

```
POPBASE = (AHHSBASE * HHBASE) + GQPOPBASE
```

#### College Vehicle Trips

For 4-year Universities: `2.5 * total enrollment`

For 2-year Community College: `1.5 * total enrollment`

### JEMnR Mode Choice Constants

The ModeCalib.csv file uses the following format:

| (blank) | hbw | hbs | hbr | hbo | nhbw | nhbnw | hbcoll |
|---------|-----|-----|-----|-----|------|-------|--------|
| driveAlone ||||||||
| drivePass ||||||||
| pass ||||||||
| busWalklowInc ||||||||
| busWalkmidInc ||||||||
| busWalkhighInc ||||||||
| bike ||||||||
| walk ||||||||
| driveAlonelowInc ||||||||
| driveAlonemidInc ||||||||
| driveAlonehighInc ||||||||
| drivePasslowInc ||||||||
| drivePassmidInc ||||||||
| drivePasshighInc ||||||||
| passlowInc ||||||||
| passmidInc ||||||||
| passhighInc ||||||||
| parkAndRideBuslowInc ||||||||
| parkAndRideBusmidInc ||||||||
| parkAndRideBushighInc ||||||||

This file can be used to further calibrate JEMnR model mode shares. To adjust from current mode share to a target mode share, an appropriate adjustment is the current constant plus the natural log of the target mode share (percent) divided by the current share. To double the bike mode share in scenario testing, ln(2) was added to each constant in the bike row of this file.  

For the University model, a similar calibration can be performed inside [Utility Expression Calculator (UEC)](University-Model#uec-calibration) files.

### JEMnR PNR Bus Factors

### JEMnR PNR Vehicle Factors

### University Person File

| Attribute | Definition | Source |
|-----------|------------|--------|

### University Household File

| Attribute | Definition | Source |
|-----------|------------|--------|

### University TAZ Data Dictionary

| Attribute | Definition | Source |
|-----------|------------|--------|
|TAZ	|TAZ ID for the zone (non-sequential JEMnR TAZ)	|JEMnR TAZ |
|TD	|Not Used	|0 |
|SF	|Number of Single Family households in the zone 	|HHBASE*PSFD |
|Duplex | Number of Duplexes in the zone | 0 |
|MF | Number of Multi-Family households in the zone |HHBASE - SF |
|MH | Number of Mobile Homes in the zone | 0 |
|TotalHH |Total number of households in the zone |HHBASE |
|OthDur_Emp |Number of employees working in non-food durable goods manufacturing|MFGEMP|
|OthNonDur_Emp |Number of employees working in non-durable goods manufacturing |0|
|Constr_Emp |Number of employees in the construction industry| CONEMP|
|TCU_Emp |Number of employees working in transportation, communications, and utilities |TCPEMP|
|Wholesale_Emp |Number of employees working in wholesale |WSTEMP |
|FIRE_Emp |Number of employees working in finance, insurance, or real estate |FINEMP |
|GenRetail_Emp |Number of employees working at retail establishments that are local attractors | RETEMP |
|GenServ_Emp | Number of employees working at service establishments that are local attractors | SVCEMP |
|MajRet_Emp |Number of employees working at retail establishments that are regional attractors |0 |
|MajSvc_Emp |Number of employees working at service establishments that are regional attractors|0 |
|TempGrp_Emp |Number of employees working in temporary housing (i.e. hotels, motels, etc.) |0 |
|Lumber_Emp |Number of employees working in the lumber industry | 0 |
|Mining_Emp |Number of employees working in the mining industry |MINEMP |
|Federal_Emp |Number of federal government employees |GVTEMP |
|StateLocGov_Emp |Number of state and local government employees |0 |
|StateLocEduc_Emp |Number of state and local education employees |0 |
|Agric_Emp |Number of employees working in agriculture |AFREMP |
|Other_Emp |All other employees| 0|
|TotalEmp |Total employment| Sum of employment|
|GQ |Number of group quarters housing units |Census block group data and university land-use inventory |
|GQType |Type of group quarters housing: 1=Major University GQ<br/> 2=Non-major university GQ<br/> 3 = Military GQ<br/> 4 = Other GQ | University land-use inventory, assumed other for non-university GQ |
|universitySqFt |Number of square feet of OSU useable space |University land-use inventory |
|universitySqFtClass |Number of square feet of OSU classroom space |University land-use inventory |
|universitySqFtOffice |Number of square feet of OSU office space |University land-use inventory |
|universitySqFtRec |Number of square feet of OSU recreational space |University land-use inventory |

Source: _[JEMnR Model User's Guide](https://github.com/RSGInc/CALM/blob/main/_resources/documents/Final_JEMnR%20Model%20User's%20Guide.pdf), Table F-4_

### University Parking Capacity Data Dictionary

University parking lots are coded in the Parking_Capacity.csv file. Each row defines spaces in a TAZ by lot type and space type. There can be multiple kinds of lots or spaces allocated to different groups in a TAZ (many rows to one TAZ).

| Attribute | Definition |
|-----------|------------|
| TAZ | TAZ ID |
| informalLot | 1 - Yes, Informal Lot <br/> 0 - No  |
| spaceType | 0 - Faculty/Staff<br/> 1 - Students<br/> 2 - Visitors  |
| spaces | Number of Spaces |
| terminalTime | Terminal Time (in minutes) |

### Commercial Vehicle Trip Production and Attraction Rates

All of the work and non-work trip production and attraction rate files use the following format:

|(blank)|Car|SU Truck|MU Truck|
|---------------|-----|-----|-----|
|Agr_Forest     ||||
|Mining         ||||
|Construction   ||||
|Manufacturing  ||||
|Transp_Comm_PU ||||
|Wholesale      ||||
|Retail         ||||
|Financial      ||||
|Service        ||||
|Government     ||||

### Commercial Vehicle Friction Factors

The CVM friction factor is calculated as:

![](images/CVM-friction-eq.png)

where _b_, _r_, _s_, _q_ are friction factors from the input file and _t_ is skimmed travel time between zone _i_ and _j_.

The work and non-work friction factor input files use this format:

|(blank)|Car|SU Truck|MU Truck|
|-------|---|--------|--------|
| b ||||
| r ||||
| s ||||
| q ||||

### Commercial Vehicle TOD Distribution

The Time-of-Day distribution files use the following format:

| Time | From Work to Visit | From Visit to Work | Visit to Visit |
|------|--------------------|--------------------|----------------|
| 0 ||||
|30 ||||
|100 ||||
|130 ||||
| _in half-hour increments, 24-hour HHMM format_ ||||
|2300||||
|2330||||


### External Model Time of Day Periods

| Attribute | Definition |
|-----------|------------|
| Period    | Text period name |
| StartTime | Period start in HHMM format [00-23][00-59] |
| EndTime   | Period end in HHMM format |
| Description | Text description |


### External Model Traffic Counts

| Attribute | Definition |
|-----------|------------|
|FROMNODE   | A node ID  |
|TONODE     | B node ID  |
|DIRECTION  | "IN" or "OUT" |
|STATIONNUMBER | Count Station |
|AutoAWDT| Auto Count |
|TruckAWDT| Truck Count |
|AWDT_YEAR| Count Year |
|GrowthRate| Growth Rate |
|pm1^DirPdFactor| PM Peak factor |

### External Model Zone Crosswalk

| Attribute | Definition |
|-----------|------------|
| SWIMZONE  | SWIM Zone ID |
| LOCALZONE | JEMnR TAZ ID |
| LOCALPCT  | % of local zone in SWIM zone |
| SWIMPCT   | % of SWIM zone overlapping local zone |

### Sqft Data Dictionary

sqft.csv contains a list of regionally-significant shopping centers.

| Attribute | Definition |
|-----------|------------|
| TAZ       | TAZ ID |
| NAME      | Shopping center name |
| SQFT_BLDG | Building square feet |
| RETEMP    | Retail Employment |

### School Districts Data Dictionary

School enrollment data is stored in districts.csv. For each TAZ, this file defines the TAZ where students attend school. Enrollment is coded in the zone where the school is located.

| Attribute | Definition |
|-----------|------------|
|zone| TAZ ID |
|sch| |
|ga| |
|ugb| Urban Growth Boundary |
|elem| TAZ ID for Elementary School (where students residing in this zone attend) |
|middle| TAZ ID for Middle School |
|high| TAZ ID for High School |
|transitDistricts| [Transit District ID] |
|elemEnrl| Elementary School Enrollment (attend school in this zone) |
|middleEnrl| Middle School Enrollment |
|highEnrl| High School Enrollment |

### Lodging Data Dictionary

Hotel room data is stored in lodging.csv. Each record is a different hotel.

| Attribute | Definition |
|-----------|------------|
| NAME      | Hotel Name |
| ROOMS     | Number of Guest Rooms |
| TAZ       | TAZ ID |

## PUMS Inputs

### PUMS Variable Data Dictionary

PUMS variables and codes can be found at the Census Bureau [PUMS website](https://www.census.gov/programs-surveys/acs/microdata/documentation.html).
