# 6.1. INS 
# 1. What an INS Is
An **INS (Instrument Namespace Specification)** is a structured ontology, encoded in an Excel workbook, used to describe:

- Instrument classes  
- Instrument components  
- The internal structure of those components  
- Their stems (templates)  
- Measurement slots  
- Codebooks (optional for continuous values)  
- Response options  
- Annotations and annotation templates  

Each element in the INS is represented as a row in one sheet, identified by a **URI** that serves as its unique semantic identifier.  
The entire INS is a **linked graph encoded in Excel**, not a relational table.  
All relationships between elements are expressed via **URI references**, never through positional or implicit relationships.

---

# 2. Global Architectural Principles

## 2.1 Everything has a URI
Every INS element—instrument, slot, component, stem, codebook, response option, annotation—has:

- A unique `hasURI`  
- A prefix derived from the Namespaces sheet (commonly `ahead:`)  
- A last URI segment whose prefix letters indicate the element type  
- **No underscores** in the last segment  

### Examples of URI Patterns
| Element Type | Example URI Pattern |
|--------------|---------------------|
| Instrument | `ahead:INS<hash>` |
| Component Stem | `ahead:DSM<hash>` or `ahead:DETSTEM-...` |
| Component | `ahead:DTC<hash>` or `ahead:DET-...` |
| Slot Element | `ahead:INS<hash>/CTS/0001` |
| Subcontainer | `ahead:SCT<hash>` |
| ContainerSlot | `<parent>/CTS/0001` |
| CodeBook | `ahead:CBK<hash>` (if used) |
| ResponseOption | Undefined in your file |

### Valid last-segment examples
- `DSM1748382198865055`  
- `INS1746034553665165`  
- `DTC1746035468273845`

Your file is fully consistent with these rules.

---

## 2.2 No underscores allowed
Correct: `ahead:INS1746034553665165`  
Incorrect: `ahead:INS_1746034553665165`

---

## 2.3 URIs express all relationships
Relationships are never positional; they are always declared explicitly.

Examples:

A **Component** references:
- its ComponentStem → `vstoi:hasComponentStem`  
- its CodeBook → `vstoi:hasCodebook` (optional)  
- its Slot → via `vstoi:isAttributeOf` or through SlotElement linkage  

A **SlotElement** references:
- parent instrument → `vstoi:belongsTo`  
- component inserted → `vstoi:hasComponent`  
- ordering → `vstoi:hasNext`, `vstoi:hasPrevious`  
- the instrument’s first slot is linked via `vstoi:hasFirst`

---

# 3. INS Workbook-Level Structure
Your template contains **11 sheets in fixed order**:

1. InfoSheet  
2. Namespaces  
3. Instruments  
4. SlotElements  
5. ComponentStems  
6. Components  
7. CodeBooks  
8. CodeBookSlots  
9. ResponseOptions  
10. Annotations  
11. AnnotationStems  

This order is part of the metadata contract.

---

# 4. The Sheets in Detail

## 4.1 InfoSheet
A simple two-column listing of dependencies and sheet ordering.

Example:
| Attribute | Value |
|-----------|--------|
| hasDependencies | #Namespaces |
| Instruments | #Instruments |
| SlotElements | #SlotElements |
| ComponentStems | #ComponentStems |
| Components | #Components |
| … | … |

Works as a **table of contents** for the workbook.

---

## 4.2 Namespaces
Defines URI prefixes.

Columns:
- `hasPrefix`
- `hasNameSpace`
- `hasFormat`
- `hasSource`

Your file contains only headers; all URIs use implicit prefix `ahead:`.

---

## 4.3 Instruments
Represents instrument classes.

Key columns:
- `hasURI`
- `hasco:hascoType`
- `rdfs:subClassOf`
- `rdfs:label`
- `vstoi:hasShortName`
- `vstoi:hasLanguage`
- `vstoi:hasVersion`
- `rdfs:comment`
- `vstoi:hasFirst` → first SlotElement

Optional fields support temperature ranges, documents, images, etc.

---

## 4.4 SlotElements
Define instrument structure and order.

Columns:
- `hasURI`
- `hasco:hascoType`
- `vstoi:belongsTo`
- `vstoi:hasComponent`
- `vstoi:hasNext`
- `vstoi:hasPrevious`
- `vstoi:hasPriority`
- `rdfs:label`

Slot URIs follow pattern:

```
ahead:INS<hash>/CTS/0001
ahead:INS<hash>/CTS/0002
```

---

## 4.5 ComponentStems
Templates for reusable components.

Columns:
- `hasURI` (e.g., `ahead:DSM<hash>`)
- `rdf:type = vstoi:ComponentStem`
- `rdfs:label`
- `vstoi:hasContent`
- `vstoi:hasLanguage`
- `vstoi:hasVersion`
- `rdfs:comment`

Usually map 1:1 to sensor categories.

---

## 4.6 Components
Concrete instances of component stems.

Columns:
- `hasURI` (`ahead:DTC<hash>`)
- `rdf:type`
- `rdfs:label`
- `vstoi:hasComponentStem`
- `vstoi:hasCodebook` (optional)
- `vstoi:isAttributeOf` (rare)

Components attach to instruments via **SlotElements**.

---

## 4.7 CodeBooks
Empty in your file. Optional.

Columns:
- `hasURI`
- `rdfs:label`
- `vstoi:hasContent`
- etc.

You conceptually support a **generic continuous-value codebook** even if not represented.

---

## 4.8 CodeBookSlots
Define entries in a codebook. Empty in your file.

Columns:
- `hasURI`
- `vstoi:belongsTo`
- `vstoi:hasResponseOption`
- `vstoi:hasPriority`

---

## 4.9 ResponseOptions
Empty in your file.

Columns:
- `hasURI`
- `rdfs:label`
- `vstoi:hasContent`

---

## 4.10 Annotations  
## 4.11 AnnotationStems
Empty, but available for metadata and documentation.

---

# 5. URI and Identity Rules

## 5.1 Required rules
- URIs are **globally unique**  
- URIs use prefixes defined in Namespaces  
- Last segment:  
  - begins with type prefix (INS, DTC, DSM, etc.)  
  - followed by numeric hash  
  - never uses underscores  

### Slot URIs:
```
ahead:INS<hash>/CTS/0001
ahead:INS<hash>/CTS/0002
```

### Slot chains:
- Instrument uses `vstoi:hasFirst`
- Slots use `vstoi:hasNext` and `vstoi:hasPrevious`

---

# 6. Component Modeling Rules

## 6.1 Every sensor = one ComponentStem  
Examples:  
- Material Weight Sensor  
- Airflow Sensor  

## 6.2 Each ComponentStem → exactly one Component

## 6.3 Components connect via SlotElements  
Not directly to the instrument.

## 6.4 Generic continuous-value codebook exists  
Optional to explicitly include it.

---

# 7. Example: Esco INS
Your Esco INS consists of:
- **1 Instrument**  
- **6 ComponentStems**  
- **6 Components**  
- **6 SlotElements**  
- No CodeBooks / ResponseOptions / Annotations  

URIs are valid and internally consistent.  
SlotElement chain is correctly linked.

---

# 8. Using This Specification Going Forward
You can now generate INS files that:
- Follow URI naming conventions  
- Maintain referential integrity  
- Build instruments via stems → components → slots  
- Optionally activate codebooks  
- Add metadata and annotations  
- Contain multiple instruments  
- Validate or compare INS structures  
- Convert informal instrument descriptions into INS format


[Back](Writing-Metadata-Templates)
