# 10.1. Testing the HASCOREPO

[Back](Testing)


The HASCOREPO project includes a comprehensive suite of automated tests to verify that the repository, ingestion processes, data configurations, and integrations are functioning correctly.

Tests are implemented in **Java** using **JUnit** and **Selenium WebDriver**, and are organized into packages based on the type of data or feature being tested.  
They can be run locally or in a continuous integration (CI) environment such as GitHub Actions.

---

## **Purpose of the Tests**
- Validate that ontologies and namespaces are correctly configured.
- Ensure that data ingestion for different file types (INS, DP2, DSG, SDD, STR, DA) works end-to-end.
- Confirm that regression tests detect unexpected changes in functionality.
- Check system configuration, environment connectivity, and backend availability.
- Support maintenance and deployment workflows (e.g., Docker reset tests).

---

## **Structure**
The test classes are grouped in packages under `tests/`:

- **A1** – Full regression and setup scripts.  
- **DA**, **DP2**, **DSG**, **INS**, **SDD**, **STR** – Tests specific to each file type, covering upload, ingestion, regression, and deletion.  
- **base** – Common base classes for consistent Selenium setup and helper methods.  
- **config** – Tests for repository configuration, backend connectivity, and environment checks.  
- **docker** – Utility tests for resetting Docker containers.  
- **repository** – Tests for namespace and repository validation.

---

## **Running the Tests**

### **Requirements**
- **Java 11 or later** (Java 21 recommended for newer tests).
- **Maven** for dependency management and execution.
- A running instance of HASCOREPO (local or remote).
- Chrome/Chromium browser with matching **ChromeDriver**.
- If running in CI, ensure the Docker services and required datasets are loaded.

### **Execution**
From the root of the project:
```bash
mvn test
````

Or run an individual test class:

```bash
mvn -Dtest=INSRegressionTest test
```

You can also run directly from an IDE such as IntelliJ IDEA or Eclipse.

---

## **Next**

See [[10.1.1. Available Tests](https://chatgpt.com/c/10.1.1.-Available-Tests)](10.1.1.-Available-Tests) for a detailed list of all tests and their descriptions.

```
