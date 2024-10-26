# 2. What is the HASCO/Repo?

**HASCO/Repo** is an open-source semantic content repository based on the [Resource Description Framework (RDF)](https://www.w3.org/RDF/) that uses a web application to enable users to access and use its underlying scientific knowledge graph (SKG). The HASCO/Repo’s architecture is composed of a front-end and back-end. 

* The HASCO/Repo front-end is the **HASCO/GUI**, which is a collection of PHP modules in an open-source [Drupal](https://www.drupal.org/) content management system (CMS). 
  * **rep module** is the core module responsible for accessing the HASCO/API. A Drupal instance that includes the **rep module** is already considered to be a HASCO/GUI. The availability of this module is a requirement for the installation of any other HASCO/GUI module. 
  * **sir module** is the module responsible for managing instruments and instrument's elements
  * **dpl module** is the module responsible for managing platforms and intrument's deployments
  * **std module** is the module responsible for managing studies and study's elements
  * **sem module** is the module responsible for managing the semantics of data and metadata 

* The HASCO/Repo back-end is the **HASCO/API** decomposed into three main components  
  * an graph database responsible for storing the underlying SKG encoded in RDF
  * a Java object model responsible for managing HASCO elements  
  * a Java component responsible for the ingestion of the content of metadata templates and data files into the SKG, and.  
  * a Java component responsible for implementing the RESTful web services between the HASCO/API and the back-end.  

Back-end components are described in more detail in Section 3.2. Finally, Figure 1 shows the types of content fed into HASCO/Repo used to build the SKG. These types are typical data sources
like data files and data streams; supporting ontologies providing community-
curated knowledge (Section 3.3); and scientist-generated metadata templates
(Section 3.4).

[Back](https://github.com/HADatAc/hascorepo-tech-guide/wiki)