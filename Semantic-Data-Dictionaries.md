# 3.12. Semantic Data Dictionaries

[Back](What-are-HASCOs-Key-Elements)

A **Semantic Data Dictionary (SDD)** in HADatAc is a structured metadata file that maps dataset columns (variables) to **semantic concepts** defined in ontologies.  
It acts as a “bridge” between raw data and machine-readable meaning, enabling automated ingestion, integration, and querying.

**Key components of a Semantic Data Dictionary:**

- **Column Name** — name of the column in the dataset (as it appears in the CSV or table).
- **Semantic Variable URI** — ontology-based unique identifier for the variable.
- **Entity URI** — the subject or object being measured (e.g., a participant, a biosample).
- **Attribute URI** — the property or quality being measured (e.g., height, age, concentration).
- **Unit URI** — standardized measurement unit from an ontology (e.g., kilograms, meters).
- **Value Type** — the datatype of the measurement (numeric, categorical, date/time, boolean, etc.).
- **Time Reference** *(optional)* — indicates when the measurement was taken.
- **Other metadata** — comments, permissible values, categories, or coding schemes.

**Why Semantic Data Dictionaries are important:**

- **Make datasets machine-interpretable** — removes ambiguity by linking each column to a clear, ontology-backed meaning.
- **Enable integration** — datasets from different studies can be combined if they share semantic definitions.
- **Support FAIR data principles** — Findable, Accessible, Interoperable, and Reusable.
- **Facilitate automated reasoning** — systems can infer relationships between datasets.

**In the HADatAc repository:**

- SDDs are uploaded and managed before data ingestion.
- During ingestion, the system uses the SDD to interpret each column semantically.
- The mappings allow SPARQL queries to find related data across multiple datasets, even if the original column names differ.

**Example SDD snippet (CSV format):**

```csv
Column,Semantic Variable URI,Entity URI,Attribute URI,Unit URI,Value Type
weight,http://semanticscience.org/resource/SIO_001342,http://hadatac.org/entity/Participant,http://purl.obolibrary.org/obo/PATO_0000128,http://purl.obolibrary.org/obo/UO_0000009,numeric
height,http://semanticscience.org/resource/SIO_001342,http://hadatac.org/entity/Participant,http://purl.obolibrary.org/obo/PATO_0000119,http://purl.obolibrary.org/obo/UO_0000008,numeric
````

**Typical workflow involving an SDD:**

1. Identify dataset columns and their meanings.
2. Map each column to ontology terms (variable, entity, attribute, unit).
3. Save mappings in a structured file (CSV or RDF).
4. Upload the SDD to HADatAc before uploading the corresponding dataset.
5. Ingest data — HADatAc uses the SDD to semantically annotate values.

```
