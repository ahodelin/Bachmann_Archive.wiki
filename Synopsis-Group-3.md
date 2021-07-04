## Synopsis

Figurative representation of data is a key factor to the rapid perception of information from it. The provision of the graphical representation of a model in a standardized, unambiguous form fosters the reusability and exchangeability of the model. The publication of the Bachmann model contains a process diagram of the model, which not uses a standard graphical notation. 

One goal of our work was to provide a standardised graphical representation of the Bachmann model [[1](https://doi.org/10.1038/msb.2011.50)] based on the Systems Biology Graphical Notation (SBGN) [[2](https://doi.org/10.1038/nbt.1558)].

Thus, we started by searching the web extensively. Since the search didn't yield the expected results, we tried to use the built-in conversion feature of some editors. Still, we couldn't produce a standardised graphical representation. Therefore, we decided to create our own SBGN map from scratch. 

Based on the authors´ diagram choice in the publications and the suggestions of Le Novère et al. and Touré et al. we chose the Process Description language for our COMBINE archive [[2](https://doi.org/10.1038/nrg3885), [3](https://doi.org/10.1038/nrg3885)]. Following the selection of the SBGN language, we identified several useful tools and ultimately created the PD map with Newt Editor. To confirm the validity of the developed SBGN we used the integrated LibSBGN-based validation feature of Newt Editor as well as imported the SBGN-ML into VANTED/SBGN-ED, Krayon for SBGN and SBGNViz. Finally, we visually improved the map by cleaning it up and colouring the most important features of the model.

In conclusion, we were able to develop a SBGN-conform process diagram for the model published in Bachmann et al. The process diagram was validated by the built-in validation tool of Newt Editor and by importing it into to three other tools. Our process diagram was mainly compatible with different tools, minor changes of the SBGN-ML code were necessary after exporting it from Newt. Finally, the diagram was beautified to provide a more readable graphical representation.


## References
**[1]** Bachmann, J. _et al._ Division of labor by dual feedback regulators controls JAK2/STAT5 signaling over broad ligand range. Molecular Systems Biology **7**, 516 (2011). [https://doi.org/10.1038/msb.2011.50](https://doi.org/10.1038/msb.2011.50)

**[2]** Novère, N., Hucka, M., Mi, H. _et al._ The Systems Biology Graphical Notation. _Nat Biotechnol_ **27**, 735–741 (2009). [https://doi.org/10.1038/nbt.1558](https://doi.org/10.1038/nbt.1558)

**[3]** Le Novère, N. Quantitative and logic modelling of molecular and gene networks. _Nat Rev Genet_ **16**, 146–158 (2015). [https://doi.org/10.1038/nrg3885](https://doi.org/10.1038/nrg3885)

**[4]** Touré, V., Le Novère, N., Waltemath, D. _et al._ Quick tips for creating effective and impactful biological pathways using the Systems Biology Graphical Notation. _PLoS Comput Biol_ **14**, e1005740 (2018). [https://doi.org/10.1371/journal.pcbi.1005740](https://doi.org/10.1371/journal.pcbi.1005740)

