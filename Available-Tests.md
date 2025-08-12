# 10.1.1. Available Tests

[Back](10.1.-Testing-the-HASCOREPO)

This section lists **all** available automated tests in HASCOREPO, organized by package.  
Each entry includes the **class name**, a short description of its purpose, and its key methods.

---

## **Package: `tests.a1`**  
General regression and workflow orchestration.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `InstrumentFullWorkflowTest` | Executes the full workflow for INS files: upload, ingest, regression check, delete. | `fullWorkflow` |
| `RepositoryFormAutomationTest` | Automates the filling of the repository configuration form in Drupal. | `configureRepositoryForm` |

---

## **Package: `tests.base`**  
Common Selenium setup and utility classes.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `BaseTest` | Handles WebDriver initialization, authentication, and helper actions. | `authenticate`, `clickWithJS`, `waitForElement` |

---

## **Package: `tests.config`**  
Environment and configuration validation.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `ConfigurationValidationTest` | Verifies repository settings and namespaces configuration. | `validateRepository`, `validateNamespaces` |
| `FusekiConnectionTest` | Validates connectivity between HASCOAPI and Fuseki backend via API. | `checkFusekiConnection` |

---

## **Package: `tests.da`**  
Tests for DA (Data Acquisition) files.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `DAUploadTest` | Uploads DA files. | `uploadDA` |
| `DAIngestTest` | Ingests uploaded DA files. | `ingestDA` |
| `DARegressionTest` | Checks if DA data exists post-ingestion. | `dataExists` |
| `DADeleteTest` | Deletes uploaded DA files. | `deleteDA` |

---

## **Package: `tests.dp2`**  
Tests for DP2 files.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `DP2UploadTest` | Uploads DP2 files. | `uploadDP2` |
| `DP2IngestTest` | Ingests uploaded DP2 files. | `ingestDP2` |
| `DP2RegressionTest` | Checks if DP2 data exists post-ingestion. | `dataExists` |
| `DP2DeleteTest` | Deletes uploaded DP2 files. | `deleteDP2` |

---

## **Package: `tests.dsg`**  
Tests for DSG (Data Study Group) files.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `DSGUploadTest` | Uploads DSG files. | `uploadDSG` |
| `DSGIngestTest` | Ingests uploaded DSG files. | `ingestDSG` |
| `DSGRegressionTest` | Verifies existence of the study. | `studyExists` |
| `DSGDeleteTest` | Deletes uploaded DSG files. | `deleteDSG` |

---

## **Package: `tests.ins`**  
Tests for INS (Instrument Specification) files.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `InstrumentInsUploadTest` | Uploads INS files. | `uploadINS` |
| `InstrumentIngestTest` | Ingests standard INS file. | `ingestINS` |
| `InstrumentIngestHierarchyTest` | Ingests INS hierarchy file. | `ingestHierarchyINS` |
| `INSRegressionTest` | Validates that INS was correctly ingested. | `instrumentExists` |
| `InstrumentDeleteTest` | Deletes uploaded INS files. | `deleteINS` |

---

## **Package: `tests.repository`**  
Namespace and repository-specific checks.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `NamespacesTest` | Verifies that namespace triples column is empty. | `checkEmptyTriples` |
| `NamespacesNHANESTest` | Checks NHANES ontologies loading, reloads and deletes triples. | `reloadTriples`, `deleteTriples` |

---

## **Package: `tests.sdd`**  
Tests for SDD (Semantic Data Dictionary) files.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `SDDUploadTest` | Uploads SDD files. | `uploadSDD` |
| `SDDIngestTest` | Ingests SDD files. | `ingestSDD` |
| `SDDRegressionTest` | Checks if semantic dictionary exists. | `semanticDictionaryExists` |
| `SDDDeleteTest` | Deletes uploaded SDD files. | `deleteSDD` |

---

## **Package: `tests.str`**  
Tests for STR (Study) files.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `STRUploadTest` | Uploads STR files. | `uploadSTR` |
| `STRIngestTest` | Ingests STR files. | `ingestSTR` |
| `STRRegressionTest` | Checks if STR study exists. | `studyExists` |
| `STRDeleteTest` | Deletes uploaded STR files. | `deleteSTR` |

---

## **Package: `tests.docker`**  
Utility scripts for Docker maintenance.

| Class | Description | Main Methods |
|-------|-------------|--------------|
| `DockerResetTest` | Resets and restarts Docker containers used by HASCOREPO. | `resetDocker` |

---

## **Test Files**
All test data files used by these scripts are located in:
