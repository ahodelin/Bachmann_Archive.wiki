## collection of metadata discovered in .sbml- and .cps-files

* Most metadata is governed by the '_Minimal Information Required In the Annotation of Models_' [(MIRIAM)](https://co.mbine.org/standards/miriam) in COPASI. The [MIRIAM Annotation](http://copasi.org/Support/Technical_Documentation/MIRIAM_Annotation/) stores the information in a Resource Description Framework [(RDF)](https://en.wikipedia.org/wiki/Resource_Description_Framework) graph which is saved in RDF/XML Syntax in the COPASI file. MIRIAM annotation is currently provided for the model, the species, the compartments, the global quantities, the reactions, and the kinetic functions. 

  Besides the annotations decribing the parameters of the model itself we found several meta-annotations e.g.
  * [Pubmed-Identifier](https://pubmed.ncbi.nlm.nih.gov/): 
  >  `<rdf:Description>`    
  >         `<CopasiMT:isDescribedBy rdf:resource="urn:miriam:pubmed:21772264"/>`  
  >   `</rdf:Description>`   
 
  serving as as [link to original paper](https://pubmed.ncbi.nlm.nih.gov/21772264/)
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
  * Taxonomies, e.g. `taxonomy:10090` describing `Mus musculus(house mouse), species, rodents`
  * [SBO](https://www.ebi.ac.uk/sbo/main/SBO:0000330)-terms, e.g. `SBO:0000330` describing `dephosphorylation`
  * [DCMI](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/terms/W3CDTF/) terms, e.g. `dcterms:W3CDTF` describing the set of dates and times constructed according to the W3C Date and Time Formats Specification. A list of the DCMI metadata terms can be found [here](https://dublincore.org/specifications/dublin-core/dcmi-terms/)


* proper citation in Metadata
* Copasi-TAgs
* annotations by author of file
