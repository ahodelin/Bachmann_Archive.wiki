## Structure of COMBINE archive
Systems biology studies generate many data files for the simulation of biological systems. Such data files can be saved and manage into fully-featured COMBINE archives. These are standardized containers for data files related to a simulation study. The COMBINE archive of a study includes the original publication, model, generated files during the simulation and analyses, and metadata. The most advantage of such a container is the reproducibility of the results of the original work([[1]](https://doi.org/10.12688/f1000research.9379.1)).

The files in a COMBINE archive are organized into folders as follows:
- **documentation**: files describing the model and its characteristics, e.g. the original publication by Bachmann *et al.*.
- **model**: files describing and encoding the biological system, e.g. the model in SBML format or graphic representations.
- **experiment**: files describing and encoding the experimental setup, e.g. SED-ML simulation descriptions.
- **result**: files obtained from running *in silico* experiments, including plots and tables.

**Note:** This structure can be extended with more files. 

## References

**[1]** Scharm, M. and Waltemath, D. A fully featured COMBINE archive of a simulation study on syncytial mitotic cycles in Drosophila embryos. _F1000Research_ **5**, 2421 (2016). [https://doi.org/10.12688/f1000research.9379.1](https://doi.org/10.12688/f1000research.9379.1)