# 3.4. Instrument Instances

[Back](What-are-HASCOs-Key-Elements)

An **Instrument Instance** in HADatAc represents a **specific, real-world occurrence** of an instrument being deployed and used to collect data.
While an **Instrument** defines the **type** and structure of the tool (e.g., questionnaire template, sensor model), an **Instrument Instance** refers to **one concrete deployment** of that instrument in the field or study.

For example:

* Instrument: *Physical Activity Questionnaire* (INS-001)
* Instrument Instance: *Physical Activity Questionnaire – Deployment 2024-02-15 for Participant P-101*

---

**Key characteristics of an Instrument Instance:**

* **Unique Identifier** – differentiates it from other instances of the same instrument
* **Linked Instrument** – references the instrument definition (INS file)
* **Deployment Context** – where, when, and in which study the instance is used
* **Participant or Location** – specifies who/what is measured
* **Collected Data Link** – connects the instance to datasets generated during that deployment

---

**In the HADatAc repository:**

* Instrument Instances are created when an instrument is **deployed** in a study
* Metadata for instances is typically included in **deployment templates** or linked during ingestion
* Each instance can be viewed and queried in the system, showing its deployment history and associated datasets

---

**Why instrument instances are important:**

* They **bridge the gap** between the instrument’s abstract definition and its actual use
* They allow **traceability** from a dataset back to the specific measurement event
* They help differentiate between multiple uses of the same instrument in different contexts

---

**Example record:**

```
InstanceID: INS-001-DEP-2024-02-15
Instrument: INS-001 (Physical Activity Questionnaire)
Study: STU-2024-01
Participant: P-101
Location: Clinic A
Date: 2024-02-15
```

---

**Typical workflow involving instrument instances:**

1. Define the **instrument** (INS file or form)
2. **Deploy** the instrument in a study → creates an instance
3. Collect data using that instance
4. **Ingest** the data and link it back to the specific instrument instance

---

