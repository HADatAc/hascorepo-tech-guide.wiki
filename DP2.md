# 6.2. DP2

### COMPATIBILITY NOTE

**1. What is a DP2 (Deployment Plan)**

A **DP2 (Deployment Plan)** is a structured metadata template, typically encoded in an Excel spreadsheet, whose primary objective is to capture the **physical and temporal context** of data collection within the HADatAc/Hascorepo repository.

While the DSG defines the *Study* and its *Study Object Collections*, the DP2 focuses on the **instantiation and deployment** of the sensing infrastructure. It answers the critical questions of **where** and **when** a specific instrument was used to collect data.

The DP2 defines the following key entities:

- **Instrument Instances:** Specific, physical instruments identified by a serial number and linked to an Instrument Model.
- **Platform Instances:** Specific, physical locations or devices where instruments are mounted (e.g., a facility, a building, a vehicle).
- **Deployments:** The act of associating a specific Instrument Instance with a specific Platform Instance over a defined period.

**2. Global Architectural Principles**

**2.1. Everything has a URI (Uniform Resource Identifier)**

Similar to other metadata templates, every central entity in the DP2 is identified by a unique URI, ensuring semantic traceability within the Knowledge Graph.

- **Deployment URIs:** Each deployment event is assigned a unique URI (e.g., ahead:DPL-AVL-EOL).
- **Instance URIs:** Every physical instrument and platform instance has its own URI (e.g., ahead:INI-AVL-TESTER-00001).

**2.2. Use of Namespaces and Ontologies**

The DP2 utilizes ontologies to semantically type and describe the deployment components. The Namespace worksheet lists the prefixes and URIs of the ontologies used, such as:

- vstoi: (VSTO Ontology)
- ahead: (HADatAc)

These prefixes are used to classify the entities (e.g., vstoi:Deployment in the Deployments worksheet), linking the physical deployment to standardized vocabularies.

**2.3. Linking to Instrument Models**

A crucial function of the DP2 is to link a physical **Instrument Instance** to its abstract **Instrument Model** (which is defined in a separate metadata template). This link is established in the InstrumentInstances worksheet, ensuring that the properties and capabilities of the instrument model are inherited by the specific instance.

**3. DP2 Workbook Structure**

The DP2 template is composed of a fixed set of worksheets, which detail the deployment components. The structure observed in the example file (DP2-AVL-SND-EOL.xlsx) is as follows:

|**Order**|**Worksheet**|**Primary Purpose**|
| :-: | :- | :- |
|1|InfoSheet|Control metadata and template dependencies.|
|2|Namespace|Definition of external ontology prefixes.|
|3|Deployments|Defines the association between Instrument Instances and Platform Instances.|
|4|Platforms|Defines the abstract Platform Models.|
|5|PlatformInstances|Defines the specific, physical Platform Instances.|
|6|FieldsOfView|Defines the field of view of the deployed instruments.|
|7|InstrumentInstances|Defines the specific, physical Instrument Instances.|
|8|ComponentInstances|Defines the specific, physical Component Instances.|
|9|SensingPerspective|Defines the perspective of the sensing event.|

**4. Worksheet Details**

**4.1. InfoSheet**

This worksheet specifies the dependencies on other worksheets within the DP2 template.

|**Attribute**|**Purpose**|**Example (DP2-AVL-SND-EOL)**|
| :- | :- | :- |
|hasDependencies|Reference to the Namespace worksheet.|#Namespace|
|Deployments|Reference to the Deployments worksheet.|#Deployments|
|Platforms|Reference to the Platforms worksheet.|#Platforms|
|PlatformInstances|Reference to the PlatformInstances worksheet.|#PlatformInstances|
|InstrumentInstances|Reference to the InstrumentInstances worksheet.|#InstrumentInstances|

**4.2. Namespace**

Defines the ontology prefixes used throughout the template.

|**Column**|**Purpose**|
| :- | :- |
|hasPrefix|The short prefix used in the template (e.g., vstoi).|
|hasNameSpace|The full URI of the ontology.|

**4.3. Deployments (The Core of DP2)**

This worksheet explicitly links a specific Instrument Instance to a specific Platform Instance, defining the deployment event.

|**Column**|**Property**|**Purpose**|
| :- | :- | :- |
|hasURI|ahead:DPL-AVL-EOL|Unique URI for the deployment event.|
|a|vstoi:Deployment|Ontological type of the entity (a Deployment).|
|rdfs:label|AVL Tester at AVL DITEST|Human-readable label for the deployment.|
|vstoi:hasPlatformInstance|ahead:AVL-DITEST-Facility|URI of the specific Platform Instance where the instrument is deployed.|
|vstoi:hasInstrumentInstance|ahead:INI-AVL-TESTER-00001|URI of the specific Instrument Instance being deployed.|
|vstoi:hasDeploymentTime|(Time URI)|URI referencing the time period of the deployment (often defined in a separate time-related template).|

**4.4. PlatformInstances**

Defines the specific physical platforms or locations used in the study.

|**Column**|**Property**|**Purpose**|
| :- | :- | :- |
|hasURI|ahead:AVL-DITEST-Facility|Unique URI for the Platform Instance.|
|a|(Ontological Type)|Ontological type of the platform (e.g., vstoi:Facility).|
|rdfs:label|AVL DITEST Facility|Human-readable label.|
|vstoi:hasSerialNumber|(Serial Number)|Serial number of the physical platform.|

**4.5. InstrumentInstances**

Defines the specific physical instruments used, linking them to their abstract models.

|**Column**|**Property**|**Purpose**|
| :- | :- | :- |
|hasURI|ahead:INI-AVL-TESTER-00001|Unique URI for the Instrument Instance.|
|a|(Instrument Model URI)|URI of the abstract Instrument Model (from the INS template).|
|rdfs:label|AVL Battery Tester SN:00001|Human-readable label, often including the serial number.|
|vstoi:hasSerialNumber|00001|Serial number of the physical instrument.|

**5. Deployment Modeling Rules**

The DP2 enforces a clear separation of concerns, ensuring that the deployment context is fully traceable:

1. **Instance-to-Model Linkage:** Every InstrumentInstance must be linked to an abstract Instrument Model. This ensures that the semantic properties (e.g., what the instrument measures, its components) are inherited from the model.
1. **Deployment as a Triple:** The core Deployments worksheet formalizes the relationship: **Deployment URI** $\rightarrow$ **Platform Instance** $\times$ **Instrument Instance** $\times$ **Time**. This is the fundamental unit of provenance for the data collected.
1. **Hierarchical Structure:** The DP2 complements the DSG by providing the *physical* context. The DSG defines the *Study Object* (e.g., a location), and the DP2 defines the *Instrument* deployed at that location, creating a complete semantic chain for the collected data.

**6. Example: Application to the DP2-AVL-SND-EOL Template**

The example file demonstrates a DP2 for a study involving battery testers at different facilities:

- **Deployment URIs:** ahead:DPL-AVL-EOL and ahead:DPL-SANDIA-EOL.
- **Platform Instances:** ahead:AVL-DITEST-Facility and ahead:SANDIA-Facility.
- **Instrument Instances:** ahead:INI-AVL-TESTER-00001 and ahead:INI-PAT-TESTER-00001.

The Deployments worksheet explicitly states that the AVL Tester SN:00001 is deployed at the AVL DITEST Facility (and similarly for the Sandia deployment), providing the exact semantic context for any data generated by these instruments.

**7. How to Use This Specification Going Forward**

This specification serves as a guide for:

- **Creating New DP2s:** Ensuring that all mandatory fields are filled correctly and that URIs and references follow the HADatAc standards.
- **Validation:** Verifying that the DP2 correctly links Instrument Instances to Platform Instances and that all instances are properly defined.
- **Integration:** Understanding how the DP2 provides the final layer of provenance by detailing the physical deployment of the instruments defined by their models.



[Back](Writing-Metadata-Templates)
