# 3.6. Deployments

[Back](What-are-HASCOs-Key-Elements)

In HADatAc, a **Deployment** represents the **event** or **period of time** in which an instrument (or set of instruments) is placed on a platform and actively used to collect data in the context of a study.
It connects three key elements:

* **Instrument** – the tool that collects the data
* **Platform** – the location or entity hosting the instrument
* **Study** – the research activity under which the deployment occurs

A deployment provides the **who, where, when, and how** for data collection.

---

**Key characteristics of a Deployment:**

* **Deployment ID** – unique identifier in HADatAc
* **Instrument** – linked instrument being deployed
* **Platform** – location or carrier of the instrument
* **Study** – the study in which the deployment occurs
* **Start and End Dates** – when data collection began and ended
* **Deployment Conditions** – optional details like environmental settings or operational parameters

---

**In the HADatAc repository:**

* Deployments are typically created by filling out **deployment metadata templates** or via the web interface
* Each deployment entry establishes the connection between instrument, platform, and study
* Deployments can be searched, listed, and linked directly to datasets in the system
* Deployment metadata ensures that collected data is **traceable and reproducible**

---

**Why deployments are important:**

* They define the **context** for each dataset
* They allow multiple instruments to be linked to the same platform or study at different times
* They make it possible to compare measurements across different times, places, and conditions

---

**Example record:**

```
DeploymentID: DEP-2024-001
Instrument: INS-003 (Thermometer)
Platform: PLT-001 (Weather Station – North Campus)
Study: STU-2024-01
Start Date: 2024-02-15
End Date: 2024-03-01
```

---

**Typical workflow involving deployments:**

1. **Define instruments** and **platforms**
2. **Create a deployment** linking them in the context of a study
3. Collect data during the deployment period
4. **Ingest datasets** and associate them with the deployment record

---
