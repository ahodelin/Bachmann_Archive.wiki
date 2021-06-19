# Creation process
Before creating the SBGN network, the web was carefully searched for available, re-useable SBGN networks representing the Bachmann model. As the search was not providing any useful results, the SBGN network was developed from scratch. 
The web tool Newt was used to develop the SBGN network representing the Bachmann model [[1](https://doi.org/10.1093/bioinformatics/btaa850),[2](https://doi.org/10.1371/journal.pone.0128985)]. To facilitate the process and to improve the readability and reusability the 10 tips published by Touré et al. were used as a guideline [[3](https://doi.org/10.1371/journal.pcbi.1005740.g001)]. 

## Drafting the SBGN network
To create the first draft of the Bachmann model as an SBGN network, all necessary biological components where identified and added to the map. Then, all important reactions where represented by adding appropriate arcs. 
In favour of clarity, the different phosphorylation states of the JAK2 EpoR complex (p1EpoRpJAK2, p2EpoRpJAK2 and p12EpoRpJAK2) where summarised. Thus, we could merge some arcs further improving readability. 
In addition, we omitted the EpoRJAK2_CIS complex. 
While creating the diagram we encountered the problem that membrane-spanning macromolecules can only be assigned to one cell compartment, whereas their parts are actually located in different compartments. 


## Validation and testing?
**TODO: validate in newt, check with different tools? talk to Clemens? **

## Beautify
**TODO: explain what happened, add before and after picture, keep both sbgn files in git as seperate files? or reference commits?**


## Provide appropriate file formats for Bachmann Archive
**TODO: tip 8**


## References
[1] Balci, H. et al. Newt: a comprehensive web-based tool for viewing, constructing and analyzing biological maps. _Bioinformatics **37**_, 1475–1477 (2021). https://doi.org/10.1093/bioinformatics/btaa850
[2] Sari, M. et al. SBGNViz: A Tool for Visualization and Complexity Management of SBGN Process Description Maps. _PLoS ONE **10**_, e0128985 (2015).
[3] Touré, V., Le Novère, N., Waltemath, D. & Wolkenhauer, O. Quick tips for creating effective and impactful biological pathways using the Systems Biology Graphical Notation. _PLoS Comput Biol **14**_, e1005740 (2018). https://doi.org/10.1371/journal.pcbi.1005740.g001
[4] Rougny, A. et al. Systems Biology Graphical Notation: Process Description language Level 1 Version 2.0. J_ournal of Integrative Bioinformatics **16**_, (2019). https://dx.doi.org/10.1515/jib-2019-0022

