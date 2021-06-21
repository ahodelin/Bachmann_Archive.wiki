# Tellurium

Tellurium is a Python platform to model, simulate, and analyse biochemical systems ([[1]](https://doi.org/10.1101/054601)). It includes a number of pre-installed Python libraries, plugins and tools for biological modelling and can be used via any Python frontend.

Since the course was already set up in the Google environment, we used Google Colaboratory (Colab), a cloud-based Jupyter notebook service for collaborative Python programming.

## General procedure

Guided by examples in the [tellurium documentation](https://tellurium.readthedocs.io/en/latest/index.html#), we built Colab notebooks to reproduce several experiments of the Bachmann _et al._ paper, described in more detail below.

1. open Colab notebook ([example](https://github.com/ahodelin/Bachmann_Archive/blob/main/experiment/SEDML_Fig4_v2.ipynb))
2. install + import tellurium and further required packages
3. mount Google Drive and set working directory (corresponding to structure of COMBINE archive)
4. load SBML model from ../models and convert to string ([Bachmann2011.xml](https://github.com/ahodelin/Bachmann_Archive/blob/main/model/Bachmann2011.xml))

_-> models can also be loaded via URLs; however, for the purpose of the COMBINE archive we decided to load it from the SBML file stored locally_

5. create phraSEDML [[2]](https://doi:10.1142/S0219720016500359) string as template for SED-ML file

_-> this is where the contents of the SED-ML (model +/- modifications, simulations, tasks, plots) need to be specified_

6. convert phraSEDML to SED-ML and write to indicated file in ../experiment
7. run the SED-ML file using the referenced model file
8. validate SED-ML file in SED-ML WebTools (described [here](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_Validation)) and download amended SED-ML file from SED-ML WebTools

## [Figure 3](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-fig-0003)

## [Figure 4](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-fig-0004)

## [Figure 5A](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-fig-0005)

## [Figure 6A](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-fig-0006)

## [Supplementary Figure 9](https://www.embopress.org/doi/full/10.1038/msb.2011.50#msb201150-sup-0001)

## References

[1] Choi, K. _et al._ Tellurium: An extensible python-based modeling environment for systems and synthetic biology. Biosystems **171**, 74-79 (2018), [https://doi.org/10.1101/054601](https://doi.org/10.1101/054601)

[2] Choi, K._et al._ phraSED-ML: A paraphrased, human-readable adaptation of SED-ML. J Bioinform Comput Biol **14**, 1650035 (2016), [https://doi:10.1142/S0219720016500359](https://doi:10.1142/S0219720016500359)

