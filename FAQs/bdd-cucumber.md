# BDD/Cucumber — Interview Q&A

## 1. How do you run some code before only the first scenario of a feature file?

**Spoken answer**

Hooks are blocks of code that run before or after each scenario. I use the Before hook to open the browser and the After hook to take a screenshot on failure and close the browser. To run something only for one scenario, I put a tag on that scenario and write a tagged hook, like Before with the tag name. If the steps are business steps that every scenario needs, I use Background instead of a hook.

**Reference / short answer**

Tag that scenario and use a tagged hook: @Before("@first"). For once-per-run setup use @BeforeAll; for steps shared by every scenario use Background.

---

## 2. Write a Scenario Outline.

**Spoken answer**

A Scenario Outline runs the same scenario many times with different data. I write the steps once and put placeholders in angle brackets, like user and password. Below the steps I add an Examples table with one row for each set of data. Cucumber runs the scenario once for every row. I use it for cases like login with valid and invalid users. It is different from a DataTable, which passes a table to one step inside a single run.

**Reference / short answer**

```gherkin
Scenario Outline: Login
  Given the user is on the login page
  When they sign in as "<user>" with "<password>"
  Then they see "<result>"
  Examples:
    | user | password | result |
    | amy  | right1   | Home   |
    | amy  | wrong    | Error  |
```

---
