The Commercial Vehicle Model is a 3-step travel model that predicts non-Home-based trips made by commercial vehicles.

## Inputs

This model uses the same TAZ employment data as the Home-based models, plus trip generation and attraction rates and gravity model friction factors specifically for commercial vehicles. The model input files and their formats are described on the [Model Inputs page](Model-Inputs#commercial-vehicle-model-inputs).

## Running the Commercial Vehicle Model

In order to run the model, input files should be checked and the following entries in `settings.csv` should be confirmed:

  - _runCommercialVehicleModel_ should be set to TRUE.
  - _maxIter_Commercial_ should be set to the desired number of iterations. The default in the JEMnR documentation is 5 iterations and CALM currently runs 20 iterations.
  - _CVMFactor_ is a single factor used to multiply CVM trips.

The model runs as part of the normal JEMnR model flow.

## Documentation
The Commercial Vehicle Model is documented in the [JEMnR Model Documentation](https://github.com/tlumip/CALM/blob/main/_resources/documents/Final_JEMnR%20Model%20User's%20Guide.pdf) in Appendix E on page 149.
