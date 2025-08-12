# 10.1.1. Available Tests


## **A1 Package**
- **FullRegressionTest** – Runs a full regression suite covering multiple components of HASCO.
- **FullSetup** – Prepares the environment with standard datasets and configurations.
- **FullSetupWSandNHANES** – Sets up environment including Web Survey (WS) and NHANES datasets.
- **RegressionOntologiesTest** – Verifies ontology-related features.
- **RegressionTEST** – General regression test runner.

---

## **DA Package**
- **DADeleteTest** – Deletes DA files from the repository.
- **DAIngestTest** – Ingests DA files into the system.
- **DARegressionTest** – Runs regression checks on DA ingestion and processing.
- **DAUploadTest** – Uploads DA files to the repository.

---

## **DP2 Package**
- **DP2DeleteTest** – Deletes DP2 files.
- **DP2IngestTest** – Ingests DP2 files into the system.
- **DP2RegressionTest** – Validates DP2 ingestion results.
- **DP2UploadTest** – Uploads DP2 files.

---

## **DSG Package**
- **DSGDeleteTest** – Deletes DSG files.
- **DSGIngestTest** – Ingests DSG files.
- **DSGRegressionTest** – Runs regression checks for DSG.
- **DSGUploadTest** – Uploads DSG files.

---

## **INS Package**
- **INSDeleteTest** – Deletes INS files.
- **INSFullIngest** – Runs a complete ingestion process for INS files.
- **INSFullWorkflowTest** – Uploads, ingests, verifies, and deletes INS files in one flow.
- **INSIngestHierarchyTest** – Ingests INS hierarchy files.
- **INSNHANESIngestTest** – Ingests NHANES-specific INS files.
- **INSRegressionTest** – Regression test for INS ingestion.
- **INSUploadTest** – Uploads INS files.

---

## **SDD Package**
- **SDDDeleteTest** – Deletes SDD files.
- **SDDIngestNHANESTest** – Ingests NHANES-specific SDD files.
- **SDDIngestWSTest** – Ingests WS-specific SDD files.
- **SDDRegressionTest** – Runs regression checks on SDD ingestion.
- **SDDUploadTest** – Uploads SDD files.

---

## **STR Package**
- **STRDeleteTest** – Deletes STR files.
- **STRIngestTest** – Ingests STR files.
- **STRRegressionTest** – Regression checks for STR ingestion.
- **STRUploadTest** – Uploads STR files.

---

## **base Package**
- **BaseDelete** – Base class for delete operations.
- **BaseIngest** – Base class for ingest operations.
- **BaseRep** – Base repository operations.
- **BaseTest** – General base class for Selenium tests.
- **BaseUpload** – Base class for upload operations.

---

## **config Package**
- **AdminAuto** – Automates configuration tasks in admin panel.
- **AttachPDFINST** – Attaches PDF documents to instruments.
- **BEViaFEStatusSimpleCheck** – Simple backend/frontend status check.
- **BEViaFEStatusTest** – Detailed backend/frontend status verification.
- **BackendUPTest** – Confirms backend service availability.
- **EnvConfig** – Configures environment variables for tests.
- **FusekiConnectionTest** – Validates Fuseki database connection.
- **FusekiFromHascorepoTest** – Checks Fuseki connection specifically from HASCOREPO.
- **UninstallPmsrModuleTest** – Tests uninstalling the PMSR module.

---

## **docker Package**
- **ResetDockerTest** – Resets and restarts all Docker containers used by HASCO.

---

## **repository Package**
- **ConfigurationValidationTest** – Verifies repository and namespace configuration.
- **DeleteALLTriplesTest** – Deletes all triples from the repository.
- **NamespaceTableVerificationTest** – Validates namespace table contents.
- **NamespacesNHANESTest** – Checks NHANES ontologies in namespaces.
- **NoNamespacesTest** – Verifies behavior when no namespaces are loaded.
- **ReloadALLTriplesTest** – Reloads all triples in the repository.
- **ReloadSelectedTest** – Reloads triples for selected ontologies.
- **RepositoryFormAutomationTest** – Automates repository form configuration.

---

## **utils Package**
- **FullDeleteTest** – Deletes all uploaded data files.
- **FullIngestNHANESTestDRAFT** – Ingests NHANES data as draft.
- **FullIngestTestCURRENT** – Ingests current data set.
- **FullIngestTestDRAFT** – Ingests draft dataset.
- **FullIngestWSTestDRAFT** – Ingests WS data as draft.
- **FullUploadNHANESTestALL** – Uploads all NHANES data files.
- **FullUploadTestDPQ** – Uploads DPQ data file.
- **FullUploadWS** – Uploads WS data.
- **FullWorkflowTest** – Complete upload, ingest, and validation workflow.
- **FullWorkflowWithDeleteTest** – Full workflow including deletion.
- **InstrumentAddPdfDemoTest** – Demo test for adding PDFs to instruments.
- **InstrumentAddPdfTest** – Adds PDFs to instruments.
