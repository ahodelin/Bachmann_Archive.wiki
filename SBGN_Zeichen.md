## Initial situation
Before creating the SBGN network, the web was carefully searched for available, re-useable SBGN networks representing the Bachmann model. To start our search we consulted the [SBGN website](https://sbgn.github.io/software) to find data bases and archives of SBGN maps. 

![Screenshot SBGN data bases and collections](https://user-images.githubusercontent.com/86014373/124265658-4a86d780-db36-11eb-88da-19bd4320e4a1.png)
_**Figure 1: Screenshot list of SBGN data bases and collections ** _

As we were interested in modifiable maps, we only consulted data bases that supported SBGN-ML export. 
The [AsthmaMap](https://asthma-map.org/), [Metabolism Regulation Mpas](https://metabolismregulation.github.io/maps/), [MetaCrop](http://metacrop.ipk-gatersleben.de/apex/f?p=269:111::::::) and [Rheumatoid Arthritis Map](https://ramap.elixir-luxembourg.org/minerva/)were omitted, since the original publication didn't mention any connection to the focus of the aforementioned data bases/collections. 

In the [Atlas of Cancer Signalling Networks](https://acsn.curie.fr/) we checked the [Cell Survical Map](https://acsn.curie.fr/navicell/maps/survival/master/index.html) for the involved proteins _JAK2_, _STAT5_, _EpoR_, _SOC3_, and _CIS_, but couldn't find any of these entities on the provided map. 

The [PANTHER Pathway](http://www.pantherdb.org/pathway/)'s pathway section was searched for the terms _JAK2_, _STAT5_, _EpoR_, _SOCS3_ and _CIS_ yielding more general representations or other aspects of the JAK-STAT-pathway excluding the dual feedback of interest.

The [Reactome](http://www.reactome.org/) data base led similar results with the search terms JAK2_, _STAT5_, _EpoR_, _SOCS3_ and _CIS_. The search results included some maps highlighting other aspects of the JAK-STAT-Pathway, e.g. [erythropoetin activating STAT5](https://reactome.org/PathwayBrowser/#/R-HSA-9027283). 

Next, we searched the [PathWiz](http://smpdb.ca/pathwhiz), and once again, got some maps featuring other like [EPO Signaling Pathway](https://smpdb.ca/pathwhiz/pathways/PW070692).

Path2Models
Search terms used for most data bases and collections were _JAK2_, _STAT5_, _EpoR_, _SOC3_, and _CIS_. 




Since the search was not providing any useful results, we tried to re-use the SBML representation of the Bachmann model researched by group 2 by importing it into several SGBN editors. 

![Screenshot Newt Editor Import](https://user-images.githubusercontent.com/86014373/124152511-e4e20f00-da93-11eb-96a9-d1c4d3cbb283.png)

_**Figure 1:** Screenshot SBML Import in Newt Editor_ 

As shown above, the import into Newt Editor yielded a complex and confusing network. Amongst other drawbacks, there was no distinction between the different types of modulation. The nuclear compartment was not integrated into the cytoplasma and the source for production and the sink for degradation weren't associated with neither of the compartments.

Next we tried the import into VANTED using the SGBN-ED add-on producing an even worse starting point. As shown below, some of the problems were the display of certain macromolecules as unspecified entities or process nodes displayed as rounded rectangles. Correcting or specifying each node and each arc did seemed error-prone.

![Screenshot SBGN-ED Import](https://user-images.githubusercontent.com/86014373/124154311-a9484480-da95-11eb-9ba6-e36e552407b5.png)

_**Figure 2:** Screenshot SBML Import in VANTED Editor using SBGN-ED add-on_ 

Since this step did not yield any satisfying results, the SBGN network was developed from scratch. 


## Drafting the SBGN network
The web tool Newt was used to develop the SBGN network representing the Bachmann model [[1](https://doi.org/10.1093/bioinformatics/btaa850), [2](https://doi.org/10.1371/journal.pone.0128985)]. To facilitate the process and to improve the readability and reusability the 10 tips published by Touré et al. were used as a guideline [[3](https://doi.org/10.1371/journal.pcbi.1005740.g001)]. 

To create the first draft of the Bachmann model as an SBGN network, all necessary biological components where identified and added to the map. Then, all important reactions where represented by adding appropriate arcs. 

**TODO: In favour of clarity, the different phosphorylation states of the JAK2 EpoR complex (p1EpoRpJAK2, p2EpoRpJAK2 and p12EpoRpJAK2) where summarised. Thus, we could merge some arcs further improving readability.

While creating the diagram we encountered the problem that membrane-spanning macromolecules can only be assigned to one cell compartment, whereas their parts are actually located in different compartments. The current level 1 specification for Process Description language does not provide a solution and postponed this issue to a future specification level. However, the level 1 specification states three workaround all coming with a trade-off [[4](https://dx.doi.org/10.1515/jib-2019-0022)]. We decided to add a membrane compartment, which contains part of the receptor. **TODO: complex drum herum?? **


## Validation and testing?
**TODO: validate in newt, check with different tools? **

## Beautify
After the created SBGN network successfully passed validation with various tools (cf. above) visual attractiveness was still limited.

![BachmannPD_newt](https://user-images.githubusercontent.com/86065680/124180198-2b476600-dab4-11eb-85a0-7ba5748e92ef.png)
_**Figure 3:** SGBN map in Newt Editor after validation_

We decided to keep the comprehensive structure of the SBGN map without further reduction of biological components or reactions to enable readers retracing the complex Ordinary Differential Equation (ODE) model. In order to make the SBGN map visually appealing and improve readibility we manually enhanced it by the following steps:

1) Removal of ports
2) Rearrangement of proteins and compartements
3) Horizontal and/or vertical alignment of entity pool nodes, process nodes and logical operators 
4) Adaptation of label sizes
5) Redirection of connecting arcs

As pointed out by Touré et al. [[3](https://doi.org/10.1371/journal.pcbi.1005740.g001)] the network design should be in line with the message and the scientific question it aims to communicate. After alignment with the full team we decided to highlight the roles of the two transcriptional negative feedback regulators of the suppressor of cytokine signaling (SOCS) family, CIS and SOCS3, with color.

![BachmannPD_beautified](https://user-images.githubusercontent.com/86065680/124179915-be33d080-dab3-11eb-9ed1-fe8b6e6c492a.png)
_**Figure 4:** SGBN map beautified in Newt Editor_ 

## Provided file formats for Bachmann Archive
The idea of this project is to generate reusable and shareable standardised information and provide it to the community. Thus, we decided to provide as many useful file formats as possible. 
First of all, we provided a SBGN-ML file. Since some tools in the community may not be maintained very well and the latest version of SBGN-ML was published quite recently, we decided to publish the SBGN-ML in version 0.2 [[5](https://doi.org/10.1515/jib-2020-0016)]. Second, we exported graphic formats, i.e. Inkscape Scalable Vector Graphics (SVG) and Portable Network Graphics (PNG). Third, we uploaded the .nwt file to allow importing and editing using the Newt Editor. The graphical formats and the .nwt was provided as both the original, SBGN-conform version as well as the beautified version. 
Besides, we also decided to provide the adjusted versions for all other tools used to facilitate and encourage re-use with a tool of choice. Our alternatively provided versions are marked with the prefix "Alt_".




## References
[1] Balci, H. _et al._ Newt: a comprehensive web-based tool for viewing, constructing and analyzing biological maps. _Bioinformatics **37**_, 1475–1477 (2021). https://doi.org/10.1093/bioinformatics/btaa850

[2] Sari, M. _et al._ SBGNViz: A Tool for Visualization and Complexity Management of SBGN Process Description Maps. _PLoS ONE **10**_, e0128985 (2015). https://doi.org/10.1371/journal.pone.0128985

[3] Touré, V., Le Novère, N., Waltemath, D. & Wolkenhauer, O. Quick tips for creating effective and impactful biological pathways using the Systems Biology Graphical Notation. _PLoS Comput Biol **14**_, e1005740 (2018). https://doi.org/10.1371/journal.pcbi.1005740.g001

[4] Rougny, A. _et al._ Systems Biology Graphical Notation: Process Description language Level 1 Version 2.0. J_ournal of Integrative Bioinformatics **16**_, (2019). https://dx.doi.org/10.1515/jib-2019-0022

[5] Bergmann, F. T. _et al._ Systems biology graphical notation markup language (SBGNML) version 0.3. _Journal of Integrative Bioinformatics **17**_, 20200016 (2020). https://doi.org/10.1515/jib-2020-0016