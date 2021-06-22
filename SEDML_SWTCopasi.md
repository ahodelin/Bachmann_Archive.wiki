# SED-ML WebTools & Copasi

## SED-ML WebTools
In a first step, a default simulation with standard settings was created using SED-ML WebTools Version 2.4.

1. http://sysbioapps.spdns.org/SED-ML_Web_Tools/Home/Create
2. upload SBML file ([Bachmann2011.xml](https://github.com/ahodelin/Bachmann_Archive/blob/main/model/Bachmann2011.xml))
3. set Start Time 0, End Time 250 -> Simulate
![DefaultSimulation_SWR](https://github.com/ahodelin/Bachmann_Archive/blob/main/result/swt_generation/DefaultSimulation.png)

4. download SED-ML file (DefaultSimulation.xml)
5. minor manual modifications (add label for all species, renamed -> [DefaultSimulation.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/DefaultSimulation.sedml))

## Copasi
The generated default simulation was then used to build a simulation experiment to reproduce Supplementary Figure 9.

1. open Copasi (COPASI 4.31 (Build 243))
2. import SBML file ([Bachmann2011.xml](https://github.com/ahodelin/Bachmann_Archive/blob/main/model/Bachmann2011.xml)
3. import SED-ML file generated in SED-ML WebTools ([DefaultSimulation.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/DefaultSimulation.sedml))
4. Plots: deleted default plot, added plots for all species included in [Supplementary Figure 9](https://www.embopress.org/action/downloadSupplement?doi=10.1038%2Fmsb.2011.50&file=msb201150-sup-0001.pdf)
5. Tasks -> Time Course -> Run ([results](https://github.com/ahodelin/Bachmann_Archive/tree/main/result/copasi_generation))
![ExamplePlotCopasi](https://github.com/ahodelin/Bachmann_Archive/blob/main/result/copasi_generation/SuppFig9_EpoRJAK2.png)

6. export SED-ML file (SuppFig9_COPASI.sedml)
7. validate SED-ML file in SED-ML WebTools (described [here](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Validation))
8. download amended SED-ML file from SED-ML WebTools ([SuppFig9_COPASI.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/SuppFig9_COPASI.sedml))

