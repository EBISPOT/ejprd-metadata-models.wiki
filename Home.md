# European Joint Program for Rare Disease metadata model for registry, biobanks, catalogs and bio-tools registration  

***
> ### Status: The metadata model is still in an early development stage. The current version of the model is intended for internal use and testing purpose only.

There are three modules in this pipeline: The first is the metadata model publisher which captures the features of the Virtual platform for the EJPRD Catalog of catalogs showing the entity relationship diagrams [Virtual Platform Model](https://github.com/EBISPOT/ejprd-metadata-models/blob/master/images/vp_model.gif). The second module is the metadata validator, this module is to validate resources against a source of truth as shown in [VPM](https://github.com/EBISPOT/ejprd-metadata-models/blob/master/images/vp_model.gif). The third module is the Semantic representation and integration [EJP-Ontology](https://github.com/EBISPOT/EJP-Ontology) of the metadata models to facilitate rare disease resources' data Interoperable (the 'I' in FAIR). Version 0.1.0. License CC0.
***


Here, we present a semantic data model of [the set of common data elements for rare diseases registration](http://www.erare.eu/sites/default/files/SetCommonData-EU%20RD%20Platform_CDS%20_final.pdf) recommended by the European commission joint research centre. There are 16 data elements: ‘Pseudonym’, ‘Date of Birth’, ‘Sex’, ‘Patient’s status’, ‘Date of death’, ‘First contact with specialised centre’, ‘Age at onset’, Age at diagnosis’, ‘Diagnosis of the rare disease’, ‘Genetic diagnosis’, ‘Undiagnosed case’, ‘Agreement to be contacted for research purposes’, ‘Consent to the reuse of data’, ’Biological sample’, ‘Link to a biobank’, ‘Classification of functioning/disability’.

The semantic data model is presented below in 11 modules describing the different 16 data elements. Central to each module is the 'person'. Each module has in addition different characteristics assigned to the person.


### Virtual Platform Model 
  * [CatalogOfRegistries](https://github.com/EBISPOT/ejprd-metadata-models/wiki/CatalogOfRegistries)
  * [PatientRegistryDataset](https://github.com/EBISPOT/ejprd-metadata-models/wiki/PatientRegistryDataset)
  * [DiseaseCode](https://github.com/EBISPOT/ejprd-metadata-models/wiki/DiseaseCode)
  * [DiseaseCodeSystem](https://github.com/EBISPOT/ejprd-metadata-models/wiki/DiseaseCodeSystem)
  * [Organisation](https://github.com/EBISPOT/ejprd-metadata-models/wiki/Organisation)
  * [Location](https://github.com/EBISPOT/ejprd-metadata-models/wiki/Location)
  