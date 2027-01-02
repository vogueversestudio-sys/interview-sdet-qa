# Framework/Architecture — Interview Q&A

## 1. How do you ignore a test method - which annotation attribute is used?

**Spoken answer**

TestNG annotations control when my code runs. BeforeSuite runs once for the whole suite, BeforeTest once for each test tag in the XML, BeforeClass once per class, and BeforeMethod before every test method. The After annotations run in the opposite order. To skip a test I write enabled equals false inside the Test annotation. To send data I use a DataProvider, and to pick tests I use groups. [Add: which ones your project uses, for example BeforeMethod to open the browser and AfterMethod to close it.]

**Reference / short answer**

@Test(enabled = false) in TestNG (or throw SkipException to skip at runtime); @Disabled in JUnit 5, @Ignore in JUnit 4.

---

## 2. Explain your Selenium framework in depth. Where have you used OOP concepts in it?

**Spoken answer**

I explain my framework in layers. At the top are the test classes, run by TestNG. Below that are page classes, one per page, which hold the locators and actions. Then there is a base layer: the driver factory, config reader, waits and utilities for Excel, API and database. On the side I have reporting and logging, and everything runs from Maven in Jenkins. For OOP: page classes use encapsulation, tests extend a base class which is inheritance, and WebDriver driver equals new ChromeDriver is polymorphism. [Add: what you built yourself.]

**Reference / short answer**

Describe layers, not tool names: test layer (TestNG/JUnit/Cucumber), page or component objects, driver factory (ThreadLocal for parallel runs), per-environment config, test-data layer, utilities (waits, API clients, DB), reporting (Extent/Allure), logging and the CI entry point. Then trace one test end to end and say what you personally built and why.

---

## 3. A package has 10 classes: how do you run the first six in parallel and the remaining four sequentially? Write the testng.xml.

**Spoken answer**

In TestNG I control parallel runs in the testng.xml file. I set the parallel attribute to methods, classes or tests, and I set thread-count. To run six classes in parallel and four one by one, I make two test tags in one suite: the first has parallel equals classes with the six classes, and the second has no parallel attribute with the other four. The important part is thread safety: I keep the driver in a ThreadLocal so each thread has its own browser, and tests do not share data.

**Reference / short answer**

Two <test> blocks in one suite: <test name="par" parallel="classes" thread-count="6"> listing six classes, and <test name="seq"> (no parallel attribute) listing four. Leave the suite itself non-parallel so the second test starts after the first.

---

## 4. An e-commerce feature A is built by one team and feature B by another. Design a test framework that can test A alone and the intersection of A and B.

**Spoken answer**

I start with questions: what type of application, which team skills, how it will run in CI. Then I design in layers: a core layer with driver, config, waits and logging; a page or API layer; test data; the tests; and reporting. For two features built by two teams, I keep one shared core and a separate module for each feature, plus an integration module for the tests that need both. I build one small flow end to end first, then add parallel runs and CI.

**Reference / short answer**

Build a shared core (drivers, clients, data, reporting) with one test module per feature and a separate integration module that depends on both. Use contract tests and stubs at the A/B boundary so A can be tested alone, tag tests by feature and integration, and run the intersection suite when either side changes.

---
