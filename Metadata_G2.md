## metadata in .sbml- and .cps-files

After working with bio models for years one started to archive them in public repositories of computational models (such as [BioModels Database](https://www.ebi.ac.uk/biomodels/), Sigpath (out of service), [EcoCyc8](https://ecocyc.org/), the [CellML repository](http://www.cellml.org/examples/repository/), [JWS Online](https://jjj.mib.ac.uk/),  [RegulonDB](http://regulondb.ccg.unam.mx/), [DOQCS](https://doqcs.ncbs.res.in/)). With the increased interest in detailed biochemical models, it became necessary to define a minimum quality standard for the encoding of those models [[1]](https://pubmed.ncbi.nlm.nih.gov/16333295/). In 2005 a first Set of _Minimum Information Requested In the Annotation of Models_  (MIRIAM) has been published.

## MIRIAM
Most metadata is governed by the '_Minimal Information Required In the Annotation of Models_' [(MIRIAM)](https://co.mbine.org/standards/miriam) in COPASI. The [MIRIAM Annotation](http://copasi.org/Support/Technical_Documentation/MIRIAM_Annotation/) stores the information in a Resource Description Framework [(RDF)](https://en.wikipedia.org/wiki/Resource_Description_Framework) graph which is saved in RDF/XML Syntax in the COPASI file. MIRIAM annotation is currently provided for the model, the species, the compartments, the global quantities, the reactions, and the kinetic functions. 

<p align="center">
<kbd> <img src="https://user-images.githubusercontent.com/77018941/122680071-dbcc8480-d1ed-11eb-942c-2019267951fc.png" /> </kbd>  
</p>

***Figure 1:*** MIRIAM overview concerning the embedded taxonomic range, knowledge domains and subjects from [[2]](https://fairsharing.org/bsg-s000178/)

***

## MIRIAM almighty
The content of the MIRIAM is widely collected from other frameworks and therefor extremely powerful! Besides the annotations describing the parameters of the model itself it contains several other meta-annotations e.g.
  
* [Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy/), e.g. `taxonomy:10090` describing `Mus musculus(house mouse), species, rodents`
* [Systems Biology Ontology (SBO)](https://www.ebi.ac.uk/sbo/main/SBO:0000330)-terms, e.g. `SBO:0000330` describing `dephosphorylation`
* [Dublin Core Metadata Initiative (DCMI)](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/W3CDTF/) terms, e.g. `dcterms:W3CDTF` describing the set of dates and times constructed according to the W3C Date and Time Formats Specification. A list of the DCMI metadata terms can be found [here](https://dublincore.org/specifications/dublin-core/dcmi-terms/)
* [Gene Ontology (GO)](http://geneontology.org/), e.g. `GO:0005634`describing  `nucleus` within a list of `cellular_component`s
* [Kyoto Encyclopedia of Genes and Genomes (KEGG)-pathways](https://www.genome.jp/kegg/pathway.html/),  a Japanese network of database and computational services for genome research and related research areas in biomedical sciences.
* [Universal Protein Resource (UniProt)](https://www.uniprot.org/) provides the scientific community with a comprehensive, high-quality and freely accessible resource of protein sequence and functional information.
* [Pubmed-Identifier](https://pubmed.ncbi.nlm.nih.gov/) (serving as as [link to original paper](https://pubmed.ncbi.nlm.nih.gov/21772264/)): 
  >  `rdf:resource="urn:miriam:pubmed:21772264"/`     
 
* vCards or [virtual contact file](https://en.wikipedia.org/wiki/VCard): 
  >`<rdf:Description>`  
  >      `<vCard:EMAIL>johannes.p.meyer@gmail.com</vCard:EMAIL>`  
  >      `<vCard:N>`  
  >      `<rdf:Description>`  
  >          `<vCard:Family>Meyer</vCard:Family>`  
  >          `<vCard:Given>Johannes</vCard:Given>`  
  >        `</rdf:Description>`  
  >      `</vCard:N>`  
  >      `<vCard:ORG>`  
  >        `<rdf:Description>`  
  >          `<vCard:Orgname>EMBL-EBI</vCard:Orgname>`  
  >        `</rdf:Description>`  
  >      `</vCard:ORG>`  
  >    `</rdf:Description>`  

## flaws
Although being a very comprehensive collection of frameworks and content it comes at the price decreased timeliness. In the vast number of URLs e.g. the following were not resolvable:
* http://www.copasi.org/static/sbml
* http://copasi.org/RDF/MiriamTerms (might be moved to http://copasi.org/Support/Technical_Documentation/MIRIAM_Annotation/)

Some of the URLs were implemented as identifiers.org [[3]](https://doi.org/10.1038/sdata.2018.29) entries, which reduced the possibility of a 404 response when opening the URLs.


***

If you now feel that this just blows your mind please note, that the MIRIAM-Annotation is just one of the [Minimum Information for Biological and Biomedical Investigation (MIBBI)](https://fairsharing.org/graph/#/collection/bsg-c000023)-frameworks. Before you click please note the actual time and see how long it might take you to find the MIRIAM-planet in the MIBBI-universe. Then 🥳!

***

## References:
[**[1]**](https://pubmed.ncbi.nlm.nih.gov/16333295/) Le Novère, Nicolas; Finney, Andrew; Hucka, Michael; Bhalla, Upinder S.; Campagne, Fabien; Collado-Vides, Julio et al. (2005): Minimum information requested in the annotation of biochemical models (MIRIAM). In: Nat Biotechnol 23 (12), S. 1509–1515. DOI: 10.1038/nbt1156.  
[**[2]**](https://fairsharing.org/bsg-s000178/) FAIRsharing Team (2015): FAIRsharing record for: Minimal Information Required In the Annotation of Models. DOI: 10.25504/FAIRsharing.ap169a
[**[3]**](https://doi.org/10.1038/sdata.2018.29) Wimalaratne, Sarala M., et al. "Uniform resolution of compact identifiers for biomedical data." Scientific data 5.1 (2018): 1-8. DOI:https://doi.org/10.1038/sdata.2018.29

***

OK, now that you found out that all the crap that comes up your mind can be an annotation you might get the urge to filddle in the metadata yourself. Learn more in the [following article](https://github.com/ahodelin/Bachmann_Archive/wiki/Annotation_G2).
