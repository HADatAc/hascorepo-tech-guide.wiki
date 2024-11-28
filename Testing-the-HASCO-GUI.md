# 10.2. Testing the HASCO/GUI

## [10.2.1 Production Test Scripts](Production-Test-Scripts)

## [10.2.2. Development Test Scripts](Development-Test-Scripts)

## REQUIREMENTS

| SOFTWARE | VERSION |
| :-------- | :-------: |
| openjdk | 11 |
| ChromeDriver | [Same as your Chrome version](https://googlechromelabs.github.io/chrome-for-testing/) |

## TEST ENVIROMENT
| SOFTWARE | VERSION |
| :-------- | :-------: |
| Drupal | 10.3.6 |
| Hascorepo | DEV_0.8+ |

## TEST FILES

**IMPORTANT:** There are several test files you can use (SDD's, DSG's, DD's) and they are located on folder **example** on the **ROOT** folder

Remeber you must change the file name on the corresponding **TEST JAVA FILE**, and **RECOMPILE** it again in order to work.

<br>

***

## COMPILE ALL JAVA FILES

```
javac -cp ".:selenium-java-4.26.0/selenium-java-4.26.0.jar:selenium-java-4.26.0/libs/*:junit-platform-console-standalone-1.8.2.jar" hascorepo/*.java
```

## RUN SPECIFIC CLASS METHOD ("studyExists")

```
java -cp ".:selenium-java-4.26.0/selenium-java-4.26.0.jar:selenium-java-4.26.0/libs/*:junit-platform-console-standalone-1.8.2.jar:hascorepo" org.junit.platform.console.ConsoleLauncher --select-method "hascorepo.DSG#studyExists"
```

## RUN ALL CLASS METHOD's

```
java -cp ".:selenium-java-4.26.0/selenium-java-4.26.0.jar:selenium-java-4.26.0/libs/*:junit-platform-console-standalone-1.8.2.jar:hascorepo" org.junit.platform.console.ConsoleLauncher --select-class "hascorepo.DSG"
```

<br>

***

## AVAILABLE TEST METHODS
Here are current available test methods you can use

<br>

| FILE | CLASS | METHOD
| -------- | -------- | -------- |
| BaseTest.java | BaseTest | **autenticate** |
| Icons.java | Icons | **checkIcon** | 
| DSG.java | DSG | **addNew<br>ingestDSG<br>studyExists** |
| SDD.java | SDD | **addNew<br>ingestSDD<br>semanticDictionaryExists** |
| Instrument.java | Instrument | --- |




<br><br>

[Back](Testing)