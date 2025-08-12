# 3.5. Platforms

[Back](What-are-HASCOs-Key-Elements)

In HADatAc, a **Platform** is any physical or virtual entity that can host, carry, or support one or more **instruments** during data collection.
Platforms provide **context** about **where** and **how** an instrument is deployed.

A platform can be:

* **Stationary** – fixed locations such as a weather station, laboratory bench, or clinic room
* **Mobile** – moving entities such as a vehicle, wearable device, or research vessel
* **Virtual** – online systems or services that host software-based instruments

---

**Key characteristics of a Platform:**

* **Platform ID** – unique identifier in HADatAc
* **Platform Label** – human-readable name
* **Platform Type** – category (e.g., Stationary, Mobile, Virtual)
* **Associated Instruments** – list of instruments deployed on the platform
* **Location Information** – geographic coordinates or address for stationary platforms
* **Operational Context** – conditions or usage notes (e.g., “mounted on drone”, “installed in lab room 3”)

---

**In the HADatAc repository:**

* Platforms are defined and managed through the *Platforms* section of the interface
* Each platform is linked to deployments that describe **when and how** an instrument was used on it
* Metadata about platforms can be provided via **platform templates** or entered manually
* Platforms can be reused across multiple studies and deployments

---

**Why platforms are important:**

* They provide **spatial and contextual metadata** for data collection events
* They help distinguish measurements collected under different conditions
* They enable **reproducibility** by documenting the environment where an instrument operated

---

**Example record:**

```
PlatformID: PLT-001
Label: Stationary Weather Station – North Campus
Type: Stationary
Location: 40.12345, -80.98765
Instruments: INS-003 (Thermometer), INS-004 (Anemometer)
```

---

**Typical workflow involving platforms:**

1. **Define the platform** (via template or form)
2. **Associate instruments** to the platform
3. **Deploy** the platform (with instruments) in a study
4. Collect and ingest data linked to both the instrument and platform

---

