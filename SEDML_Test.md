# Testing of SED-ML files

Testing SED-ML files in a different environment or using different tools is of great importance to ensure reproducibility and interchangeability. This page describes the performed validation and testing tasks.

## Simulating the COMBINE archive using Tellurium

After integrating the generated SED-ML files into the COMBINE archive as described [here](https://github.com/ahodelin/Bachmann_Archive/wiki/Integration_COMBINE), the first version of the COMBINE archive was downloaded from [COMBINE Archive Web](https://cat.bio.informatik.uni-rostock.de/rest/share/6b507398-c103-4b92-9c90-d6b105ff1372) (bachmann.omex). The omex file was then loaded and executed using Tellurium.

```
import os
import tellurium as te

workingDir = _(directory containing the omex file)_
omex_path = os.path.join(workingDir, 'bachmann.omex')
output_directory=os.path.join(workingDir, 'output/')
te.sedml.tesedml.executeCombineArchive(omex_path, workingDir, printPython=True, createOutputs=True, saveOutputs=True, outputDir=output_directory)
```

The results, including plots (.png / .pdf) and model data (.csv), were added to the final version of the COMBINE archive ([./result](https://github.com/ahodelin/Bachmann_Archive/tree/main/result)), with separate subfolders for each SED-ML file (i.e. each figure). 

## Interchangeability of validated SED-ML files
1. The SED-ML files [Fig3.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/Fig3.sedml) and [SuppFig9.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/SuppFig9.sedml) to generate the plots for Figure 3 and Supplementary Figure 9, respectively, were loaded into COPASI v4.33 together with the [model](https://github.com/ahodelin/Bachmann_Archive/blob/main/model/Bachmann2011.xml). The results of the time course simulation can be found [here](https://github.com/ahodelin/Bachmann_Archive/tree/main/result/Validation/Test_COPASI_2021-06-28), including plots (.png), model data (.txt) and COPASI files (.cps).
2. All SED-ML files created in Tellurium ([Fig3.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/Fig3.sedml), [Fig4.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/Fig4.sedml), [Fig5.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/Fig5.sedml), [SuppFig9.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/SuppFig9.sedml)) were loaded into [SED-ML WebTools v2.4](http://sysbioapps.spdns.org/SED-ML_Web_Tools) together with the [model](https://github.com/ahodelin/Bachmann_Archive/blob/main/model/Bachmann2011.xml) and simulated. The results, including plots (.png) and model data (.xml) can be found [here](https://github.com/ahodelin/Bachmann_Archive/tree/main/result/Validation/Test_SWT_2021-06-28), with separate subfolders for each figure. For some reason, the .xml files could not be uploaded into the final COMBINE archive at this stage(see [issue #72](https://github.com/ahodelin/Bachmann_Archive/issues/72)). 

## Testing of the COMBINE Archive using [run.biosimulations/run](https://run.biosimulations.org/run) [2]
The biosimulations/run functions is testing entire COMBINE Archives as described in [2]. This tool 
> determine(s) which tools are capable of executing your archive. [(RunBioSimulations documentation)](https://run.biosimulations.org/run)

Result:

## References

[1] Shaikh, B. _et al._ SED-ML Validator: tool for debugging simulation experiments. arXiv preprint arXiv:2106.00844 (2021), [https://doi.org/10.1186/1752-0509-5-198](https://arxiv.org/abs/2106.00844)

[2] Shaikh, B. _et al._ RunBioSimulations: an extensible web application that simulates a wide range of computational modeling frameworks, algorithms, and formats bioRxiv:2021.03.05.433787v1 (2021), [https://doi.org/10.1101/2021.03.05.433787](https://www.biorxiv.org/content/10.1101/2021.03.05.433787v1)
