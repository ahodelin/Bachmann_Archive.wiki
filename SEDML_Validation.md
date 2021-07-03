# Validation of SED-ML files

## [SED-ML WebTools](http://sysbioapps.spdns.org/SED-ML_Web_Tools)

All generated SED-ML files were first individually validated using the "Validate" function of [SED-ML WebTools v2.4](http://sysbioapps.spdns.org/SED-ML_Web_Tools/Home/Validate). 

1. upload SED-ML to be validated -> "Validate" tab
2. error message for invalid SED-ML files (for all files generated in Tellurium, example shown for Fig3.sedml)

 ![SEDMLValidationError](https://user-images.githubusercontent.com/86002179/122831075-a1e0a880-d2e9-11eb-8b0c-6ff764119ff9.png)

| SED-ML file  | Result validation |
| ------------- | ------------- |
| DefaultSimulation.sedml | valid |
| Fig3.sedml | invalid |
| Fig4.sedml | invalid |
| Fig5.sedml | invalid |
| SuppFig9.sedml | invalid |
| SuppFig9_COPASI.sedml | invalid |

3. fix SED-ML file by clicking "Fix Common Errors"

![SEDMLValidation](https://user-images.githubusercontent.com/86002179/122831230-dd7b7280-d2e9-11eb-8b4b-ea1ce24143b8.png)
 
4. download modified and validated SED-ML file
5. manually modify file extension (.xml -> .sedml)
6. use validated SED-ML files for downstream applications ([COMBINE archive](https://github.com/ahodelin/Bachmann_Archive/wiki/Integration_COMBINE), [Testing](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Test))
