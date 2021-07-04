# SED-ML WebTools & COPASI

## SED-ML WebTools
In a first step, a default simulation with standard settings was created using SED-ML WebTools Version 2.4.

1. open [SED-ML WebTools v2.4](http://sysbioapps.spdns.org/SED-ML_Web_Tools/Home/Create)
2. upload SBML file ([Bachmann2011.xml](https://github.com/ahodelin/Bachmann_Archive/blob/main/model/Bachmann2011.xml))
3. set Start Time 0, End Time 250 -> Simulate
![DefaultSimulation_SWR](https://github.com/ahodelin/Bachmann_Archive/blob/main/result/DefaultSimulation/DefaultSimulation.png)

4. download SED-ML file (DefaultSimulation.xml)
5. minor manual modifications (added label for all species, changed id for plot & report, changed file extension .xml -> .sedml) -> [DefaultSimulation.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/DefaultSimulation.sedml))

## COPASI
The generated default simulation was then used to create a SED-ML file in COPASI v4.33 to reproduce Supplementary Figure 9.

1. open COPASI (COPASI 4.33 (Build 246))
2. import SBML file ([Bachmann2011.xml](https://github.com/ahodelin/Bachmann_Archive/blob/main/model/Bachmann2011.xml))
3. import SED-ML file generated in SED-ML WebTools as described above ([DefaultSimulation.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/DefaultSimulation.sedml))
4. Plots: deleted default plot, added plots for all parameters included in [Supplementary Figure 9](https://www.embopress.org/action/downloadSupplement?doi=10.1038%2Fmsb.2011.50&file=msb201150-sup-0001.pdf)
5. Tasks -> Time Course -> Run ([results](https://github.com/ahodelin/Bachmann_Archive/tree/main/result/SuppFig9_COPASI))

![ExamplePlotCopasi](https://github.com/ahodelin/Bachmann_Archive/blob/main/result/SuppFig9_COPASI/SuppFig9_COPASI_EpoRJAK2.png)

6. export SED-ML file (SuppFig9_COPASI.sedml)
7. validate SED-ML file in SED-ML WebTools as described [here](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Validation))
8. download amended SED-ML file from SED-ML WebTools (SuppFig9_COPASI.xml)
9. minor manual modifications (corrected model source, changed file extension .xml -> .sedml) -> [SuppFig9_COPASI.sedml](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/SuppFig9_COPASI.sedml)
