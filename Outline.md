# CALM Documentation Outline

## Guides

- [x] Getting Started
- [x] RunModel batch file
- [x] Network Data
  - VISUM Attributes
  - Auto + Transit Network Coding
  - Walk/Bike Network Coding
- [ ] TAZs and Socioeconomic Data
  - TAZ attributes
  - Editing Land Use Data
- [ ] Model Parameters
  - Listing of parameters, coefficients, factors, etc. used in JEMnR models
  - CVM and External model settings
- [ ] Analyzing Model Outputs
  - Reporting script (excludes University model outputs)
  - OMX skims and demand matrices
  - VISUM version file outputs: by time period (daily + PM peak)
  - Links: Auto volumes, transit volumes by link
  - Line Routes: transit boardings by lines
  - Line Route Items: transit boardings by stop
  - Computing/exporting total mode share, VMT, VHT
- [ ] Troubleshooting and Debugging
  - Common errors: wrong path(s), R version mismatch (> v3.5), University model incomplete, server error (VISUM license not available)


## Model Description

- System Design
- Model Steps
- Model Outputs
  - Location and format of outputs from VISUM, JEMnR, and University model (trips, parking)

## Appendices
- University Model
  - Note the SOABM wiki Major University Model page is based on CALM's University model
  - TAZ, population, and supporting input data (parking, university space)
  - Model Design
  - Model Steps
- Migration from Emme to VISUM
  - Describe ODOT's process of importing Emme network
  - Notable differences between software (per-lane vs. directional capacity, stick network vs. GIS line network, turns, VDF, transit settings)
  - Describe changes made to the network to improve alignment between Emme and VISUM results

*******

Topics covered:

## Home page
  - introduction, general model description, etc.
  - JEMnR background

## Computing environment and software requirements
  - Model was tested on Windows Server 2019 Standard build 1809, 2x 2.6 GHz Intel Xenon processors, 224 GB RAM
  - VISUM software requirements
  - dependencies + where to find
  - note on R version < 3.5 and RData files
  - Required R packages + how to install

## System Design
  - details of software implementation (batch setup, model runner scripts, etc.)
  - RunModel batch
  - VISUM Runner (Python)
  - University model
  - folder layout
  - model schematic and steps, finalized flow chart
  - Why move from Emme to VISUM?

## Network
  - data dictionary/important attributes
  - coding Link Type + VDF
  - coding transit network
  - Walk/bike network

## Transportation Analysis Zones (TAZs)
  - data dictionary/important attributes for: taz.csv
  - data sources

## Other Inputs
  - data dictionary + sources for: sqft.csv, puma/pums csv, ModeCalib, lodging, busPeriodFactors
  - Synthetic population
  - External model select links
  - CVM inputs

## Model settings and configuration
  - Settings.csv
    - Note any (re)moved settings
  - University model properties
  - VISUM Runner options/properties: path to version file

## RunModel batch – how to run the model
  - Step through the batch file
  - Batch file options: number of iterations, paths to dependencies
  - Table of tokens used in the R and VISUM runner scripts

## Skimming – network preparation, generating LOS skims in VISUM, settings, assumptions, etc.
  - Auto skims: t0 on connectors, free-flow speed assumptions, allowed paths (no U-turns)
  - Transit skims: time profile = headway, VISUM headway-based transit skim, dwell time assumption (from Emme), run times use TTFs from Emme
  - Walk + Bike Skims: change from igraph/Emme to VISUM

## JEMNR – model components, inputs, outputs, settings
  - JEMnR components: get inputs, trip generation, accessibility, destination choice, mode choice, allocation/Time of Day
  - Inputs: taz inputs, model coefficients, skims (OMX => RData)
  - Outputs: demand matrices for assignment (auto + transit) as OMX
  - Also: Commercial Vehicle Model and SWIM (external model)

## University Model – inputs, outputs, model steps, UECs, settings, etc.
  - properties file
  - Batch file
  - TourModeChoice UEC updated

## Auto Assignment – settings, VDF functions, etc.
  - VDFs imported from Emme, link type determines VDF
  - Convergence

## Transit Assignment
  - run times use TTFs from Emme + uncongested travel times

## Troubleshooting and Debugging
  - Common errors: wrong path(s), R version mismatch (> v3.5), University model incomplete, server error (VISUM license not available)  

## Analyzing model outputs
  - Reporting script (excludes University model outputs)
  - OMX skims and demand matrices
  - VISUM version file outputs: by time period (daily + PM peak)
    - Transit only included in peak file if peak/off-peak transit assignment is enabled in Settings.csv
  - Links: Auto volumes, transit volumes by link
  - Line Routes: transit boardings by lines
  - Line Route Items: transit boardings by stop
  - Computing/exporting mode share, VMT, VHT

Notes:
  - can use University and JEMnR documentation for useful information + what has been changed/updated

## External Links

- [Oregon Statewide Integrated Model (SWIM)](https://github.com/tlumip/tlumip/wiki) External Model
- SOABM
- R software
- open matrix
