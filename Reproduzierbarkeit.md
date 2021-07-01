# Reproducibility

## Creating the COMBINE archive
To reproduce the study from Bachmann *et al.* we have uploaded our repository into the CombineArchiveWeb. To perform this task, we have inserted our credentials and created a new empty archive with the name **bachmann** and the folders *documentation, model, result, and experiment* (see section [Structure of COMBINE archive](https://github.com/ahodelin/Bachmann_Archive/wiki/COMBINE_Archive_Structure)).

The folder documentation includes the original paper of Bachmann's study **"Division of labor by dual feedback regulators controls
JAK2/STAT5 signaling over broad ligand range"**, its supplementary materials, the paper **"A fully featured COMBINE archive of a simulation study on syncytial mitotic cycles in Drosophila embryos"**, and the file with the used references in our project.

In the model's folder are the file with the last version of the Bachmann model from 2019 (see section [The chosen one](https://github.com/ahodelin/Bachmann_Archive/wiki/Best_version)) and the subfolder *sbgn*. The *sbgn* folder contains pictures, **(System Biology Graphical Notation Markup Language)** SBGNML files in  PD language (see section [Choice of SBGN language](https://github.com/ahodelin/Bachmann_Archive/wiki/Choice-of-SBGN-language)), and other files to visualize the model.

The folder experiment has **(IPython Notebook or Jupyter Notebook)** IPYNB-files, **(Simulation Experiment Description Markup Language)** SEDML files, and other files for the simulation (see section [Generation of SED-ML files](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_SBML)).

The results of the different simulations and validations are in the folder result. This folder contains the subfolders *Default, Fig(3 - 5), SuppFig9*; these incorporate CSV files with tables, PDF files with reports, and pictures of the performed simulations with different tools. The subfolder Validation has the folders *Test_COPASI_2021-06-28* and *Test_SWT_2021-06-28*, with subfolders and data files of the validations realized with COPASI and SWT.

## Can the experiment be reproduced?
We could upload all files from our repository, but report XML files for validations.  On this step, the CobineArchiveWeb interface throws the following error: "Unknown Error: Cannot upload file". We have made a new [issue](https://github.com/SemsProject/CombineArchiveWeb/issues/146) in our GitHub repository and the repository from the [WebCAT](https://github.com/SemsProject/CombineArchiveWeb).

After the creation of this COMBINE archive, we selected the option Simulate. This simulation shows the species and its behavior in the reactions. We note that this visualization is only the Default simulation. However, we have tried a previous simulation without the Default folder, which functioned too, showing the result of one of our simulations. At this point, we can conclude, the described Bachmann study can be reproduced.