To set up a model run or create a scenario, start by making a copy of the `template` folder. This ensures that the source code is preserved for a baseline run and allows any modification needed for scenario runs.

## Check Settings

Check all of the files where settings are stored to ensure proper setup. See [Settings] page.

## Modifications

Possible modifications for scenario runs include:
  - edit socioeconomic data in the TAZ file
  - change network coding in the input VISUM version file
  - alter transit routes, stops, frequency (headway), in the input VISUM version file
  - modify mode choice constants
  - adjust <abbr title="Utility Expression Calculator">UEC</abbr>s in the University model

## Run the Model

To run the model, open the folder created for the desired scenario or current run. Double-click RunModel.bat to start the batch file.

Alternatively, open a command prompt in the current directory (in Windows Explorer, type `cmd` in the location bar) and type `RunModel.bat` to start the batch file. This also keeps the command prompt window open, allowing error messages to be read.
