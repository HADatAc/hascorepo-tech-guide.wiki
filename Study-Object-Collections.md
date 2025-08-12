# 3.8. Study Object Collections

[Back](What-are-HASCOs-Key-Elements)

In HADatAc, a **Study Object Collection** is a group of related **study objects** that are part of the same study and share a common context or purpose.
A **study object** represents any entity observed, measured, or described in the course of a study — such as a participant, sample, specimen, location, or event.

A Study Object Collection acts as a **logical container** that organizes these objects to make data management, querying, and analysis easier.

---

**Key characteristics of a Study Object Collection:**

* **Collection ID** – unique identifier within HADatAc
* **Linked Study** – the study to which the collection belongs
* **Object Type** – ontology class describing what kind of objects are in the collection (e.g., Human Participant, Water Sample, Soil Plot)
* **Number of Objects** – count of objects in the collection
* **Purpose or Context** – description of why the collection exists (e.g., “Control group participants” or “Samples from Site A”)

---

**In the HADatAc repository:**

* Study Object Collections are typically created during **metadata ingestion** using object collection templates
* Each collection groups together study objects with shared metadata (e.g., same location, same role in experiment)
* Collections can be browsed, queried, and linked to datasets that were collected from those objects

---

**Why Study Object Collections are important:**

* They provide **structured grouping** of study objects for easier data organization
* They enable **bulk linking** between datasets and the objects they describe
* They support semantic queries that filter results by collection membership
* They improve **traceability** between datasets and the specific study objects involved

---

**Example record:**

```
CollectionID: COL-2024-01
Study: STU-2024-01 (Physical Activity and Health in Adults)
Object Type: Human Participant
Number of Objects: 120
Purpose: Participants assigned to the intervention group
```

---

**Typical workflow involving Study Object Collections:**

1. Define study objects (e.g., participants, samples)
2. Group related objects into a collection
3. Link datasets and measurements to the collection
4. Use collections to filter and analyze results in the context of the study

---

