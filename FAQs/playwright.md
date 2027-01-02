# Playwright — Interview Q&A

## 1. How do you avoid logging in through the UI in every test?

**Spoken answer**

Logging in through the UI in every test is slow. So I log in only once, in a setup step. After login, I save the cookies and local storage to a JSON file using storageState. Then in the config I tell all tests to start with that file. Each test still gets its own fresh browser context, but it is already logged in. I keep that file out of Git because it has session data. For different roles, I save one file per role.

**Reference / short answer**

Log in once in a setup project, save the session with page.context().storageState({ path }), and let the other projects depend on it and load the file via use: { storageState }. Every test then starts authenticated in its own context. Keep the file out of Git.

---

## 2. What does auto-waiting check before an action such as click()?

**Spoken answer**

Playwright waits by itself before every action. Before a click, it checks that the element is visible, is not moving, is not covered by another element and is enabled. So I do not write sleep or explicit waits for normal actions. For checks, I use web-first assertions like expect locator toBeVisible. They keep retrying until the condition is true or the timeout ends. This removes most of the timing problems I had in Selenium.

**Reference / short answer**

Actionability checks: the locator resolves to exactly one element that is visible, stable (not animating), able to receive events (not covered by another element) and enabled; fill() also requires it to be editable. The action retries these checks until the action timeout expires.

---

## 3. What are fixtures and how do you write a custom one?

**Spoken answer**

A fixture gives a test what it needs, for example the page or a logged-in user. Playwright has built-in fixtures like page, context and request. I can write my own with test.extend. In my fixture, the code before use is the setup and the code after use is the cleanup. The test just asks for the fixture by name. I use fixtures instead of before and after hooks because they are reusable and run only for the tests that need them.

**Reference / short answer**

Fixtures provide each test with exactly what it declares (page, context, request, your own objects), with setup before use() and teardown after it. They replace before/after hooks, compose with each other and are created lazily.

---

## 4. Why are getByRole, getByLabel, getByText and getByTestId preferred to CSS and XPath?

**Spoken answer**

My first choice is getByRole, for example a button with the name Save. Then getByLabel for form fields and getByText for text. These find elements the same way a user sees them, so they do not break when developers change the HTML structure. If there is nothing usable, I ask for a test ID and use getByTestId. CSS and XPath are my last choice, because they depend on the page structure and break more often.

**Reference / short answer**

They find elements the way users and assistive technology do, so they survive DOM restructuring and double as an accessibility check. getByRole('button', { name: 'Save' }) is the first choice, getByLabel for form fields, getByTestId as an explicit contract. CSS/XPath tied to structure are the fallback.

---

## 5. How does Playwright talk to the browser, and how is that different from Selenium WebDriver?

**Spoken answer**

Selenium sends every command as a separate HTTP request to a driver, and the driver talks to the browser. Playwright keeps one open connection to the browser and talks to it directly. Because of that, Playwright is faster and it can listen to the browser, so it knows when an element is ready. It also gives me auto-waiting, network mocking, tracing and parallel runs without extra tools. Selenium supports more languages and older browsers, so the choice depends on the project.

**Reference / short answer**

Playwright keeps one persistent WebSocket connection to the browser and drives it through the browser's own protocol (CDP for Chromium, Playwright's patched protocols for Firefox and WebKit). Commands and events flow both ways, which enables auto-waiting, network interception and tracing. Classic WebDriver sends one HTTP request per command to a separate driver process.

---

## 6. Explain Browser, BrowserContext and Page.

**Spoken answer**

The browser is the real browser process. A browser context is like a new incognito window inside it, with its own cookies and storage. A page is one tab inside a context. Creating a context is very fast, so Playwright gives every test a new context. That means tests do not share login or data in the browser. If I need two users in one test, like an admin and a customer, I create two contexts.

**Reference / short answer**

Browser is the launched browser process. A BrowserContext is an isolated, incognito-like session inside it with its own cookies, storage and permissions; creating one takes milliseconds. A Page is a tab in a context. The test runner gives every test a fresh context, which is the isolation model.

---

## 7. How do you implement POM in Playwright, and what should stay out of a page object?

**Spoken answer**

I create one class for each page. The constructor takes the Playwright page and defines the locators. The class has methods for user actions, like login with email and password. The tests call these methods, so if the UI changes I fix it in one place. I create the page objects inside fixtures, so a test just asks for loginPage and gets it ready. I keep test data and test checks out of the page classes.

**Reference / short answer**

A class takes the Page, exposes locators as readonly fields and user-level actions as methods. Inject page objects through fixtures. Keep assertions about test outcomes and test data out of page objects; prefer small component objects (header, table, modal) to deep inheritance.

---

## 8. What does a trace contain and how do you use it for a CI-only failure?

**Spoken answer**

A trace is a recording of the test run. It shows every action with a snapshot of the page before and after, plus network calls and console logs. I set trace to on-first-retry in the config, so it is saved only when a test fails and retries. When a test fails in CI, I download the trace file and open it with the show-trace command. I can see exactly what the page looked like at the failed step.

**Reference / short answer**

A trace.zip holds the action timeline with before/after DOM snapshots, screenshots, network, console and source. Configure trace: 'on-first-retry' (or 'retain-on-failure'), download the artefact from CI and open it with npx playwright show-trace trace.zip or trace.playwright.dev.

---

## 9. A test passes locally but fails in CI. Walk through your debugging.

**Spoken answer**

First I open the trace from the failed CI run, before I change any code. Then I check the common causes one by one. Is the locator matching more than one element? Is an assertion missing before a step that needs data? Is another parallel test using the same data? Is the CI machine slower, or using a different screen size or timezone? I try to repeat it locally with one worker, and then by running the test many times.

**Reference / short answer**

Open the CI trace first. Then check: missing web-first assertion before a dependent step, ambiguous locator, data shared with another worker, slower CI hardware exposing races, viewport/headless/locale/timezone differences, environment variables and base URL, and parallelism (reproduce with --workers=1, then --repeat-each=20).

---

## 10. How do you mock an API response?

**Spoken answer**

I use page.route to catch a request before it goes to the server. Inside, I can use fulfill to send back my own response, abort to make it fail, or continue to let it go. For example, I return an empty list from the orders API and check that the page shows 'No orders'. I use mocking for error cases and third-party services that are hard to control. I do not mock everything, because then I am not testing the real system.

**Reference / short answer**

Register a route before the request is made and fulfil it. route.fulfill() returns a stub, route.abort() simulates failure, route.continue() forwards (optionally modified), and route.fetch() lets you alter the real response.

---

## 11. Can Playwright test APIs without a browser?

**Spoken answer**

Yes, Playwright can test APIs without opening a browser. I use the request fixture. I call get, post, put or delete, and then check the status and the JSON body with expect. I also use it inside UI tests: I create the test data by API, check the result in the UI, and delete the data by API at the end. This makes UI tests faster, because only the part under test goes through the browser.

**Reference / short answer**

Yes, through APIRequestContext: the request fixture or playwright.request.newContext(). It honours baseURL and extraHTTPHeaders, can share storageState with a browser context and appears in traces. Common uses: API suites, data setup and teardown, checking backend state after a UI action.

---

## 12. What is sharding and how do you merge the reports?

**Spoken answer**

Playwright runs tests in workers. Each worker is a separate process with its own browser. By default, test files run in parallel, and tests inside one file run in order. With fullyParallel, all tests can run in parallel. Sharding splits the whole suite across several CI machines, for example shard one of four. Each machine runs its part, and then I merge the reports into one. My tests must be independent for this to work.

**Reference / short answer**

Sharding splits the suite across machines: npx playwright test --shard=1/4 ... 4/4 in a CI matrix. Use the blob reporter on each shard, upload the blob reports as artefacts and combine them with npx playwright merge-reports --reporter html ./all-blob-reports.

---

## 13. How do you run Playwright in GitHub Actions or Jenkins?

**Spoken answer**

In the pipeline I install the packages, install the browsers with the playwright install command, and then run npx playwright test. In CI I set retries and the number of workers in the config. After the run, I upload the HTML report and the traces as artifacts, so anyone can open them. It runs on every pull request, so a failing test blocks the merge. [Add: the tool you use, like GitHub Actions or Jenkins.]

**Reference / short answer**

Install dependencies (npm ci), install browsers (npx playwright install --with-deps) or use the official Docker image, run npx playwright test with CI-specific workers and retries, then upload playwright-report and traces as artefacts and publish JUnit results. Use a matrix for shards.

---

## 14. How do retries work, and what is their risk?

**Spoken answer**

In the config I can set retries, for example two in CI. If a test fails, Playwright runs it again in a fresh worker. If it passes on retry, the report marks it as flaky, not passed. Retries help when the environment is unstable, but they can hide real problems. So I save a trace on the first retry, I look at the flaky list regularly, and I fix the root cause instead of raising the retry count.

**Reference / short answer**

retries: N re-runs a failed test in a fresh worker; a test that passes on retry is reported as flaky. Retries hide real intermittent defects, so pair them with trace: 'on-first-retry', track the flaky list and fix root causes.

---

## 15. Tests modify server-side state and share one account, so parallel runs collide. What do you do?

**Spoken answer**

Browser contexts separate only cookies and storage. If two parallel tests use the same account and change data on the server, they will still clash. So every test should use its own data. I create the data through the API with a unique name or ID, and delete it at the end. For login, I give each worker its own user account, using the worker index. Then tests can run in parallel without affecting each other.

**Reference / short answer**

Browser contexts isolate only browser state. Give each worker its own account: a worker-scoped fixture that picks or creates user-<workerIndex>, authenticates once (ideally through the API) and saves a per-worker storageState file.

---

## 16. What is the Playwright MCP server and how might a QA team use it?

**Spoken answer**

MCP is a standard way for an AI assistant to use external tools. The Playwright MCP server lets the AI open a browser, read the page and click, like a user. Teams use it to explore an application and to write a first draft of a test from the real page. I treat the output as a draft. I review the locators and assertions, and the final test is normal Playwright code that runs without AI.

**Reference / short answer**

It exposes browser automation as Model Context Protocol tools so an AI assistant can navigate, read the page's accessibility snapshot and act. Teams use it for exploratory assistance and drafting tests from the live DOM. Generated tests still need review, deterministic assertions and the usual code-review gate.

---
