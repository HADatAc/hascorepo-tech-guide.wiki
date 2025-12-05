# 6.5. SDD
**1. What is an SDD (Semantic Data Dictionary)**

The **SDD (Semantic Data Dictionary)** is a crucial metadata template, typically encoded in an Excel spreadsheet, whose primary objective is to provide **semantic annotation** for the variables within a dataset.

The SDD is the mechanism by which raw data columns are transformed into semantically meaningful, machine-readable concepts. It ensures that the meaning of every data point is explicitly defined and linked to controlled vocabularies (ontologies).

The SDD defines the following key elements:

- **Variables:** The columns or fields in the raw data file (e.g., Timestamp, Temperature).
- **Semantic Annotation:** The ontological terms (URIs) that define the meaning of each variable (e.g., envo:09200001 for Temperature).
- **Unit of Measure:** The unit associated with the variable's value (e.g., unit:DEG\_C).
- **Contextual Entities:** Defines the entities that contextualize the data, such as the ??instant (time) and ??weather (phenomenon) associated with the measurement.

**2. Global Architectural Principles**

**2.1. Semantic Annotation of Variables**

The core function of the SDD is to link a variable name (e.g., Temperature) to a precise ontological concept (e.g., envo:09200001 for "Air Temperature"). This is achieved by mapping the variable to an **Entity** and an **Attribute** defined by URIs.

**2.2. Fully Parameterized Variable Names (fPVN)**

The SDD is designed to support the creation of **Fully Parameterized Variable Names (fPVN)**. An fPVN is a complete semantic description of a variable, combining the variable itself with its context (Study Object, Unit, etc.).

The structure of the Dictionary Mapping sheet, particularly the use of contextual columns like attributeOf, Time, Entity, and Relation, is essential for building the fPVN and ensuring that the meaning of the variable is unambiguous and fully traceable within the Knowledge Graph.

**3. SDD Workbook Structure**

The SDD template is composed of several worksheets focused on variable definition and annotation.

|**Order**|**Worksheet**|**Primary Purpose**|
| :-: | :- | :- |
|1|InfoSheet|Control metadata and template dependencies.|
|2|Namespaces|Definition of external ontology prefixes.|
|3|Dictionary Mapping|The core mapping of data columns to semantic variables and contextual entities.|
|4|Codebook|Defines allowed values for categorical variables (e.g., male/female).|
|5|Timeline|Defines the temporal context of the data collection.|

**4. Worksheet Details (Key Sheets)**

**4.1. Dictionary Mapping (The Core)**

This is the central sheet, mapping the raw data columns to semantic concepts and defining contextual entities.

|**Column**|**Example Value**|**Purpose**|
| :- | :- | :- |
|Column|Temperature|The name of the column in the raw data file.|
|Attribute|envo:09200001|The ontological property (e.g., Air Temperature).|
|attributeOf|??weather|The entity this attribute describes (a placeholder for the weather phenomenon).|
|Unit|unit:DEG\_C|The unit of measure.|
|Time|??instant|The time entity associated with the measurement.|
|Entity|envo:01001079|The ontological class of the entity being measured (e.g., weather).|

**Contextual Entities (Placeholders):**

The sheet also defines abstract entities using ?? prefixes, which are then mapped to ontological classes:

|**Placeholder**|**Ontological Class**|**Purpose**|
| :- | :- | :- |
|??weather|envo:01001079|Defines the weather phenomenon as an entity.|
|??observation|time:Interval|Defines the time interval over which the observation occurred.|
|??instant|time:Instant|Defines a specific point in time, related to the observation interval.|

**4.2. Namespaces**

Defines the ontology prefixes used throughout the template. The example shows use of **ENVO** (Environmental Ontology), **PATO** (Phenotype and Trait Ontology), and **QUDT** (Units of Measure).

**4.3. Codebook and Timeline**

- **Codebook:** Used to provide semantic labels for coded values (e.g., mapping 1 to male and 2 to female for a gender column).
- **Timeline:** Used to define the temporal scope and structure of the data collection, often linking to time-related ontologies.

**5. SDD Role in the Metadata Ecosystem**

The SDD provides the semantic meaning for the actual data values, completing the metadata chain:

- **DSG** $\rightarrow$ Defines the **Study** and the **Study Objects** (the context).
- **DP2** $\rightarrow$ Defines the **Deployment** (the provenance).
- **SDD** $\rightarrow$ Defines the **Semantic Variables** (the meaning of the data) and links them to the context defined by the DSG and DP2.


[Back](Writing-Metadata-Templates)
