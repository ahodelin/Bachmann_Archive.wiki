## COMBINE Archive (Testversion)

At the end of our project, we have built a fully-featured COMBINE archive of the Bachmann model in the web platform CombineArchiveWeb. We have used a similar files structure as described by Bachmann *et. al.* This structure is presented in the section [Structure of COMBINE archive](https://github.com/ahodelin/Bachmann_Archive/wiki/COMBINE_Archive_Structure). To perform this task, we have created a new empty archive with our credentials on the CombineArchiveWeb with the name **bachmann** with the folders *documentation, model, result, and experiment* (see section [Structure of COMBINE archive](https://github.com/ahodelin/Bachmann_Archive/wiki/COMBINE_Archive_Structure)).

We have extended the COMBINE archive with other file's data. The folder "result" contains many subfolders with the generated files during the simulations and validations of the Bachmann model. On the other side, we have added a subfolder "sbgn" in "model" to save files for the visualization. The metadata section of our COMBINE archive includes a brief description of the study and the contact data of the members.

The folder documentation includes the original paper of Bachmann's study **"Division of labor by dual feedback regulators controls
JAK2/STAT5 signaling over broad ligand range"**, its supplementary materials, the paper **"A fully featured COMBINE archive of a simulation study on syncytial mitotic cycles in Drosophila embryos"**, and the file with the used references in our project.

In the model's folder are the file with the last version of the Bachmann model from 2019 (see section [The chosen one](https://github.com/ahodelin/Bachmann_Archive/wiki/Best_version)) and the subfolder *sbgn*. The *sbgn* folder contains pictures, **(System Biology Graphical Notation Markup Language)** SBGNML files in  PD language (see section [Choice of SBGN language](https://github.com/ahodelin/Bachmann_Archive/wiki/Choice-of-SBGN-language)), and other files to visualize the model.

The folder experiment has **(IPython Notebook or Jupyter Notebook)** IPYNB-files, **(Simulation Experiment Description Markup Language)** SEDML files, and other files for the simulation (see section [Generation of SED-ML files](https://github.com/ahodelin/Bachmann_Archive/wiki/SEDML_SBML)).

The results of the different simulations and validations are in the folder result. This folder contains the subfolders *Default, Fig(3 - 5), SuppFig9*; these incorporate CSV files with tables, PDF files with reports, and pictures of the performed simulations with different tools. The subfolder Validation has the folders *Test_COPASI_2021-06-28* and *Test_SWT_2021-06-28*, with subfolders and data files of the validations realized with COPASI and SWT.

## Difficulties
We could upload all files from our repository, but report XML files for validations.  On this step, the CobineArchiveWeb interface throws the following error: "Unknown Error: Cannot upload file". We have made a new [issue](https://github.com/SemsProject/CombineArchiveWeb/issues/146) in our GitHub repository and the repository from the [WebCAT](https://github.com/SemsProject/CombineArchiveWeb).

## Information of our COMBINE archive 
- **id**: a4e1b6fe-94d9-410c-af36-c7048d92859a
- **name**: bachmann
- **url**: https://cat.bio.informatik.uni-rostock.de/rest/share/6b507398-c103-4b92-9c90-d6b105ff1372