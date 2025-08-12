# 3.1. Ontologies (and Namespaces) 

[Back](What-are-HASCOs-Key-Elements)

**Ontologies** are structured, formal definitions of concepts and relationships used to describe data in HADatAc.
They provide a **shared vocabulary** so that datasets can be linked, queried, and interpreted consistently by both humans and machines.
In HADatAc, ontologies are stored in the repository and define things like:

* Classes (e.g., `Study`, `Instrument`, `Dataset`)
* Properties (e.g., `hasParticipant`, `measuresVariable`)
* Controlled vocabularies for values

These ontologies are typically written in **OWL** or **RDF** and are loaded into the **Fuseki triple store**.

---

**Namespaces** are short, unique prefixes that reference the full URI of ontology terms.
They allow writing SPARQL queries and RDF data in a concise and readable way.

**Example:**

```
@prefix hasco: <http://hadatac.org/ont/hasco/> .
@prefix sio:   <http://semanticscience.org/resource/> .

hasco:Study1 sio:hasParticipant hasco:Participant42 .
```

**Here:**

* `hasco:` and `sio:` are **namespaces** (prefixes)
* The full URIs are only stored once and referenced by the prefixes
* The terms `Study1`, `hasParticipant`, and `Participant42` are **ontology terms** defined in their respective ontologies

---

**In the HADatAc repository:**

* Ontologies are managed via the *Namespaces* page (`/rep/manage/namespaces`)
* Each namespace entry specifies:

  * **Abbreviation** (prefix)
  * **Namespace** (full URI)
  * **In-Memory** status (if triples are loaded in Fuseki memory)
  * **Source URL** (where to fetch/update the ontology)
  * **MIME Type** (format, e.g., `application/rdf+xml`)

---

**Maintaining correct ontologies and namespaces is essential for:**

* Ensuring data ingestion works (links between datasets and metadata rely on them)
* Enabling correct prefix resolution in SPARQL and YASGUI queries
* Guaranteeing interoperability with external linked data sources

---

