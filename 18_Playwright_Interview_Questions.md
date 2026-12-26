
# 1. What is Playwright? Advantages and Disadvantages

Playwright is an open-source end-to-end test automation framework developed by Microsoft. It is used to automate modern web applications and supports multiple browsers—Chromium, Firefox, and WebKit—using a WebSocket-based protocol. It supports multiple languages such as TypeScript, JavaScript, Python, Java, and .NET.

## Advantages:
- **Cross-browser support:** A single test can run on Chromium, Firefox, and WebKit, covering Chrome, Edge, Safari, and Firefox.
- **Auto-waiting mechanism:** Playwright automatically waits for elements to be visible, enabled, and stable, reducing flaky tests.
- **Fast and reliable execution:** Based on websocket based protocol and uses browser contexts instead of full browser instances, making tests faster and more isolated.
- **Modern locator strategy:** Supports role-based, text-based, and test-id locators aligned with accessibility standards.
- **Rich features out of the box:** Includes codegen, network mocking, API testing, screenshots, videos, and tracing without extra libraries.

## Disadvantages:
- **Relatively new framework:** Smaller ecosystem and community compared to Selenium.
- **Limited legacy browser support:** Does not support Internet Explorer or very old browser versions.
- **Mobile testing not supported:** Does not support mobile testing out of the box.

# 2. Describe the Playwright's architecture? Playwright vs Selenium

Architecturally, Playwright uses a client–server architecture following WebSocket protocol, where the test code communicates with a Playwright server that directly controls browser engines like Chromium, Firefox, and WebKit. It also uses lightweight browser contexts instead of launching new browsers, which makes execution faster, more isolated, and more reliable.

```text
Test Code - Playwright Client - Playwright Server (Node.js) - Browser Engine (Chromium / Firefox / WebKit)

```

On the other hand, Selenium also uses client–server architecture but works through the WebDriver protocol, where test scripts send HTTP commands to a browser-specific driver like ChromeDriver, which then controls the browser. This adds another layer that introduces latency and flakiness.

```text
Test Code - Selenium Client - WebDriver Protocol (HTTP) - Browser Driver (ChromeDriver / GeckoDriver) - Browser
```

Fewer hops mean lower latency and better synchronization, so Playwright is faster.

# 3. Basic cli commands(npm/npx) that you have used in playwright.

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

# 4. What are the Configuration Files you have in your Playwright Framework

| File | Purpose |
| :--- | :--- |
| `playwright.config.ts` | Core Playwright test execution configuration, defines browsers, reporters, timeouts, retries, and parallelism |
| `tsconfig.json` | TypeScript configuration, defines TypeScript compilation, module resolution and strictness |
| `package.json` | Manages dependencies, defines npm scripts for test execution |
| `cucumber.json` | Cucumber BDD execution and reporting configuration |
| CI config files | CI/CD pipeline execution in .yml files |
| `.env` | Environment-specific variables like URLs, credentials, tokens to Avoid hardcoding sensitive data |
| Test data config files | External test data management |

# 5. What is the @playwright/test package in Playwright? How is it different from the playwright package?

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

# 6. What are the different locators that Playwright supports?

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

# 7. Why should you avoid XPath in Playwright? Or, Why role-based selectors like getByRole() are recommended by Playwright?

-> XPath is brittle (depends on DOM structure), hard to read and maintain, and also is slower compared to Playwright's native locators,

While role-based selectors like `getByRole()` are **more readable** (uses ARIA roles and accessible names), **stable**(Less affected by DOM changes) and also **faster** (optimized by playwright internally).

# 8. Difference between page.locator(selector).click(), page.click(selector) and page.$(selector).click()?

-> **locator().click()** is the recommended, more reliable approach with auto-waiting and retries. 

-> **page.click()** is a convenience shortcut performs a direct one-time action but with limited flexibility. 

-> **page.$().click()** uses a static element handle and should be avoided in test automation.

# 9. How do you select multiple elements?

-> In Playwright, we **select multiple elements using locator()**, which can represent one or many matching elements, so when multiple elements match the selector, the same Locator object acts as a collection that Playwright resolves dynamically at runtime.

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
# 10. How do you handle dropdowns in Playwright?

-> For native dropdowns with `<select>` elements, Playwright provides a direct API - `page.selectOption('dropdownLocator', 'option')`. For custom or dynamic dropdowns, we interact **using locators and click or fill action.**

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


## 2. What are the main features of Playwright?
Some of the main features include multi-browser support, headless mode, auto-waiting for elements, capturing screenshots and videos, and support for handling multiple tabs and frames.

## 3. Why would you choose Playwright over Selenium?
Playwright provides better support for modern web applications, offering features like automatic waiting for elements, browser context isolation, faster execution, and native support for handling tabs, frames, and shadow DOMs.

## 4. What browsers does Playwright support?
Playwright supports Chromium (Google Chrome), Firefox, and WebKit (Safari).

## 5. What is the difference between Playwright and Puppeteer?
Playwright is designed to work with multiple browsers (Chromium, Firefox, WebKit), while Puppeteer is mainly focused on Chrome/Chromium. Playwright also has more advanced features like cross-browser support and better network management.

## 6. What is a BrowserContext in Playwright?
A BrowserContext in Playwright is an isolated, incognito-like environment where a browser instance can be executed without sharing cookies or cache with other contexts, useful for parallel tests.

## 7. Can you explain what auto-waiting in Playwright means?
Auto-waiting means Playwright automatically waits for elements to be ready (such as visible or interactable) before interacting with them, reducing the need for explicit waits in test scripts.

## 8. How does Playwright handle multiple tabs?
Playwright allows you to handle multiple tabs through the page object. You can create new tabs and interact with each tab by switching between the page instances.

## 9. What are selectors in Playwright?
Selectors are used to identify elements on the web page. Playwright supports various types of selectors, including CSS, XPath, text-based, and even custom selectors.

## 10. What is headless mode in Playwright?
Headless mode runs the browser without a graphical user interface (GUI). It is commonly used in automated testing to run tests faster.

## 11. How do you handle dropdowns and pop-ups in Playwright?
Playwright provides methods to handle dropdowns using `selectOption()` for dropdowns and `page.on()` event listeners for pop-ups and dialogs.

## 12. What is Page in Playwright?
A Page is a single tab or a single frame in the browser that Playwright interacts with. Each page is a fresh context for performing user actions or extracting data.

## 13. How do you capture a screenshot in Playwright?
Playwright allows capturing screenshots using the `screenshot()` method. It can capture the entire page or a specific element.

## 14. What is the use of the waitForSelector method?
`waitForSelector()` is used to pause the script until a specified element appears on the page. This is helpful to avoid timing issues.

## 15. What is Playwright's approach to handling iframes?
Playwright allows interaction with elements inside iframes using the `frame()` method to access and manipulate iframe content.

## 16. How does Playwright handle network interception?
Playwright provides APIs to intercept and modify network requests and responses using `route()`, `setRequestInterception()`, and `on()` methods.

## 17. How can you emulate mobile devices using Playwright?
Playwright supports device emulation using the `playwright.devices[]` method. It allows emulation of various devices such as iPhone or iPad with custom viewport sizes and user agent strings.

## 18. What is tracing in Playwright?
Tracing is a feature that allows you to record the browser's execution steps, capturing screenshots, and other data that can help debug failed tests.

## 19. Can you explain browser isolation in Playwright?
Browser isolation ensures that each BrowserContext runs in a separate browser session without sharing cookies, local storage, or session data, which is useful for parallel testing.

## 20. What are the benefits of headless browser testing?
Headless browser testing is faster since it skips rendering the GUI, making it ideal for CI/CD pipelines. It also reduces memory usage.

## 21. Can you explain parallelism in Playwright?
Playwright supports parallel execution by running tests in separate browser contexts or across different browser instances simultaneously, improving test speed.

## 22. How does Playwright handle file uploads?
Playwright uses `setInputFiles()` to handle file uploads by simulating the action of selecting files from the local file system.

## 23. What is the role of context in Playwright?
A context in Playwright is an instance of a browser that provides an isolated environment for running tests. Multiple contexts can be created to simulate multiple users.

## 24. What types of waits does Playwright support?
Playwright supports three main types of waits: implicit waiting (built-in auto-waiting), explicit waiting (using `waitFor()` methods), and hard waits (using timeouts).

## 25. How can you record tests in Playwright?
Playwright provides a CLI tool called `codegen` that can generate test scripts by recording user interactions on the browser.

## 26. How does Playwright handle authentication in tests?
Playwright allows you to handle authentication by storing cookies or tokens and reusing them in subsequent tests or contexts to avoid logging in repeatedly.

## 27. How can you simulate slow network conditions in Playwright?
Playwright allows you to simulate slow network conditions using `context.setNetworkConditions()` to throttle the network speed during testing.

## 28. What is the significance of beforeAll and afterAll hooks in Playwright?
`beforeAll` and `afterAll` hooks are used to set up and tear down resources before and after a suite of tests run, like initializing a browser or clearing data.

## 29. Can Playwright run on cloud-based services?
Yes, Playwright can be integrated with cloud-based services like BrowserStack, Sauce Labs, or Playwright's own cloud solution for scalable, distributed testing.

## 30. How does Playwright manage cookies?
Playwright allows you to get, set, or clear cookies using methods like `context.addCookies()` and `context.clearCookies()`.

## 31. What is the use of page.route() in Playwright?
`page.route()` is used to intercept network requests, allowing you to mock responses or modify requests during the test execution.

## 32. How do you handle authentication pop-ups in Playwright?
Playwright can handle basic authentication pop-ups by passing the credentials in the `page.authenticate()` method.

## 33. What is a web socket, and does Playwright support it?
A web socket is a protocol used for two-way communication between a client and a server. Playwright supports intercepting and testing web socket communications.

## 34. Can Playwright capture videos during test execution?
Yes, Playwright can capture videos by enabling the video recording feature when creating a new BrowserContext.

## 35. How does Playwright handle incognito mode?
Every new BrowserContext created in Playwright runs in incognito mode by default, ensuring session isolation.

## 36. What are the common use cases of Playwright in testing?
Playwright is commonly used for end-to-end testing, cross-browser testing, mobile emulation, headless testing, and UI regression testing.

## 37. What are the limitations of Playwright?
Playwright is relatively new, so it may have less community support compared to Selenium. It also has a learning curve for advanced features like network interception.

## 38. How can you handle timeouts in Playwright?
Playwright allows you to handle timeouts globally using `context.setDefaultTimeout()` or individually for actions like clicks or navigation.

## 39. What is the use of playwright.config file?
The `playwright.config` file is used to configure global settings like browser options, timeouts, retries, test folders, and other configuration parameters.

## 40. Can Playwright be used for API testing?
While Playwright is primarily for UI automation, it supports making HTTP requests and can be used for basic API testing using its `request` module.

## 41. What is a HAR file, and how does Playwright use it?
HAR (HTTP Archive) files capture a record of network interactions. Playwright can generate HAR files to record network activity and analyze performance issues.

## 42. How does Playwright handle Shadow DOM?
Playwright can handle elements inside Shadow DOM using built-in support for selecting shadow DOM elements via CSS selectors or custom locators.

## 43. How can Playwright be integrated with CI/CD tools?
Playwright can be integrated with CI/CD tools like Jenkins, GitHub Actions, CircleCI, etc., to run automated tests in the pipeline using headless browsers.

## 44. What is the role of fixtures in Playwright?
Fixtures in Playwright provide reusable components that are initialized and cleaned up automatically for test suites, such as browsers, contexts, or databases.

## 45. How does Playwright support localization testing?
Playwright allows you to set the locale and language preferences in the browser context to test websites with different language settings.

## 46. How do you monitor network performance using Playwright?
Playwright allows you to intercept and measure network request/response times using `page.on('request')` and `page.on('response')`.

## 47. What are the benefits of using Python with Playwright?
Python is known for its simplicity and readability, making Playwright with Python an easy choice for writing tests quickly and integrating with other Python-based tools.

## 48. How does Playwright handle SSL certificate errors?
Playwright can handle SSL certificate errors by configuring the browser context to ignore these errors using `ignoreHTTPSErrors`.

## 49. What is a viewport in Playwright, and how is it managed?
A viewport is the visible area of the browser window. You can set or adjust the viewport size in Playwright for different screen resolutions.

## 50. What is the difference between headful and headless mode in Playwright?
Headful mode runs the browser with its full graphical user interface (GUI), while headless mode runs it in the background without any GUI, improving performance and speed for automation.
