## Synopsis

The goal was to create SED-ML files that could be used to reproduce [selected experiments](https://github.com/ahodelin/Bachmann_Archive/wiki/Experimente) from Bachmann _et al._ [[1]](https://doi.org/10.1038/msb.2011.50) in combination with the [model selected by Group 2](https://github.com/ahodelin/Bachmann_Archive/wiki/Best_version). 

Following an initial review of available [tools for creating SED-ML files](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Tools) we decided on [two separate approaches](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_SBML):

1. default simulation in [SED-ML WebTools](http://sysbioapps.spdns.org/SED-ML_Web_Tools) as a basis for experiment-specific simulations in [COPASI](http://copasi.org/) (as described by Scharm & Waltemath [[2]](https://doi.org/10.12688/f1000research.9379.1))
2. experiment-specific simulations in Tellurium, a Python platform for systems biology [[3]](https://doi.org/10.1101/054601)

The created SED-ML files were [validated](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Validation) in [SED-ML WebTools](http://sysbioapps.spdns.org/SED-ML_Web_Tools) and [integrated](https://github.com/ahodelin/Bachmann_Archive/wiki/Integration_COMBINE) into the COMBINE archive. 

Subsequently, [output files](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Test) were created by (A) simulating all SED-ML files within the COMBINE archive using Tellurium and (B) loading individual SED-ML files in COPASI or SED-ML WebTools, and included in the COMBINE archive.

In summary, we were able to reproduce many, but not all experiments presented by Bachmann _et al._. Several parameters required to reproduce individual plots were not included in the model itself and would have to be added manually based on details provided in the supplementary material. The specific problems encountered while attempting to reproduce the experiments will be addressed in separate github issues for future reference. 

## References
[1] Bachmann, J. _et al._ Division of labor by dual feedback regulators controls JAK2/STAT5 signaling over broad ligand range. Molecular Systems Biology **7**, 516 (2011). [https://doi.org/10.1038/msb.2011.50](https://doi.org/10.1038/msb.2011.50)

[2] Scharm, M. and Waltemath, D. A fully featured COMBINE archive of a simulation study on syncytial mitotic cycles in Drosophila embryos. F1000Research **5**, 2421 (2016). [https://doi.org/10.12688/f1000research.9379.1](https://doi.org/10.12688/f1000research.9379.1)

[3] Choi, K. _et al._ Tellurium: An extensible python-based modeling environment for systems and synthetic biology. Biosystems **171**, 74-79 (2018), [https://doi.org/10.1101/054601](https://doi.org/10.1101/054601)