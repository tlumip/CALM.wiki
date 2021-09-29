This page lists input files and their data dictionaries (if applicable) for the following inputs:

- [TAZs](#taz-inputs)
- [Additional Land Use Inputs](#additional-land-use-inputs)
- [Networks](#networks)
- [JEMnR Inputs](#jemnr-inputs)
- [University Model Inputs](#university-model-inputs)
- [Commercial Vehicle Model Inputs](#commercial-vehicle-model-inputs)
- [External Model Inputs](#external-model-inputs)
- [Miscellaneous Inputs](#miscellaneous-inputs)


## TAZ Inputs

Traffic Analysis Zone (TAZ) data is stored in 3 CSV files:

| File Name              | Description              | Folder Location | File Type | Data Dictionary |
|:----------------------:|:------------------------:|:---------------:|:---------:|:---------------:|
|taz.csv                 |JEMnR TAZs                | inputs/         | CSV       | [Link](#taz-data-dictionary) |
|taz_census.csv          |JEMnR TAZs                | inputs/         | CSV       | [Link](#taz-data-dictionary) |
|tazData.csv             |University model TAZs     | unimodel/       | CSV       | [Link](#unviersity-taz-data-dictionary) |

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

## University Model Inputs

| File Name              | Description              | Folder Location | File Type | Data Dictionary |
|:----------------------:|:------------------------:|:---------------:|:---------:|:---------------:|
|ss11pRVMPOwithzeros.csv |2011 ACS PUMS Person File | unimodel/       | CSV       | Link            |
|ss11hRVMPOwithzeros.csv |2011 ACS PUMS Household File | unimodel/       | CSV       | Link            |
|persons.csv             |Synthetic population person file | unimodel/       | CSV       | Link            |
|households.csv          |Synthetic population household file | unimodel/       | CSV       | Link            |
|tazData.csv             |University model TAZs | unimodel/       | CSV       | [Link](#unviersity-taz-data-dictionary)    |
|Parking_Capacity.csv    |Parking Capacity data file | unimodel/       | CSV       | [Link](#university-parking-capacity-data-dictionary) |

## Commercial Vehicle Model Inputs

## External Model Inputs

## Miscellaneous Inputs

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

Source: _JEMnR Model User's Guide, Table F-4_

### University Parking Capacity Data Dictionary

University parking lots are coded in the Parking_Capacity.csv file. Each row defines spaces in a TAZ by lot type and space type. There can be multiple kinds of lots or spaces allocated to different groups (multiple rows) in a TAZ.

| Attribute | Definition |
|-----------|------------|
| TAZ | TAZ ID |
| informalLot | 1 - Yes, Informal Lot <br/> 0 - No  |
| spaceType | 0 - Faculty/Staff<br/> 1 - Students<br/> 2 - Visitors  |
| spaces | Number of Spaces |
| terminalTime | Terminal Time (in minutes) |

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
