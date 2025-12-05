# 6.3. DSG

**1. What is a DSG (Data Set Generator)**

A **DSG (Data Set Generator)** is a structured metadata template, typically encoded in an Excel spreadsheet, whose primary objective is to describe the **Scientific Study** within the context of the HADatAc/Hascorepo repository.

The DSG defines the **context** and **scope** of the study, including:

- **Basic Study Properties (STD):** High-level administrative information (title, PI, institution).
- **Study Object Collections (SSD/SOCs):** The entities or groups of objects that are the focus of the study (e.g., subjects, locations, samples).
- **Variable Design (VD):** Optionally, the design of the variables to be measured.

The DSG is a fundamental component for metadata ingestion, as it establishes the ontological basis for creating the **Scientific Knowledge Graph**, ensuring that the data is semantically rich and interoperable.

**2. Global Architectural Principles**

**2.1. Everything has a URI (Uniform Resource Identifier)**

Every central element in the DSG — the Study itself, the Study Object Collections (SOCs) — is identified by a unique URI. This URI serves as its semantic identifier within the Knowledge Graph.

- **hasStudyURI:** The main URI that identifies the Study, as defined in the InfoSheet worksheet.
- **hasURI in SOCs:** Each Study Object Collection (SOC) has its own URI, ensuring that entities are uniquely referenceable.

**2.2. Use of Namespaces and Ontologies**

The DSG makes extensive use of external ontologies to provide robust semantic definitions. The Namespaces worksheet lists the prefixes and URIs of the ontologies used, such as:

- ahead: (HADatAc)
- pato: (Phenotype and Trait Ontology)
- exo: (Exposure Ontology)
- ncit: (NCI Thesaurus)

These prefixes are used to classify and describe the study objects (e.g., rdf:type in the SOC-\* worksheet), linking the study to controlled and standardized vocabularies.

**2.3. Relationships Expressed by URI References**

Relationships between the different parts of the DSG are established by explicit references to URIs, rather than by position or implication. For example, the SSD worksheet references the Study Object Collection (SOC) worksheets by name (e.g., #SOC-WEATHER-AT-LOCATION), and SOCs can reference other SOCs to define scopes (e.g., spaceScopeID referencing LTE-PIAGET-LOCATION).

**3. DSG Workbook Structure**

The DSG template is composed of a fixed set of worksheets, which must be maintained in a specific order for correct processing. The structure observed in the example file (DSG-LTE-PIAGET-WEATHER-STATION.xlsx) is as follows:

|**Order**|**Worksheet**|**Primary Purpose**|
| :-: | :- | :- |
|1|InfoSheet|Control metadata and template dependencies.|
|2|Namespaces|Definition of external ontology prefixes.|
|3|SSD|Definition of **Study Object Collections**.|
|4|STD|Administrative and descriptive properties of the **Study**.|
|5|VD|**Variable Design** (Optional/Empty in the example).|
|6+|SOC-\*|Detailed worksheets for each Study Object Collection defined in SSD.|

**4. Worksheet Details**

**4.1. InfoSheet**

This worksheet acts as the DSG's "table of contents," specifying the study's URI and the dependencies of the other worksheets.

|**Attribute**|**Purpose**|**Example (LTE-PIAGET-WEATHER-STATION)**|
| :- | :- | :- |
|hasStudyURI|Unique URI of the Study.|LTE-PIAGET-WEATHER-STATION|
|hasStudyKG|Name of the Knowledge Graph.|ahead|
|hasDependencies|Reference to the Namespaces worksheet.|#Namespaces|
|hasStudyDescription|Reference to the Study Properties worksheet.|#STD|
|hasEntityDesign|Reference to the Object Collections worksheet.|#SSD|
|hasVariableDesign|Reference to the Variable Design worksheet.|#VD|

**4.2. Namespaces**

Defines the ontology prefixes used to classify and describe the study objects.

|**Column**|**Purpose**|
| :- | :- |
|hasPrefix|The short prefix used in the template (e.g., pato).|
|hasNameSpace|The full URI of the ontology (e.g., http://purl.obolibrary.org/obo/PATO\_).|
|hasFormat|Format of the ontology file.|
|hasSource|URL for the ontology file.|

**4.3. STD (Basic Study Properties)**

Contains the high-level metadata that describes the study in human and administrative terms.

|**Column**|**Purpose**|
| :- | :- |
|Study ID|Unique identifier of the study (corresponds to hasStudyURI).|
|Title|Full title of the study.|
|Specific Aims|Specific objectives of the study.|
|Significance|Importance and relevance of the study.|
|Institution, Principal Investigator, Email, etc.|Contact and administrative information.|

**4.4. SSD (Study Object Collections)**

Defines the classes of objects that will be studied. Each row here corresponds to a detailed SOC-\* worksheet.

|**Column**|**Purpose**|
| :- | :- |
|sheet|Name of the corresponding SOC-\* worksheet.|
|hasURI|URI of the Study Object Collection.|
|type|Ontological type of the collection (e.g., hasco:SubjectGroup, hasco:SpaceCollection).|
|hasSOCReference|Reference to a study object.|
|comment, label, definition|Description of the collection.|
|hasSpaceScope|Reference to another SOC that defines the spatial scope (e.g., LTE-PIAGET-LOCATION).|

**4.5. VD (Variable Design)**

This worksheet, although present, was empty in the example. It is reserved for the design of measurement variables, which are often defined in the **SDD (Semantic Data Dictionaries)** template.

**4.6. SOC-\* (Study Object Collection Worksheets)**

These worksheets detail the concrete **instances** of each Study Object Collection defined in SSD.

|**Column**|**Purpose**|
| :- | :- |
|originalID|A local identifier for the instance (e.g., weather-H-outdoor).|
|rdf:type|The ontological type of the instance (e.g., ncit:C170964).|
|scopeID, timeScopeID, spaceScopeID|References to other SOC instances that define the scope of the current instance.|

**5. Study Modeling Rules**

The DSG modeling rules ensure the consistency and traceability of the metadata:

1. **Scope Hierarchy:** The DSG allows the definition of nested scopes. In the example, the SOC-WEATHER-AT-LOCATION collection uses the LTE-PIAGET-LOCATION collection as its spatial scope (hasSpaceScope), and this, in turn, uses LTE-PIAGET-LOCATION-TYPE. This creates a clear hierarchy:
   - **Location Type** (indoor/outdoor)
   - **Specific Location** (H-outdoor, C-indoor, etc.)
   - **Phenomenon at Location** (weather-H-outdoor, weather-C-indoor, etc.)
1. **Use of Ontologies for Typing:** SOC instances are typed using external ontologies. For example, in the SOC-LOCATION worksheet, the rdf:type is pato:0000140 (Location), and in SOC-LOCATION-TYPE, terms from the Exposure Ontology (exo:0000020 for *outdoor* and exo:0000019 for *indoor*) are used.
1. **Metadata Complementarity:** The DSG (Study/Entities) works in conjunction with other metadata templates, such as the **SDD (Semantic Data Dictionaries)**, to provide a complete semantic description of the data. The DSG defines *what* is being studied and *where*, while the SDD defines the semantics of the *variables* being measured.

**6. Example: Application to the LTE-PIAGET-WEATHER-STATION DSG**

The example file demonstrates a complete DSG for a weather station data acquisition study:

- **Study:** LTE-PIAGET-WEATHER-STATION.
- **Entities (SOCs):**
  - SOC-WEATHER-AT-LOCATION: The meteorological phenomenon at a location.
  - SOC-LOCATION: The physical location (e.g., H-outdoor, C-indoor).
  - SOC-LOCATION-TYPE: The type of location (e.g., outdoor, indoor).
- **Instances:** The SOC-\* worksheets list the specific instances that will be monitored, such as the different weather stations (H-outdoor, C-outdoor, etc.) and their respective location types.

**7. How to Use This Specification Going Forward**

This specification serves as a guide for:

- **Creating New DSGs:** Ensuring that all mandatory fields (STD, SSD, SOCs) are filled correctly and that URIs and Namespaces follow the HADatAc standards.
- **Validation:** Comparing a newly created DSG against this structure to verify integrity and compliance with modeling rules.
- **Integration:** Understanding how the DSG connects to other metadata templates (like the SDD) to form a complete set of metadata for the Knowledge Graph.
- **Documentation:** Serving as a consolidated reference for understanding the role and structure of the DSG in the Hascorepo workflow.


[Back](Writing-Metadata-Templates)
