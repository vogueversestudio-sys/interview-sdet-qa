### 1. What is Playwright? Advantages and Disadvantages

Playwright is an open-source end-to-end test automation framework developed by Microsoft. It is used to automate modern web applications and supports multiple browsers—Chromium, Firefox, and WebKit—using browser automation protocols. It supports multiple languages such as TypeScript, JavaScript, Python, Java, and .NET.

#### Advantages:
- **Cross-browser support:** A single test can run on Chromium, Firefox, and WebKit, covering Chrome, Edge, Safari, and Firefox.
- **Auto-waiting mechanism:** Playwright automatically waits for elements to be visible, enabled, and stable, reducing flaky tests.
- **Fast and reliable execution:** Based on WebSocket-based communication and uses browser contexts instead of full browser instances, making tests faster and more isolated.
- **Modern locator strategy:** Supports role-based, text-based, and test-id locators aligned with accessibility standards.
- **Rich features out of the box:** Includes codegen, network mocking, API testing, screenshots, videos, and tracing without extra libraries.

#### Disadvantages:
- **Relatively new framework:** Smaller ecosystem and community compared to Selenium.
- **Limited legacy browser support:** Does not support Internet Explorer or very old browser versions.
- **Mobile testing not supported:** Does not automate native mobile apps out of the box, but it does support mobile browser emulation.

### 2. Describe Playwright's architecture. How does it compare with Selenium? Playwright vs Selenium

Architecturally, Playwright uses a client–server architecture following WebSocket protocol, where the test code communicates with a Playwright server that directly controls browser engines like Chromium, Firefox, and WebKit. It also uses lightweight browser contexts instead of launching new browsers, which makes execution faster, more isolated, and more reliable.

```text
Test Code - Playwright Client - Playwright Server (Node.js) - Browser Engine (Chromium / Firefox / WebKit)

```

On the other hand, Selenium also uses client–server architecture but works through the WebDriver protocol, where test scripts send HTTP commands to a browser-specific driver like ChromeDriver, which then controls the browser. This adds another layer that introduces latency and flakiness.

```text
Test Code - Selenium Client - WebDriver Protocol (HTTP) - Browser Driver (ChromeDriver / GeckoDriver) - Browser
```

Fewer hops mean lower latency and better synchronization, so Playwright is faster.

### 3. Basic CLI commands (npm/npx) used in Playwright

| Category | Command | Purpose |
| :--- | :--- | :--- |
| Setup | `npm init playwright@latest` | Initializes a Playwright project with config, tests, and dependencies |
| Setup | `npm install -D @playwright/test` | Installs only the Playwright test runner package, does not create folders or config or install browsers, used for Existing project with manual setup |
| Browser Install | `npx playwright install` | Installs Chromium, Firefox, and WebKit |
| Browser Install | `npx playwright install chromium` | Installs only Chromium |
| Test Execution | `npx playwright test` | Runs all tests in headless mode |
| Test Execution | `npx playwright test --headed` | Runs tests with browser UI |
| Test Execution | `npx playwright test login.spec.ts` | Runs a specific test file |
| Test Execution | `npx playwright test --project=chromium` | Runs tests on a specific browser |
| Debugging | `npx playwright test --debug` | Opens Playwright Inspector |
| Debugging | `npx playwright test --ui` | Launches Playwright Test UI |
| Debugging | `npx playwright test --trace on-first-retry` | Captures trace on failures only |
| Codegen | `npx playwright codegen https://example.com` | Generates test code for a URL |
| Reporting | `npx playwright show-report` | Opens HTML test report |
| Reporting | `npx playwright test --reporter=html` | Runs tests with HTML reporter |
| CI / Advanced | `npx playwright test --workers=1` | Runs tests sequentially |
| CI / Advanced | `npx playwright test --grep "@smoke"` | Runs tests by tag |
| CI / Advanced | `npx playwright test --shard=1/3` | Runs tests in shards for CI, for parallel execution in multiple machines or jobs |

### 4. What configuration files are used in a Playwright framework?

| File | Purpose |
| :--- | :--- |
| `playwright.config.ts` | Core Playwright test execution configuration, defines browsers, reporters, timeouts, retries, and parallelism |
| `tsconfig.json` | TypeScript configuration, defines TypeScript compilation, module resolution and strictness |
| `package.json` | Manages dependencies, defines npm scripts for test execution |
| `cucumber.json` | Cucumber BDD execution and reporting configuration |
| CI config files | CI/CD pipeline execution in .yml files |
| `.env` | Environment-specific variables like URLs, credentials, tokens to Avoid hardcoding sensitive data |
| Test data config files | External test data management |

### 5. What is the @playwright/test package in Playwright? How is it different from the playwright package?

`@playwright/test` is Playwright’s official test runner and assertion library. It provides a complete testing framework that can be used to write, run, and manage end-to-end tests in Playwright without relying on third-party test frameworks.

**<u>playwright (Automation Layer):</u>** This is the lowest usable layer, talks directly to browser engines, it provides APIs like:

* `chromium.launch()`
* `browser.newContext()`
* `page.goto()`
* `page.click()`

**<u>@playwright/test (Test Runner Layer):</u>** This layer is built on top of playwright, it adds:

* Test runner (`test()`)
* Built-in assertions (`expect`)
* Auto-waiting and auto-retries
* Fixtures (`page`, `browser`, `context`)
* Parallel execution (`workers`)
* Reporting (HTML, JSON)
* CLI (`npx playwright test`)

### 6. What are the different locators that Playwright supports?

| Locator Type | Example Code Snippet |
| :--- | :--- |
| Role-based (Recommended) | `page.getByRole('button', { name: 'Login' })` |
| Text-based | `page.getByText('Welcome')` |
| Label-based | `page.getByLabel('Username')` |
| Placeholder-based | `page.getByPlaceholder('Enter email')` |
| Test ID (Best Practice) | `page.getByTestId('login-button')` |
| CSS Selector | `page.locator('#login')` |
| XPath Selector | `page.locator('//button[text()="Login"]')` |
| Chained Locator | `page.locator('form').locator('button')` |
| Frame Locator | `page.frameLocator('#payment-frame').getByRole('button', { name: 'Pay' })` |

### 7. Why should you avoid XPath in Playwright? Or, Why role-based selectors like getByRole() are recommended by Playwright?

-> XPath is brittle (depends on DOM structure), hard to read and maintain, and also is slower compared to Playwright's native locators,

While role-based selectors like `getByRole()` are **more readable** (uses ARIA roles and accessible names), **stable**(Less affected by DOM changes) and also **faster** (optimized by playwright internally).

### 8. Difference between page.locator(selector).click(), page.click(selector) and page.$(selector).click()?

**locator().click()** is the recommended, more reliable approach with auto-waiting and retries.

**page.click()** is a convenience shortcut performs a direct one-time action but with limited flexibility.

**page.$().click()** uses a static element handle and should be avoided in test automation.

### 9. How do you select multiple elements?

In Playwright, we **select multiple elements using locator()**, which can represent one or many matching elements, so when multiple elements match the selector, the same Locator object acts as a collection that Playwright resolves dynamically at runtime.

Then, use APIs like **count() to get the count of matching elements and, nth(index) to perform any action on a particular element.**

```javascript
const items = page.locator('.product-item'); //locates all matching elements
const count = await items.count(); // get the count
for (let i = 0; i < count; i++) { //iterate all the elements
  await items.nth(i).click(); //perform action using index
}

//perform assertion on multiple elements
await expect(page.locator('.product-item')).toHaveCount(5);
await expect(page.locator('.product-item')).toContainText(['Item1','Item2']);
```
### 10. How do you handle dropdowns in Playwright?

-> For native dropdowns with `<select>` tags elements, Playwright provides a direct API - `page.selectOption('dropdownLocator', 'option')`. For custom or dynamic dropdowns, we interact **using locators and click or fill action.**

**1. Native HTML `<select>` Dropdown:** Use `selectOption()`.

```javascript
await page.selectOption('#country', 'India');
//For multi-select dropdowns
await page.selectOption('#skills', ['Java', 'TypeScript']);
```

**2. Custom / Non-`<select>` Dropdowns:** These are built using div, ul, li, etc.

```javascript
await page.locator('#dropdown').click();
await page.getByText('India').click();
//Or using role-based locators
await page.getByRole('option', { name: 'India' }).click();
```
**3. Handling Auto-Suggest / Dynamic Dropdowns:**

```javascript
await page.locator('#search').fill('Ind');
await page.getByText('India').click();
```
### 11. How do you handle checkboxes?

Using **.check()**

**1. Checking a Checkbox:** checks the checkbox only if it is not already checked [avoid .click()]

```javascript
await page.locator('#terms').check();
```

**2. Unchecking a Checkbox**

```javascript
await page.locator('#terms').uncheck();
```

**3. Verify Checkbox State**

```javascript
await expect(page.locator('#terms')).toBeChecked();
```

**4. Handling Multiple Checkboxes**

```javascript
const options = page.locator('input[type="checkbox"]');
const count = await options.count();
for (let i = 0; i < count; i++) {
  await options.nth(i).check();
}
```
### 12. How do you check whether an input element already has a value?

Using **.inputValue()**

```javascript
const value = await page.locator('#username').inputValue();
if (value !== '') {
  // input already has a value
}
await expect(page.locator('#username')).toHaveValue('admin'); //assertion
```
### 13. How do you handle Shadow DOM?

-> Playwright automatically supports open Shadow DOM, so standard locators like `locator()` and `getBy()` selector strategies work without special handling; closed Shadow DOM cannot be accessed/handled by playwright and should be tested through user-facing interactions.

**HTML:** sample shadow-root DOM

```html
<my-login>
  #shadow-root (open)
    <button>Login</button>
</my-login>
```

Normal playwright locator strategies will work

```javascript
await page.locator('my-login button').click();
await page.getByRole('button', { name: 'Login' }).click();
```
### 14. How do you handle iframes?

In Playwright, iframes are handled using **frameLocator()** or **locator.contentFrame()**, which automatically waits for the iframe and its elements

```javascript
await page.frameLocator('#payment-frame')
  .getByRole('button', { name: 'Pay' })
  .click();
// using locator.contentFrame()
const locator=page.locator('#my-frame').contentFrame().getByText('Submit');
await locator.click();
```

For nested iframes,

```javascript
await page.frameLocator('#outer-frame')
  .frameLocator('#inner-frame')
  .getByText('Confirm')
  .click();
```
### 15. How do you handle a new page or tab?

In Playwright, new pages or tabs are handled by waiting for the page event in the browser context, clicking the element that'll open the new page/tab and then interacting with the returned Page object.

```javascript
const [newPage] = await Promise.all([
  context.waitForEvent('page'), //wait for the 'page' event
  page.click('#open-new-tab') //click the element that'll open the new tab
]);
await newPage.waitForLoadState();
await newPage.bringToFront();
await newPage.click('#confirm'); //performing any action on the new tab
```

**Handling Multiple Tabs:**

**1️⃣ Handle Multiple Tabs Opened Dynamically- One After Another**

```javascript
const pages: Page[] = [];
// 1. Listener (ready first)
context.on('page', async page => {
  await page.waitForLoadState();
  pages.push(page);
});
// 2. Action that triggers new tab
await page.click('#open-new-tab');
```

**2️⃣ Handle Multiple Tabs from Different Actions**

```javascript
const [tab1] = await Promise.all([
  context.waitForEvent('page'),
  page.click('#open-tab-1')
]);
const [tab2] = await Promise.all([
  context.waitForEvent('page'),
  page.click('#open-tab-2')
]);
await tab1.bringToFront(); //switch between tabs
await tab2.bringToFront();
```
### 16. How do you handle pop-ups and windows?

=> Playwright handles popups based on their type: new windows via the popup event, JavaScript dialogs via the dialog event, and application modals using normal locators.

**1️⃣ Browser Popups (New Window):** Handled using the popup event.

```javascript
const [popup] = await Promise.all([
  page.waitForEvent('popup'),
  page.click('#open-popup')
]);
```

**2️⃣ JavaScript Alert / Confirm / Prompt Popups:** Handled using the dialog event.

```javascript
page.on('dialog', async dialog => {
  console.log(dialog.message());
  await dialog.accept();
});
await dialog.dismiss(); //to dismiss
```

**3️⃣ Application Modal Popups (HTML / CSS Modals):** These are not browser popups, but part of the DOM.

```javascript
await page.getByRole('dialog').getByText('Confirm').click();
```

Handled like normal elements using locators.
### 17. How do you handle file downloads and uploads?

Using the download event for download

```javascript
const [download] = await Promise.all([
  page.waitForEvent('download'),
  page.click('#download-report')
]);
// Save the Downloaded File
await download.saveAs('downloads/report.pdf');
```

using setInputFiles() for upload

```javascript
await page.setInputFiles('#upload', 'files/sample.pdf');
//upload multiple files
await page.setInputFiles('#upload', ['files/doc1.pdf', 'files/doc2.pdf']);
```
### 18. How do you handle Excel files?

=> Playwright itself does not provide Excel-specific APIs. Excel files are handled using Node.js libraries like xlsx to read or write Excel data.

**Reading Data from an Excel File:**

```javascript
import * as XLSX from 'xlsx';

const workbook = XLSX.readFile('test data.xlsx');
const sheet = workbook.Sheets[workbook.SheetNames[0]];
const data = XLSX.utils.sheet_to_json(sheet);

console.log(data);
```

**Writing Data to an Excel File:**

```javascript
const newSheet = XLSX.utils.json_to_sheet([{ name: 'John', age: 30 }]);
XLSX.utils.book_append_sheet(workbook, newSheet, 'Results');
XLSX.writeFile(workbook, 'output.xlsx');
```
### 19. How do you handle JSON files?

In Playwright, JSON files are handled using native Node.js support—either by importing them directly for static test data or reading/writing them with fs for dynamic use cases.

**1️⃣ Reading JSON Files (Static JSON import)**

```javascript
import data from '../data/testData.json';

console.log(data.username);
```

**2️⃣ Reading/Writing JSON Using fs (Dynamic / Runtime JSON update)**

```javascript
import fs from 'fs';
//to read
const data = JSON.parse(fs.readFileSync('data/testData.json', 'utf-8'));
//to write
const result = { status: 'PASS', time: '2s' };
fs.writeFileSync('output/result.json', JSON.stringify(result, null, 2));
```
### 20. How do you handle mouse actions?

Using locator-based APIs like `click()`, `hover()`, `dblclick()`, `dragAndDrop()` for reliability, and the low-level mouse API for advanced interactions like mouse move, down, up and scroll.

| Mouse Action | Example Code |
| :--- | :--- |
| Single Click | `page.locator('#submit').click()` |
| Hover | `page.locator('#menu').hover()` |
| Double Click | `page.locator('#item').dblclick()` |
| Right Click | `page.locator('#file').click({ button: 'right' })` |
| Drag & Drop | `page.dragAndDrop('#src', '#dest')` |
| Mouse Move | `await page.mouse.move(100, 200);` |
| Mouse Down | `await page.mouse.down();`<br>`await page.mouse.move(300, 200);` |
| Mouse Up | `await page.mouse.up();` |
| Scroll | `page.mouse.wheel(0, 500)` |

### 21. How do you handle keyboard actions?

Using locator-based APIs for common typing like `fill()`, `type()` and the keyboard API for advanced key presses and shortcuts.

| Keyboard Action | Example Code |
| :--- | :--- |
| Type text | `page.locator('#username').type('admin')` |
| Fill input | `page.locator('#username').fill('admin')` |
| Clear input | `page.locator('#search').fill('')` |
| Press single key | `page.keyboard.press('Enter')` |
| Key combination | `page.keyboard.press('Control+A')` |
| Tab navigation, move to next field | `page.keyboard.press('Tab')` |
| Sequential keys | `page.keyboard.down()` / `up()` |

### 22. How do you handle JavaScript actions?

=> JavaScript actions in Playwright are handled using `evaluate()`, but we should only use it when Element is not interactable using recommended locator-based actions.

```javascript
// to run JS inside the browser to click the element with id submit
await page.evaluate(() => {
  document.querySelector('#submit')?.click();
});
// perform js action on a specific element
await page.locator('#price').evaluate(el => el.click());
```
### 23. How to automate date pickers in Playwright?

=> if, native HTML date inputs then we can use `.fill()` but for custom date pickers we need to interact with the calendar UI using stable locators.

**1️⃣ Native HTML `<input type="date">` :** directly set the value using `fill()`.

```javascript
await page.locator('#dob').fill('2024-10-15');
```

**2️⃣ Custom Date Picker:** Usually built with `<div>`, `<span>`, `<button>`, interact with the calendar UI

```javascript
// Open date picker
await page.locator('#date-input').click();
// Select month/year if needed
await page.getByRole('button', { name: 'October 2024' }).click();
// Select day
await page.getByRole('gridcell', { name: '15' }).click();
```

**3️⃣ Dynamic / Navigable Calendar (Month-by-Month):** interact with the calendar UI

```javascript
while (!(await page.getByText('October 2024').isVisible())) {
  await page.getByRole('button', { name: 'Next Month' }).click();
}
await page.getByRole('gridcell', { name: '15' }).click();
```
### 24. How do you get the CSS value of an element?

Using `evaluate()` with `getComputedStyle()` or built-in assertions like `.toHaveCSS('property', 'expected value')`

```javascript
//using evaluate()
const color = await page
  .locator('#error')
  .evaluate(el => getComputedStyle(el).color); //actual value used by browser
expect(color).toBe('rgb(255, 0, 0)');

//using built-in assertion
await expect(page.locator('#error')).toHaveCSS(
  'color',
  'rgb(255, 0, 0)'
);
```
### 25. How to navigate forward and backward in Playwright?

Using built-in page navigation APIs.

**Navigate Back:** Moves to the previous page in browser history, Auto-waits for the page to load

```javascript
await page.goBack();
```

**Navigate Forward:** Moves to the next page in browser history, works only if forward history exists

```javascript
await page.goForward();
```

**Validate Navigation:**

```javascript
await expect(page).toHaveURL('/home');
```
### 26. How do you handle waiting and synchronization issues in Playwright? OR Explain Actionability / Auto-waiting

=> Playwright solves synchronization issues using auto-waiting and actionability checks, where it automatically waits for elements to be visible, enabled, and stable before interacting, which reduces flaky tests and the need for explicit waits.

* **What Is Auto-Wait / Actionability?**

Before performing actions like `click()`, `fill()`, or `type()`, Playwright automatically checks that the element is:

1. Attached to the
2. Visible
3. Enabled
4. Stable (not moving due to animations)
5. Receives events (not covered by another element

Only after all these conditions are satisfied does Playwright perform the action.
### 27. Assertions in Playwright - Hard assertions vs Soft assertions

=> Hard assertions stop the test immediately on failure, while soft assertions allow the test to continue and report all assertion failures together.

* Use **hard assertions** for blocking conditions/ crucial validations
* Use **soft assertions** for visual/UI validations like validating multiple labels, icons, colors (Avoid overusing soft assertions for critical flows)

```javascript
await expect(page.getByText('Welcome')).toBeVisible();
// If this fails, the test stops here

await expect.soft(page.getByText('Welcome')).toBeVisible();
await expect.soft(page.locator('#profile')).toBeVisible();
// Test continues even if one or both fail
```
### 28. Action timeout vs Expect timeout vs Test Timeout

**Action timeout** applies to **user actions**, it controls how long Playwright waits for an action (click, fill, type, etc.) to become actionable. (Default - 30secs)

**Expect timeout** applies to **assertions**, it controls how long Playwright retries an assertion [toBeVisible(), toHaveText(), toHaveURL()] before failing. (Default -5secs)

```javascript
await page.locator('#submit').click(); //uses actionTimeout
await expect(page.locator('#success')).toBeVisible(); //uses expect timeout
```

**Test timeout** in Playwright defines the **maximum time a single test is allowed to run**. If the test execution exceeds this time, Playwright fails the test. It can be configured globally ( in playwright.config.ts ), per suite, or per test ( using test.setTimeout() ).
### 29. How do you handle dynamic or delayed elements?

=> Playwright automatically waits for elements to become **visible, enabled, and stable**, which eliminates most manual synchronization issues. But if needed, we can use explicit waits like waitForURL, .waitForLoadState or wait for a specific element.

```javascript
// Primary approach
await page.locator('#submit').click(); // Auto-wait (default action timeout)
await expect(page.locator('#success')).toBeVisible();// Assertion (default expect timeout)
// wait for url
await page.waitForURL('**/dashboard');
// wait for load state
await page.waitForLoadState('networkidle');
// Explicit wait for specific element with state + timeout
await page.locator('#toast').waitFor({ state: 'visible', timeout: 10000 });
```
### 30. What are fixtures in Playwright?

=> Fixtures in Playwright are reusable test setup and teardown components that provide ready-to-use objects (like page, browser, context, request, testInfo) to tests. It helps to manage clean, isolated, and scalable test execution. Basically, Fixtures prepare the test environment before a test runs and clean it up afterward.

**Built-in Fixtures:** Playwright automatically creates a browser context, opens a page and closes everything after the test.

```javascript
test('example test', async ({ page }) => {
  await page.goto('https://example.com');
});
```

**Custom Fixtures:** You can create your own fixtures to reuse setup logic.

```javascript
import { test as base } from '@playwright/test';

export const test = base.extend({
  loggedInPage: async ({ page }, use) => {
    await page.goto('/login');
    await page.fill('#user', 'admin');
    await page.fill('#pass', 'admin123');
    await page.click('#login');
    await use(page);
  }
});
```

Usage:

```javascript
test('dashboard test', async ({ loggedInPage }) => {
  await loggedInPage.click('#profile');
});
```
### 31. How to use test hooks and where to place them?

**Hooks in Playwright** are lifecycle methods that run **before or after tests** to handle **setup and cleanup** tasks. They help avoid duplication, keep tests clean, get the test details and debugging.

We can create a "hooks" folder to keep all the hooks at one place(recommended) or we can keep it in the test file.

| Hook | When It Runs | Typical Use |
| :--- | :--- | :--- |
| `beforeAll` | Once before all tests in a file/describe | Global setup (login once, seed data) |
| `afterAll` | Once after all tests | Cleanup (close DB, clear data) |
| `beforeEach` | Before every test | Navigate, reset state, log testinfo |
| `afterEach` | After every test | Screenshot on failure, cleanup |

```javascript
//beforeAll - global setup (browser initialization etc.)
test.beforeAll(async () => {
  console.log('Runs once before all tests');
});

//beforeEach - before every test (for login or logging the test details)
test.beforeEach(async ({ page }) => {
  await page.goto('/login');
});
```
### 32. How do you set cookies in Playwright? OR How do you handle session storage / session management, avoid logging in multiple times, or skip the login step?

In Playwright, cookies are handled at the **browser context level**. You can **read, add, modify, or clear cookies** using the context APIs. Cookies are commonly used for **authentication, session management, and test setup.**

**1️⃣ Get All Cookies**

```javascript
const cookies = await page.context().cookies();
//for a particular URL
const cookies = await page.context().cookies('https://example.com');
//validating a cookie value
const session = cookies.find(c => c.name === 'session_id');
expect(session?.value).toBe('abc123');
```

**2️⃣ Add Cookies** (Common for Login Bypass)

```javascript
await page.context().addCookies([
  {
    name: 'session_id',
    value: 'abc123',
    domain: 'example.com',
    path: '/',
    httpOnly: true,
    secure: true
  }
]);
//After adding cookies:
```

**3️⃣ Clear Cookies**

```javascript
await page.context().clearCookies();
```

**4️⃣ Cookies with Storage State:** Cookies are automatically included when using storage state

```javascript
await context.storageState({ path: 'auth.json' });
//Reused later
test.use({ storageState: 'auth.json' }); // -> login in that same session
```
### 33. What are the testInfo and testError objects?

**testInfo** provides metadata and runtime details of a test, while **testError** represents the error details when a test fails and is accessed via **testInfo.error**.

testInfo and testError are used inside beforeEach and afterEach hooks to get the tests details and for handling error and debugging.

**<u>Using testInfo in beforeEach:</u>** Log test metadata / conditional setup

```javascript
import { test } from '@playwright/test';

test.beforeEach(async ({ page }, testInfo) => {
  console.log(`Starting test: ${testInfo.title}`);
  console.log(`Project: ${testInfo.project.name}`);

  await page.goto('/');
});
```

**<u>Using testInfo + testError in afterEach:</u>** Handle failure, capture error details
### 34. How do you share data across tests? / How do you handle data-driven tests? / How do you parameterize tests?

Using `test.describe` with external JSON/Excel test data files to create clean, data-driven tests where each data set generates its own independent test. Also we can use fixtures and parameterized tests to pass the test data.

**1️⃣ External JSON Test Data (`users.json`)**

```json
[
  { "username": "admin", "password": "admin123", "role": "admin" },
  { "username": "user1", "password": "user123", "role": "user" }
]
```

**2️⃣ Playwright Data-driven test Using `test.describe`**

```javascript
// (Code snippet cropped between screenshots — share if you'd like it added!)
```

**3️⃣ Parameterization Using `test.describe.each()`**

```javascript
test.describe.each(users)('Login as \$role', ({ username, password }) => {
  test('should login successfully', async ({ page }) => {
    // test steps
    await page.fill('#username', username);
    // test steps
  });
});
```

**4️⃣ Sharing Data Across Tests Using Fixtures**

```javascript
import { test as base } from '@playwright/test';
import userData from '../data/users.json';

export const test = base.extend({
  userData: async ({}, use) => {
    await use(userData);
  }
});
```

Use the Fixture in Tests

```javascript
import { test, expect } from './fixture';

test('login using fixture data', async ({ page, userData }) => {
  await page.goto('/login');
  await page.fill('#username', userData.username);
  await page.fill('#password', userData.password);
});
```

**<u>What is the recommended approach:</u>**

* Use parameterization when each dataset must behave like an independent test with clear reporting and parallel execution (each data represents different test)
* Use a for loop for simple, lightweight data reuse where reporting granularity is not critical. (maybe for test data generation, where testing/reporting is not critical)
* If the same data is needed across multiple tests, I pass it through a fixture so tests explicitly declare the dependency instead of looping or parameterizing, not recommended (For ex, if you want to run same set of tests but for different user levels)

### 49. How have you implemented OOP concepts in your Playwright framework?

=> I implemented OOP in Playwright using the Page Object Model with encapsulation, abstraction, inheritance, and polymorphism to build a scalable and maintainable framework.

I've implemented POM as OOPs Foundation where Each page acts as a class, Each action acts as a method and Each locator acts as a property. Using this -

* Reduced duplication
* Introduce modularity
* Faster maintenance
* Cleaner test structure

**1️⃣ <u>Encapsulation</u> - Bundling data and methods together for data security and controlled access.**

I keep locators and methods private inside page classes and expose only reusable actions - this hides implementation details and reduces test maintenance

```typescript
class LoginPage {
  private username = '#username';
  private password = '#password';

  async login(page, user, pass) {
    await page.fill(this.username, user);
    await page.fill(this.password, pass);
  }
}
```

**2️⃣ <u>Abstraction</u>: Hiding implementation and showing only the necessary actions to the user**

In the Tests, we only call high-level methods from the page class. So the user doesn't know how the method is implemented. It provides cleaner tests and focuses on business logic.

```typescript
await loginPage.login('admin', 'admin123');
```

**3️⃣ <u>Inheritance</u>: Extending the properties from parent class to child class**

We use a base/common page for common methods and extend other pages from that page, that'll reduce duplication and implemented centralized updates

```typescript
class LoginPage {
  async login(page, user, pass) {
    // login steps
  }
}

class AdminPage extends LoginPage {
  async deleteUser() {}
}

class UserPage extends LoginPage {
  async updateProfile() {}
}
```

**4️⃣ <u>Polymorphism</u>: Same methods to perform different tasks**

**Method Overriding:** Same method in parent class and child class, child class will override the parent class method to perform some different action.

```typescript
class LoginPage {
  async login(page) {
    console.log('Generic login');
  }
}

class AdminLoginPage extends LoginPage {
  async login(page) {
    console.log('Admin login');
  }
}
```

**Method Overloading:** Same methods in a single class, same method name but different parameters.

```typescript
await page.goto('https://example.com');
await page.goto('https://example.com', { timeout: 60000 });
//OR
await page.locator('#login').click();
await page.locator('#login').click({ force: true });
```

**5️⃣ <u>Interface</u>: Pure abstraction, we've implemented a Test Data Interface to define strict contracts for test data and fixtures, ensuring consistency and type safety across the framework.**

interfaces/UserData.ts - outline for the structure of test data

```typescript
export interface UserData {
  username: string;
  password: string;
  role: 'admin' | 'user';
}
```

Using the Interface with External Test Data - data/users.json

```json
{
  "username": "admin",
  "password": "admin123",
  "role": "admin"
}
```

Using It in a Test / Fixture

```typescript
import { UserData } from '../interfaces/UserData';
import user from '../data/users.json';
```

**<u>NOTE:</u>** TypeScript is not a purely OOP language, It is a multi-paradigm language that supports OOP. TypeScript compiles to JavaScript, and JavaScript itself is Prototype-based and not a pure class-based OOP language like Java.

So TypeScript basically adds **OOP syntax and type safety on top of JavaScript.**

### Additional Playwright Interview Questions

#### 1. What are the main features of Playwright?
Some of the main features include multi-browser support, headless mode, auto-waiting for elements, capturing screenshots and videos, and support for handling multiple tabs and frames.

#### 2. Why would you choose Playwright over Selenium?
Playwright provides better support for modern web applications, offering features like automatic waiting for elements, browser context isolation, faster execution, and native support for handling tabs, frames, and shadow DOMs.

#### 3. What browsers does Playwright support?
Playwright supports Chromium (Google Chrome), Firefox, and WebKit (Safari).

#### 4. What is the difference between Playwright and Puppeteer?
Playwright is designed to work with multiple browsers (Chromium, Firefox, WebKit), while Puppeteer is mainly focused on Chrome/Chromium. Playwright also has more advanced features like cross-browser support and better network management.

#### 5. What is a BrowserContext in Playwright?
A BrowserContext in Playwright is an isolated, incognito-like environment where a browser instance can be executed without sharing cookies or cache with other contexts, useful for parallel tests.

#### 6. Can you explain what auto-waiting in Playwright means?
Auto-waiting means Playwright automatically waits for elements to be ready (such as visible or interactable) before interacting with them, reducing the need for explicit waits in test scripts.

#### 7. How does Playwright handle multiple tabs?
Playwright allows you to handle multiple tabs through the page object. You can create new tabs and interact with each tab by switching between the page instances.

#### 8. What are selectors in Playwright?
Selectors are used to identify elements on the web page. Playwright supports various types of selectors, including CSS, XPath, text-based, and even custom selectors.

#### 9. What is headless mode in Playwright?
Headless mode runs the browser without a graphical user interface (GUI). It is commonly used in automated testing to run tests faster.

#### 10. How do you handle dropdowns and pop-ups in Playwright?
Playwright provides methods to handle dropdowns using `selectOption()` for dropdowns and `page.on()` event listeners for pop-ups and dialogs.

#### 11. What is Page in Playwright?
A Page is a single tab or a single frame in the browser that Playwright interacts with. Each page is a fresh context for performing user actions or extracting data.

#### 12. How do you capture a screenshot in Playwright?
Playwright allows capturing screenshots using the `screenshot()` method. It can capture the entire page or a specific element.

#### 13. What is the use of the waitForSelector method?
`waitForSelector()` is used to pause the script until a specified element appears on the page. This is helpful to avoid timing issues.

#### 14. What is Playwright's approach to handling iframes?
Playwright allows interaction with elements inside iframes using the `frame()` method to access and manipulate iframe content.

#### 15. How does Playwright handle network interception?
Playwright provides APIs to intercept and modify network requests and responses using `route()`, `setRequestInterception()`, and `on()` methods.

#### 16. How can you emulate mobile devices using Playwright?
Playwright supports device emulation using the `playwright.devices[]` method. It allows emulation of various devices such as iPhone or iPad with custom viewport sizes and user agent strings.

#### 17. What is tracing in Playwright?
Tracing is a feature that allows you to record the browser's execution steps, capturing screenshots, and other data that can help debug failed tests.

#### 18. Can you explain browser isolation in Playwright?
Browser isolation ensures that each BrowserContext runs in a separate browser session without sharing cookies, local storage, or session data, which is useful for parallel testing.

#### 19. What are the benefits of headless browser testing?
Headless browser testing is faster since it skips rendering the GUI, making it ideal for CI/CD pipelines. It also reduces memory usage.

#### 20. Can you explain parallelism in Playwright?
Playwright supports parallel execution by running tests in separate browser contexts or across different browser instances simultaneously, improving test speed.

#### 21. How does Playwright handle file uploads?
Playwright uses `setInputFiles()` to handle file uploads by simulating the action of selecting files from the local file system.

#### 22. What is the role of context in Playwright?
A context in Playwright is an instance of a browser that provides an isolated environment for running tests. Multiple contexts can be created to simulate multiple users.

#### 23. What types of waits does Playwright support?
Playwright supports three main types of waits: implicit waiting (built-in auto-waiting), explicit waiting (using `waitFor()` methods), and hard waits (using timeouts).

#### 24. How can you record tests in Playwright?
Playwright provides a CLI tool called `codegen` that can generate test scripts by recording user interactions on the browser.

#### 25. How does Playwright handle authentication in tests?
Playwright allows you to handle authentication by storing cookies or tokens and reusing them in subsequent tests or contexts to avoid logging in repeatedly.

#### 26. How can you simulate slow network conditions in Playwright?
Playwright allows you to simulate slow network conditions using `context.setNetworkConditions()` to throttle the network speed during testing.

#### 27. What is the significance of beforeAll and afterAll hooks in Playwright?
`beforeAll` and `afterAll` hooks are used to set up and tear down resources before and after a suite of tests run, like initializing a browser or clearing data.

#### 28. Can Playwright run on cloud-based services?
Yes, Playwright can be integrated with cloud-based services like BrowserStack, Sauce Labs, or Playwright's own cloud solution for scalable, distributed testing.

#### 29. How does Playwright manage cookies?
Playwright allows you to get, set, or clear cookies using methods like `context.addCookies()` and `context.clearCookies()`.

#### 30. What is the use of page.route() in Playwright?
`page.route()` is used to intercept network requests, allowing you to mock responses or modify requests during the test execution.

#### 31. How do you handle authentication pop-ups in Playwright?
Playwright can handle basic authentication pop-ups by passing the credentials in the `page.authenticate()` method.

#### 32. What is a WebSocket, and does Playwright support it?
A WebSocket is a protocol used for two-way communication between a client and a server. Playwright supports intercepting and testing WebSocket communications.

#### 33. Can Playwright capture videos during test execution?
Yes, Playwright can capture videos by enabling the video recording feature when creating a new BrowserContext.

#### 34. How does Playwright handle incognito mode?
Every new BrowserContext created in Playwright runs in incognito mode by default, ensuring session isolation.

#### 35. What are the common use cases of Playwright in testing?
Playwright is commonly used for end-to-end testing, cross-browser testing, mobile emulation, headless testing, and UI regression testing.

#### 36. What are the limitations of Playwright?
Playwright is relatively new, so it may have less community support compared to Selenium. It also has a learning curve for advanced features like network interception.

#### 37. How can you handle timeouts in Playwright?
Playwright allows you to handle timeouts globally using `context.setDefaultTimeout()` or individually for actions like clicks or navigation.

#### 38. What is the use of `playwright.config` file?
The `playwright.config` file is used to configure global settings like browser options, timeouts, retries, test folders, and other configuration parameters.

#### 39. Can Playwright be used for API testing?
While Playwright is primarily for UI automation, it supports making HTTP requests and can be used for basic API testing using its `request` module.

#### 40. What is a HAR file, and how does Playwright use it?
HAR (HTTP Archive) files capture a record of network interactions. Playwright can generate HAR files to record network activity and analyze performance issues.

#### 41. How does Playwright handle Shadow DOM?
Playwright can handle elements inside Shadow DOM using built-in support for selecting shadow DOM elements via CSS selectors or custom locators.

#### 42. How can Playwright be integrated with CI/CD tools?
Playwright can be integrated with CI/CD tools like Jenkins, GitHub Actions, CircleCI, etc., to run automated tests in the pipeline using headless browsers.

#### 43. What is the role of fixtures in Playwright?
Fixtures in Playwright provide reusable components that are initialized and cleaned up automatically for test suites, such as browsers, contexts, or databases.

#### 44. How does Playwright support localization testing?
Playwright allows you to set the locale and language preferences in the browser context to test websites with different language settings.

#### 45. How do you monitor network performance using Playwright?
Playwright allows you to intercept and measure network request/response times using `page.on('request')` and `page.on('response')`.

#### 46. What are the benefits of using Python with Playwright?
Python is known for its simplicity and readability, making Playwright with Python an easy choice for writing tests quickly and integrating with other Python-based tools.

#### 47. How does Playwright handle SSL certificate errors?
Playwright can handle SSL certificate errors by configuring the browser context to ignore these errors using `ignoreHTTPSErrors`.

#### 48. What is a viewport in Playwright, and how is it managed?
A viewport is the visible area of the browser window. You can set or adjust the viewport size in Playwright for different screen resolutions.

#### 49. What is the difference between headful and headless mode in Playwright?
Headful mode runs the browser with its full graphical user interface (GUI), while headless mode runs it in the background without any GUI, improving performance and speed for automation.

---

## Interview Quick Notes

> Use these as 20–30 second spoken answers. Keep the answer short, add one project example, and stop.

### Core Concepts

| Topic | Quick Interview Answer |
| :--- | :--- |
| **What is Playwright?** | An open-source Microsoft end-to-end automation framework for web apps. It supports Chromium, Firefox, and WebKit across JavaScript, TypeScript, Python, Java, and .NET. |
| **Playwright vs Selenium** | Playwright uses browser-specific protocols over WebSocket and has built-in waiting, isolation, tracing, and network control. Selenium uses WebDriver, which is standard and widely supported but requires more explicit synchronization and setup. |
| **Architecture** | Test code talks to the Playwright client/server, which directly controls browser engines. Browser contexts provide isolated sessions, cookies, cache, storage, permissions, and geolocation. |
| **Locators** | Prefer `getByRole()`, `getByLabel()`, `getByPlaceholder()`, and `getByTestId()`. Use CSS for stable attributes. Avoid XPath and brittle DOM traversal. |
| **Auto-waiting** | Playwright waits for an element to be attached, visible, enabled, and stable before actions. It also waits for navigation and relevant DOM conditions. |
| **Assertions** | Use web-first assertions such as `expect(locator).toBeVisible()`. Hard assertions stop the test; soft assertions report all failures and are used only when needed. |
| **Timeout layers** | Action timeout controls an action, expect timeout controls an assertion, and test timeout controls the full test. |
| **Fixtures** | Fixtures create and clean up dependencies such as `page`, `context`, browser, API request, test data, or database connections. Use `test.extend()` for custom fixtures. |
| **Hooks** | `beforeEach/afterEach` run for every test; `beforeAll/afterAll` run once per describe suite. Keep setup focused and avoid hidden shared state. |
| **BrowserContext** | An isolated browser session with independent cookies and storage. Creating contexts is faster than launching separate browsers and is ideal for parallel users. |
| **Page** | A page represents one browser tab and is used for navigation and interaction. |
| **Parallelism** | Tests run on worker processes, and Playwright normally gives each test an isolated context. Configure workers and projects for CI. |
| **Tracing** | Tracing captures actions, DOM snapshots, screenshots, network calls, console logs, and source data to debug failures. |
| **Screenshots and videos** | Configure screenshots and video recording in `playwright.config.ts`; capture traces on first retry or always. |
| **Test isolation** | Give every test independent state, context, storage, test data, and cleanup. Reuse only safe static data. |

### Handling Common Scenarios

| Scenario | Quick Interview Answer |
| :--- | :--- |
| **Dropdown** | Use `selectOption()` for native selects and click/type operations for custom dropdowns. |
| **Checkbox/radio** | Use `check()` or `uncheck()` and assert the checked state with `expect(locator).toBeChecked()`. |
| **Shadow DOM** | Playwright locators pierce open Shadow DOM automatically; use stable accessible locators inside it. |
| **Iframe** | Use `page.frameLocator('#frame').getByRole(...)` or `page.frames()` for a frame object. |
| **New tab** | Use `context.waitForEvent('page')` together with the action that opens the tab, then interact with the returned `Page`. |
| **Pop-up/dialog** | Listen with `page.once('dialog', dialog => dialog.accept())` and perform the triggering action. |
| **Upload** | Use `locator.setInputFiles('path/file.pdf')`; for `<input type=file>`, this is the simplest approach. |
| **Download** | Wait for `page.waitForEvent('download')`, trigger the download, and verify `suggestedFilename()` or saved path. |
| **Mouse actions** | Use `hover()`, `dragTo()`, `dblclick()`, or `locator.click({ button, position })`. |
| **Keyboard actions** | Use `press()` or `keyboard.press()` for keys and shortcuts. |
| **Date picker** | Prefer filling the native date input. For custom calendars, select year/month/day using stable locators and verify the value. |
| **Dynamic elements** | Use web-first locators and assertions, or `waitFor()` with a clear state such as visible or hidden. Avoid `sleep()`/`waitForTimeout()`. |
| **Network mocking** | Use `page.route('**/api/**', route => route.fulfill(...))` or `route.continue()` to mock or modify traffic. |
| **Authentication** | Reuse verified sessions with `storageState()` or configure `httpCredentials` in the context. |
| **Cookies/storage** | Use `context.addCookies()`, `storageState()`, and `page.evaluate()` only when direct browser storage access is required. |
| **Data-driven tests** | Use arrays or external JSON/CSV/Excel data with `test.describe.configure()` or loop-driven tests. Use fixtures for shared setup. |
| **API testing** | Use `request` fixtures or `context.request` for status, headers, body, and authentication checks. |
| **Mobile emulation** | Use `devices['iPhone 13']` or configure `viewport`, `deviceScaleFactor`, `isMobile`, and `userAgent`. |
| **CI/CD** | Run through `npx playwright test` in GitHub Actions, Jenkins, or other CI, with retries, sharding, reporting, and artifacts. |
| **Retries** | Configure retries for transient failures; do not use retries to hide real defects or flaky tests. |
| **Sharding** | Use `--shard=1/3`, `--shard=2/3`, and `--shard=3/3` across CI jobs to distribute tests. |
| **Flaky tests** | Identify race conditions, unstable locators, shared state, network dependencies, or timing issues. Reproduce repeatedly and fix root cause. |
| **Debugging** | Use `npx playwright test --debug`, Playwright Inspector, UI mode, trace viewer, screenshots, and console/network logs. |

### Framework and Project Example

| Topic | Quick Interview Answer |
| :--- | :--- |
| **Configuration** | `playwright.config.ts` defines projects, browsers, base URL, workers, retries, timeouts, reporters, tracing, screenshots, and videos. |
| **Page Object Model** | Create page classes with private locators and public user actions. Tests remain readable and business-focused. |
| **Inheritance and reuse** | Put shared navigation, login, API setup, and assertions in base pages or fixtures. |
| **Fixtures vs POM** | POM organizes page interactions; fixtures manage setup and dependency lifecycle. Use both. |
| **Data and secrets** | Keep environment values in `.env`, CI variables, or secret managers. Never hardcode credentials or API keys. |
| **Reporting** | Use HTML, line, JSON, JUnit, Allure, or CI-native reporters, and attach screenshots, traces, and videos on failure. |
| **Test strategy** | Automate critical user journeys, stable API contracts, and high-risk integrations. Keep unit coverage fast and UI coverage focused. |

### 30-Second Framework Answer

**In my project,** I use Playwright Test with TypeScript and Page Object Model. The framework uses fixtures for browser setup and test data, role-based locators, web-first assertions, JSON/CSV data, environment configuration, HTML/JUnit reporting, tracing on retry, screenshots on failure, parallel workers, and CI sharding. I use API fixtures for setup or validation and UI tests for critical end-to-end journeys.

### Quick `npx` Commands

| Task | Command |
| :--- | :--- |
| Initialize project | `npm init playwright@latest` |
| Install browsers | `npx playwright install` |
| Run tests | `npx playwright test` |
| Run in browser UI | `npx playwright test --headed` |
| Debug | `npx playwright test --debug` |
| Record selectors/tests | `npx playwright codegen <url>` |
| Run one file | `npx playwright test login.spec.ts` |
| Run one project | `npx playwright test --project=chromium` |
| Use one worker | `npx playwright test --workers=1` |
| Open report | `npx playwright show-report` |
