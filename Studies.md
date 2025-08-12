# 3.7. Studies

[Back](What-are-HASCOs-Key-Elements)

In HADatAc, a **Study** is the overarching research activity or project under which data is collected, organized, and analyzed.
A study provides the **scientific and organizational context** for all related instruments, deployments, and datasets.

Studies are the **top-level entity** in the HADatAc data model — all instruments, platforms, deployments, and datasets must be associated with a study to ensure proper traceability and organization.

---

**Key characteristics of a Study:**

* **Study ID** – unique identifier in HADatAc
* **Study Title** – human-readable name of the study
* **Principal Investigator (PI)** – person responsible for the study
* **Description** – purpose, background, and scope of the study
* **Start and End Dates** – timeframe of the research activity
* **Funding Information** – grants, sponsors, or funding agencies (if applicable)
* **Associated Metadata** – links to protocols, consent forms, and study design details

---

**In the HADatAc repository:**

* Studies are created and managed via the *Studies* section of the interface or through **study metadata templates**
* Each study acts as a container for:

  * Instruments and instrument instances
  * Platforms and platform instances
  * Deployments
  * Datasets
* Study metadata is stored in RDF and linked to ontology terms for semantic consistency

---

**Why studies are important:**

* Provide the **organizational framework** for all collected data
* Ensure every dataset has a clear scientific context
* Enable filtering, querying, and reporting by research project
* Facilitate **data sharing** and interoperability with external repositories

---

**Example record:**

```
StudyID: STU-2024-01
Title: Physical Activity and Health in Adults
Principal Investigator: Dr. Jane Smith
Start Date: 2024-02-01
End Date: 2025-01-31
Description: Longitudinal study assessing the impact of physical activity on cardiovascular health in adults aged 30-50.
```

---

**Typical workflow involving studies:**

1. **Define the study** in HADatAc (via template or interface)
2. Link instruments, platforms, and deployments to the study
3. Collect and ingest datasets under the study’s context
4. Use study metadata to query, visualize, and report research results

---

If you want, I can now prepare **3.8: Datasets** so the wiki flows from *Study → Dataset* in the HADatAc data model. That’s where we describe the actual outputs from deployments.
