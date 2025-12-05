# 6.3. DSG

## 1. What is a DSG (Data Set Generator)

A DSG (Data Set Generator) is a structured metadata template, usually encoded in an Excel spreadsheet, whose purpose is to describe a Scientific Study within the context of the HADatAc/Hascorepo repository.

It defines:
- **Basic Study Properties (STD)**  
- **Study Object Collections (SSD/SOCs)**  
- **Variable Design (VD)**  

The DSG is essential for metadata ingestion because it establishes the ontological foundation of the Scientific Knowledge Graph.

---

## 2. Global Architectural Principles

### 2.1 Everything has a URI  
Each core element — Study, SOCs — is identified by a unique URI.

- **hasStudyURI**: Main URI of the Study  
- **hasURI (in SOCs)**: Unique identifiers for each SOC  

### 2.2 Use of Namespaces and Ontologies  
Namespaces define ontology prefixes (ahead, pato, exo, ncit).  
These prefixes classify and describe study objects.

### 2.3 Relationships via URI References  
Links between parts of the DSG are explicit URIs.  
Examples:
- SSD links to SOC sheets by name.  
- SOCs reference other SOCs as scopes.

---

## 3. DSG Workbook Structure

| Order | Worksheet | Purpose |
|------|-----------|---------|
| 1 | InfoSheet | Control metadata |
| 2 | Namespaces | Ontology prefixes |
| 3 | SSD | Study Object Collections |
| 4 | STD | Administrative Study Properties |
| 5 | VD | Variable Design |
| 6+ | SOC-* | Detailed SOC sheets |

---

## 4. Worksheet Details

### 4.1 InfoSheet
Defines study URI and worksheet dependencies.

### 4.2 Namespaces
Lists ontology prefixes, URIs, formats, and sources.

### 4.3 STD (Basic Study Properties)
Administrative metadata such as:
- Study ID  
- Title  
- Specific Aims  
- Institution, PI, etc.

### 4.4 SSD (Study Object Collections)
Defines collections of study entities.

### 4.5 VD (Variable Design)
Optional; often defined in SDD.

### 4.6 SOC-*  
Defines instances of each collection:
- originalID  
- rdf:type  
- scope references  

---

## 5. Study Modeling Rules

- Scope hierarchy (Location Type → Location → Weather at Location)  
- Ontological typing (pato, exo, ncit)  
- Complementarity with SDD  

---

## 6. Example: LTE-PIAGET-WEATHER-STATION

Study: **LTE-PIAGET-WEATHER-STATION**

Key SOCs:
- **SOC-WEATHER-AT-LOCATION**
- **SOC-LOCATION**
- **SOC-LOCATION-TYPE**

Instances include weather station points like H-outdoor, C-indoor, etc.

---

## 7. How to Use This Specification

- Create new DSGs  
- Validate structure  
- Integrate with SDD  
- Serve as documentation  


[Back](Writing-Metadata-Templates)
