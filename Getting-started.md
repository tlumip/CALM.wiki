The CALM model is a collection of different travel modeling components.  The core components of the model system are:
  - JEMnR – ODOT’s trip-based household travel demand model, implemented in R.
  - VISUM and Python – Zone and network data management, as well as network skimming and assignment procedures.
  - University model - a tour-based model implemented in Java, using the CT-RAMP Common Modeling Framework (CMF) library of tools.
  - Commercial vehicle model (CVM) – ODOT’s trip-based commercial vehicle model implemented in R.
  - External model – ODOT’s external travel model based on select link analysis flows from SWIM at each model external station location, implemented in R.

The model system is run from a DOS batch program, [RunModel.bat](RunModel-batch-file).

### Hardware Requirements

The modeling machine must be capable of running VISUM 20, but this model does not otherwise require extensive machine resources.

### Software Requirements
The model is configured to run on Windows, and uses VISUM, Python, Java, and R.  To ease installation and setup, complete installations of Python, Java, and R are included in a [software dependency package](#Software-Dependencies) and are used when running the model.

* Python is VISUM’s preferred scripting tool, Java is used for the University model, and R is used for JEMnR, the commercial vehicle model, and the external model.  The software dependency package includes the required third-party libraries as well.  
* VISUM is a commercial transport modeling software package developed by PTV.

## Model Setup

First, download the model program files from GitHub. It is best to clone the GitHub repository [CALM](https://github.com/tlumip/CALM) to the machine that the model is going to be run, either via the [GitHub Desktop](https://desktop.github.com/) software or via command line with git installed. Cloning allows for easy updates by `pull`ing down newer changes or `push`ing up local changes. Alternatively, GitHub offers a simple [ZIP download](https://github.com/tlumip/CALM/archive/refs/heads/main.zip) but this does not include git's version control features.

To clone with GitHub desktop, first sign in with a GitHub.com account with access to the repository. Click on File, then Clone a repository. Search for `tlumip/CALM`, click on the correct result, and select a local folder location. Click Clone to start the download.

![](images/GitHub-Desktop-clone.png)

If using a command line, follow the directions below. Otherwise, skip to [Software Dependencies](#software-dependencies).

```
# open a dos prompt, navigate to or create the desired directory, and type:
git clone https://github.com/tlumip/CALM.git

```

The CALM repository is currently private and requires user authentication to be cloned. When using the command line, [GitHub requires users to authenticate](https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/about-authentication-to-github#authenticating-with-the-command-line) using a Personal Access Token over HTTPS or public/private keys via SSH. Username and Password authentication is no longer allowed.

## Software Dependencies

Complete installations of specific versions of Python, Java, and R are kept in a "dependency package." This ensures that the correct version of software is always available to the model directory regardless of software installed elsewhere on the computer. CALM uses the same dependency package developed for Southern Oregon Activity-based Model (SOABM), which includes the following software packages:

- Java JDK 1.8.0_111
- ~~Pandoc~~ _(SOABM visualizer requirement, but not used in CALM)_
- Python 2.7.3
- Python 3.7.4
- R 3.4.1

Neither git clone nor the GitHub ZIP file include the contents of the `dependencies` folder. The dependencies are the same as those in SOABM and can be copied if available locally or obtained from the [SOABM](https://github.com/RSGInc/SOABM) GitHub repository. A direct download of [`dependencies.zip`](https://github.com/RSGInc/SOABM/blob/master/dependencies.zip) is available as well.

On initial checkout/download, the user will need to:

  - Expand `dependencies.zip` into a directory at the same level as the `template` folder since it will be used by multiple scenarios.
  - Create and rename a copy of the `template` folder to create a new scenario.

### Additional Software

**7-zip** is required to be installed in order to generate ZMX matrix files for the University model.

## File Structure
The directory structure for the CALM model consists of a software dependencies directory and a template model setup directory. The template directory can simply be copied to create a new scenario. The template directory structure is shown below. A brief description of the components of the directories follows.
### Template Model Directory
The [template directory](https://github.com/tlumip/CALM/tree/main/template) should have a file structure as shown below (all paths relative to the root directory):

![](images/Template-folder.png)

Following is a description of each folder:
```
root/
│
├── dependencies/
│   ├── jdk1.8.0_111/ – Java installation directory
│   ├── Pandoc/ - used only in SOABM
│   ├── Python27/ – Python 2.7 installation directory
│   ├── Python37/ – Python 3.7 installation directory
│   └── R-3.4.1/ – R installation directory
│
└── template/
    ├── RunModel.bat – Script used to run model
    ├── modelRunner.R - Script for running JEMnR model components
    ├── VISUM_Runner.py - Script for skimming and assignment via VISUM API
    ├── functiontable.csv - List of R scripts to source for necessary JEMnR functions
    ├── access/ - JEMnR intermediate files for accessibilities
    ├── inputs/ - JEMnR inputs including settings and TAZ data
    ├── modec/ - JEMnR intermediate files for mode choice
    ├── outputs/ - skims, demand matrices, and loaded VISUM networks
    ├── peaking/ - JEMnR intermediate files for P-A to O-D and TOD
    ├── pregen/ - JEMnR intermediate files
    ├── rcode/ - JEMnR source code
    ├── resultsAnalysis/ - support files for JEMnR HTML model report
    ├── tripdist/ - JEMnR intermediate files for trip distribution
    ├── tripgen/ - JEMnR intermediate files for trip generation
    ├── unimodel/ - University model inputs, scripts, Java binary
    └── visum/ - input version file and procedures

```


## Creating and Running a new Scenario

To create and run a new model scenario (run), do the following:  
1. Ensure the required dependencies folder is in place. See [Software Dependencies](#software-dependencies) for details.
2. Create a scenario folder by duplicating `template` and renaming the new folder. Every scenario is contained within its own folder, with a unique name. The dependencies folder must be next to the scenario folder since it is referenced in the RunModel.bat via ..\dependencies.
3. Edit the necessary input files for the scenario:
   1. Network – If there are network revisions for the scenario, edit the `visum/CALM.ver` file in VISUM. Set [connector times](Auto-Network#centroid-connector-times) with the included procedure or manually, or enable the [automated procedure](Properties#added-settings) in Settings by changing `setConnectorTimes` to TRUE.
   2. TAZ land use data – If there are population, employment, or other zone related revisions, edit `inputs/taz.csv`
   3. If any edits are made in the version file, the user should ensure that the revised version file passes all relevant Network checks under the Calculate -> Network check function in Visum.  All checks may not be necessary. Typically the user should be able to ensure the follow checks complete without issue:
      - Isolated nodes
      - Zones not connected for PrT
      - Check network consistency (for all auto modes)
      - Dead-end roads PrT (for all auto modes)
      - Links without succeed. link (for all auto modes)
      - Links with Capacity PrT = 0 or V<sub>0</sub> = 0
5. Model setup – If desired, set the number of feedback iterations in the RunModel.bat file.
7. Open a DOS command prompt in the scenario folder: clear the location bar, then type `cmd` and hit enter to launch the command prompt or via Shift + Right click then Open Command Window Here (or "Open PowerShell Window Here")
8. Type `RunModel.bat` in the DOS window and hit enter to run the model (if in PowerShell type .\RunModel.bat). Prior to running the RunModel.bat file the user can consider if any changes to the bat file are needed such as the number of iterations. More information on making changes to the bat file can be found on the [RunModel batch file](RunModel-batch-file) page.
