# 10.2.2 - Development Test Scripts

This section explains how developers can test their changes within the drupal_tests container. The drupal_tests container provides an isolated environment with all the necessary tools for running Java-based tests using Selenium and JUnit. This allows developers to test their code changes without affecting the main system environment.

## Prerequisites

Before starting, ensure that you have already set up the development environment by running the following command:

```
docker-compose -f docker-compose-hascorepo-development.yml up --build -d
```

This will start all the necessary containers, including the drupal_tests container, which is configured for testing.

## Accessing the drupal_tests Container

Once the development environment is up and running, you can access the drupal_tests container in one of two ways:

### Option 1: Access via Docker
To access the drupal_tests container directly via the command line, use the following command:

```
docker exec -it drupal_tests bash
```

This will open an interactive shell session inside the drupal_tests container.

### Option 2: Access via Visual Studio Code (VSCode)

You can also access the container through Visual Studio Code, as explained in the [Development of GUI using VSCode](https://github.com/HADatAc/hascorepo/wiki/Development-of-GUI-using-Visual-Studio-Code) section of the Started Guide documentation. This method allows you to work in a more integrated development environment with code editing features.

## Running the Tests
Once inside the container, navigate to the tests directory, which contains the test files, and compile the Java tests.

### Step 1: Navigate to the Tests Directory
```
cd /opt/development/tests
```

### Step 2: Compile the Tests
To compile the Java tests, run the following javac command:

```
javac -cp ".:/opt/development/tests/selenium-java-4.26.0/*:/opt/development/tests/selenium-java-4.26.0/libs/*:/opt/development/junit4/*" /opt/development/tests/UnitTest.java
```

This command will compile the UnitTest.java file and any dependencies required for the test run.

### Step 3: Run the Tests
Once the tests are compiled, you can run them using the run-tests.sh script. This script will initiate the required environment and execute the tests using Selenium and JUnit.

Run the script with the following command:

```
./run-tests.sh
```
The test results will be displayed in the terminal after execution.

## Test Failure:
If a test fails, check the log output to identify the issue. You can debug further by looking into the specific test cases and reviewing the Selenium setup.

[Back](https://github.com/HADatAc/hascorepo-tech-guide/wiki/Testing-the-HASCO-GUI)

