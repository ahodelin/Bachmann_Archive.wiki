# Testing of SED-ML files

Testing of generated SED-ML files in a different environment or tool is of great importance to ensure reproducibility and interchangeability. This page describes the performed validation and testing tasks.

## Testing/interchangeability of validated SED-ML files
1. The created SED-ML file **SuppFig9.sedml**  to generate the plots for Supplementary Figure 9 were loaded into COPASI vers. 4.31 together with the SBML file. The generated plots can be found [here](https://github.com/ahodelin/Bachmann_Archive/tree/main/result/copasi_test).
2. The created SED-ML file **Fig4.sedml** to generate the plots for Figure 4 were loaded into SED ML Web tools together with the SBML file. The generated plots can be found [here](https://github.com/ahodelin/Bachmann_Archive/tree/main/result/swt_test). 

## Validation of SED-ML files in COMBINE Archive using [run.biosimulations/validate](https://run.biosimulations.org/utils/validate) [1]
After completion, the SED-ML files of the COMBINE Archive were validated using the Biosimulations SED-ML Validator, as described in [1]. 

Result:

## Testing of the COMBINE Archive using [run.biosimulations/run](https://run.biosimulations.org/run) [2]
The biosimulations/run functions is testing entire COMBINE Archives as described in [2]. This tool 
> determine(s) which tools are capable of executing your archive. [(RunBioSimulations documentation)](https://run.biosimulations.org/run)

Result:

## Testing of the COMBINE Archive using Tellurium
Tellurium is able to 
> Read a COMBINE archive and convert its contents to an inline Omex. [(Tellurium documentation)](https://tellurium.readthedocs.io/en/latest/notebooks.html#combine-inline-omex)

The results are described in the following **Colaboratory book**.


## References

[1] Shaikh, B. _et al._ SED-ML Validator: tool for debugging simulation experiments. arXiv preprint arXiv:2106.00844 (2021), [https://doi.org/10.1186/1752-0509-5-198](https://arxiv.org/abs/2106.00844)

[2] Shaikh, B. _et al._ RunBioSimulations: an extensible web application that simulates a wide range of computational modeling frameworks, algorithms, and formats bioRxiv:2021.03.05.433787v1 (2021), [https://doi.org/10.1101/2021.03.05.433787](https://www.biorxiv.org/content/10.1101/2021.03.05.433787v1)
