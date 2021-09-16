The CALM model mixes the JEMnR demand model with the turnkey model design from Southern Oregon Activity-based Model (SOABM) utilizing PTV VISUM for the network supply model. A single batch file runs all model components.

## Folder Structure

  - **dependencies**
  - **template**
    - :file-folder: access
    - :file-folder: inputs
    - :file-folder: modec
    - :file-folder: outputs
    - :file-folder: peaking
    - :file-folder: pregen
    - :file-folder: rcode
    - :file-folder: resultsAnalysis
    - :file-folder: tripdist
    - :file-folder: tripgen
    - :file-folder: unimodel
    - :file-folder: visum
    - RunModel.bat
    - VISUM_Runner.py
    - debug.log
    - functiontable.csv
    - modelReport.html
    - modelRunner.R

| Top level       | Secondary | Description |
|-----------------|-----------|-------------|
| **dependencies**|           | Unzipped SOABM dependencies |
| **template**    |           | Standard model setup and source code|
|      \|-        | access    | JEMnR accessibility |
|      \|-        | inputs    | JEMnR inputs |


| Directory     | File      | Description |
|---------------|-----------|-------------|
| **access**    | | |
| **inputs**    | taz.csv | |
| "             | ModeCalib.csv| JEMnR Mode Choice constants|
| **modec** |||
| **outputs** |||
| **peaking** |||
| **pregen** |||
| **rcode** ||JEMnR source code |
| **resultsAnalysis** ||JEMnR Reporting output|
| **tripdist** |||
| **tripgen** |||
| **unimodel** ||University model inputs/outputs|
| **visum** || VISUM input version file and procedures|
