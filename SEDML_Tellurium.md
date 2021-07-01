# Tellurium

Tellurium is a Python platform to model, simulate, and analyse biochemical systems ([[1]](https://doi.org/10.1101/054601)). It includes a number of pre-installed Python libraries, plugins and tools for biological modelling and can be used via any Python frontend.

Since the course was already set up in the Google environment, we used [Google Colaboratory](https://colab.research.google.com/) (Colab), a cloud-based Jupyter notebook service for collaborative Python programming.

## General procedure

Guided by examples in the [tellurium documentation](https://tellurium.readthedocs.io/en/latest/index.html#), we built Colab notebooks to reproduce several experiments of the Bachmann _et al._ paper, described in more detail below.

1. open Colab notebook ([example](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/SEDML_Fig5_v2.ipynb))
2. install + import tellurium and further required packages (os, phrasedml)
3. mount Google Drive and set working directory (corresponding to folder structure of COMBINE archive)
4. load SBML model from ../models and convert to string ([Bachmann2011.xml](https://github.com/ahodelin/Bachmann_Archive/blob/main/model/Bachmann2011.xml))

_-> note: models can also be loaded via URLs; however, for the purpose of the COMBINE archive we decided to load it from the SBML file stored locally_

5. create phraSEDML [[2]](https://doi:10.1142/S021972001> 6500359) string as template for SED-ML file - this is where the contents of the SED-ML (model +/- modifications, simulations, tasks, plots, reports) need to be specified
  * model: specify model and any modifications (e.g. changes to parameters)
  * simulation: specify time course simulation (start time, end time, intervals)
  * task: specify tasks, i.e. running a simulation on a model
  * plot: specify plot(s) as output of the simulation
  * report: specify parameters to include in model data

```
# create phraSEDML string as template for SED-ML
phrasedml_str = """
    model1 = model "{}"
    model2 = model model1 with SOCS3oe=1
    model3 = model model1 with CISoe=1
    
    sim1 = simulate uniform(0, 80, 1000)
    task1 = run sim1 on model1
    task2 = run sim1 on model2
    task3 = run sim1 on model3

    plot "Figure 5A Nuclear pSTAT5" task1.time vs task1.npSTAT5, task2.npSTAT5, task3.npSTAT5

    report "Report Figure 5A" task1.time, task1.npSTAT5, task2.npSTAT5, task3.npSTAT5

""".format('../model/Bachmann2011.xml')
```

6. convert phraSEDML to SED-ML and write to indicated file in ../experiment
7. run the SED-ML file using the referenced model file to check simulation
8. validate SED-ML file in SED-ML WebTools (described [here](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Validation)) and download amended SED-ML file from SED-ML WebTools
9. manually change IDs of plots and reports to include a reference to the figure (e.g. Fig5_npSTAT5, Fig5_Report) - otherwise, when simulating the whole COMBINE archive in Tellurium, the outputs are overwritten by the next figure


## [Figure 3](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-fig-0003)

## [Figure 4](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-fig-0004)
Figure 4 shows model simulations for various parameters (SOCS3, CIS, pJAK2, pEPOR, SHP1, pSTAT5) in different experimental conditions (wildtype, SOCS3 overexpression, CIS overexpression, SHP1 overexpression).
* To simulate the wildtype condition, the [model](https://github.com/ahodelin/Bachmann_Archive/blob/main/model/Bachmann2011.xml) could be used without any modifications (_model1_). 
* To simulate the overexpression of SOCS3 and CIS, two new models were created based on _model1_, where the parameters SOCS3oe and CISoe were set to 1 to create _model2_ and _model3_, respectively. In addition, the initial concentrations for SOCS3 and CIS were roughly set to maximum values for each molecule based on the plots generated. 
* The overexpression of SHP1 could not be reproduced since a corresponding parameter (SHP1oe) was not available in the model (nor in any other Bachmann model files). 
* The plots for pJAK2 and pEPOR could not be reproduced since the definition for these parameters is missing from the model itself. This is most likely due to the fact that, for instance, pEPOR is composed of several model parameters - p1EpoRpJAK2, p2EpoRpJAK2, p12EpoRpJAK2. Information on how to derive these from existing model parameters is included in the supplementary material ([Supplementary Information, page 21](https://github.com/ahodelin/Bachmann_Archive/blob/main/documentation/bachmann_et_al_supp.pdf)), however, given the time frame we did not attempt to include this in the simulation at this stage. As far as we could tell, this information was not included in the model.
* A time course simulation from 0-120 min was defined and applied to each model, generating _task1-3_.
* Plots for each molecule of interest were defined based on the plots presented in the Bachmann paper. 

![ExamplePlotpsTAT5CISoe](https://github.com/ahodelin/Bachmann_Archive/blob/main/result/Fig4/Fig4_Middle_pSTAT5.png)

_Example plot showing pSTAT5 concentrations under wildtype conditions (task1 - blue line) or with CIS overexpression (task3 - orange line)_

[Colaboratory Notebook](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/SEDML_Fig4_v3.ipynb)

[SED-ML file](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/Fig4.sedml)

[Tellurium Plots](https://github.com/ahodelin/Bachmann_Archive/blob/main/result/Fig4/Figure2_Repro_Fig4.v1.pdf)

## [Figure 5A](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-fig-0005)

## [Figure 6A](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-fig-0006)

## [Supplementary Figure 9](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-sup-0001)

## General Issues
* Many figures (e.g. Figure 4) contain experimental data in addition to model simulations. Although this data is referenced as supplementary material in the online version of the paper, we did not include this in our plots.
* The ranges of the y axes do not correspond to the plots included in the manuscript. 

## References

[1] Choi, K. _et al._ Tellurium: An extensible python-based modeling environment for systems and synthetic biology. Biosystems **171**, 74-79 (2018), [https://doi.org/10.1101/054601](https://doi.org/10.1101/054601)

[2] Choi, K._et al._ phraSED-ML: A paraphrased, human-readable adaptation of SED-ML. J Bioinform Comput Biol **14**, 1650035 (2016), [https://doi:10.1142/S0219720016500359](https://doi:10.1142/S0219720016500359)

