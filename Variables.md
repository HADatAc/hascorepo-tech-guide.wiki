# 3.10. Variables


[Back](What-are-HASCOs-Key-Elements)

In HADatAc, a **Variable** represents a specific **property, characteristic, or measurement** that is observed, recorded, or derived during a study.
Variables define **what is being measured**, independent of the specific instrument, platform, or object used in data collection.

Each variable is described semantically, using ontology terms, to ensure that its meaning is **clear**, **consistent**, and **machine-readable**.

---

**Key characteristics of a Variable:**

* **Variable ID** – unique identifier in HADatAc
* **Variable Label** – human-readable name (e.g., "Systolic Blood Pressure", "Air Temperature")
* **Ontology Term** – URI pointing to the formal semantic definition (e.g., from SIO, HASCO, or other ontologies)
* **Unit of Measurement** – linked to a standardized unit ontology (e.g., `obo:UO_0000275` for millimeters of mercury)
* **Data Type** – numeric, categorical, text, date/time, etc.
* **Linked Study Objects** – entities the variable is measured from or about

---

**In the HADatAc repository:**

* Variables are typically defined in **instrument metadata** or **variable templates** before data ingestion
* Each variable is **associated with an instrument** that can measure it
* Variables are reused across multiple instruments and studies to ensure semantic alignment
* Variable metadata is stored in RDF and linked to ontology definitions for interoperability

---

**Why Variables are important:**

* They provide a **semantic definition** for what is being measured
* They enable combining and comparing data collected from different studies and instruments
* They improve **data discoverability** in SPARQL queries and external linked data systems
* They allow statistical analysis across datasets with confidence in measurement meaning

---

**Example record:**

```
VariableID: VAR-001
Label: Systolic Blood Pressure
Ontology Term: sio:SystolicBloodPressure
Unit: obo:UO_0000275 (millimeters of mercury)
Data Type: Numeric
Measured On: Human Participant
```

---

**Typical workflow involving Variables:**

1. Define variables in metadata (via templates or ontology mapping)
2. Link variables to instruments that can measure them
3. Associate variables with study objects during data collection
4. Store and query datasets using the variables’ semantic definitions

---
