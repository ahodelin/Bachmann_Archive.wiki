# Validation of SED-ML files

## Validation of SED-ML files using [SED-ML WebTools](http://sysbioapps.spdns.org/SED-ML_Web_Tools)

All generated SED-ML files were first individually validated using the "Validate" function of [SED-ML WebTools](http://sysbioapps.spdns.org/SED-ML_Web_Tools/Home/Validate). 

1. upload SED-ML to be validated -> "Validate" tab
2. error message in case of invalid SED-ML files (for all files generated in tellurium, example shown for Figure 3)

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

![SEDKLValidation](https://user-images.githubusercontent.com/86002179/122831230-dd7b7280-d2e9-11eb-8b4b-ea1ce24143b8.png)
 
4. download modified and validated SED-ML file
5. use validated SED-ML files for downstream applications (COMBINE archive, [Testing](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Test))


## Validation of SED-ML files in COMBINE archive using [Biosimulations SED-ML Validator](https://run.biosimulations.org/utils/validate) [[1]](https://arxiv.org/abs/2106.00844)

After completion, the SED-ML files of the finalised COMBINE archive were validated using the Biosimulations SED-ML Validator, as described in [[1]](https://arxiv.org/abs/2106.00844).

## References

[1] Shaikh, B. _et al._ SED-ML Validator: tool for debugging simulation experiments. arXiv preprint arXiv:2106.00844 (2021), [https://arxiv.org/abs/2106.00844](https://arxiv.org/abs/2106.00844) 
