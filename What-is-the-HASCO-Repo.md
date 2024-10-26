# 2. What is the HASCO/Repo?

HASCO/Repo is a semantic content repository based on the Resource Description Framework (RDF) that uses a web application to enable users to access and use its underlying scientific knowledge graph (SKG). The HASCO/Repo’s architecture is composed of a front-end and back-end. 

* The HASCO/Repo front-end (also called hascogui) is composed of six web components. 

* The back-end is decomposed into  

  * core components responsible for storing the underlying SKG,  
  * a content ingestion component responsible for annotating and moving content from data sources into the SKG, and.  
  * the HAScO API responsible for the communication between the front-end and the back-end.  

Back-end components are described in more detail in Section 3.2. Finally, Figure 1 shows the types of content fed into HASCO/Repo used to build the SKG. These types are typical data sources
like data files and data streams; supporting ontologies providing community-
curated knowledge (Section 3.3); and scientist-generated metadata templates
(Section 3.4).

[Back](https://github.com/HADatAc/hascorepo-tech-guide/wiki)