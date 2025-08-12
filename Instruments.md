# 3.3. Instrument

[Back](What-are-HASCOs-Key-Elements)

In HADatAc, an **Instrument** is any physical device, software tool, or structured questionnaire used to collect data during a study.
Instruments can be **hardware-based** (e.g., blood pressure monitors, accelerometers) or **form-based** (e.g., surveys, clinical questionnaires).

Each instrument is described in the repository using metadata that defines:

* **Instrument ID** – a unique identifier within HADatAc
* **Instrument Label** – a human-readable name for the instrument
* **Instrument Type** – category (e.g., Sensor, Survey, Assay)
* **Variables measured** – ontology terms representing what the instrument records or observes
* **Deployment details** – where and when the instrument is used, and in which study
* **Associated files** – such as instrument definition files (e.g., `.INS`) or questionnaires (e.g., PDF)

---

**In the HADatAc repository:**

* Instruments are created and managed via the *Instruments* section of the web interface
* Each instrument must be **linked to an ontology** so that measured variables are semantically described
* The instrument’s definition is typically uploaded in **INS format**, which lists its metadata, structure, and mappings to ontology terms
* Instruments can have **multiple deployments** across different studies or time periods

---

**Why instruments are important:**

* They provide the **context** for the data collected
* They ensure measurements are **semantically described** for integration and analysis
* They allow **traceability** from raw data back to the method of collection

---

**Example instrument record:**

```
InstrumentID: INS-001
Label: Physical Activity Questionnaire
Type: Survey
Measures: hasco:PhysicalActivityLevel
Deployed in: Study STU-2024-01
```

---

**Typical workflows involving instruments:**

1. **Define the instrument** (upload `.INS` file or fill metadata form)
2. **Link variables** to ontology terms
3. **Deploy** the instrument in a specific study
4. **Ingest** collected data and associate it with the instrument’s record

---
