# 3.11. Semantic Variables


[Back](What-are-HASCOs-Key-Elements)A **Semantic Variable** in HADatAc extends the concept of a regular *Variable* by adding **semantic annotations** that precisely describe its meaning using ontology terms and linked-data URIs.  
Where a regular variable may only have a label or local identifier, a semantic variable **links that label to a formal ontology term** so the meaning is unambiguous for both humans and machines.

**Key characteristics of a Semantic Variable:**

- **Semantic Identifier (URI)** — globally unique reference to the variable’s concept (e.g., `http://semanticscience.org/resource/SIO_000300`)  
- **Variable Label** — human-readable name (e.g., "Body Mass Index")  
- **Definition** — formal definition taken from an ontology  
- **Measurement Type** — what the variable measures (e.g., height, mass, temperature)  
- **Unit of Measurement** — standardized unit reference (e.g., `obo:UO_0000039` for kilograms)  
- **Value Type** — expected data type (numeric, categorical, text, date/time, boolean, etc.)  
- **Linked Ontologies** — one or more ontologies providing the definition and context

**Differences between Regular Variables and Semantic Variables:**

| Regular Variable | Semantic Variable |
| ---------------- | ----------------- |
| May have only a name or project-specific ID | Has a globally unique URI from an ontology |
| Interpretation can be ambiguous or context-dependent | Interpretation is explicit and machine-readable |
| Harder to combine across studies | Easily comparable and integrable across studies |

**In the HADatAc repository:**

- Semantic Variables are registered with ontology URIs in metadata templates and instrument definitions.  
- They are used when mapping instrument fields and uploaded data to ontology terms during ingestion.  
- They enable SPARQL queries and reasoning that find equivalent variables across datasets.  
- They support FAIR principles (Findable, Accessible, Interoperable, Reusable).

**Why Semantic Variables matter:**

- Remove ambiguity and ensure consistent interpretation of measurements.  
- Enable cross-study and cross-instrument integration and comparison.  
- Support automated reasoning, data discovery, and long-term reuse.

**Example (Turtle-like snippet):**

```turtle
@prefix sio: <http://semanticscience.org/resource/> .
@prefix obo: <http://purl.obolibrary.org/obo/> .

<http://hadatac.org/var/VAR-001> a sio:Measurement ;
    rdfs:label "Body Mass Index" ;
    rdfs:comment "A measurement that relates a person's weight to their height." ;
    sio:hasUnit obo:UO_0000187 ;    # kilograms per square meter
    sio:hasValueType "Numeric" .
````

**Typical workflow involving Semantic Variables:**

1. Choose or register an ontology term (URI) for the variable.
2. Add the semantic variable to instrument or variable templates.
3. Map instrument fields to the semantic variable during ingestion.
4. Query and analyze datasets using the semantic variable URIs.

```
