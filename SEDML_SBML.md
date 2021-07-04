# Generation of SED-ML files

## SED-ML
Simulation Experiment Description Markup Language (SED-ML) was developed as a community project starting in 2007 and was initially published in 2011 ([Source](http://sed-ml.org/presentations/Biomodel.Meta-Information.and.SED-ML_Waltemath2010.pdf)). SED-ML represents a computer-readable, XML-based exchange format enabling the validation and reproduction of simulation experiments [[1]](https://doi.org/10.1186/1752-0509-5-198). 

SED-ML documents contain five major elements:
1. Models: reference to model used in the experiment
2. Simulation: definition of simulation settings and algorithms e.g. KiSAO
3. Tasks: application of a simulation algorithm to a model
4. Data Generators: post-processing of results
5. Output: reports or plots based on the data from the data generators

Further information regarding the specifications of the latest release L1V3 can be found on the [SED-ML website](http://sed-ml.org/). 

## Creation of SED-ML files

Initially, we decided to follow the steps taken by Scharm & Waltemath [[2]](https://doi.org/10.12688/f1000research.9379.1) to generate a default simulation using [SED-ML WebTools](http://sysbioapps.spdns.org/SED-ML_Web_Tools v2.4) and modify this for a specific experiment in [COPASI 4.33](http://copasi.org/). This approach is documented in more detail [here](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_SWTCopasi).

COPASI's support for SED-ML files, however, is limited to simulations using only one model. It is often necessary though to combine different model setups in one simulation, e.g. to compare a wildtype and overexpression condition. 

We therefore generated experiment-specific SED-ML files using an alternative tool, Tellurium v2.2.0, a python-based environment to build, analyse, simulate and reproduce biological models [[3]](https://doi.org/10.1101/054601). This approach is documented in more detail [here](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Tellurium).

## References

[1] Waltemath, D. _et al._ Reproducible computational biology experiments with SED-ML--the Simulation Experiment Description Markup Language. BMC Syst Biol **5**, 198 (2011), [https://doi.org/10.1186/1752-0509-5-198](https://doi.org/10.1186/1752-0509-5-198)

[2] Scharm, M. and Waltemath, D. A fully featured COMBINE archive of a simulation study on syncytial mitotic cycles in Drosophila embryos. F1000Research **5**, 2421 (2016). [https://doi.org/10.12688/f1000research.9379.1](https://doi.org/10.12688/f1000research.9379.1)

[3] Choi, K. _et al._ Tellurium: An extensible python-based modeling environment for systems and synthetic biology. Biosystems **171**, 74-79 (2018), [https://doi.org/10.1101/054601](https://doi.org/10.1101/054601)
