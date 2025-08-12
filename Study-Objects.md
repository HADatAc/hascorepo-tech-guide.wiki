# 3.9. Study Objects

[Back](What-are-HASCOs-Key-Elements)

In HADatAc, a **Study Object** is any identifiable entity that is observed, measured, or described as part of a study.
Study objects are the **primary subjects of observation** and can represent people, animals, biological samples, physical artifacts, locations, or events.

Every study object is defined with metadata so that it can be **uniquely identified**, **linked to datasets**, and **described semantically** using ontology terms.

---

**Key characteristics of a Study Object:**

* **Object ID** – unique identifier in HADatAc
* **Object Label** – human-readable name or description
* **Object Type** – ontology class describing the nature of the object (e.g., Human Participant, Water Sample, Weather Station)
* **Linked Study** – the study in which the object exists
* **Associated Collections** – one or more Study Object Collections the object belongs to
* **Attributes** – additional metadata, such as age, species, material type, or location

---

**In the HADatAc repository:**

* Study Objects are usually created through **object templates** uploaded during metadata ingestion
* Each object can be part of one or more collections
* Objects are linked to measurements and datasets that describe their properties or states
* Object metadata is stored in RDF and linked to ontology terms for semantic consistency

---

**Why Study Objects are important:**

* They are the **anchor** for data in HADatAc — all measurements must be associated with a study object
* They ensure traceability from raw data back to the subject of observation
* They enable filtering, grouping, and comparison across studies and datasets
* They provide the **semantic context** for interpreting data correctly

---

**Example record:**

```
ObjectID: P-101
Label: Participant 101
Type: Human Participant
Study: STU-2024-01 (Physical Activity and Health in Adults)
Collections: COL-2024-01 (Intervention Group)
Attributes: Age 35, Male, BMI 27.4
```

---

**Typical workflow involving Study Objects:**

1. Define study objects in metadata templates
2. Assign objects to one or more collections
3. Collect data from or about the objects
4. Link datasets and measurements to the corresponding objects
5. Query and analyze results in the context of the objects’ metadata

---
