# Complete Interview Q&A

A consolidated chapter compiled from every question source in this repository.

## 01_Python_Basic_Questions.md

### Q1. Tell me about yourself.

**Answer / Details:**

Hi, I'm Vikrant Mishra. I'm a Senior SDET with 8+ years of experience in web automation, API testing, biometric testing, and AI-assisted testing and knowlage about Capital marketings.

Currently, I am working at Personify Health platform, where I handle UI and API automation using Playwright, Python, and REST Assured. I also contribute to test strategy, mentor QA automation team members, and use AI tools like Windsurf,Claude to improve automation efficiency.

---

### Q2. Describe your current project and your role.

**Answer / Details:**

"am a Senior SDET at personifyhealth. I lead a team of 4 qa member and I am the main contact for our client. I built the automation framework with Playwright and Python, and we run it in Jenkins after every build. I also review my team’s work and share test reports with the client. This reduced our testing time and improved release quality."

---

### Q3. Which automation framework have you built or owned?

**Answer / Details:**

"I built a Python framework on pytest and Playwright. It has page objects and components, API clients for test setup, data factories, environment config through env variables, and Allure reporting. It runs in parallel with pytest-xdist in CI. It cut regression time from 1 day to 4 hr and brought flaky failures down from 70% to 80%."

---

### Q4. Biggest technical challenge and how you solved it?

**Answer / Details:**

"Situation: our regression suite had 70-80% flaky tests and nobody trusted the results. Task: I had to bring that down and stabilise the pipeline. Action: I classified failures by cause, mostly shared data and fixed waits. I replaced sleeps with web-first assertions, created data per test through the API, and mocked an unstable third-party service. Result: flakiness dropped from 50% to Y% and runtime fell by 60%."

---

### Q5. Which JD requirement is your weakest?

**Answer / Details:**

"I am strongest in Python, Playwright and API testing. Capital markets is newer to me, so I have been studying the trade lifecycle and market data, and I learn domains fast by working closely with product and data teams."

---

### Q6. Why Playwright, and what are its key features?

**Answer / Details:**

"Playwright gives me auto-waiting, isolated browser contexts, Chromium, Firefox and WebKit through one API, native network interception, built-in API testing, and strong debugging with Trace Viewer, codegen and video."

---

### Q7. Explain Browser, BrowserContext and Page.

**Answer / Details:**

"A Browser is the browser process. A BrowserContext is an isolated profile with its own cookies and storage, and it is cheap to create. A Page is a tab inside a context. With pytest-playwright every test gets a fresh context, so I get isolation without relaunching the browser."

---

### Q8. What is auto-waiting?

**Answer / Details:**

"Before every action, Playwright waits until the element is attached, visible, stable, enabled and able to receive events. That removes most explicit waits and a big share of timing flakiness."

---

### Q9. Which locators do you prefer?

**Answer / Details:**

"I prefer get_by_role, get_by_label, get_by_text and get_by_test_id, because they mirror how users find elements and survive DOM changes. CSS and XPath are my last resort."
python
page.get_by_role("button", name="Run analysis").click()
page.locator("tr").filter(has_text="AAPL").get_by_role("button", name="Edit").click()

---

### Q10. Web-first assertions: why `expect` instead of `assert`?

**Answer / Details:**

"expect retries until the condition is true or times out. A plain assert on is_visible() checks only once, so it is flaky on dynamic pages."
python
expect(page.get_by_text("Report ready")).to_be_visible()
expect(page.locator(".row")).to_have_count(5)

---

### Q11. Locator vs ElementHandle?

**Answer / Details:**

"Locators are lazy and re-resolve on every action, so they survive re-renders. ElementHandles point to one DOM node and can go stale. I always prefer locators."

---

### Q12. How do you reuse login across tests and roles?

**Answer / Details:**

"I log in once and save storage_state to a file. Then I create contexts from that state, usually in a session-scoped fixture. I keep one state file per role, such as admin, analyst and viewer, and I can open two contexts in one test to verify permissions."
python
@pytest.fixture(scope="session")
def browser_context_args(browser_context_args):
    return {**browser_context_args, "storage_state": "auth/analyst.json"}

---

### Q13. How do you mock or intercept network calls?

**Answer / Details:**

"I use page.route to fulfill, modify or abort requests. I use it for unstable third-party services, error simulation and edge cases."
python
page.route("**/api/prices", lambda r: r.fulfill(status=200, json={"AAPL": 190.5}))

---

### Q14. Iframes, popups, dialogs and downloads?

**Answer / Details:**

"For iframes I use frame_locator. For new tabs, expect_popup. For alerts, page.on('dialog'). For files, expect_download."
python
page.frame_locator("#chart").get_by_text("Export").click()
with page.expect_download() as d: page.get_by_text("Download CSV").click()

---

### Q15. Dynamic content and slow loads?

**Answer / Details:**

"I rely on auto-wait and expect. If I need a specific backend call, I use page.expect_response. I avoid time.sleep, and I avoid networkidle as a default because it is fragile."

---

### Q16. Parallel and cross-browser runs?

**Answer / Details:**

"I run pytest -n auto with xdist and --browser chromium --browser firefox. Tests must have independent data. I run the full suite on Chromium and a critical-path suite on Firefox and WebKit."

---

### Q17. Does Playwright for Python have built-in retries?

**Answer / Details:**

"No. Config-level retries belong to the Node runner. In Python I use pytest-rerunfailures with --reruns 2, sparingly, and I report reruns so they do not hide flakiness."

---

### Q18. How do you debug Playwright tests?

**Answer / Details:**

"I use PWDEBUG=1 for the Inspector, --headed --slowmo, page.pause(), and --tracing retain-on-failure with playwright show-trace. I also capture screenshots and video on failure, and use codegen to find locators."

---

### Q19. What does Trace Viewer show?

**Answer / Details:**

"An action timeline, DOM snapshots before and after each step, network requests, console logs and the source line. It is the best tool for failures that happen only in CI."

---

### Q20. API testing with Playwright?

**Answer / Details:**

"I use playwright.request.new_context. My favourite pattern is to set up data through the API and verify it in the UI."
python
api = playwright.request.new_context(base_url=BASE,
        extra_http_headers={"Authorization": f"Bearer {TOKEN}"})
r = api.post("/orders", data={"symbol": "AAPL", "qty": 10})
assert r.ok and r.json()["status"] == "NEW"

---

### Q21. Playwright vs Selenium?

**Answer / Details:**

"Playwright has built-in auto-wait, fast isolated contexts, tracing, native network control and three engines. Selenium has a bigger ecosystem, Grid, and wider language and legacy-browser support. I choose based on project constraints."

---

### Q22. Dynamic tables, date pickers, custom dropdowns?

**Answer / Details:**

"For tables I filter rows with locator('tr').filter(has_text=...). For custom dropdowns I click the trigger and then get_by_role('option', name=...). For very large grids I validate against API or DB data instead of scraping every cell."

---

### Q23. Running Playwright in CI?

**Answer / Details:**

"I install dependencies with playwright install --with-deps, run headless, parallelise or shard, and upload traces, videos and reports as artifacts. The official Playwright Python Docker image avoids missing-dependency problems."

---

### Q24. Common Playwright mistakes?

**Answer / Details:**

"Sleeps, brittle XPath chains, shared state between tests, using assert instead of expect, logging in through the UI in every test, and relying on networkidle."

---

### Q25. Why pytest over unittest?

**Answer / Details:**

"Plain asserts with rich failure output, powerful fixtures, parametrization, markers and a big plugin ecosystem such as xdist, rerunfailures, allure-pytest and pytest-playwright, all with less boilerplate."

---

### Q26. What is a fixture and what scopes exist?

**Answer / Details:**

"A fixture gives setup and teardown through dependency injection. Scopes are function, class, module, package and session. Code after yield is teardown."
python
@pytest.fixture(scope="session")
def api_token():
    token = login()
    yield token
    logout(token)

---

### Q27. What is conftest.py?

**Answer / Details:**

"It holds shared fixtures and hooks. pytest finds it automatically through the directory tree, so no import is needed."

---

### Q28. How do you parametrize tests?

**Answer / Details:**

python
@pytest.mark.parametrize("qty,valid", [(1, True), (0, False), (-5, False)])
def test_qty(qty, valid):
    assert validate_qty(qty) is valid

"This gives me data-driven tests with one function."

---

### Q29. Markers, skip and xfail?

**Answer / Details:**

"I tag tests with markers like @pytest.mark.smoke and select with -m 'smoke and not slow'. I register markers in pytest.ini. I use skipif with a reason, and xfail for known defects."

---

### Q30. Parallel runs and re-running failures?

**Answer / Details:**

"pytest -n auto for xdist and --reruns 2 for rerunfailures. Tests must be independent for parallel runs."

---

### Q31. How do you handle test data?

**Answer / Details:**

"I use factories or builders, JSON or YAML files, and API or DB seeding through fixtures. I create unique data per test, clean up in teardown, and never share mutable data across parallel tests."

---

### Q32. Reports?

**Answer / Details:**

"--junitxml for CI, --html for a quick view, and allure-pytest for rich reports with steps, attachments and history."

---

### Q33. Asserting exceptions?

**Answer / Details:**

python
with pytest.raises(ValueError, match="invalid qty"):
    place_order(qty=-1)

---

### Q34. How would you design a framework for this analytics platform?

**Answer / Details:**

"I would use layers: pytest tests on top, then page objects and components, then API and service clients, then utilities like data factories, DB helpers and config. Fixtures handle auth and data setup and teardown through APIs, so UI tests cover only the UI. Config comes from env variables for dev, stage and prod. Markers split smoke, regression and critical path. I would use Allure for reporting, xdist for parallelism, and CI would publish traces and reports."
text
project/
  conftest.py  pytest.ini
  pages/   api/   tests/(ui, api, e2e)   utils/(data, db, config)

---

### Q35. Which design patterns have you used?

**Answer / Details:**

"Page Object and Component Object for UI, Factory and Builder for test data, Strategy for swapping environments or browsers, Facade for simple workflow APIs, Singleton carefully for config, and dependency injection through pytest fixtures."

---

### Q36. Page Object Model: benefits and pitfalls?

**Answer / Details:**

"Benefits are reuse, readability and a single point of change. Pitfalls are god-classes, assertions buried in page objects and returning raw elements. I keep assertions in tests and use components for repeated widgets."

---

### Q37. How do you decide what to automate?

**Answer / Details:**

"I automate stable, repetitive, high-risk and data-driven flows: smoke, regression, API and critical end-to-end. I keep exploratory, one-off and fast-changing areas manual. I follow the test pyramid: more API and unit tests, fewer UI tests."

---

### Q38. How do you reduce flaky tests?

**Answer / Details:**

"First I classify the cause: timing, shared data, environment, order dependency or a real intermittent bug. Then I fix it with web-first assertions instead of sleeps, role and test-id locators, isolated data per test, mocks for unstable services, and removing order dependencies. I track flake rate in CI, quarantine the worst offenders with a ticket and an owner, and use retries only as a diagnostic."

---

### Q39. Test passes locally but fails in CI?

**Answer / Details:**

"I download the trace and logs, compare viewport, browser version and resources, check timing and data dependencies, rerun in the same Docker image, and look for parallelism and ordering issues."

---

### Q40. Root-cause analysis on a defect?

**Answer / Details:**

"I reproduce it, narrow the scope between UI, API, data and environment, check logs and traces, compare with the last good build, confirm the cause with the developer, document it, and add a regression test."

---

### Q41. How do you reduce suite runtime?

**Answer / Details:**

"I parallelise, set up data through the API instead of the UI, reuse auth state, move checks down to API level, shard in CI, remove duplicates, and run only the relevant subset on PRs."

---

### Q42. What if 20% of tests are flaky?

**Answer / Details:**

"I triage by failure frequency and fix the top causes first, usually data and waits. I quarantine the rest, add a flake dashboard, and require new tests to pass N consecutive runs before merging."

---

### Q43. Multiple environments?

**Answer / Details:**

"Env variables or config files per environment, selected with a CLI option like --env stage. Secrets come from a secrets manager. Prod gets read-only smoke tests only."

---

### Q44. Keeping a framework maintainable?

**Answer / Details:**

"Code reviews, linting with ruff or flake8, type hints, small focused page objects, naming conventions, documentation, deleting dead tests, and a regular flaky-test review."

---

### Q45. How do you automate API tests in Python?

**Answer / Details:**

"I use pytest with requests, or Playwright's request context, a session-scoped auth fixture and reusable clients."
python
def test_create_order(api_base, token):
    r = requests.post(f"{api_base}/orders",
                      json={"symbol": "AAPL", "qty": 100, "side": "BUY"},
                      headers={"Authorization": f"Bearer {token}"}, timeout=10)
    assert r.status_code == 201
    assert r.json()["status"] == "NEW"

---

### Q46. What do you validate in a response?

**Answer / Details:**

"Status code, response time, headers, body fields and types, schema with jsonschema, business rules, and side effects in the database."

---

### Q47. Negative cases?

**Answer / Details:**

"Missing or invalid token (401), no permission (403), bad payload (400 or 422), not found (404), duplicate (409), large payloads, wrong content type and rate limiting (429)."

---

### Q48. Common HTTP status codes?

**Answer / Details:**

"200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests, 500 Server Error, 503 Service Unavailable."

---

### Q49. Path vs query parameters? PUT vs PATCH vs POST?

**Answer / Details:**

"Path parameters identify a resource, like /orders/123. Query parameters filter it, like /orders?status=NEW&limit=10. POST creates, PUT replaces and is idempotent, PATCH updates part of a resource."

---

### Q50. Serialization and deserialization?

**Answer / Details:**

"Serialization turns an object into a transferable format like JSON with json.dumps. Deserialization rebuilds the object with json.loads."

---

### Q51. Postman vs code-based API tests?

**Answer / Details:**

"Postman is quick for exploration and sharing. Code-based tests with pytest and requests are version-controlled, reviewable, data-driven and fit CI better. I explore in Postman and regress in pytest."

---

### Q52. Authentication and contract testing?

**Answer / Details:**

"I get the token in a session fixture for OAuth or JWT, refresh it when it expires, and never hardcode credentials. For contracts I validate responses against OpenAPI or JSON schema, and consumer-driven contracts with Pact catch breaking changes between services."

---

### Q53. How do you use Claude, Copilot or Microsoft Copilot?

**Answer / Details:**

"I use Claude to turn acceptance criteria into test matrices and edge cases, and for first-pass failure triage from logs. I use GitHub Copilot for boilerplate like page objects, parametrized tests and utilities. I always review the output, verify assertions against requirements, run for stability, and keep sensitive client data out of prompts."

---

### Q54. Give a concrete example.

**Answer / Details:**

"For a new analytics screen I gave Claude the acceptance criteria and got about 40 candidate scenarios. I kept 28 after review, added 6 it missed, and automated the critical ones. It saved me about X hours."

---

### Q55. Risks of AI-generated tests?

**Answer / Details:**

"Hallucinated locators or APIs, assertions that always pass, tests coupled to implementation instead of requirements, data and IP leakage, and false confidence. I mitigate with human review, approved tools only, and checking that a test fails when I deliberately break the behaviour."

---

### Q56. How do you validate AI-generated test cases?

**Answer / Details:**

"I trace each one to a requirement, check the assertions are meaningful, make the test fail on purpose by breaking behaviour, and run it repeatedly for stability."

---

### Q57. What is agentic AI in test automation?

**Answer / Details:**

"Agents that plan and execute multi-step tasks, such as exploring an app, generating tests, running them and triaging failures, with access to the browser, repo and CI. They need guardrails: scoped permissions, review before merge and audit logs."

---

### Q58. Self-healing tests: would you use them?

**Answer / Details:**

"They adjust locators automatically when the UI changes. They reduce maintenance but can hide real regressions, so I would use them with logging and review, not silently."

---

### Q59. How would you test an AI / ML system?

**Answer / Details:**

"I validate data quality, check accuracy metrics against thresholds on a held-out set, test edge cases and bias, monitor consistency and drift, and keep a golden dataset for regression. Outputs are probabilistic, so I assert on ranges or properties instead of exact values."

---

### Q60. How do you test data transformations?

**Answer / Details:**

"I define rules from the spec and build a golden dataset with edge cases: nulls, duplicates, late-arriving records, currency conversion. I assert counts, field mappings and aggregates at each stage, and reconcile source to target with SQL. I automate the checks in CI so every pipeline change reruns them."

---

### Q61. Very large datasets?

**Answer / Details:**

"I reconcile with SQL aggregates, counts and checksums instead of row-by-row checks, sample strategically with risk-based edge cases, and test performance at realistic volume."

---

### Q62. SQL: find duplicates.

**Answer / Details:**

sql
SELECT trade_id, COUNT(*) FROM trades GROUP BY trade_id HAVING COUNT(*) > 1;

"I group by the key and filter groups with HAVING."

---

### Q63. SQL: records in source but missing in target.

**Answer / Details:**

sql
SELECT s.id FROM source s LEFT JOIN target t ON s.id = t.id WHERE t.id IS NULL;
-- or: SELECT id FROM source EXCEPT SELECT id FROM target;

---

### Q64. SQL: second-highest value.

**Answer / Details:**

sql
SELECT MAX(price) FROM trades WHERE price < (SELECT MAX(price) FROM trades);

---

### Q65. SQL: total notional per symbol above a threshold.

**Answer / Details:**

sql
SELECT symbol, SUM(qty*price) AS notional
FROM trades GROUP BY symbol
HAVING SUM(qty*price) > 1000000 ORDER BY notional DESC;

---

### Q66. JOIN types? WHERE vs HAVING?

**Answer / Details:**

"INNER returns matches only. LEFT returns all left rows plus matches. RIGHT is the mirror. FULL returns all rows from both. CROSS is the Cartesian product. WHERE filters rows before grouping; HAVING filters groups after aggregation."

---

### Q67. Validating numeric precision?

**Answer / Details:**

"I use Decimal or exact comparison with a defined tolerance, never float equality. I check rounding rules, currency scale and aggregate totals."

---

### Q68. Describe a CI/CD pipeline for tests.

**Answer / Details:**

"On a PR: lint, unit tests and a parallel smoke suite. Nightly: full regression sharded across workers. After each run I publish Allure reports, traces and videos as artifacts and notify the team on failure. Merge is gated on smoke passing."

---

### Q69. Running across dev / stage / prod?

**Answer / Details:**

"Config by env variable and CLI option, per-environment credentials from a secrets manager, and tags so prod runs only safe, read-only smoke tests."

---

### Q70. Sample GitHub Actions job?

**Answer / Details:**

yaml
- uses: actions/setup-python@v5
  with: { python-version: "3.12" }
- run: pip install -r requirements.txt && playwright install --with-deps
- run: pytest -n auto --tracing retain-on-failure --alluredir=allure-results
- uses: actions/upload-artifact@v4
  if: always()
  with: { name: results, path: allure-results }

"It installs, runs in parallel with traces, and always uploads artifacts."

---

### Q71. AWS touchpoints for QA?

**Answer / Details:**

"CodeBuild and CodePipeline for runs, S3 for artifacts and test data, IAM roles for access, Secrets Manager or Parameter Store for credentials, CloudWatch for logs, and EC2 or ECS for runners."

---

### Q72. Secrets, and why Docker?

**Answer / Details:**

"I never store secrets in the repo. I use CI secrets or a secrets manager and inject them as env variables at runtime. A Docker image with fixed Python, dependencies and browsers makes CI and local runs identical."

---

### Q73. What is a quality gate?

**Answer / Details:**

"A pipeline rule that blocks promotion when a threshold fails, such as smoke pass rate, critical defects or coverage of critical flows."

---

### Q74. Implicit vs explicit vs fluent wait?

**Answer / Details:**

"Implicit is a global polling time when finding elements. Explicit waits for a specific condition with ExpectedConditions. Fluent is explicit with a custom polling interval and ignored exceptions. I never mix implicit and explicit waits."

---

### Q75. StaleElementReferenceException?

**Answer / Details:**

"I re-locate the element, use explicit waits, avoid caching elements, and make page-object methods find elements fresh each time."

---

### Q76. What is Cucumber / BDD?

**Answer / Details:**

"BDD writes scenarios in Gherkin, Given, When, Then, and step definitions execute them. It improves shared understanding between product, dev and QA, but adds overhead if overused for purely technical tests."

---

### Q77. Scenario vs Scenario Outline? Hooks and tags?

**Answer / Details:**

"A Scenario runs once. A Scenario Outline with an Examples table runs once per data row. Hooks like @Before and @After handle setup and teardown. Tags like @smoke select which scenarios run."

---

### Q78. Java concepts?

**Answer / Details:**

"OOP, collections like ArrayList, HashMap and HashSet, exceptions, String vs StringBuilder, == vs equals, interface vs abstract class, and Java 8 streams."
java
List<Integer> evens = nums.stream().filter(n -> n % 2 == 0).collect(Collectors.toList());

---

### Q79. TestNG / JUnit vs pytest?

**Answer / Details:**

"They play similar roles. pytest has simpler fixtures and plain asserts. TestNG has built-in groups, data providers and XML suites."

---

### Q80. Migrating Selenium to Playwright?

**Answer / Details:**

"I would start with the flakiest or highest-value flows, run both in parallel for a while, port page objects, compare results, then retire the old tests gradually."

---

### Q81. Test design techniques?

**Answer / Details:**

"Equivalence partitioning, boundary-value analysis, decision tables, state transition, pairwise testing and error guessing."

---

### Q82. Severity vs priority?

**Answer / Details:**

"Severity is the technical impact of a defect. Priority is how urgently it should be fixed. A homepage typo can be low severity but high priority."

---

### Q83. A good bug report?

**Answer / Details:**

"Title, environment and build, steps to reproduce, expected versus actual, evidence such as screenshot, logs, trace or API response, and severity."

---

### Q84. Which KPIs would you define?

**Answer / Details:**

"Defect escape rate, automation coverage of critical flows, suite runtime, flake rate, defect leakage per release, and mean time to detect and triage."

---

### Q85. Regression scope?

**Answer / Details:**

"Risk-based: critical paths, recently changed code, defect-prone modules and customer impact, plus a fast smoke subset for every build."

---

### Q86. QA role in Agile? Test plan vs strategy?

**Answer / Details:**

"I join refinement to challenge acceptance criteria, plan tests early, automate within the sprint, run regression and share quality metrics. A strategy is the high-level, long-lived approach. A plan is release- or project-specific, covering scope, schedule and resources."

---

### Q87. Performance test types and JMeter?

**Answer / Details:**

"Load is expected volume, stress is beyond capacity, spike is a sudden surge, soak is long duration. In JMeter I use Thread Groups for users, ramp-up and loops, plus Samplers, Config elements, Assertions, Timers and Listeners, and I run non-GUI mode in CI."

---

### Q88. Which metrics matter?

**Answer / Details:**

"Response time including average, p95 and p99, throughput, error rate, and resource usage like CPU, memory and DB connections."

---

### Q89. Sudden traffic increase?

**Answer / Details:**

"I find the bottleneck with load tests first. Then I apply caching, horizontal autoscaling, load balancing, queues, rate limiting and database optimisation, and validate again with spike and soak tests."

---

### Q90. Explain the trade lifecycle.

**Answer / Details:**

"An order is placed, validated, executed on a venue, confirmed, cleared and settled, then reported and reconciled."

---

### Q91. What would you test in a financial analytics platform?

**Answer / Details:**

"Calculation accuracy and precision, data lineage and reconciliation, timezone and holiday handling, permissions and audit trails, performance on large volumes, and report and export correctness."

---

### Q92. Why does precision matter? What if you lack domain experience?

**Answer / Details:**

"Floating-point errors cause cent-level mismatches that grow in aggregate, so I use Decimal and defined rounding rules. On domain experience: I have studied the trade lifecycle and key terms, I ask product and data teams early, and my data-validation skills transfer directly."

---

### Q93. Mutable vs immutable?

**Answer / Details:**

"Mutable: list, dict, set. Immutable: int, str, tuple, frozenset. A classic trap is a mutable default argument, because that object is shared across calls."
python
def add(item, bucket=None):
    if bucket is None: bucket = []
    bucket.append(item); return bucket

---

### Q94. List vs tuple vs set vs dict? `==` vs `is`?

**Answer / Details:**

"List is ordered and mutable. Tuple is ordered and immutable. Set is unordered, unique and fast for membership. Dict is key-value and insertion-ordered since 3.7. == compares values; is compares identity, and I use it only for None."

---

### Q95. Shallow vs deep copy?

**Answer / Details:**

"A shallow copy copies the outer container but shares nested objects. deepcopy copies everything recursively."

---

### Q96. *args and **kwargs?

**Answer / Details:**

"*args collects extra positional arguments into a tuple. **kwargs collects extra keyword arguments into a dict. They are handy for flexible helpers and wrappers."

---

### Q97. Decorator with a QA example?

**Answer / Details:**

"A decorator wraps a function to add behaviour. Here is a retry."
python
import functools, time
def retry(times=3, delay=1):
    def deco(fn):
        @functools.wraps(fn)
        def wrapper(*a, **kw):
            for i in range(times):
                try: return fn(*a, **kw)
                except AssertionError:
                    if i == times - 1: raise
                    time.sleep(delay)
        return wrapper
    return deco

---

### Q98. Generator and context manager?

**Answer / Details:**

"A generator uses yield to produce values lazily, which saves memory on large files. A context manager guarantees setup and cleanup with with."
python
def read_rows(path):
    with open(path) as f:
        for line in f:
            yield line.strip().split(",")

---

### Q99. What is the GIL?

**Answer / Details:**

"In CPython only one thread runs Python bytecode at a time, which limits CPU-bound threading. For CPU work I use multiprocessing. Test parallelism usually comes from processes, like pytest-xdist."

---

### Q100. OOP pillars and MRO?

**Answer / Details:**

"Encapsulation, inheritance, polymorphism through duck typing, and abstraction with abc.ABC. MRO is the order Python searches base classes, using C3 linearisation, visible through __mro__."

---

### Q101. Exception handling best practice?

**Answer / Details:**

"Catch specific exceptions, never a bare except. Use else for the no-exception path, finally for cleanup, and raise ... from e to keep the cause."

---

### Q102. staticmethod vs classmethod vs instance method? `__str__` vs `__repr__`?

**Answer / Details:**

"An instance method gets self. A classmethod gets cls and is good for alternative constructors. A staticmethod gets neither. __str__ is the readable string; __repr__ is the unambiguous developer string."

---

### Q103. Dataclasses, type hints, logging?

**Answer / Details:**

"Dataclasses give typed test-data objects without boilerplate. Type hints improve readability and enable mypy, though they are not enforced at runtime. I use the logging module with levels instead of print, and attach logs to reports."
python
@dataclass
class Order:
    symbol: str
    qty: int
    side: str = "BUY"

---

### Q104. Output-prediction traps.

**Answer / Details:**

python
print(type([]) is list)                  # True
print([1,2,3][::-1])                     # [3, 2, 1]
print(0.1 + 0.2 == 0.3)                  # False
a = [1,2]; b = a; b.append(3); print(a)  # [1, 2, 3]
print("abc"[5:])                         # ''  (no IndexError)

---

### Q105. Pairs that sum to a target.

**Answer / Details:**

"I will use a set of seen values so it is O(n)."
`python
def pairs(nums, target):
    seen, out = set(), []
    for n in nums:
        if target - n in seen:
            out.append((target - n, n))
        seen.add(n)
    return out

---

### Q106. Longest run of consecutive positive numbers.

**Answer / Details:**

"I track the current run and the best run, and reset on a non-positive number."
python
def longest_positive_run(nums):
    best, cur = [], []
    for n in nums:
        if n > 0:
            cur.append(n)
            if len(cur) > len(best): best = cur[:]
        else:
            cur = []
    return best

---

### Q107. Duplicates, word frequency, first unique character.

**Answer / Details:**

python
from collections import Counter
def duplicates(items): return [k for k, v in Counter(items).items() if v > 1]
def word_freq(text):   return Counter(text.lower().split())
def first_unique(s):
    c = Counter(s)
    return next((ch for ch in s if c[ch] == 1), None)

---

### Q108. Palindrome and anagram.

**Answer / Details:**

"I normalise first, then compare."
python
def is_palindrome(s):
    s = "".join(c.lower() for c in s if c.isalnum())
    return s == s[::-1]
def is_anagram(a, b):
    return Counter(a.replace(" ", "").lower()) == Counter(b.replace(" ", "").lower())

---

### Q109. OTP-style string like A23DR.

**Answer / Details:**

"For real security tokens I would use the secrets module, but for test data this is fine."
python
import random, string
def make_otp():
    return (random.choice(string.ascii_uppercase)
            + "".join(random.choices(string.digits, k=2))
            + "".join(random.choices(string.ascii_uppercase, k=2)))

---

### Q110. Card type from the sum of the first four digits.

**Answer / Details:**

python
def card_type(card: str) -> str:
    assert len(card) == 16 and card.isdigit()
    return "visa" if sum(int(d) for d in card[:4]) == 16 else "master"

---

### Q111. Compare two dicts and flatten a nested list.

**Answer / Details:**

python
def diff(exp, act):
    return {"missing": exp.keys() - act.keys(),
            "extra": act.keys() - exp.keys(),
            "changed": {k: (exp[k], act[k]) for k in exp.keys() & act.keys() if exp[k] != act[k]}}
def flatten(lst):
    for x in lst:
        if isinstance(x, list): yield from flatten(x)
        else: yield x

---

### Q112. Full Playwright test with Page Object and API setup.

**Answer / Details:**

"The API fixture creates and cleans up data, the page object finds elements, and the test uses expect."
python
class OrdersPage:
    def __init__(self, page): self.page = page
    def open(self, base): self.page.goto(f"{base}/orders")
    def status_of(self, oid):
        return self.page.locator("tr").filter(has_text=oid).get_by_test_id("status")

@pytest.fixture
def order_id(api_base, token):
    h = {"Authorization": f"Bearer {token}"}
    oid = requests.post(f"{api_base}/orders", json={"symbol": "AAPL", "qty": 10},
                        headers=h, timeout=10).json()["id"]
    yield oid
    requests.delete(f"{api_base}/orders/{oid}", headers=h, timeout=10)

def test_new_order_visible(logged_in_page, base_url, order_id):
    orders = OrdersPage(logged_in_page)
    orders.open(base_url)
    expect(orders.status_of(str(order_id))).to_have_text("NEW")

---

### Q113. Disagreement with a developer about a defect?

**Answer / Details:**

"I stay evidence-based. I share steps, logs and the requirement, and ask for their view. If we still disagree, I involve the product owner. In the end we [outcome], and we added [process improvement]."

---

### Q114. A bug escaped to production?

**Answer / Details:**

"I owned it. The impact was [X]. The root cause was [Y]. We fixed it in [time], and I added a regression test and a checklist item so it cannot happen again."

---

### Q115. Tight deadlines?

**Answer / Details:**

"I prioritise by risk, communicate trade-offs early, automate the critical path, and defer low-risk items with stakeholder agreement."

---

### Q116. Mentoring juniors?

**Answer / Details:**

"I pair with them on tests, explain in code reviews, share checklists and templates, and give small tasks with real ownership."

---

### Q117. Working with Product, Developers and Data / AI engineers?

**Answer / Details:**

"I clarify expected behaviour early through refinement and example mapping, share test results openly, and agree on acceptance criteria and data before development finishes."

---

### Q118. Why are you leaving? Why Luxoft?

**Answer / Details:**

"I want broader ownership of quality strategy and exposure to capital-markets analytics. Luxoft offers engineering depth, complex client projects, and the chance to combine automation with AI-assisted testing."

---

### Q119. Where do you see yourself in 3-5 years?

**Answer / Details:**

"Leading quality engineering for a platform: framework architecture, mentoring, and AI-assisted testing strategy."

---

### Q120. Notice period, expected CTC, location?

**Answer / Details:**

"My notice period is [X]. My expected CTC is [range], based on market research and my experience. I am comfortable with Noida and can discuss hybrid or remote expectations."

---

## 02_Python_Intermediate_Questions.md

### B1. Object-Oriented Programming (OOP)

**Answer / Details:**

_No answer text provided._

---

### Q25. Four pillars of OOP in Python?

**Answer / Details:**

OOP (Object-Oriented Programming) is built on four fundamental pillars that help organize code into reusable, maintainable structures. In SDET work, OOP is crucial for designing Page Object Models, test frameworks, and utility classes.

1. Encapsulation:
Bundling data (attributes) and methods that operate on that data into a single unit (class), while restricting direct access to internal state. Python uses naming conventions: _protected (single underscore) and __private (double underscore, name-mangled).
python
class BankAccount:
    def __init__(self):
        self.__balance = 0       # private (name mangled)
        self._transactions = []  # protected (convention)

    def deposit(self, amount):
        self.__balance += amount

    def get_balance(self):
        return self.__balance


2. Inheritance:
A mechanism where a child class inherits attributes and methods from a parent class, promoting code reuse. In SDET, we use inheritance for base test classes, base page objects, and shared utilities.

python
class Animal:
    def speak(self):
        raise NotImplementedError

class Dog(Animal):
    def speak(self):
        return "Woof!"


3. Polymorphism:
"Many forms" — the ability of different classes to respond to the same method call in their own way. Achieved through method overriding (runtime) and duck typing in Python.

python
class Cat(Animal):
    def speak(self):
        return "Meow!"

for animal in [Dog(), Cat()]:
    print(animal.speak())  # Woof! then Meow!


4. Abstraction:
Hiding complex implementation details and exposing only the necessary interface. Python uses the abc module (Abstract Base Class) to enforce that child classes implement required methods.

python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return 3.14159 * self.radius ** 2

---

### Q26. What is MRO (Method Resolution Order)?

**Answer / Details:**

Python uses C3 Linearization to determine method lookup order in multiple inheritance.

`python
class A:
    def show(self): print("A")

class B(A):
    def show(self): print("B")

class C(A):
    def show(self): print("C")

class D(B, C):
    pass

d = D()
d.show()  # "B"
print(D.__mro__)

---

### Q27. `@staticmethod` vs `@classmethod` vs instance method?

**Answer / Details:**

- Instance method — takes self as first parameter, can access both instance and class data. Most common type.
- Class method (@classmethod) — takes cls as first parameter, can access class-level data but NOT instance data. Used for factory methods and alternative constructors.
- Static method (@staticmethod) — no self or cls. Just a regular function namespaced inside the class. Used for utility functions logically related to the class.

SDET example: In a framework, @staticmethod for utility helpers, @classmethod for browser factory methods, instance methods for page interactions.

python
class MyClass:
    class_var = 0

    def instance_method(self):       # accesses instance & class
        return f"instance: {self}"

    @classmethod
    def class_method(cls):           # accesses class only
        cls.class_var += 1
        return cls.class_var

    @staticmethod
    def static_method(x, y):        # no access to instance/class
        return x + y


| Feature | Instance Method | Class Method | Static Method |
|---------|----------------|--------------|---------------|
| First param | self | cls | None |
| Access instance | Yes | No | No |
| Access class | Yes | Yes | No |

---

### Q28. Dunder (magic) methods?

**Answer / Details:**

Dunder (double underscore) or magic methods are special methods surrounded by __ that Python calls automatically in response to certain operations. They allow you to define how objects behave with built-in operations like +, ==, len(), print(), in, and for loops.

Why important for SDET: Custom assertion messages (__str__, __repr__), comparable test results (__eq__, __lt__), iterable test data (__iter__, __next__), and callable test objects (__call__).

python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y

    def __repr__(self):
        return f"Vector({self.x}, {self.y})"

    def __str__(self):
        return f"({self.x}, {self.y})"

    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)

    def __eq__(self, other):
        return self.x == other.x and self.y == other.y

    def __len__(self):
        return int((self.x2 + self.y2)**0.5)

    def __getitem__(self, index):
        return (self.x, self.y)[index]

    def __call__(self):
        return self.x, self.y

    def __contains__(self, value):
        return value in (self.x, self.y)


Key dunders:
- __init__, __new__, __del__
- __str__, __repr__
- __add__, __sub__, __mul__, __eq__, __lt__, __gt__
- __len__, __getitem__, __setitem__, __delitem__
- __iter__, __next__
- __enter__, __exit__ (context managers)
- __call__, __hash__

---

### Q29. `__str__` vs `__repr__`?

**Answer / Details:**

- __str__: Human-readable, used by print(), str()
- __repr__: Unambiguous, used in REPL, containers. Ideally valid Python expression.

python
import datetime
d = datetime.date(2026, 2, 7)
print(str(d))    # 2026-02-07
print(repr(d))   # datetime.date(2026, 2, 7)

Rule: Always implement __repr__. __str__ falls back to __repr__ if missing.

---

### Q30. Properties in Python?

**Answer / Details:**

Properties allow you to define getter, setter, and deleter methods that are accessed like regular attributes. They enable controlled access to private attributes — you can add validation, logging, or computed values without changing the calling code.

Why use properties instead of getters/setters? Pythonic approach — obj.name is cleaner than obj.get_name(). Properties let you start with simple attributes and add logic later without breaking existing code.

python
class Temperature:
    def __init__(self, celsius=0):
        self._celsius = celsius

    @property
    def celsius(self):
        return self._celsius

    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Below absolute zero!")
        self._celsius = value

    @property
    def fahrenheit(self):
        return self._celsius * 9/5 + 32

t = Temperature(100)
print(t.fahrenheit)  # 212.0
t.celsius = 37       # uses setter

---

### Q31. Multiple inheritance & diamond problem?

**Answer / Details:**

Multiple inheritance means a class inherits from more than one parent class. The diamond problem occurs when two parent classes inherit from the same grandparent, creating ambiguity about which method to call.

Python resolves this using MRO (Method Resolution Order) with C3 Linearization algorithm — it creates a deterministic, left-to-right, depth-first order. Use ClassName.__mro__ or ClassName.mro() to inspect the resolution order.

python
class A:
    def greet(self): print("A")
class B(A):
    def greet(self): print("B")
class C(A):
    def greet(self): print("C")
class D(B, C):
    pass

d = D()
d.greet()  # "B" — resolved by MRO: D → B → C → A → object


Use super() for cooperative multiple inheritance.

---

### B2. Decorators

**Answer / Details:**

_No answer text provided._

---

### Q32. What are decorators?

**Answer / Details:**

A decorator is a function that takes another function as input, adds some functionality (wraps it), and returns the enhanced function — all without modifying the original function's code. The @decorator syntax is syntactic sugar for func = decorator(func).

Key concepts:
- Always use @functools.wraps(func) inside your decorator to preserve the original function's __name__, __doc__, and other metadata
- Decorators are heavily used in test frameworks: @pytest.fixture, @pytest.mark.parametrize, @retry, @allure.step
- They follow the Open/Closed Principle — open for extension, closed for modification

`python

---

### Q33. Class-based decorators?

**Answer / Details:**

Instead of using a function, you can create decorators using a class with __call__ method. This is useful when you need to maintain state across multiple calls (e.g., counting invocations, caching results). The __init__ receives the decorated function, and __call__ is invoked every time the decorated function is called.

python
class CountCalls:
    def __init__(self, func):
        self.func = func
        self.count = 0

    def __call__(self, *args, **kwargs):
        self.count += 1
        print(f"{self.func.__name__} called {self.count} times")
        return self.func(*args, **kwargs)

@CountCalls
def say_hello():
    print("Hello!")

say_hello()  # say_hello called 1 times
say_hello()  # say_hello called 2 times

---

### B3. Generators & Iterators

**Answer / Details:**

_No answer text provided._

---

### Q34. Generators?

**Answer / Details:**

A generator is a special function that uses yield instead of return to produce a sequence of values lazily (one at a time, on demand). Unlike regular functions that compute all values and return a list (consuming memory), generators produce values only when requested — making them memory-efficient for large datasets.

How it works: When yield is encountered, the function's state is frozen (local variables, instruction pointer) and the yielded value is returned. On the next call to next(), execution resumes from where it left off.

SDET use cases: Reading large log files line-by-line, generating test data streams, paginated API responses, and processing large CSV test datasets.

`python
def fibonacci(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

for num in fibonacci(10):
    print(num, end=" ")  # 0 1 1 2 3 5 8 13 21 34

---

### Q35. Iterator vs Iterable?

**Answer / Details:**

- Iterable: has __iter__() → list, str, dict
- Iterator: has __iter__() AND __next__()

python
my_list = [1, 2, 3]         # iterable
my_iter = iter(my_list)      # iterator
print(next(my_iter))  # 1
print(next(my_iter))  # 2


`python

---

### Q36. `yield from`?

**Answer / Details:**

yield from delegates iteration to another iterable or sub-generator. Instead of manually looping and yielding each item from a nested generator, yield from does it in a single statement — cleaner and more efficient. It also properly propagates send(), throw(), and close() calls to the sub-generator.

python
def inner():
    yield 1
    yield 2

def outer():
    yield from inner()
    yield 3

list(outer())  # [1, 2, 3]

---

### B4. Exception Handling

**Answer / Details:**

_No answer text provided._

---

### Q37. Exception handling syntax?

**Answer / Details:**

Python uses try/except/else/finally blocks for exception handling:
- try — code that might raise an exception
- except — handles specific exceptions (catch most specific first)
- else — runs only if no exception occurred (good for code that should run on success)
- finally — always runs regardless of exceptions (cleanup: close files, release resources)

Best practices: Never use bare except: — always catch specific exceptions. Use except Exception as e to log the error message.

python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error: {e}")
except (TypeError, ValueError) as e:
    print(f"Type/Value Error: {e}")
except Exception as e:
    print(f"Unexpected: {e}")
else:
    print("No exception")    # only if no exception
finally:
    print("Always executes") # cleanup

---

### Q38. Custom exceptions?

**Answer / Details:**

Create custom exceptions by inheriting from Exception (or a more specific built-in exception). Custom exceptions provide meaningful error context specific to your application or test framework. They make error handling more precise and debugging easier.

SDET pattern: Create a base exception for your framework (e.g., TestFrameworkError), then specific exceptions like ElementNotFoundError, APITimeoutError, TestDataError that inherit from it.

python
class TestExecutionError(Exception):
    def __init__(self, test_name, message="Test failed"):
        self.test_name = test_name
        super().__init__(f"{message}: {test_name}")

class ElementNotFoundError(TestExecutionError):
    def __init__(self, locator):
        super().__init__("Element Lookup", f"Not found: {locator}")

try:
    raise ElementNotFoundError("//button[@id='submit']")
except TestExecutionError as e:
    print(e)

---

### Q39. `raise` vs `raise from`?

**Answer / Details:**

- raise ExceptionType(msg) — raises a new exception. If inside an except block, Python automatically chains it with the original exception as __context__.
- raise NewException() from original — explicitly sets the cause (__cause__), showing "The above exception was the direct cause of the following exception."
- raise NewException() from None — suppresses the exception chain entirely, hiding the original error.

When to use from: When you want to clearly indicate that one error directly caused another, providing a clean traceback for debugging.

python
try:
    int("abc")
except ValueError as original:
    raise RuntimeError("Conversion failed") from original
    "The above exception was the direct cause..."

try:
    int("abc")
except ValueError:
    raise RuntimeError("Failed") from None
    Suppresses the original exception chain

---

### B5. File Handling

**Answer / Details:**

_No answer text provided._

---

### Q40. File operations?

**Answer / Details:**

Python uses the built-in open() function with mode flags: r (read), w (write/overwrite), a (append), rb/wb (binary). Always use the with statement (context manager) — it automatically closes the file even if an exception occurs.

SDET use cases: Reading test data from files, writing test reports, parsing log files for error analysis, generating CSV/JSON test results.

`python

---

### Q41. JSON and CSV handling?

**Answer / Details:**

JSON (JavaScript Object Notation) is the standard format for API request/response bodies. CSV (Comma-Separated Values) is used for tabular test data and data-driven testing.

Key JSON functions:
- json.dump(obj, file) — write Python dict to JSON file
- json.load(file) — read JSON file to Python dict
- json.dumps(obj) — convert to JSON string
- json.loads(string) — parse JSON string to dict

SDET use: JSON for API test payloads and config files. CSV for parametrized test data (login credentials, search queries, etc.).

`python
import json, csv

---

### B6. Context Managers

**Answer / Details:**

_No answer text provided._

---

### Q42. What are context managers?

**Answer / Details:**

A context manager is an object that manages resource setup and teardown automatically using the with statement. It ensures resources (files, DB connections, browser sessions) are properly acquired on entry and released on exit, even if exceptions occur.

Two ways to create:
1. Class-based — implement __enter__() (setup, returns resource) and __exit__() (teardown, handles exceptions)
2. Function-based — use @contextmanager decorator from contextlib with a yield statement

SDET use cases: Managing browser sessions, database connections, temporary test data, API authentication tokens, and timing test execution.

`python

---

### B7. Regular Expressions

**Answer / Details:**

_No answer text provided._

---

### Q43. Regex basics in Python?

**Answer / Details:**

Regular expressions (regex) are patterns used to match, search, and manipulate strings. Python's re module provides regex support. Key for SDETs when validating data formats, parsing logs, extracting test data, and API response validation.

Key functions:
- re.search(pattern, string) — finds first match anywhere in string
- re.match(pattern, string) — matches only at the beginning of string
- re.findall(pattern, string) — returns all matches as a list
- re.sub(pattern, replacement, string) — replaces all matches
- re.compile(pattern) — pre-compiles for reuse (performance optimization)

`python
import re

text = "Error 404: Page not found at 2026-02-07 13:00:00"

---

### B8. Multithreading Basics

**Answer / Details:**

_No answer text provided._

---

### Q44. Threading in Python?

**Answer / Details:**

Threading allows concurrent execution of multiple tasks. Python's threading module creates threads that share the same memory space. Due to the GIL (Global Interpreter Lock), threads don't achieve true parallelism for CPU-bound tasks but are excellent for I/O-bound operations (file reading, network requests, database queries).

Key concepts:
- Thread(target=func, args=()) — creates a thread
- thread.start() — begins execution
- thread.join() — waits for thread to finish
- Lock() — prevents race conditions when multiple threads access shared data

SDET use cases: Parallel API calls, concurrent file downloads, running browser tests alongside API checks.

`python
import threading
import time

def download_file(filename):
    print(f"Downloading {filename}...")
    time.sleep(2)
    print(f"Downloaded {filename}")

---

### Q45. concurrent.futures?

**Answer / Details:**

The concurrent.futures module provides a high-level interface for asynchronous execution using thread or process pools. It's simpler than raw threading/multiprocessing.

- ThreadPoolExecutor — pool of threads for I/O-bound tasks (API calls, file I/O)
- ProcessPoolExecutor — pool of processes for CPU-bound tasks (data processing, heavy computation)
- as_completed(futures) — yields futures as they finish (not in submission order)
- executor.map(func, iterable) — parallel map (results in submission order)

SDET use: Running multiple API tests concurrently, parallel data validation, bulk file processing.

`python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor, as_completed

---

## 03_Python_Advanced_Questions.md

### Q46. What are metaclasses?

**Answer / Details:**

A metaclass is a class whose instances are classes. Default metaclass is type.

`python
print(type(int))   # <class 'type'>
print(type(str))   # <class 'type'>

---

### Q47. `__new__` vs `__init__`?

**Answer / Details:**

- __new__: Creates and returns a new instance (static method, called before __init__)
- __init__: Initializes the instance (called after __new__)

python
class Singleton:
    _instance = None
    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance
    def __init__(self):
        self.value = 42

s1 = Singleton()
s2 = Singleton()
print(s1 is s2)  # True

---

### Q48. What is the GIL?

**Answer / Details:**

The Global Interpreter Lock is a mutex in CPython allowing only one thread to execute Python bytecode at a time.

Impact:
- CPU-bound multithreaded programs don't benefit from multiple cores
- I/O-bound programs are fine (GIL released during I/O)

Solutions for CPU-bound:
python
from multiprocessing import Pool

def cpu_heavy(n):
    return sum(i * i for i in range(n))

with Pool(4) as pool:
    results = pool.map(cpu_heavy, [10**6] * 4)


I/O-bound (threading works):
python
from concurrent.futures import ThreadPoolExecutor
import requests

def fetch(url):
    return requests.get(url).status_code

with ThreadPoolExecutor(max_workers=5) as executor:
    results = list(executor.map(fetch, ["https://httpbin.org/get"] * 10))

---

### Q49. Threading vs Multiprocessing vs Asyncio?

**Answer / Details:**

| Feature | Threading | Multiprocessing | Asyncio |
|---------|-----------|-----------------|---------|
| Type | Preemptive | Parallelism | Cooperative |
| GIL | Affected | Not affected | Affected |
| Best for | I/O-bound | CPU-bound | Many I/O connections |
| Memory | Shared | Separate | Shared |
| Overhead | Low | High | Very low |

---

### Q50. What are coroutines?

**Answer / Details:**

Coroutines are special functions defined with async def that can be paused and resumed using await. Unlike threads (preemptive multitasking), coroutines use cooperative multitasking — they voluntarily yield control at await points, allowing other coroutines to run.

Key concepts:
- async def — declares a coroutine function
- await — pauses execution until the awaited task completes
- asyncio.gather() — runs multiple coroutines concurrently (not in parallel)
- asyncio.run() — entry point to start the event loop

SDET use: Running multiple API health checks concurrently, parallel page load verification, bulk data validation.

`python
import asyncio

async def fetch_data(delay, name):
    print(f"Starting {name}")
    await asyncio.sleep(delay)
    print(f"Finished {name}")
    return f"{name}: data"

async def main():
    results = await asyncio.gather(
        fetch_data(2, "API-1"),
        fetch_data(1, "API-2"),
        fetch_data(3, "API-3"),
    )
    print(results)

asyncio.run(main())

---

### Q51. Async API testing example?

**Answer / Details:**

Using aiohttp (async HTTP client) with asyncio to make concurrent API calls. This is significantly faster than sequential requests calls when testing multiple endpoints. For 100 API calls, async can complete in the time of 1 call vs 100x time with synchronous code.

python
import asyncio
import aiohttp

async def fetch_url(session, url):
    async with session.get(url) as response:
        return await response.json()

async def main():
    urls = ["https://httpbin.org/get"] * 10
    async with aiohttp.ClientSession() as session:
        tasks = [fetch_url(session, url) for url in urls]
        results = await asyncio.gather(*tasks)
    return results

asyncio.run(main())

---

### Q52. What are descriptors?

**Answer / Details:**

Descriptors are objects that define any of __get__(), __set__(), or __delete__() methods to customize attribute access on another class. When a descriptor is assigned as a class variable, Python calls its descriptor methods instead of normal attribute access. They are the mechanism behind @property, @classmethod, @staticmethod, and __slots__.

SDET use: Creating reusable validators for test configuration (e.g., ensuring timeout values are within range, URLs are valid format).

python
class Validator:
    def __init__(self, min_val, max_val):
        self.min_val = min_val
        self.max_val = max_val

    def __set_name__(self, owner, name):
        self.name = name

    def __get__(self, obj, objtype=None):
        return getattr(obj, f"_{self.name}", None)

    def __set__(self, obj, value):
        if not self.min_val <= value <= self.max_val:
            raise ValueError(f"{self.name} must be {self.min_val}-{self.max_val}")
        setattr(obj, f"_{self.name}", value)

class TestConfig:
    timeout = Validator(1, 300)
    retries = Validator(0, 10)

config = TestConfig()
config.timeout = 30   # OK
config.retries = 3    # OK
config.timeout = 500  # ValueError!


Descriptor types:
- Data descriptor: __get__ + __set__/__delete__
- Non-data descriptor: only __get__
- Priority: Data descriptor > Instance __dict__ > Non-data descriptor

---

### Q53. What are `__slots__`?

**Answer / Details:**

__slots__ is a class variable that explicitly declares which instance attributes are allowed. By defining __slots__, Python skips creating a __dict__ for each instance, resulting in significant memory savings (up to 40%) and slightly faster attribute access. However, you lose the ability to dynamically add new attributes.

When to use: Classes with many instances (e.g., test data objects, page element wrappers), performance-critical code, and when you want to prevent accidental attribute creation.

`python
class WithSlots:
    __slots__ = ['x', 'y']
    def __init__(self, x, y):
        self.x = x
        self.y = y

b = WithSlots(1, 2)
b.z = 3  # AttributeError!

---

### Q54. Singleton Pattern

**Answer / Details:**

The Singleton pattern ensures a class has only one instance throughout the application's lifecycle. It provides a global access point to that instance. Implemented by overriding __new__() to check if an instance already exists.

SDET use: Managing a single WebDriver instance, database connection pool, configuration manager, or logger across all test classes.

python
class WebDriverManager:
    _instance = None
    _driver = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def get_driver(self):
        if self._driver is None:
            self._driver = "ChromeDriver()"
        return self._driver

---

### Q55. Factory Pattern

**Answer / Details:**

The Factory pattern creates objects without exposing the creation logic to the client. It delegates instantiation to a factory method that returns the appropriate object based on input parameters.

SDET use: Creating browser drivers (Chrome/Firefox/Safari) based on config, generating different types of test data, creating API clients for different environments.

python
class BrowserFactory:
    @staticmethod
    def create_driver(browser_type):
        drivers = {
            "chrome": lambda: "ChromeDriver()",
            "firefox": lambda: "FirefoxDriver()",
            "safari": lambda: "SafariDriver()",
        }
        creator = drivers.get(browser_type.lower())
        if not creator:
            raise ValueError(f"Unsupported: {browser_type}")
        return creator()

---

### Q56. Page Object Model (POM)

**Answer / Details:**

POM is the most important design pattern in test automation. Each web page is represented by a separate class that contains the page's locators (as class variables) and interaction methods. Benefits:
- Single point of maintenance — if a locator changes, update only one place
- Readable tests — loginPage.login("admin", "pass") instead of raw Selenium commands
- Reusability — page methods can be reused across multiple test cases
- Separation of concerns — tests focus on "what to test", page objects handle "how to interact"

python
class BasePage:
    def __init__(self, driver):
        self.driver = driver
    def find_element(self, locator):
        return self.driver.find_element(*locator)
    def click(self, locator):
        self.find_element(locator).click()
    def enter_text(self, locator, text):
        el = self.find_element(locator)
        el.clear()
        el.send_keys(text)

class LoginPage(BasePage):
    USERNAME = ("id", "username")
    PASSWORD = ("id", "password")
    LOGIN_BTN = ("id", "login-btn")

    def login(self, username, password):
        self.enter_text(self.USERNAME, username)
        self.enter_text(self.PASSWORD, password)
        self.click(self.LOGIN_BTN)
        return DashboardPage(self.driver)

---

### Q57. Strategy Pattern

**Answer / Details:**

The Strategy pattern defines a family of algorithms (strategies), encapsulates each one, and makes them interchangeable. The client can switch between strategies at runtime without changing the code that uses them.

SDET use: Different wait strategies (explicit/fluent/custom), different locator strategies (CSS/XPath/ID), different reporting strategies (Allure/Extent/HTML), or different data sources (CSV/JSON/DB) for data-driven tests.

python
from abc import ABC, abstractmethod

class WaitStrategy(ABC):
    @abstractmethod
    def wait_for(self, driver, locator, timeout): pass

class ExplicitWait(WaitStrategy):
    def wait_for(self, driver, locator, timeout=10):
        pass  # WebDriverWait implementation

class FluentWait(WaitStrategy):
    def wait_for(self, driver, locator, timeout=10):
        pass  # Custom polling

class ElementFinder:
    def __init__(self, strategy: WaitStrategy):
        self.strategy = strategy
    def find(self, driver, locator, timeout=10):
        return self.strategy.wait_for(driver, locator, timeout)

---

### Q58. Builder Pattern (for test data)

**Answer / Details:**

The Builder pattern constructs complex objects step by step using method chaining. Instead of a constructor with many parameters, you call readable builder methods. The build() method returns the final object.

SDET use: Creating test data with many optional fields (user profiles, API payloads, test configurations). Makes test data creation readable and avoids telescoping constructors.

`python
class UserBuilder:
    def __init__(self):
        self._name = "Default User"
        self._email = "default@test.com"
        self._role = "user"
        self._active = True

    def with_name(self, name):
        self._name = name
        return self

    def with_email(self, email):
        self._email = email
        return self

    def with_role(self, role):
        self._role = role
        return self

    def inactive(self):
        self._active = False
        return self

    def build(self):
        return {
            "name": self._name,
            "email": self._email,
            "role": self._role,
            "active": self._active,
        }

---

### Q59. Dataclasses?

**Answer / Details:**

Dataclasses (Python 3.7+) automatically generate __init__, __repr__, __eq__, and other boilerplate methods based on class annotations. They're ideal for data containers — objects that primarily hold data with minimal behavior.

Key features:
- @dataclass — auto-generates __init__, __repr__, __eq__
- field(default_factory=list) — mutable default values
- @dataclass(frozen=True) — creates immutable instances (hashable, usable as dict keys)
- asdict(obj) — converts to dictionary (useful for JSON serialization)

SDET use: Test results, test configurations, API response models, test data objects.

`python
from dataclasses import dataclass, field, asdict
from typing import List, Optional

@dataclass
class TestResult:
    test_name: str
    status: str
    duration: float
    error_message: Optional[str] = None
    tags: List[str] = field(default_factory=list)

    @property
    def passed(self):
        return self.status == "PASS"

result = TestResult("test_login", "PASS", 2.5, tags=["smoke"])
print(asdict(result))
print(result.passed)  # True

---

### Q60. Type hinting?

**Answer / Details:**

Type hints (PEP 484, Python 3.5+) add optional type annotations to function parameters, return values, and variables. They don't enforce types at runtime but enable IDE autocompletion, static analysis (mypy), and serve as living documentation.

Key types: List[str], Dict[str, Any], Optional[int] (can be None), Union[str, int], Callable[[args], return], Tuple[int, str], TypeVar (generics), Protocol (structural typing).

SDET benefit: Catch type errors before running tests, better code readability, easier framework maintenance.

`python
from typing import List, Dict, Optional, Union, Callable, Any, TypeVar, Protocol

def run_tests(
    test_names: List[str],
    config: Dict[str, Any],
    timeout: Optional[int] = None,
    callback: Callable[[str, bool], None] = None
) -> Dict[str, bool]:
    results: Dict[str, bool] = {}
    for name in test_names:
        results[name] = True
        if callback:
            callback(name, True)
    return results

---

### Q61. `__getattr__` vs `__getattribute__` vs `__setattr__`?

**Answer / Details:**

These magic methods control attribute access on objects:
- __getattribute__(self, name) — called on every attribute access. Use with caution (easy to cause infinite recursion). Always call super().__getattribute__() inside.
- __getattr__(self, name) — called only when the attribute is not found through normal mechanisms. Good for default values or proxying.
- __setattr__(self, name, value) — called on every attribute assignment. Use super().__setattr__() to actually set the value.

SDET use: Logging attribute access for debugging, creating proxy objects for API clients, implementing lazy-loading page elements.

python
class LoggingObject:
    def __getattribute__(self, name):
        Called for EVERY attribute access
        print(f"Accessing: {name}")
        return super().__getattribute__(name)

    def __getattr__(self, name):
        Called ONLY when attribute NOT found
        return f"{name} not found"

    def __setattr__(self, name, value):
        Called for EVERY attribute assignment
        print(f"Setting {name} = {value}")
        super().__setattr__(name, value)

---

### Q62. Monkey patching?

**Answer / Details:**

Monkey patching is dynamically modifying a class, module, or object at runtime by replacing its attributes or methods. While generally considered bad practice in production code, it's extremely useful for testing — replacing real implementations with mocks or stubs without modifying source code.

SDET use: Mocking API calls, replacing database connections with test doubles, simulating error conditions. Python's unittest.mock.patch is the preferred way (structured monkey patching with automatic cleanup).

`python
class APIClient:
    def get(self, url):
        import requests
        return requests.get(url)

---

### Q63. `collections` module?

**Answer / Details:**

The collections module provides specialized container datatypes that extend Python's built-in containers (dict, list, tuple, set):

- defaultdict(type) — dict that auto-creates missing keys with a default value
- Counter(iterable) — counts occurrences, has most_common(n) method
- namedtuple(name, fields) — lightweight immutable object with named fields
- deque — double-ended queue with O(1) append/pop on both ends
- ChainMap — combines multiple dicts into a single view (first match wins)
- OrderedDict — dict that remembers insertion order (redundant since Python 3.7+)

`python
from collections import defaultdict, Counter, namedtuple, deque, ChainMap, OrderedDict

---

### Q64. `itertools` module?

**Answer / Details:**

The itertools module provides memory-efficient iterator building blocks for working with sequences. All functions return lazy iterators, making them perfect for large datasets.

Key functions for SDET:
- chain() — combine multiple iterables into one
- product() — cartesian product (generate all browser + environment combinations)
- combinations() / permutations() — test input combinations
- groupby() — group test results by status/category
- islice() — slice an iterator without loading all data
- accumulate() — running totals (useful for performance trend analysis)

`python
import itertools

---

### Q65. `functools` module?

**Answer / Details:**

The functools module provides higher-order functions that act on or return other functions:

- lru_cache(maxsize) — memoization decorator that caches function results (Least Recently Used eviction)
- partial(func, *args) — creates a new function with some arguments pre-filled (currying)
- reduce(func, iterable) — cumulatively applies function to pairs
- wraps(func) — preserves metadata when creating decorators
- total_ordering — auto-generates comparison methods from __eq__ + one other

SDET use: lru_cache for expensive API lookups, partial for creating pre-configured HTTP clients, wraps in custom test decorators.

`python
from functools import lru_cache, partial, reduce, wraps, total_ordering

---

### Q66. Weak references?

**Answer / Details:**

A weak reference allows you to refer to an object without preventing garbage collection. Normal references increase the reference count; weak references don't. When the object is garbage collected, the weak reference returns None.

Use cases: Caching expensive objects (they get cleaned up when memory is needed), observer patterns (observers don't keep subjects alive), and preventing circular references in parent-child relationships.

python
import weakref

class ExpensiveObject:
    def __init__(self, name):
        self.name = name

obj = ExpensiveObject("test")
weak = weakref.ref(obj)

print(weak())       # <ExpensiveObject object>
print(weak().name)  # test

del obj
print(weak())       # None — object garbage collected

---

### Q67. Abstract Base Classes (ABC)?

**Answer / Details:**

ABCs define a blueprint/contract for subclasses. Methods decorated with @abstractmethod must be implemented by any concrete subclass — attempting to instantiate a class with unimplemented abstract methods raises TypeError.

SDET use: Defining a base test runner contract (setup/run/teardown), base page object interface, base API client with required methods. Ensures all implementations follow a consistent interface.

Template Method Pattern: The ABC defines the algorithm skeleton (execute), while subclasses fill in the specific steps — one of the most common patterns in test frameworks.

python
from abc import ABC, abstractmethod

class TestRunner(ABC):
    @abstractmethod
    def setup(self):
        pass

    @abstractmethod
    def run(self):
        pass

    @abstractmethod
    def teardown(self):
        pass

    def execute(self):  # template method
        self.setup()
        try:
            result = self.run()
        finally:
            self.teardown()
        return result

class SeleniumTestRunner(TestRunner):
    def setup(self):
        self.driver = "ChromeDriver()"

    def run(self):
        return "test passed"

    def teardown(self):
        pass  # self.driver.quit()

---

### Q68. Enums?

**Answer / Details:**

Enums (Enumerations) represent a fixed set of named constants. They prevent magic strings/numbers in code, provide type safety, and make code self-documenting. Use Enum for string/custom values, IntEnum for integer values that support comparison.

Key features:
- .value — the assigned value ("pass", 1, etc.)
- .name — the constant name ("PASS", "HIGH")
- Iterable — loop through all members
- Comparable — IntEnum supports <, >, ==
- auto() — auto-assign incrementing integer values

SDET use: Test statuses, priority levels, browser types, environment names — anything with a fixed set of valid values.

`python
from enum import Enum, auto, IntEnum

class TestStatus(Enum):
    PASS = "pass"
    FAIL = "fail"
    SKIP = "skip"
    ERROR = "error"

class Priority(IntEnum):
    LOW = auto()      # 1
    MEDIUM = auto()   # 2
    HIGH = auto()     # 3
    CRITICAL = auto() # 4

---

## 04_Python_SDET_Specific_Questions.md

### Q69. pytest vs unittest?

**Answer / Details:**

| Feature | pytest | unittest |
|---------|--------|----------|
| Style | Function-based | Class-based (xUnit) |
| Assertions | Plain assert | self.assertEqual etc. |
| Fixtures | @pytest.fixture (flexible) | setUp/tearDown |
| Parametrize | @pytest.mark.parametrize | subTest (limited) |
| Plugins | 800+ plugins | Limited |
| Discovery | Auto test_* | Needs unittest.main() |
| Parallel | pytest-xdist | Not built-in |

`python

---

### Q70. pytest fixtures in detail?

**Answer / Details:**

Fixtures are pytest's way of providing setup/teardown and dependency injection for tests. They replace traditional setUp/tearDown with a more flexible, composable system.

Key concepts:
- Scope: function (default, runs per test), class, module, package, session (runs once for all tests)
- yield: Code before yield is setup; code after is teardown
- autouse=True: Applies fixture to all tests automatically without requesting it
- Parametrized fixtures: Run tests with different data/configurations by passing params list
- Fixture chaining: Fixtures can depend on other fixtures (dependency injection)

`python
import pytest

---

### Q71. pytest markers?

**Answer / Details:**

Markers are decorators that add metadata to tests for categorization, conditional execution, and test selection. They let you tag tests (smoke, regression, api, ui) and run specific subsets using -m flag.

Built-in markers:
- @pytest.mark.skip — always skip this test
- @pytest.mark.skipif(condition) — skip if condition is true
- @pytest.mark.xfail — expected to fail (known bug)
- @pytest.mark.parametrize — run test with multiple inputs

Custom markers must be registered in pytest.ini to avoid warnings.

`python
import pytest

@pytest.mark.skip(reason="Not implemented")
def test_feature_x(): pass

@pytest.mark.skipif(sys.platform == "win32", reason="Linux only")
def test_linux_feature(): pass

@pytest.mark.xfail(reason="Known bug JIRA-1234")
def test_known_bug():
    assert False

@pytest.mark.smoke
def test_login(): pass

@pytest.mark.regression
def test_search(): pass

---

### Q72. pytest conftest.py?

**Answer / Details:**

conftest.py is a special pytest file for sharing fixtures, hooks, and plugins across multiple test files. Key features:
- No import needed — fixtures defined in conftest.py are automatically available to all tests in the same directory and subdirectories
- Multiple levels — you can have conftest.py at project root, per test directory, etc. (nearest scope wins)
- Hooks — customize pytest behavior (collection, reporting, CLI options)
- Plugin registration — register local plugins

`python

---

### Q73. Test reports with pytest?

**Answer / Details:**

Test reporting is essential for visibility into test results. Popular options:
- pytest-html — generates standalone HTML reports with pass/fail/skip statistics
- Allure Report — rich, interactive reports with steps, attachments, severity levels, and history trends
- JUnit XML — standard format consumed by CI tools (Jenkins, GitHub Actions)

Allure annotations add context: @allure.feature, @allure.story, @allure.severity, @allure.step, and allure.attach for screenshots/logs.

`python

---

### Q74. Parallel test execution?

**Answer / Details:**

pytest-xdist enables running tests in parallel across multiple CPUs, significantly reducing execution time. Key distribution modes:
- -n auto — auto-detect CPU count
- --dist loadfile — group tests by file (keeps file-level fixtures together)
- --dist loadscope — group by class/module
- --dist no — disable distribution

Important: Parallel tests must be independent — no shared state between tests. Use FileLock for shared resources like databases.

`bash

---

### Q75. API testing with requests?

**Answer / Details:**

The requests library is Python's most popular HTTP client for API testing. It supports all HTTP methods, JSON handling, authentication, session management, and response validation.

Key assertions for API tests:
- Status code — assert resp.status_code == 200
- Response body — validate JSON fields and values
- Response time — assert resp.elapsed.total_seconds() < 2.0
- Headers — assert 'application/json' in resp.headers['Content-Type']
- JSON Schema — validate response structure with jsonschema library

python
import requests
import pytest

BASE_URL = "https://jsonplaceholder.typicode.com"

class TestUserAPI:

    def test_get_users(self):
        resp = requests.get(f"{BASE_URL}/users")
        assert resp.status_code == 200
        users = resp.json()
        assert len(users) > 0
        assert "email" in users[0]

    def test_create_user(self):
        payload = {"name": "Vikrant", "email": "vikrant@test.com"}
        resp = requests.post(f"{BASE_URL}/users", json=payload)
        assert resp.status_code == 201
        assert resp.json()["name"] == payload["name"]

    def test_update_user(self):
        resp = requests.put(f"{BASE_URL}/users/1", json={"name": "Updated"})
        assert resp.status_code == 200

    def test_delete_user(self):
        resp = requests.delete(f"{BASE_URL}/users/1")
        assert resp.status_code == 200

    def test_response_time(self):
        resp = requests.get(f"{BASE_URL}/users")
        assert resp.elapsed.total_seconds() < 2.0

    def test_json_schema(self):
        from jsonschema import validate
        schema = {
            "type": "object",
            "required": ["id", "name", "email"],
            "properties": {
                "id": {"type": "integer"},
                "name": {"type": "string"},
                "email": {"type": "string"}
            }
        }
        resp = requests.get(f"{BASE_URL}/users/1")
        validate(instance=resp.json(), schema=schema)

---

### Q76. requests.Session and authentication?

**Answer / Details:**

requests.Session() maintains cookies, headers, and connection pooling across multiple requests — essential for testing authenticated workflows.

Authentication types:
- Basic Auth — HTTPBasicAuth(user, pass) — base64 encoded username:password
- Bearer Token — JWT token in Authorization header
- API Key — custom header like X-API-Key
- Session/Cookie — login once, session auto-manages cookies

Retry strategy with HTTPAdapter handles transient failures (500, 502, 503) with exponential backoff.

`python
import requests
from requests.auth import HTTPBasicAuth

---

### Q77. API test framework structure?

**Answer / Details:**

A well-structured API test framework follows the Service Object pattern (similar to POM for UI). The BaseAPI class handles HTTP methods, logging, and session management. Specific API classes (e.g., UserAPI) inherit from BaseAPI and provide domain-specific methods.

Benefits: Single point of change for base URL, headers, and authentication. Clean, readable tests that focus on business logic, not HTTP details.

`python

---

### Q78. unittest.mock in detail?

**Answer / Details:**

Mocking is essential for isolating the unit under test by replacing real dependencies (APIs, databases, file systems) with controlled fake objects.

Key classes:
- Mock() — general-purpose mock; auto-creates attributes and methods on access
- MagicMock() — Mock + support for magic methods (__len__, __getitem__, etc.)
- patch(target) — temporarily replaces a real object with a mock during the test

Key features: return_value (fixed return), side_effect (sequence of returns or exceptions), and assertion methods (assert_called_once_with, call_count).

`python
from unittest.mock import Mock, MagicMock, patch, call

---

### Q79. Mock vs MagicMock vs patch?

**Answer / Details:**

| Feature | Mock | MagicMock | patch |
|---------|------|-----------|-------|
| Purpose | General mock | Mock + magic methods | Replace objects during test |
| Magic methods | Not supported | Supported | N/A |
| Usage | m = Mock() | m = MagicMock() | @patch('module.Class') |

---

### Q80. pytest-mock (mocker fixture)?

**Answer / Details:**

pytest-mock provides a mocker fixture that wraps unittest.mock.patch with automatic cleanup — mocks are automatically removed after each test. It also provides mocker.spy() to wrap a real function while tracking calls.

Advantages over raw unittest.mock: No need for decorators or context managers, automatic teardown, cleaner syntax, and integration with pytest's fixture system.

`python

---

### Q81. Selenium fundamentals for SDET?

**Answer / Details:**

Selenium WebDriver is the industry standard for browser automation. Key concepts every SDET must know:

8 Locator strategies (priority order): ID > Name > CSS Selector > XPath > LinkText > PartialLinkText > ClassName > TagName

Waits: Always use Explicit Wait (WebDriverWait) over implicit or time.sleep(). Custom wait conditions can be created with callable classes.

Actions: Mouse hover, drag-drop, double-click, right-click via ActionChains. JavaScript execution for scrolling, clicking hidden elements, and DOM manipulation.

`python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.action_chains import ActionChains
from selenium.common.exceptions import TimeoutException, NoSuchElementException

---

### Q82. Page Object Model implementation?

**Answer / Details:**

A complete POM implementation has three layers:
1. BasePage — common methods (find, click, type, wait, screenshot) shared by all pages
2. Page classes — each page has locators as class constants and interaction methods
3. Test classes — use page methods to write clean, readable tests

Key rules: Locators are class-level tuples (By.ID, "value"). Page methods return self or the next page object for fluent chaining. Tests never use raw Selenium commands.

`python

---

### Q83. BDD with Behave?

**Answer / Details:**

BDD (Behavior-Driven Development) bridges the gap between business and technical teams using Gherkin syntax (Given/When/Then). Behave is Python's BDD framework.

Structure:
- Feature files (.feature) — written in plain English, define scenarios with Gherkin
- Step definitions — Python functions decorated with @given, @when, @then that map Gherkin steps to code
- environment.py — hooks for setup/teardown (before_scenario, after_scenario)
- Scenario Outline — parametrized scenarios using Examples table

SDET benefit: Non-technical stakeholders can read and validate test scenarios.

`gherkin

---

### Q84. Database testing with Python?

**Answer / Details:**

Database testing verifies data integrity, queries, constraints, and stored procedures. Python approaches:
- sqlite3 — built-in, great for in-memory test databases (:memory:)
- SQLAlchemy — ORM and raw SQL support for MySQL, PostgreSQL, Oracle
- pytest fixtures — create/teardown test databases per test for isolation

Common DB test scenarios: CRUD operations, constraint validation (unique, not null, foreign key), data migration verification, query performance, and stored procedure output.

`python
import sqlite3
import pytest

---

### Q85. Framework structure for SDET?

**Answer / Details:**

A production-grade SDET framework follows separation of concerns with dedicated folders for configuration, page objects, API clients, tests, utilities, and test data. This structure supports both UI and API testing in a single framework.

Key components: config/ (environment configs), pages/ (POM classes), api/ (service objects), tests/ (test cases with conftest), utils/ (helpers like logger, DB, data generators), test_data/ (JSON/CSV/Excel data files).


project/
├── config/
│   ├── config.yaml
│   └── constants.py
├── pages/
│   ├── base_page.py
│   ├── login_page.py
│   └── dashboard_page.py
├── api/
│   ├── base_api.py
│   └── user_api.py
├── tests/
│   ├── conftest.py
│   ├── ui/
│   │   ├── test_login.py
│   │   └── test_dashboard.py
│   └── api/
│       └── test_user_api.py
├── utils/
│   ├── logger.py
│   ├── db_helper.py
│   └── data_generator.py
├── test_data/
│   ├── users.json
│   └── test_data.xlsx
├── reports/
├── requirements.txt
├── pytest.ini
├── Dockerfile
└── .github/workflows/ci.yml

---

### Q86. GitHub Actions CI for tests?

**Answer / Details:**

CI/CD integration ensures tests run automatically on every push/PR. GitHub Actions is a popular choice with YAML-based workflow configuration.

Typical CI pipeline for SDET:
1. Checkout code → Install Python → Install dependencies
2. Run tests with pytest (parallel with -n auto)
3. Generate HTML/Allure reports
4. Upload reports as artifacts (accessible even if tests fail)
5. Notify on Slack/Teams on failure

`yaml

---

### Q87. Logging setup for test framework?

**Answer / Details:**

Structured logging is critical for debugging test failures, especially in CI/CD where you can't interactively debug. A proper logging setup has:
- File handler — DEBUG level, persists all details to log files with timestamps
- Console handler — INFO level, shows only important messages during test runs
- Formatter — consistent format: timestamp | module | level | message

Best practice: Create one logger per module/class. Use logger.info() for test steps, logger.error() for failures, logger.debug() for detailed data.

`python
import logging
import os
from datetime import datetime

def setup_logger(name, log_dir="logs"):
    os.makedirs(log_dir, exist_ok=True)
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")

    logger = logging.getLogger(name)
    logger.setLevel(logging.DEBUG)

    File handler
    fh = logging.FileHandler(f"{log_dir}/test_{timestamp}.log")
    fh.setLevel(logging.DEBUG)

    Console handler
    ch = logging.StreamHandler()
    ch.setLevel(logging.INFO)

    formatter = logging.Formatter(
        '%(asctime)s | %(name)s | %(levelname)s | %(message)s'
    )
    fh.setFormatter(formatter)
    ch.setFormatter(formatter)

    logger.addHandler(fh)
    logger.addHandler(ch)
    return logger

---

### Q88. Python tools for performance testing?

**Answer / Details:**

Performance testing measures response times, throughput, and system behavior under load. Key Python tools:
- Locust — Python-based load testing tool with web UI. Define user behavior as Python code, scale to millions of users.
- pytest-benchmark — micro-benchmarking for unit-level performance
- Custom measurement — time.perf_counter() with statistical analysis (min, max, avg, p95, p99)

Key metrics: Response time (avg, p95, p99), throughput (requests/sec), error rate, and resource utilization.

`python

---

### Q89. Dockerfile for test framework?

**Answer / Details:**

Docker provides consistent, reproducible test environments. Benefits for SDET:
- Eliminates "works on my machine" — same environment everywhere
- Selenium Grid — scale browser instances with docker-compose
- CI/CD integration — tests run in isolated containers
- Parallel execution — multiple browser nodes for faster execution

Docker Compose orchestrates multi-container setups: Selenium Hub + Chrome/Firefox nodes for distributed testing.

`dockerfile
FROM python:3.11-slim

---

## 05_Python_Coding_Problems.md

### CP1. Find duplicate characters in a string

**Answer / Details:**

Approach: Use Counter from collections to count character frequencies, then filter characters with count > 1.
Time: O(n) | Space: O(n)

python
def find_duplicates(s):
    from collections import Counter
    return {ch: cnt for ch, cnt in Counter(s).items() if cnt > 1}

print(find_duplicates("automation"))  # {'a': 2, 't': 2, 'o': 2}

---

### CP2. Check if two strings are anagrams

**Answer / Details:**

Anagram = two strings containing the exact same characters with the same frequency (e.g., "listen" / "silent"). Approach: Compare character frequency counts. Alternative: sort both strings and compare.
Time: O(n) with Counter, O(n log n) with sorting | Space: O(n)

python
def is_anagram(s1, s2):
    from collections import Counter
    return Counter(s1.lower()) == Counter(s2.lower())

print(is_anagram("listen", "silent"))  # True
print(is_anagram("hello", "world"))    # False

---

### CP3. First non-repeating character

**Answer / Details:**

Approach: Count frequencies first, then iterate the string again to find the first character with count == 1. Must iterate in original order (not the Counter) to preserve position.
Time: O(n) | Space: O(n)

python
def first_non_repeating(s):
    from collections import Counter
    count = Counter(s)
    for ch in s:
        if count[ch] == 1:
            return ch
    return None

print(first_non_repeating("aabbcdd"))  # 'c'
print(first_non_repeating("aabb"))     # None

---

### CP4. Reverse words in a string

**Answer / Details:**

python
def reverse_words(s):
    return " ".join(s.split()[::-1])

print(reverse_words("Hello World Python"))  # "Python World Hello"

---

### CP5. Longest substring without repeating characters

**Answer / Details:**

Approach: Sliding window technique — maintain a window [start, end] with no duplicates. When a duplicate is found, move start to just after the previous occurrence. Track maximum window size.
Time: O(n) — single pass | Space: O(min(n, alphabet_size))

This is a very common interview problem (LeetCode #3).

python
def longest_unique_substring(s):
    char_index = {}
    start = max_len = 0
    result = ""

    for end, ch in enumerate(s):
        if ch in char_index and char_index[ch] >= start:
            start = char_index[ch] + 1
        char_index[ch] = end
        if end - start + 1 > max_len:
            max_len = end - start + 1
            result = s[start:end+1]

    return result

print(longest_unique_substring("abcabcbb"))   # "abc"
print(longest_unique_substring("bbbbb"))       # "b"
print(longest_unique_substring("pwwkew"))      # "wke"

---

### CP6. String compression (Run-Length Encoding)

**Answer / Details:**

RLE compresses consecutive repeated characters into char + count. Only return compressed version if it's actually shorter than the original.
Time: O(n) | Space: O(n)

python
def compress(s):
    if not s:
        return s
    result = []
    count = 1
    for i in range(1, len(s)):
        if s[i] == s[i-1]:
            count += 1
        else:
            result.append(f"{s[i-1]}{count}")
            count = 1
    result.append(f"{s[-1]}{count}")
    compressed = "".join(result)
    return compressed if len(compressed) < len(s) else s

print(compress("aabcccccaaa"))  # "a2b1c5a3"
print(compress("abc"))          # "abc" (not shorter)

---

### CP7. Check if string is a valid palindrome (ignoring non-alphanumeric)

**Answer / Details:**

python
def is_valid_palindrome(s):
    cleaned = ''.join(ch.lower() for ch in s if ch.isalnum())
    return cleaned == cleaned[::-1]

print(is_valid_palindrome("A man, a plan, a canal: Panama"))  # True
print(is_valid_palindrome("race a car"))                       # False

---

### CP8. Count vowels and consonants

**Answer / Details:**

python
def count_vowels_consonants(s):
    vowels = set("aeiouAEIOU")
    v = c = 0
    for ch in s:
        if ch.isalpha():
            if ch in vowels:
                v += 1
            else:
                c += 1
    return {"vowels": v, "consonants": c}

print(count_vowels_consonants("Hello World"))  # {'vowels': 3, 'consonants': 7}

---

### CP9. Remove duplicates from string (preserve order)

**Answer / Details:**

python
def remove_dup_chars(s):
    seen = set()
    return ''.join(ch for ch in s if not (ch in seen or seen.add(ch)))

print(remove_dup_chars("programming"))  # "progamin"

---

### CP10. Check if string contains only digits

**Answer / Details:**

`python
def is_numeric(s):
    Multiple approaches
    return s.isdigit()            # True for "123"
    return s.isnumeric()        # True for "123", "²" (superscript)
    return s.isdecimal()        # True for "123" only

---

### CP11. Longest common prefix

**Answer / Details:**

python
def longest_common_prefix(strs):
    if not strs:
        return ""
    prefix = strs[0]
    for s in strs[1:]:
        while not s.startswith(prefix):
            prefix = prefix[:-1]
            if not prefix:
                return ""
    return prefix

print(longest_common_prefix(["flower", "flow", "flight"]))  # "fl"

---

### CP12. String permutations

**Answer / Details:**

Approach: Recursion — for each character, fix it at the front and recursively permute the remaining characters. Total permutations = n! (factorial).
Time: O(n! × n) | Space: O(n!) for storing all permutations

`python
def permutations(s):
    if len(s) <= 1:
        return [s]
    result = []
    for i, ch in enumerate(s):
        remaining = s[:i] + s[i+1:]
        for perm in permutations(remaining):
            result.append(ch + perm)
    return result

print(permutations("abc"))

---

### CP13. Two Sum — find two numbers adding to target

**Answer / Details:**

Approach: Use a hash map to store {number: index}. For each number, check if target - number exists in the map. One-pass solution.
Time: O(n) | Space: O(n)

This is the #1 most asked coding problem in interviews (LeetCode #1).

python
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]

---

### CP14. Remove duplicates (preserve order)

**Answer / Details:**

`python
def remove_duplicates(lst):
    seen = set()
    return [x for x in lst if not (x in seen or seen.add(x))]

---

### CP15. Flatten nested list

**Answer / Details:**

Approach: Recursion — iterate through items; if an item is a list, recursively flatten it. Generator version with yield from is more memory-efficient for large nested structures.
Time: O(n) where n is total elements | Space: O(d) where d is max nesting depth (recursion stack)

`python
def flatten(lst):
    result = []
    for item in lst:
        if isinstance(item, list):
            result.extend(flatten(item))
        else:
            result.append(item)
    return result

---

### CP16. Find missing number in 1 to N

**Answer / Details:**

Two approaches:
1. Math formula — expected sum n*(n+1)/2 minus actual sum gives the missing number
2. XOR approach — XOR all numbers 1 to N with all array elements; duplicates cancel out, leaving the missing number. No integer overflow risk.
Time: O(n) | Space: O(1)

`python
def find_missing(arr, n):
    expected = n * (n + 1) // 2
    return expected - sum(arr)

---

### CP17. Second largest element

**Answer / Details:**

python
def second_largest(arr):
    if len(arr) < 2:
        return None
    first = second = float('-inf')
    for num in arr:
        if num > first:
            second = first
            first = num
        elif num > second and num != first:
            second = num
    return second if second != float('-inf') else None

print(second_largest([10, 5, 20, 8, 20]))  # 10

---

### CP18. Rotate array by K positions

**Answer / Details:**

python
def rotate_array(arr, k):
    k = k % len(arr)
    return arr[-k:] + arr[:-k]

print(rotate_array([1, 2, 3, 4, 5], 2))  # [4, 5, 1, 2, 3]

---

### CP19. Merge two sorted arrays

**Answer / Details:**

python
def merge_sorted(a, b):
    result = []
    i = j = 0
    while i < len(a) and j < len(b):
        if a[i] <= b[j]:
            result.append(a[i]); i += 1
        else:
            result.append(b[j]); j += 1
    result.extend(a[i:])
    result.extend(b[j:])
    return result

print(merge_sorted([1, 3, 5], [2, 4, 6]))  # [1, 2, 3, 4, 5, 6]

---

### CP20. Find all pairs with given sum

**Answer / Details:**

python
def find_pairs(arr, target):
    seen = set()
    pairs = []
    for num in arr:
        complement = target - num
        if complement in seen:
            pairs.append((min(num, complement), max(num, complement)))
        seen.add(num)
    return pairs

print(find_pairs([1, 5, 7, -1, 5], 6))  # [(1, 5), (7, -1), (1, 5)]

---

### CP21. Move zeros to end

**Answer / Details:**

python
def move_zeros(arr):
    pos = 0
    for i in range(len(arr)):
        if arr[i] != 0:
            arr[pos], arr[i] = arr[i], arr[pos]
            pos += 1
    return arr

print(move_zeros([0, 1, 0, 3, 12]))  # [1, 3, 12, 0, 0]

---

### CP22. Find intersection of two arrays

**Answer / Details:**

`python
def intersection(a, b):
    return list(set(a) & set(b))

---

### CP23. Maximum subarray sum (Kadane's Algorithm)

**Answer / Details:**

Kadane's Algorithm finds the contiguous subarray with the largest sum in O(n) time. Key idea: At each position, decide whether to extend the current subarray or start a new one.
Time: O(n) | Space: O(1)

Very frequently asked in SDET interviews — know this algorithm by heart.

python
def max_subarray_sum(arr):
    max_sum = current = arr[0]
    for num in arr[1:]:
        current = max(num, current + num)
        max_sum = max(max_sum, current)
    return max_sum

print(max_subarray_sum([-2, 1, -3, 4, -1, 2, 1, -5, 4]))  # 6 ([4,-1,2,1])

---

### CP24. Find the leader elements (greater than all to its right)

**Answer / Details:**

python
def find_leaders(arr):
    leaders = []
    max_right = arr[-1]
    leaders.append(max_right)
    for i in range(len(arr)-2, -1, -1):
        if arr[i] > max_right:
            leaders.append(arr[i])
            max_right = arr[i]
    return leaders[::-1]

print(find_leaders([16, 17, 4, 3, 5, 2]))  # [17, 5, 2]

---

### CP25. Group anagrams

**Answer / Details:**

Approach: Sort each word's characters to create a canonical key. Words with the same sorted key are anagrams. Use defaultdict(list) to group them.
Time: O(n × k log k) where k is max word length | Space: O(n × k)

`python
def group_anagrams(words):
    from collections import defaultdict
    groups = defaultdict(list)
    for word in words:
        key = tuple(sorted(word))
        groups[key].append(word)
    return list(groups.values())

print(group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"]))

---

### CP26. Most frequent element

**Answer / Details:**

python
def most_frequent(lst):
    from collections import Counter
    return Counter(lst).most_common(1)[0]

print(most_frequent([1, 3, 2, 1, 4, 1, 3]))  # (1, 3)

---

### CP27. Invert a dictionary

**Answer / Details:**

`python
def invert_dict(d):
    return {v: k for k, v in d.items()}

---

### CP28. Merge two dictionaries

**Answer / Details:**

`python

---

### CP29. Find common keys between two dicts

**Answer / Details:**

python
def common_keys(d1, d2):
    return set(d1.keys()) & set(d2.keys())

def common_items(d1, d2):
    return {k: d1[k] for k in d1 if k in d2 and d1[k] == d2[k]}

---

### CP30. Sort dictionary by value

**Answer / Details:**

`python
d = {"banana": 3, "apple": 1, "cherry": 2}

---

### CP31. Binary search

**Answer / Details:**

Binary search works on sorted arrays by repeatedly halving the search space. Compare the target with the middle element; eliminate the half where the target cannot exist.
Time: O(log n) — logarithmic | Space: O(1) iterative, O(log n) recursive

Prerequisite: Array must be sorted. This is fundamental for many advanced problems.

python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1

print(binary_search([1, 3, 5, 7, 9, 11], 7))  # 3

---

### CP32. Sorting algorithms

**Answer / Details:**

| Algorithm | Time (Best) | Time (Avg) | Time (Worst) | Space | Stable |
|-----------|------------|------------|-------------|-------|--------|
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |

Interview tip: Python's built-in sorted() uses Timsort (hybrid merge+insertion sort) — O(n log n) guaranteed. Know when to use which algorithm.

`python

---

### CP33. Search in rotated sorted array

**Answer / Details:**

python
def search_rotated(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        if arr[left] <= arr[mid]:  # left half sorted
            if arr[left] <= target < arr[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:  # right half sorted
            if arr[mid] < target <= arr[right]:
                left = mid + 1
            else:
                right = mid - 1
    return -1

print(search_rotated([4,5,6,7,0,1,2], 0))  # 4

---

### CP34. Fibonacci (multiple approaches)

**Answer / Details:**

Fibonacci is the classic recursion/DP problem. Know all four approaches:
1. Naive recursion — O(2^n) time, exponential (terrible for large n)
2. Memoization (@lru_cache) — O(n) time, O(n) space (top-down DP)
3. Iterative — O(n) time, O(1) space (best for interviews)
4. Generator — lazy evaluation, memory-efficient for streaming

`python

---

### CP35. Factorial

**Answer / Details:**

`python
def factorial(n):
    if n <= 1: return 1
    return n * factorial(n-1)

---

### CP36. Power of a number (fast exponentiation)

**Answer / Details:**

python
def power(base, exp):
    if exp == 0: return 1
    if exp < 0: return 1 / power(base, -exp)
    if exp % 2 == 0:
        half = power(base, exp // 2)
        return half * half
    return base * power(base, exp - 1)

print(power(2, 10))  # 1024
print(power(2, -2))  # 0.25

---

### CP37. Longest Common Subsequence (LCS)

**Answer / Details:**

LCS finds the longest sequence common to two strings (not necessarily contiguous). Classic dynamic programming problem with a 2D table.
Approach: Build a DP table where dp[i][j] = LCS length of s1[:i] and s2[:j]. If characters match, dp[i][j] = dp[i-1][j-1] + 1. Otherwise, dp[i][j] = max(dp[i-1][j], dp[i][j-1]).
Time: O(m × n) | Space: O(m × n)

python
def lcs(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0]*(n+1) for _ in range(m+1)]

    for i in range(1, m+1):
        for j in range(1, n+1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])

    Backtrack for the actual subsequence
    result = []
    i, j = m, n
    while i > 0 and j > 0:
        if s1[i-1] == s2[j-1]:
            result.append(s1[i-1])
            i -= 1; j -= 1
        elif dp[i-1][j] > dp[i][j-1]:
            i -= 1
        else:
            j -= 1
    return ''.join(reversed(result))

print(lcs("ABCBDAB", "BDCAB"))  # "BCAB"

---

### CP38. Coin change (minimum coins)

**Answer / Details:**

Classic DP problem: Find the minimum number of coins that make up a given amount. Build a DP array where dp[i] = minimum coins needed for amount i.
Time: O(amount × coins) | Space: O(amount)

python
def coin_change(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for i in range(1, amount + 1):
        for coin in coins:
            if coin <= i and dp[i - coin] + 1 < dp[i]:
                dp[i] = dp[i - coin] + 1
    return dp[amount] if dp[amount] != float('inf') else -1

print(coin_change([1, 5, 10, 25], 30))  # 2 (25 + 5)

---

### CP39. Climbing stairs (ways to reach top)

**Answer / Details:**

python
def climb_stairs(n):
    if n <= 2: return n
    a, b = 1, 2
    for _ in range(3, n+1):
        a, b = b, a + b
    return b

print(climb_stairs(5))  # 8

---

### CP40. 0/1 Knapsack

**Answer / Details:**

python
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0]*(capacity+1) for _ in range(n+1)]

    for i in range(1, n+1):
        for w in range(capacity+1):
            if weights[i-1] <= w:
                dp[i][w] = max(
                    dp[i-1][w],
                    dp[i-1][w - weights[i-1]] + values[i-1]
                )
            else:
                dp[i][w] = dp[i-1][w]
    return dp[n][capacity]

print(knapsack([2, 3, 4, 5], [3, 4, 5, 6], 5))  # 7

---

### CP41. Rotate matrix 90° clockwise

**Answer / Details:**

`python
def rotate_matrix(matrix):
    return [list(row) for row in zip(*matrix[::-1])]

m = [[1,2,3],[4,5,6],[7,8,9]]
print(rotate_matrix(m))

---

### CP42. Spiral traversal

**Answer / Details:**

`python
def spiral_order(matrix):
    result = []
    while matrix:
        result += matrix.pop(0)
        if matrix and matrix[0]:
            for row in matrix:
                result.append(row.pop())
        if matrix:
            result += matrix.pop()[::-1]
        if matrix and matrix[0]:
            for row in matrix[::-1]:
                result.append(row.pop(0))
    return result

print(spiral_order([[1,2,3],[4,5,6],[7,8,9]]))

---

### CP43. Transpose a matrix

**Answer / Details:**

`python
def transpose(matrix):
    return [list(row) for row in zip(*matrix)]

print(transpose([[1,2,3],[4,5,6]]))

---

### CP44. Singly linked list with common operations

**Answer / Details:**

Linked list operations are frequently asked in interviews. Key algorithms:
- Reverse — three-pointer technique (prev, curr, next)
- Find middle — slow/fast pointer (Floyd's tortoise and hare)
- Detect cycle — slow/fast pointer; if they meet, there's a cycle
- Remove nth from end — two pointers with n-gap

python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class LinkedList:
    def __init__(self):
        self.head = None

    def append(self, val):
        if not self.head:
            self.head = ListNode(val)
            return
        curr = self.head
        while curr.next:
            curr = curr.next
        curr.next = ListNode(val)

    def reverse(self):
        prev, curr = None, self.head
        while curr:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt
        self.head = prev

    def find_middle(self):
        slow = fast = self.head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        return slow.val if slow else None

    def has_cycle(self):
        slow = fast = self.head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow is fast:
                return True
        return False

    def remove_nth_from_end(self, n):
        dummy = ListNode(0)
        dummy.next = self.head
        fast = slow = dummy
        for _ in range(n + 1):
            fast = fast.next
        while fast:
            slow = slow.next
            fast = fast.next
        slow.next = slow.next.next
        self.head = dummy.next

    def to_list(self):
        result, curr = [], self.head
        while curr:
            result.append(curr.val)
            curr = curr.next
        return result

---

### CP45. Balanced parentheses

**Answer / Details:**

Approach: Use a stack. Push opening brackets, pop on closing brackets and verify match. If stack is empty at the end, parentheses are balanced.
Time: O(n) | Space: O(n)

One of the most common stack problems in interviews.

python
def is_balanced(s):
    stack = []
    mapping = {')': '(', '}': '{', ']': '['}
    for ch in s:
        if ch in mapping.values():
            stack.append(ch)
        elif ch in mapping:
            if not stack or stack[-1] != mapping[ch]:
                return False
            stack.pop()
    return len(stack) == 0

print(is_balanced("({[]})"))  # True
print(is_balanced("({[}])"))  # False

---

### CP46. Min Stack (O(1) getMin)

**Answer / Details:**

Approach: Maintain two stacks — one for values and one for tracking minimums. Push to min_stack only when the new value ≤ current minimum. This gives O(1) for push, pop, and getMin.
Time: O(1) for all operations | Space: O(n)

python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)

    def pop(self):
        val = self.stack.pop()
        if val == self.min_stack[-1]:
            self.min_stack.pop()
        return val

    def get_min(self):
        return self.min_stack[-1]

---

### CP47. Evaluate postfix expression

**Answer / Details:**

python
def eval_postfix(expr):
    stack = []
    operators = {'+', '-', '*', '/'}
    for token in expr.split():
        if token in operators:
            b, a = stack.pop(), stack.pop()
            if token == '+': stack.append(a + b)
            elif token == '-': stack.append(a - b)
            elif token == '*': stack.append(a * b)
            elif token == '/': stack.append(int(a / b))
        else:
            stack.append(int(token))
    return stack[0]

print(eval_postfix("2 3 + 4 *"))  # 20

---

### CP48. Implement queue using two stacks

**Answer / Details:**

python
class QueueUsingStacks:
    def __init__(self):
        self.in_stack = []
        self.out_stack = []

    def enqueue(self, val):
        self.in_stack.append(val)

    def dequeue(self):
        if not self.out_stack:
            while self.in_stack:
                self.out_stack.append(self.in_stack.pop())
        return self.out_stack.pop() if self.out_stack else None

---

### CP49. BST implementation with traversals

**Answer / Details:**

Binary Search Tree (BST): Left child < parent < right child. Four traversal types:
- Inorder (Left → Root → Right) — gives sorted order
- Preorder (Root → Left → Right) — used to copy/serialize a tree
- Postorder (Left → Right → Root) — used to delete a tree
- Level order (BFS) — uses a queue, processes level by level

Time: O(n) for all traversals | Space: O(h) where h is tree height

python
class TreeNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None

class BST:
    def __init__(self):
        self.root = None

    def insert(self, val):
        self.root = self._insert(self.root, val)

    def _insert(self, node, val):
        if not node: return TreeNode(val)
        if val < node.val:
            node.left = self._insert(node.left, val)
        else:
            node.right = self._insert(node.right, val)
        return node

    def inorder(self, node):
        if not node: return []
        return self.inorder(node.left) + [node.val] + self.inorder(node.right)

    def preorder(self, node):
        if not node: return []
        return [node.val] + self.preorder(node.left) + self.preorder(node.right)

    def postorder(self, node):
        if not node: return []
        return self.postorder(node.left) + self.postorder(node.right) + [node.val]

    def level_order(self):
        if not self.root: return []
        result, queue = [], [self.root]
        while queue:
            level = []
            for _ in range(len(queue)):
                node = queue.pop(0)
                level.append(node.val)
                if node.left: queue.append(node.left)
                if node.right: queue.append(node.right)
            result.append(level)
        return result

    def height(self, node):
        if not node: return 0
        return 1 + max(self.height(node.left), self.height(node.right))

    def search(self, node, val):
        if not node or node.val == val: return node
        if val < node.val: return self.search(node.left, val)
        return self.search(node.right, val)

---

### CP50. Check if binary tree is balanced

**Answer / Details:**

python
def is_balanced(root):
    def check(node):
        if not node: return 0
        left = check(node.left)
        right = check(node.right)
        if left == -1 or right == -1 or abs(left - right) > 1:
            return -1
        return 1 + max(left, right)
    return check(root) != -1

---

### CP51. Log file parser — find top N errors

**Answer / Details:**

python
import re
from collections import Counter

def parse_logs(log_file, top_n=5):
    pattern = re.compile(r'ERROR\s+\d{4}-\d{2}-\d{2}\s+\d{2}:\d{2}:\d{2}\s+(.*)')
    errors = []
    with open(log_file) as f:
        for line in f:
            m = pattern.search(line)
            if m:
                errors.append(m.group(1).strip())
    return Counter(errors).most_common(top_n)

---

### CP52. Retry decorator with exponential backoff

**Answer / Details:**

python
import time, functools

def retry(max_attempts=3, backoff=2, exceptions=(Exception,)):
    def decorator(func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    if attempt == max_attempts: raise
                    wait = backoff ** attempt
                    print(f"Attempt {attempt} failed: {e}. Retry in {wait}s")
                    time.sleep(wait)
        return wrapper
    return decorator

@retry(max_attempts=3, exceptions=(ConnectionError, TimeoutError))
def call_api(url):
    import requests
    return requests.get(url, timeout=5).json()

---

### CP53. Data-driven test reader (JSON/CSV/YAML)

**Answer / Details:**

python
import json, csv
from pathlib import Path

class TestDataReader:
    @staticmethod
    def read(file_path):
        ext = Path(file_path).suffix.lower()
        if ext == '.json':
            with open(file_path) as f: return json.load(f)
        elif ext == '.csv':
            with open(file_path, newline='') as f: return list(csv.DictReader(f))
        elif ext in ('.yaml', '.yml'):
            import yaml
            with open(file_path) as f: return yaml.safe_load(f)
        raise ValueError(f"Unsupported format: {ext}")

---

### CP54. API response validator (fluent/chained)

**Answer / Details:**

`python
class ResponseValidator:
    def __init__(self, response):
        self.response = response
        self.errors = []

    def status_code(self, expected):
        if self.response.status_code != expected:
            self.errors.append(f"Status: expected {expected}, got {self.response.status_code}")
        return self

    def json_has_key(self, key):
        if key not in self.response.json():
            self.errors.append(f"Missing key: {key}")
        return self

    def json_value(self, key, expected):
        actual = self.response.json().get(key)
        if actual != expected:
            self.errors.append(f"{key}: expected {expected}, got {actual}")
        return self

    def response_time_under(self, seconds):
        elapsed = self.response.elapsed.total_seconds()
        if elapsed > seconds:
            self.errors.append(f"Response time {elapsed:.2f}s > {seconds}s")
        return self

    def validate(self):
        if self.errors:
            raise AssertionError("\n".join(self.errors))
        return True

---

### CP55. Parallel test data generator

**Answer / Details:**

python
import random
import string
from dataclasses import dataclass, field
from typing import List

@dataclass
class TestUser:
    name: str
    email: str
    age: int
    active: bool = True

def random_string(length=8):
    return ''.join(random.choices(string.ascii_lowercase, k=length))

def generate_users(count=100) -> List[TestUser]:
    return [
        TestUser(
            name=f"User_{random_string(6)}",
            email=f"{random_string(8)}@test.com",
            age=random.randint(18, 65),
            active=random.choice([True, False])
        )
        for _ in range(count)
    ]

---

### CP56. Compare two JSON responses (deep diff)

**Answer / Details:**

`python
def json_diff(expected, actual, path=""):
    diffs = []
    if type(expected) != type(actual):
        diffs.append(f"{path}: type mismatch {type(expected).__name__} vs {type(actual).__name__}")
        return diffs

    if isinstance(expected, dict):
        for key in set(list(expected.keys()) + list(actual.keys())):
            new_path = f"{path}.{key}" if path else key
            if key not in expected:
                diffs.append(f"{new_path}: unexpected key")
            elif key not in actual:
                diffs.append(f"{new_path}: missing key")
            else:
                diffs.extend(json_diff(expected[key], actual[key], new_path))

    elif isinstance(expected, list):
        if len(expected) != len(actual):
            diffs.append(f"{path}: length {len(expected)} vs {len(actual)}")
        for i, (e, a) in enumerate(zip(expected, actual)):
            diffs.extend(json_diff(e, a, f"{path}[{i}]"))

    elif expected != actual:
        diffs.append(f"{path}: {expected!r} vs {actual!r}")

    return diffs

---

### CP57. Wait utility with polling

**Answer / Details:**

`python
import time

def wait_until(condition, timeout=30, poll=0.5, message="Condition not met"):
    end_time = time.time() + timeout
    while time.time() < end_time:
        try:
            result = condition()
            if result:
                return result
        except Exception:
            pass
        time.sleep(poll)
    raise TimeoutError(f"{message} after {timeout}s")

---

### CP58. Convert Excel to test data

**Answer / Details:**

`python
def read_excel_test_data(file_path, sheet_name=0):
    import openpyxl

    wb = openpyxl.load_workbook(file_path)
    ws = wb[sheet_name] if isinstance(sheet_name, str) else wb.worksheets[sheet_name]

    headers = [cell.value for cell in ws[1]]
    data = []
    for row in ws.iter_rows(min_row=2, values_only=True):
        data.append(dict(zip(headers, row)))
    return data

---

### CP59. FizzBuzz

**Answer / Details:**

python
def fizzbuzz(n):
    for i in range(1, n+1):
        if i % 15 == 0: print("FizzBuzz")
        elif i % 3 == 0: print("Fizz")
        elif i % 5 == 0: print("Buzz")
        else: print(i)

---

### CP60. Check prime number

**Answer / Details:**

python
def is_prime(n):
    if n < 2: return False
    if n < 4: return True
    if n % 2 == 0 or n % 3 == 0: return False
    i = 5
    while i * i <= n:
        if n % i == 0 or n % (i+2) == 0:
            return False
        i += 6
    return True

---

### CP61. GCD and LCM

**Answer / Details:**

`python
import math

def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

---

### CP62. Roman to Integer

**Answer / Details:**

python
def roman_to_int(s):
    values = {'I': 1, 'V': 5, 'X': 10, 'L': 50, 'C': 100, 'D': 500, 'M': 1000}
    result = 0
    for i in range(len(s)):
        if i + 1 < len(s) and values[s[i]] < values[s[i+1]]:
            result -= values[s[i]]
        else:
            result += values[s[i]]
    return result

print(roman_to_int("MCMXCIV"))  # 1994

---

### CP63. Find Armstrong numbers

**Answer / Details:**

`python
def is_armstrong(n):
    digits = str(n)
    power = len(digits)
    return n == sum(int(d) ** power for d in digits)

---

### CP64. Matrix multiplication

**Answer / Details:**

python
def matrix_multiply(A, B):
    rows_a, cols_a = len(A), len(A[0])
    rows_b, cols_b = len(B), len(B[0])
    assert cols_a == rows_b

    result = [[0] * cols_b for _ in range(rows_a)]
    for i in range(rows_a):
        for j in range(cols_b):
            for k in range(cols_a):
                result[i][j] += A[i][k] * B[k][j]
    return result

---

### CP65. Implement LRU Cache

**Answer / Details:**

python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity):
        self.cache = OrderedDict()
        self.capacity = capacity

    def get(self, key):
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)

cache = LRUCache(2)
cache.put(1, "a")
cache.put(2, "b")
print(cache.get(1))  # "a"
cache.put(3, "c")    # evicts key 2
print(cache.get(2))  # -1

---

### CP66. Producer-Consumer pattern

**Answer / Details:**

python
import threading
import queue
import time

def producer(q, items):
    for item in items:
        print(f"Producing: {item}")
        q.put(item)
        time.sleep(0.5)
    q.put(None)  # sentinel

def consumer(q):
    while True:
        item = q.get()
        if item is None:
            break
        print(f"Consuming: {item}")
        q.task_done()

q = queue.Queue(maxsize=5)
t1 = threading.Thread(target=producer, args=(q, range(10)))
t2 = threading.Thread(target=consumer, args=(q,))
t1.start(); t2.start()
t1.join(); t2.join()

---

## 06_LinkedIn_Profile_Review.md

### Q1. Explain your Selenium framework architecture.

**Answer / Details:**

Expected Answer (based on your profile):

"I designed a hybrid framework combining Page Object Model with Data-Driven approach:


framework/
├── src/main/java/
│   ├── pages/              # Page Objects (POM)
│   │   ├── BasePage.java
│   │   ├── LoginPage.java
│   │   └── DashboardPage.java
│   ├── utils/
│   │   ├── DriverFactory.java    # Browser factory (Singleton)
│   │   ├── ConfigReader.java     # Property file reader
│   │   ├── ExcelUtils.java       # Data-driven from Excel
│   │   ├── WaitUtils.java        # Custom waits
│   │   └── ScreenshotUtils.java
│   └── constants/
│       └── Constants.java
├── src/test/java/
│   ├── tests/
│   │   ├── BaseTest.java         # Setup/teardown
│   │   ├── LoginTest.java
│   │   └── SearchTest.java
│   └── listeners/
│       └── TestListener.java     # ITestListener
├── testdata/
│   └── testdata.xlsx
├── config/
│   └── config.properties
├── pom.xml                       # Maven dependencies
├── testng.xml                    # Suite configuration
└── Jenkinsfile                   # CI/CD pipeline


Key design decisions:
- Singleton for WebDriver management
- Factory Pattern for cross-browser support
- Page Object Model for maintainability
- TestNG for test execution and reporting
- Maven for dependency management
- Jenkins pipeline triggers on every Bitbucket PR"

---

### Q2. How do you handle dynamic elements in Selenium?

**Answer / Details:**

Answer:
java
// 1. Dynamic XPath with contains()
driver.findElement(By.xpath("//div[contains(@id, 'product_')]"));

// 2. CSS with partial attribute
driver.findElement(By.cssSelector("div[id^='product_']"));  // starts with
driver.findElement(By.cssSelector("div[id$='_item']"));     // ends with
driver.findElement(By.cssSelector("div[id*='product']"));   // contains

// 3. Explicit Wait for dynamic loading
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement el = wait.until(ExpectedConditions.visibilityOfElementLocated(
    By.xpath("//div[@class='dynamic-content']")
));

// 4. Fluent Wait with polling
Wait<WebDriver> fluentWait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class);

// 5. JavaScript for hidden elements
JavascriptExecutor js = (JavascriptExecutor) driver;
js.executeScript("arguments[0].click();", element);

---

### Q3. Explain the difference between Implicit, Explicit, and Fluent Wait.

**Answer / Details:**

Answer:
| Feature | Implicit Wait | Explicit Wait | Fluent Wait |
|---------|--------------|---------------|-------------|
| Scope | Global (all elements) | Specific element | Specific element |
| Condition | Only presence | Any ExpectedCondition | Any custom condition |
| Polling | Default 500ms | Default 500ms | Configurable |
| Exception handling | No | No | Can ignore exceptions |
| Best practice | Avoid mixing | Preferred | Complex scenarios |

java
// Implicit (NOT recommended with Explicit)
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));

// Explicit (PREFERRED)
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
wait.until(ExpectedConditions.elementToBeClickable(By.id("submit")));

// Fluent
Wait<WebDriver> wait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofSeconds(2))
    .ignoring(NoSuchElementException.class)
    .ignoring(StaleElementReferenceException.class);

---

### Q4. How do you handle StaleElementReferenceException?

**Answer / Details:**

Answer:
java
// Cause: DOM has been refreshed/changed after element was found

// Solution 1: Re-find the element
public void clickWithRetry(By locator, int maxRetries) {
    for (int i = 0; i < maxRetries; i++) {
        try {
            driver.findElement(locator).click();
            return;
        } catch (StaleElementReferenceException e) {
            // Element went stale, re-find
        }
    }
    throw new RuntimeException("Element still stale after " + maxRetries + " retries");
}

// Solution 2: Use Explicit Wait
wait.until(ExpectedConditions.refreshed(
    ExpectedConditions.elementToBeClickable(locator)
));

// Solution 3: Use Page Factory with @CacheLookup wisely
// DON'T use @CacheLookup on dynamic elements

---

### Q5. How do you handle multiple windows/tabs?

**Answer / Details:**

Answer:
java
// Store original window
String originalWindow = driver.getWindowHandle();

// Click link that opens new window
driver.findElement(By.id("newWindowLink")).click();

// Wait for new window
wait.until(ExpectedConditions.numberOfWindowsToBe(2));

// Switch to new window
for (String handle : driver.getWindowHandles()) {
    if (!handle.equals(originalWindow)) {
        driver.switchTo().window(handle);
        break;
    }
}

// Perform actions on new window
System.out.println(driver.getTitle());

// Close and switch back
driver.close();
driver.switchTo().window(originalWindow);

---

### Q6. How do you handle frames/iframes?

**Answer / Details:**

Answer:
java
// Switch by name/id
driver.switchTo().frame("frameName");

// Switch by index
driver.switchTo().frame(0);

// Switch by WebElement
WebElement frameEl = driver.findElement(By.cssSelector("iframe.content"));
driver.switchTo().frame(frameEl);

// Switch back to main document
driver.switchTo().defaultContent();

// Switch to parent frame (nested frames)
driver.switchTo().parentFrame();

// Nested frames
driver.switchTo().frame("outerFrame");
driver.switchTo().frame("innerFrame");
// ... interact with inner frame elements
driver.switchTo().defaultContent();  // back to main

---

### Q7. How do you take screenshots on test failure?

**Answer / Details:**

Answer:
java
// Using TestNG Listener
public class TestListener implements ITestListener {
    @Override
    public void onTestFailure(ITestResult result) {
        WebDriver driver = ((BaseTest) result.getInstance()).getDriver();
        TakesScreenshot ts = (TakesScreenshot) driver;
        File src = ts.getScreenshotAs(OutputType.FILE);
        String path = "screenshots/" + result.getName() + "_" 
                      + System.currentTimeMillis() + ".png";
        try {
            FileUtils.copyFile(src, new File(path));
        } catch (IOException e) {
            e.printStackTrace();
        }
        
        // Attach to Allure report
        Allure.addAttachment("Failure Screenshot", 
            new ByteArrayInputStream(ts.getScreenshotAs(OutputType.BYTES)));
    }
}

---

### Q8. How do you handle file upload and download?

**Answer / Details:**

Answer:
java
// Upload — using sendKeys (no OS dialog)
WebElement upload = driver.findElement(By.id("fileInput"));
upload.sendKeys("/path/to/file.pdf");

// Upload — using Robot class (OS dialog)
Robot robot = new Robot();
StringSelection selection = new StringSelection("/path/to/file.pdf");
Toolkit.getDefaultToolkit().getSystemClipboard().setContents(selection, null);
robot.keyPress(KeyEvent.VK_CONTROL);
robot.keyPress(KeyEvent.VK_V);
robot.keyRelease(KeyEvent.VK_V);
robot.keyRelease(KeyEvent.VK_CONTROL);
robot.keyPress(KeyEvent.VK_ENTER);
robot.keyRelease(KeyEvent.VK_ENTER);

// Download — set Chrome preferences
HashMap<String, Object> prefs = new HashMap<>();
prefs.put("download.default_directory", "/path/to/downloads");
prefs.put("download.prompt_for_download", false);
ChromeOptions options = new ChromeOptions();
options.setExperimentalOption("prefs", prefs);

// Verify download
File downloadedFile = new File("/path/to/downloads/file.pdf");
wait.until(d -> downloadedFile.exists());

---

### Q9. Why Playwright over Selenium? When would you use which?

**Answer / Details:**

Answer:
| Feature | Selenium | Playwright |
|---------|----------|------------|
| Language support | Java, Python, C#, JS, Ruby | JS/TS, Python, Java, .NET |
| Auto-wait | No (manual waits) | Yes (built-in) |
| Speed | Slower (WebDriver protocol) | Faster (CDP/BiDi) |
| Browser install | Manual + driver management | playwright install |
| Network mocking | Not built-in | Built-in |
| Parallel | TestNG/pytest-xdist | Built-in |
| Traces | No | Built-in trace viewer |
| iframes | Manual switching | Auto-resolved |
| Multiple tabs | Complex | Native support |
| Community | Very large (15+ years) | Growing fast |
| Mobile | Appium (separate) | Mobile emulation built-in |

When Selenium: Legacy projects, Java-heavy teams, mobile native (Appium), large existing framework
When Playwright: New projects, modern web apps, need speed, need network mocking, need trace debugging

---

### Q10. What is Playwright MCP? Explain the architecture.

**Answer / Details:**

Answer:
"MCP (Model Context Protocol) is a protocol that allows AI models to interact with external tools. Playwright MCP exposes Playwright's browser automation capabilities as an MCP server, enabling AI assistants (like Windsurf, Copilot) to:

1. Navigate to pages
2. Click elements
3. Fill forms
4. Take screenshots
5. Assert page state
6. Extract data

Architecture:

AI Model (Claude/Copilot)
    ↓ MCP Protocol (JSON-RPC)
Playwright MCP Server
    ↓ CDP (Chrome DevTools Protocol)
Browser (Chromium/Firefox/WebKit)
    ↓
Web Application


Use case in our project: We used Playwright MCP to let AI assistants automatically generate and execute test scripts by interacting with the browser in real-time. The AI could observe the UI, identify elements, and create test steps without manual scripting."

---

### Q11. Write a Playwright test in Python.

**Answer / Details:**

Answer:
`python
import pytest
from playwright.sync_api import Page, expect

class TestLogin:
    def test_valid_login(self, page: Page):
        page.goto("https://example.com/login")
        page.fill("#username", "admin")
        page.fill("#password", "admin123")
        page.click("button[type='submit']")
        
        Auto-wait built-in
        expect(page).to_have_url("**/dashboard")
        expect(page.locator("h1")).to_have_text("Welcome")

    def test_invalid_login(self, page: Page):
        page.goto("https://example.com/login")
        page.fill("#username", "admin")
        page.fill("#password", "wrong")
        page.click("button[type='submit']")
        
        expect(page.locator(".error")).to_be_visible()
        expect(page.locator(".error")).to_contain_text("Invalid credentials")

    def test_api_mocking(self, page: Page):
        Mock API response
        page.route("**/api/users", lambda route: route.fulfill(
            status=200,
            content_type="application/json",
            body='[{"id": 1, "name": "Mocked User"}]'
        ))
        page.goto("https://example.com/users")
        expect(page.locator(".user-name")).to_have_text("Mocked User")

    def test_network_interception(self, page: Page):
        responses = []
        page.on("response", lambda resp: responses.append(resp))
        page.goto("https://example.com")
        api_calls = [r for r in responses if "/api/" in r.url]
        assert all(r.status == 200 for r in api_calls)

---

### Q12. How does Playwright handle auto-waiting?

**Answer / Details:**

Answer:
Playwright auto-waits for elements to be:
1. Attached to DOM
2. Visible
3. Stable (not animating)
4. Enabled (not disabled)
5. Receives events (not obscured)

`python

---

### Q13. Explain your API testing framework using Rest Assured.

**Answer / Details:**

Answer:
java
// Base setup
public class BaseAPI {
    protected RequestSpecification requestSpec;
    
    @BeforeClass
    public void setup() {
        requestSpec = new RequestSpecBuilder()
            .setBaseUri("https://api.example.com")
            .setContentType(ContentType.JSON)
            .addHeader("Authorization", "Bearer " + getToken())
            .addFilter(new AllureRestAssured())  // Allure reporting
            .log(LogDetail.ALL)
            .build();
    }
    
    protected String getToken() {
        return given()
            .contentType(ContentType.JSON)
            .body("{\"username\":\"admin\",\"password\":\"admin123\"}")
        .when()
            .post("/auth/login")
        .then()
            .statusCode(200)
            .extract().path("token");
    }
}

// Test class
public class UserAPITest extends BaseAPI {
    
    @Test
    public void testGetUsers() {
        given()
            .spec(requestSpec)
        .when()
            .get("/users")
        .then()
            .statusCode(200)
            .body("size()", greaterThan(0))
            .body("[0].email", notNullValue())
            .time(lessThan(2000L));  // response time < 2s
    }
    
    @Test
    public void testCreateUser() {
        String body = """
            {
                "name": "Vikrant",
                "email": "vikrant@test.com",
                "role": "SDET"
            }
            """;
        
        int userId = given()
            .spec(requestSpec)
            .body(body)
        .when()
            .post("/users")
        .then()
            .statusCode(201)
            .body("name", equalTo("Vikrant"))
            .extract().path("id");
        
        // Verify created user
        given()
            .spec(requestSpec)
        .when()
            .get("/users/" + userId)
        .then()
            .statusCode(200)
            .body("name", equalTo("Vikrant"));
    }
    
    @Test
    public void testJsonSchemaValidation() {
        given()
            .spec(requestSpec)
        .when()
            .get("/users/1")
        .then()
            .statusCode(200)
            .body(matchesJsonSchemaInClasspath("schemas/user-schema.json"));
    }
}

---

### Q14. How do you validate JSON response in Rest Assured?

**Answer / Details:**

Answer:
java
Response response = given().spec(requestSpec).get("/users/1");

// 1. JsonPath extraction
String name = response.jsonPath().getString("name");
List<String> emails = response.jsonPath().getList("users.email");
int count = response.jsonPath().getInt("total");

// 2. Hamcrest matchers
given().spec(requestSpec).get("/users")
.then()
    .body("users.name", hasItems("Vikrant", "Admin"))
    .body("users.size()", equalTo(10))
    .body("users[0].age", greaterThan(18))
    .body("users.findAll { it.active == true }.size()", greaterThan(5));

// 3. Groovy GPath
.body("users.find { it.email == 'vikrant@test.com' }.name", equalTo("Vikrant"))
.body("users.collect { it.name }", hasItem("Vikrant"))
.body("users.sum { it.age }", greaterThan(100));

// 4. POJO deserialization
User user = response.as(User.class);  // Jackson/Gson
assertEquals("Vikrant", user.getName());

---

### Q15. How do you handle authentication in API testing?

**Answer / Details:**

Answer:
java
// 1. Basic Auth
given().auth().basic("user", "password").get("/api/data");

// 2. Bearer Token
given().header("Authorization", "Bearer " + token).get("/api/data");

// 3. OAuth 2.0
given().auth().oauth2(accessToken).get("/api/data");

// 4. API Key
given().header("X-API-Key", apiKey).get("/api/data");
given().queryParam("api_key", apiKey).get("/api/data");

// 5. Session-based (cookies)
SessionFilter session = new SessionFilter();
given().filter(session)
    .body(loginPayload)
    .post("/login");
// Subsequent requests auto-send cookies
given().filter(session).get("/protected");

---

### Q16. How do you test negative scenarios in API?

**Answer / Details:**

Answer:
java
// 400 Bad Request — invalid payload
@Test
public void testCreateUserWithMissingFields() {
    given().spec(requestSpec)
        .body("{}")
    .when()
        .post("/users")
    .then()
        .statusCode(400)
        .body("error", containsString("name is required"));
}

// 401 Unauthorized
@Test
public void testUnauthorizedAccess() {
    given()  // no auth header
    .when()
        .get("/users")
    .then()
        .statusCode(401);
}

// 404 Not Found
@Test
public void testGetNonExistentUser() {
    given().spec(requestSpec)
    .when()
        .get("/users/99999")
    .then()
        .statusCode(404);
}

// 409 Conflict — duplicate
@Test
public void testDuplicateEmail() {
    String body = "{\"name\":\"Test\",\"email\":\"existing@test.com\"}";
    given().spec(requestSpec).body(body).post("/users");
    given().spec(requestSpec).body(body)
    .when()
        .post("/users")
    .then()
        .statusCode(409)
        .body("error", containsString("already exists"));
}

// Boundary testing
@Test
public void testNameMaxLength() {
    String longName = "A".repeat(256);
    given().spec(requestSpec)
        .body("{\"name\":\"" + longName + "\",\"email\":\"t@t.com\"}")
    .when()
        .post("/users")
    .then()
        .statusCode(400);
}

---

### Q17. How have you used AI in test automation? Give specific examples.

**Answer / Details:**

Answer:
"I used AI tools in three key areas:

1. Windsurf (AI IDE) — Test Design & Code Generation:
- Used AI to generate Page Objects from URL — AI analyzes the page and creates locators
- Generated test data sets using AI prompts
- Refactored legacy Selenium scripts to Playwright using AI assistance
- AI suggested optimal XPath/CSS selectors

2. GitHub Copilot — Test Script Acceleration:
- Copilot auto-completes test methods based on method names and comments
- Generated API test scenarios from OpenAPI/Swagger specs
- Created data-driven test parameters from business requirements
- Reduced boilerplate code writing time by ~40%

3. Mabl — Self-Healing & Intelligent Testing:
- Mabl's auto-healing feature detects when locators break and self-corrects
- AI identifies visual regressions automatically
- Smart test recommendations based on code changes
- Flaky test detection and auto-remediation

Impact:
- Reduced test creation time by 40%
- Reduced flaky test failures by 60%
- Reduced locator maintenance effort by 50%"

---

### Q18. What is self-healing in test automation?

**Answer / Details:**

Answer:
"Self-healing is an AI capability where the automation framework automatically fixes broken locators at runtime without human intervention.

How it works:
1. Framework stores multiple locator strategies for each element (ID, XPath, CSS, text, attributes)
2. When primary locator fails, AI tries alternative locators
3. Uses ML models to identify the most likely matching element based on visual/structural similarity
4. Updates the locator repository automatically
5. Logs the change for human review

Implementation approaches:
- Mabl: Built-in self-healing
- Custom: Store backup locators + fuzzy matching

`python

---

### Q19. How do you reduce flaky tests?

**Answer / Details:**

Answer:
"Flaky tests are tests that pass and fail intermittently. My approach:

Root Causes & Fixes:
| Cause | Fix |
|-------|-----|
| Timing issues | Replace sleep() with explicit waits |
| Dynamic content | Use stable locators (data-testid, aria-label) |
| Test data dependency | Isolate test data per test, use API for setup |
| Environment instability | Retry mechanism + Docker containers |
| Shared state | Reset state in setUp/tearDown |
| Async operations | Wait for network idle / specific API responses |

AI-driven approach (Mabl):
- Automatic flaky test detection via ML
- Auto-retry with exponential backoff
- AI-recommended stable locator alternatives
- Visual diff instead of brittle text assertions

Metrics I track:
- Flaky test rate (target: <2%)
- Test stability score per sprint
- Mean time to fix flaky test"

---

### Q20. How did you set up Jenkins CI/CD for test automation?

**Answer / Details:**

Answer:
groovy
// Jenkinsfile
pipeline {
    agent any
    
    parameters {
        choice(name: 'BROWSER', choices: ['chrome', 'firefox'], description: 'Browser')
        choice(name: 'ENV', choices: ['staging', 'prod'], description: 'Environment')
        string(name: 'TAGS', defaultValue: 'smoke', description: 'Test tags')
    }
    
    triggers {
        cron('H 6 * * 1-5')  // Daily at 6 AM on weekdays
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', 
                    url: 'https://bitbucket.org/team/automation-framework.git',
                    credentialsId: 'bitbucket-creds'
            }
        }
        
        stage('Setup') {
            steps {
                sh 'pip install -r requirements.txt'
                // or: sh 'mvn clean compile'
            }
        }
        
        stage('Run Tests') {
            steps {
                sh """
                    pytest tests/ \
                        -m ${params.TAGS} \
                        --browser=${params.BROWSER} \
                        --env=${params.ENV} \
                        -n 4 \
                        --alluredir=allure-results \
                        --html=reports/report.html
                """
            }
        }
        
        stage('Reports') {
            steps {
                allure includeProperties: false,
                       results: [[path: 'allure-results']]
                publishHTML([
                    reportDir: 'reports',
                    reportFiles: 'report.html',
                    reportName: 'Test Report'
                ])
            }
        }
    }
    
    post {
        failure {
            emailext(
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Check: ${env.BUILD_URL}",
                to: 'team@company.com'
            )
        }
        always {
            cleanWs()
        }
    }
}

---

### Q21. How do you trigger tests on Bitbucket PR?

**Answer / Details:**

Answer:
"In our project:
1. Developer pushes code to Bitbucket feature branch
2. Creates Pull Request
3. Bitbucket webhook triggers Jenkins pipeline
4. Jenkins runs smoke tests automatically
5. Test results posted back as PR comment
6. PR cannot merge if tests fail (branch protection)

Bitbucket webhook config:
- URL: https://jenkins.company.com/bitbucket-scmsource-hook/notify
- Events: PR Created, PR Updated

Jenkins config:
- Multibranch Pipeline with Bitbucket source
- Jenkinsfile in repository root"

---

### Q22. Explain your role in Agile ceremonies.

**Answer / Details:**

Answer:
| Ceremony | My Role |
|----------|---------|
| Sprint Planning | Estimate test effort (story points), identify automation candidates, raise test dependencies |
| Daily Standup | Report testing progress, blockers, automation status |
| Backlog Grooming | Review stories for testability, add acceptance criteria, identify edge cases |
| Sprint Review | Demo automated test runs, show coverage metrics |
| Retrospective | Suggest process improvements, report flaky test trends |

"I use JIRA for:
- Linking test cases to user stories
- Tracking defects with severity/priority
- Managing test execution cycles
- Sprint burndown tracking
- Automation coverage dashboard (via Zephyr/Xray)"

---

### Q23. How do you estimate testing effort?

**Answer / Details:**

Answer:
"I use story points relative estimation:

| Complexity | Points | Example |
|-----------|--------|---------|
| Trivial | 1 | Static page text validation |
| Simple | 2 | Single form with basic validations |
| Medium | 3 | Multi-step workflow with API integration |
| Complex | 5 | Payment flow with third-party integration |
| Very Complex | 8 | End-to-end with multiple systems + edge cases |
| Epic-level | 13+ | Break it down further |

Factors I consider:
- Number of test scenarios
- API vs UI complexity
- Test data setup effort
- Environment dependencies
- Automation feasibility"

---

### Q24. E-commerce testing (Office Depot) — What key areas did you test?

**Answer / Details:**

Answer:
"Key testing areas for E-commerce:
- Product Search & Filters — autocomplete, category filters, sorting
- Product Detail Page — images, pricing, availability, reviews
- Shopping Cart — add/remove, quantity, coupon codes, price calculation
- Checkout Flow — address, shipping, payment, order confirmation
- Payment Gateway — credit card, PayPal, gift cards, error handling
- User Account — registration, login, order history, address book
- Inventory Management — stock updates, out-of-stock handling
- Performance — page load time, concurrent users during sales
- Cross-browser/device — desktop, mobile, tablet"

---

### Q25. Health Insurance testing (Aflac/Personify Health) — What's unique?

**Answer / Details:**

Answer:
"Insurance domain specifics:
- HIPAA compliance — PHI (Protected Health Information) data handling
- Claims processing — submission, adjudication, appeals, EOB
- Enrollment flows — plan selection, eligibility, dependent management
- Premium calculation — age, location, plan type, deductibles
- Data validation — SSN, DOB, policy numbers, medical codes (ICD-10)
- Integration testing — with third-party providers, clearinghouses
- Regulatory compliance — state-specific rules, ACA requirements
- Security testing — authentication, authorization, data encryption
- Accessibility — WCAG 2.1 compliance (legal requirement)"

---

### Q26. Biometrics testing (IDEMIA) — What challenges?

**Answer / Details:**

Answer:
"Biometric system testing challenges:
- Accuracy testing — False Accept Rate (FAR), False Reject Rate (FRR)
- Enrollment testing — fingerprint, iris, face capture quality
- Matching algorithms — 1:1 verification, 1:N identification
- Edge cases — wet/dry fingers, glasses, lighting conditions
- Performance — matching speed with millions of records
- Hardware integration — scanner/camera compatibility
- Security — template encryption, liveness detection (anti-spoofing)
- Compliance — NIST standards, GDPR for biometric data"

---

### Q27. Tell me about a time you improved test efficiency.

**Answer / Details:**

Answer (STAR format):
"Situation: At Office Depot, regression testing took 3 days manually with 800+ test cases.

Task: Reduce regression cycle time while maintaining coverage.

Action:
1. Analyzed test cases — identified 500 automatable
2. Built Selenium framework with POM pattern
3. Implemented data-driven testing for search/filter scenarios
4. Set up Jenkins pipeline for nightly regression runs
5. Added parallel execution (4 threads)

Result: Reduced regression from 3 days to 4 hours (89% reduction). Freed up 2 manual testers for exploratory testing. Caught 15 critical defects in first month that were previously missed."

---

### Q28. Tell me about a critical defect you found.

**Answer / Details:**

Answer:
"Situation: At Aflac, during payment processing testing.

Task: Validate payment gateway integration for premium payments.

Action: While running API tests, I noticed that the payment API was returning 200 OK even when the payment processor returned a decline. The backend was silently swallowing the error and marking the transaction as successful.

Result: Reported as P1/Critical. If released, customers would see 'Payment Successful' but money wouldn't be deducted — creating reconciliation nightmares. Fixed before release, saving potential $500K+ in financial discrepancies."

---

### Q29. How do you mentor junior team members?

**Answer / Details:**

Answer:
"My mentoring approach:
1. Pair programming sessions — work together on framework code
2. Code reviews — provide constructive feedback on PRs
3. KT sessions — weekly automation best practices sessions
4. Assign progressive tasks — start simple, increase complexity
5. Documentation — maintain wiki with framework guides and patterns
6. Defect triage together — teach how to analyze and debug
7. Encourage certifications — ISTQB, tool-specific certifications"

---

### Q30. How do you decide what to automate vs manual?

**Answer / Details:**

Answer:
"My automation candidate selection criteria:

Automate:
- Regression tests (run every sprint)
- Data-driven scenarios (100s of input combinations)
- Cross-browser/cross-device tests
- API tests (fast, reliable, high ROI)
- Smoke/sanity tests
- Performance benchmarks

Keep Manual:
- Exploratory testing
- Usability/UX testing
- One-time tests
- Tests requiring visual judgment
- Tests with constantly changing requirements
- Ad-hoc testing

ROI Formula:
ROI = (Manual_Time × Runs - Automation_Time) / Automation_Time × 100

If a test takes 30 min manually, runs 50 times/year, and takes 4 hours to automate:
ROI = (30×50 - 240) / 240 × 100 = 525% ROI"

---

### Q31. Java OOP concepts relevant to test frameworks?

**Answer / Details:**

Answer:
java
// 1. Encapsulation — Page Objects
public class LoginPage {
    private WebDriver driver;
    private By username = By.id("username");
    
    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }
    
    public void login(String user, String pwd) {
        driver.findElement(username).sendKeys(user);
    }
}

// 2. Inheritance — Base classes
public class BasePage {
    protected WebDriver driver;
    protected WebDriverWait wait;
    
    public BasePage(WebDriver driver) {
        this.driver = driver;
        this.wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    }
}
public class LoginPage extends BasePage { ... }

// 3. Polymorphism — Driver Factory
public interface Browser {
    WebDriver createDriver();
}
public class ChromeBrowser implements Browser {
    public WebDriver createDriver() { return new ChromeDriver(); }
}
public class FirefoxBrowser implements Browser {
    public WebDriver createDriver() { return new FirefoxDriver(); }
}

// 4. Abstraction
public abstract class BaseTest {
    protected abstract void setupTestData();
    protected abstract void cleanupTestData();
    
    @BeforeMethod
    public void setup() {
        setupTestData();
    }
}

---

### Q32. Collections used in test automation?

**Answer / Details:**

Answer:
java
// HashMap — test data, config
Map<String, String> config = new HashMap<>();
config.put("browser", "chrome");
config.put("env", "staging");

// ArrayList — dynamic test data
List<String> testUrls = new ArrayList<>(Arrays.asList(
    "/login", "/dashboard", "/profile"
));

// LinkedHashMap — ordered config
Map<String, Object> orderedData = new LinkedHashMap<>();

// HashSet — unique test data
Set<String> uniqueEmails = new HashSet<>();

// Properties — config files
Properties props = new Properties();
props.load(new FileInputStream("config.properties"));
String url = props.getProperty("base.url");

---

### Q33. Exception handling in test framework?

**Answer / Details:**

Answer:
java
// Custom exceptions
public class FrameworkException extends RuntimeException {
    public FrameworkException(String message) {
        super(message);
    }
    public FrameworkException(String message, Throwable cause) {
        super(message, cause);
    }
}

public class ElementNotFoundException extends FrameworkException {
    public ElementNotFoundException(String locator) {
        super("Element not found: " + locator);
    }
}

// Usage in framework
public WebElement findElement(By locator) {
    try {
        return wait.until(ExpectedConditions.presenceOfElementLocated(locator));
    } catch (TimeoutException e) {
        throw new ElementNotFoundException(locator.toString());
    }
}

// Soft assertions (TestNG)
@Test
public void testMultipleAssertions() {
    SoftAssert soft = new SoftAssert();
    soft.assertEquals(title, "Dashboard");
    soft.assertTrue(isLogoVisible);
    soft.assertEquals(userName, "Vikrant");
    soft.assertAll();  // reports all failures at once
}

---

### Q34. How do you structure a pytest-based framework?

**Answer / Details:**

Answer:
`python

---

### Q35. How do you do data-driven testing in pytest?

**Answer / Details:**

Answer:
`python
import pytest
import json

---

### 1. Inline parametrize

**Answer / Details:**

@pytest.mark.parametrize("username,password,expected", [
    ("admin", "admin123", 200),
    ("user", "wrong", 401),
    ("", "", 400),
    ("admin", "", 400),
    ("sql'injection", "test", 400),
])
def test_login_api(api_client, username, password, expected):
    resp = api_client.post("/login", json={"username": username, "password": password})
    assert resp.status_code == expected

---

### 2. From JSON file

**Answer / Details:**

def load_test_data(file_path):
    with open(file_path) as f:
        return json.load(f)

@pytest.mark.parametrize("data", load_test_data("testdata/login.json"))
def test_login_from_file(page, data):
    page.goto("/login")
    page.fill("#username", data["username"])
    page.fill("#password", data["password"])
    page.click("#submit")
    if data["expected"] == "success":
        assert "/dashboard" in page.url
    else:
        assert page.locator(".error").is_visible()

---

### 3. From CSV

**Answer / Details:**

import csv
def load_csv(path):
    with open(path) as f:
        return list(csv.DictReader(f))

@pytest.mark.parametrize("row", load_csv("testdata/users.csv"))
def test_user_creation(api_client, row):
    resp = api_client.post("/users", json=row)
    assert resp.status_code == int(row["expected_status"])
`

---

## 07_Review_Agile_SDLC_Framework.md

### Q1. What is Agile Methodology?

**Answer / Details:**

Interview Answer:

"Agile is a project management and software development methodology that helps teams deliver valuable products.

In Agile, software is developed in small parts called sprints. After every sprint, the team delivers a working product, takes feedback from customers, and continuously improves the product.

Agile focuses on flexibility, collaboration, customer feedback, and continuous delivery."

Example:
"For example, instead of developing a complete application in one year, Agile teams deliver small features every 2–4 weeks and improve them based on feedback."

Waterfall is a traditional model where each phase (Requirement → Design → Development → Testing → Deployment) is completed before moving to the next phase.The entire application is delivered after all phases are completed.

SDLC Phases (Software Development Life Cycle):
1. Requirement Gathering & Analysis
2. Planning
3. Design
4. Development (Coding)
5. Testing
6. Deployment
7. Maintenance

STLC Phases (Software Testing Life Cycle):
1. Requirement Analysis — understand what needs to be tested
2. Test Planning — write the test plan, estimate effort
3. Test Case Design & Development — write test cases and scripts
4. Test Environment Setup — prepare servers, test data, tools
5. Test Execution — run the tests
6. Test Cycle Closure — defect summary, lessons learned

---

### Q2. Types of Agile Methodology?

**Answer / Details:**

Interview Answer:

"Different types of Agile methodologies are used depending on project requirements and team size. The most popular Agile frameworks are Scrum, Kanban, SAFe, and Extreme Programming (XP)."

Scrum:

 Scrum is the most widely used Agile framework for managing complex software projects.
 In Scrum, work is divided into fixed time periods called sprints, usually 2 weeks.

The main roles in Scrum are:

Product Owner
Scrum Master
Development Team

The main Scrum ceremonies are:

Sprint Planning
Daily Standup
Sprint Review
Sprint Retrospective"

Kanban:

Kanban is an Agile workflow management method that focuses on continuous delivery and improving workflow.
Unlike Scrum, Kanban does not use fixed-length sprints. It uses a visual board to track tasks and maintain a smooth flow of work."

---

### Q3. What is Daily Stand-Up Meeting?

**Answer / Details:**

Simple Answer:
A 15-minute meeting held every morning where each team member answers 3 questions: what I did yesterday, what I'll do today, and any blockers. It keeps the whole team in sync.

As a Senior SDET, what I typically report:
- How many test cases I wrote or automated yesterday
- Which test run results I am investigating
- Any environment issues, test data problems, or API failures blocking testing
- Defect trends from the latest regression run

---

### Q4. Design patterns?

**Answer / Details:**

Design patterns are a set of reusable solutions to common problems that arise during the design and development of software
in test automation, popular patterns include Page Object Model (POM), Factory Pattern, and Singleton Pattern to improve code maintainability, reusability, and scalability.

---

### Q5. Sprint Planning vs Sprint Review vs Sprint Retrospective?

**Answer / Details:**

Simple Answer:
- Sprint Planning = At the START Sprint , decide what to build this sprint
  Attendees: Product Owner, Scrum Master, Dev Team
  As SDET: I estimate test effort for each story, identify automation candidates, raise any missing acceptance criteria

- Sprint Review = At the END Sprint, show what was built
  Team demos completed work to stakeholders and the Product Owner
  As SDET: I show automation test results, coverage dashboards, and defect trends

- Sprint Retrospective = After the review , discuss how to improve as a team
  Three questions: What went well? What didn't go well? What can we improve?
  Output: Action items to make the next sprint better
  As SDET: I raise issues like flaky tests, missing test data, late requirement changes

---

### Q6. What are User Stories?

**Answer / Details:**

Simple Answer:

1- A user story is a simple description of a feature from the user's perspective.
2- It usually follows the format: "As a user, I want [feature] so that [benefit].
3- It helps the development and testing teams understand the requirement and ensures the feature delivers value to the user.

---

### Q7. Story Points?

**Answer / Details:**

Simple Answer:
1-Story points are used to estimate the effort required to complete a task. They are not based on hours but on how difficult and complex the task is compared to other tasks.
2-Teams usually use the Fibonacci sequence (1, 2, 3, 5, 8, 13, 21) to estimate story points.

⚡ Key Points:
- As SDET, you estimate TEST effort separately from dev effort
- Planning Poker = team votes together to agree on points

---

### Q8. Verification vs Validation?

**Answer / Details:**

Simple Answer:
- Verification = checking the work WHILE building ,"Are we following the process correctly?"
- Validation = checking the final product, "Does it actually work for the user?"

I do both verification and validation in my work. 
Verification  happens when I review requirements and test cases before execution — I'm checking that we have the right coverage and the right approach. 
Validation  happens when I actually run the tests and verify the software does what the user needs.

---

### Q9. Priority vs Severity?

**Answer / Details:**

Simple Answer:
- Severity = how badly the bug impacts the system (set by the QA/tester)
- Priority = how urgently it needs to be fixed (set by the business/PM)
- They are NOT the same thing — a serious bug can sometimes be low priority, and a minor bug can be high priority.

The 4 Important Combinations — With Real Examples:

| Combination | Real-World Example |
|-------------|-------------------|
| High Severity + High Priority | Payment gateway fails — users cannot complete purchases. Fix immediately. |
| High Severity + Low Priority | App crashes on Internet Explorer 6 — nobody uses IE6 anymore. Fix eventually. |
| Low Severity + High Priority | Company logo is missing on the homepage — doesn't break anything but looks bad to all users. Fix today. |
| Low Severity + Low Priority | Typo in the footer on the "About Us" page. Fix whenever convenient. |

---

### Q10. Bug Life Cycle?

**Answer / Details:**

Simple Answer:
Bug Life Cycle is the journey of a bug from the time it is found until it is closed.
The common stages are: New → Assigned → Open → Fixed → Retest → Verified → Closed.
If the issue still exists after the fix, the bug is reopened and the cycle continues.

I manage the full bug life cycle in JIRA. When I find a bug, I log it with detailed steps to reproduce, expected vs actual result, screenshots, and a severity label. After the developer fixes it, they move it to 'Fixed' and I retest it.

Error: A developer accidentally writes the wrong formula.(Human mistake.)
Fault/Defect: The incorrect formula exists in the code.
Bug: The tester discovers and reports this defect as a bug.
Failure: Users receive Incorrect behaviour observed when using the application.

---

### Q11. What is a Test Plan?

**Answer / Details:**

Simple Answer:
A Test Plan is a document that defines the entire testing strategy for a project — what will be tested, how, by whom, and when. It is the roadmap for the QA team.
A Test Plan is a formal document that covers the complete testing strategy. It is written by the QA Lead or Senior SDET at the beginning of the project

 Q12. What is the difference between a test scenario and a test case.
 A test scenario is a high-level description of what needs to be tested, 
 And a test case is a detailed document that describes the steps, test data, expected results, and preconditions to verify a specific requirement.

Smoke Testing: Checks whether the build is stable for testing.(quick, high-level test performed on a new build to verify that the critical functionalities are working and the build is stable)
Sanity Testing: Verifies a specific bug fix or small change.

Regression Testing: Ensures existing functionality is unaffected by recent changes.(like - recent code changes, bug fixes, or new features have not affected the existing functionality of the application.)
Exploratory Testing: Tests the application without predefined test cases to find hidden defects.

Black Box Testing checks whether the application works correctly based on requirements without looking at the code.
White Box Testing checks the internal code structure, logic, and paths to ensure the code works as expected.

---

### Q13. how do you prioritise test case?

**Answer / Details:**

I prioritize test cases based on business impact, risk, and critical functionality. My goal is to ensure that the most important features are tested first, especially when time is limited.

---

### Q14. What is difference between functional and non functional testing

**Answer / Details:**

Software testing is classified into Functional Testing and Non-Functional Testing.

Functional testing verifies what the application does according to the business requirements.
And Non-Functional testing verifies how well the application performs in terms of performance, security, usability.

---

### Q15. Entry Criteria vs Exit Criteria?

**Answer / Details:**

Simple Answer:
- Entry Criteria = the checklist of things that must be ready BEFORE testing starts
- Exit Criteria = the checklist of things that must be achieved BEFORE testing is signed off

⚡ Key Points:
- Entry Criteria = gates before testing starts (incomplete = don't start testing)
- Exit Criteria = gates before you say "ready to release"

---

## 08_Review_SQL_Questions.md

### Q1. WHERE vs HAVING clause?

**Answer / Details:**

The main difference is when the filtering happens.

   WHERE -filters rows before grouping or aggregation.
   HAVING -filters the aggregated result after the GROUP BY.
    
   For example -if I want all employees from the QA department, I use WHERE Department = 'QA'.

    If I want departments having more than 10 employees, I use:
    
    SELECT Department, COUNT(*)
    FROM Employee
    GROUP BY Department
    HAVING COUNT(*) > 10;

As an SDET, I use WHERE  while validating API/database data, And HAVING is useful when validating reporting or analytics data.

---

### Q2. SQL Joins?

**Answer / Details:**

SQL Joins are used to combine data from two or more tables based on a common column or related key. They help retrieve meaningful information that is spread across multiple tables. There are several types of joins:

   INNER - Returns only the records that have matching values in both tables.
                Example: If you join an Employees table with a Departments table, it returns only employees who are assigned to a department.
    
   LEFT - Returns all records from the left table and the matching records from the right table. If there is no match, the right-side columns                   contain NULL
    
   RIGHT - Returns all records from the right table and the matching records from the left table. If there is no match, the left-side columns                    contain NULL
    
   FULL - Returns all records from both tables. Where there is no match, the missing side is filled with NULL.
    
   CROSS - Returns every possible combination of rows from the two tables, meaning every row from the first table is combined with every row                     from the second table.
    
   SELF - A table is joined with itself. It is commonly used to represent hierarchical relationships, such as finding an employee's manager from                the same Employees table.

In real-world projects, I most commonly use INNER JOIN to retrieve matching records and 
LEFT JOIN when I need all records from one table even if related data is missing. 
Self joins are useful for hierarchical data, 
while Cross and Full Joins are used in specific scenarios depending on the business requirement.

---

### Q3. What are Aggregate Functions?

**Answer / Details:**

Aggregate functions are SQL functions that perform calculations on a group of rows and return a single summarized value.
They are mainly used for reporting, data analysis, and validation. 
Aggregate functions can be used with or without the GROUP BY clause. 
When used with GROUP BY, they return one result for each group.

In automation testing, I use aggregate functions to validate data between the UI, APIs, and the database. For example, I use COUNT() to verify the number of records, SUM() to validate totals in reports, and AVG(), MAX(), or MIN() to ensure calculations are accurate.

The most commonly used aggregate functions are:

    COUNT() – Counts the number of rows.
    SUM() – Returns the total of a numeric column.
    AVG() – Calculates the average value.
    MAX() – Returns the highest value.
    MIN() – Returns the lowest value.

Q - Do aggregate functions always require GROUP BY? - 
    No. Aggregate functions can be used without GROUP BY, in which case they return a single result for the entire table. GROUP BY is only needed         when you want aggregate results for each group.

---

### Q4. What is GROUP BY?

**Answer / Details:**

GROUP BY is used to group rows that have the same values in one or more columns. It is commonly used with aggregate functions like COUNT(), SUM(), AVG(), MAX(), and MIN() to calculate summary results for each group

In automation testing, I frequently use GROUP BY for database validation.
For example, I compare the number of records displayed in the UI or returned by an API with the grouped results from the database. 
It's also useful for validating reports, dashboards, and business summaries

Q- Can we use GROUP BY without an aggregate function?- 
Yes, but it's generally equivalent to using SELECT DISTINCT on those columns. GROUP BY is most useful when it's combined with aggregate functions to summarize data.

---

### Q5. What is ORDER BY?

**Answer / Details:**

Simple Answer:
ORDER BY is used to sort the result set of a query based on one or more columns. 
By default, SQL sorts the data in ascending order (ASC). To sort in descending order, we use the DESC keyword.

In automation testing, I use ORDER BY to retrieve data in a predictable order before comparing it with API responses or UI results. 
For example, if a report should display the highest-paid employees first, I validate it using ORDER BY salary DESC

Q: What is the execution order of GROUP BY and ORDER BY?- 
GROUP BY groups the data first, and then ORDER BY sorts the final result set.
That's why we can sort aggregated values, such as AVG(salary) or COUNT(*), after grouping

---

### Q6. How to handle NULL values?

**Answer / Details:**

Simple Answer:
NULL means "no value" or "unknown" — it is NOT zero, NOT empty string. You cannot check for NULL using = NULL. You must use IS NULL or IS NOT NULL.

-- IMPORTANT: NULL in aggregations is automatically ignored

⚡ Key Points:
- NULL ≠ 0 and NULL ≠ empty string. NULL means "no value"
- Always use IS NULL not = NULL

---

### Q7. How to remove duplicates?

**Answer / Details:**

There are two common ways to handle duplicates in SQL:

Use DISTINCT to remove duplicate values from the query result.
Use ROW_NUMBER() with a CTE to identify and permanently delete duplicate rows from a table. This is the preferred approach in real-world projects.

If I only need unique values in the output, I use DISTINCT. 
If duplicate records actually exist in the table, I use ROW_NUMBER() with a Common Table Expression (CTE) to identify and safely remove the duplicates while keeping one original record

---

### Q8. CASE Statement?

**Answer / Details:**

The CASE statement is used to implement conditional logic in SQL. It works like an if-else statement in programming languages. Based on one or more conditions, it returns different values. It is commonly used in SELECT, UPDATE, ORDER BY, and sometimes WHERE clauses.

In automation testing, I use CASE statements to validate business rules directly in SQL. 
For example, I categorize records, calculate expected values based on conditions, or verify that data falls into the correct business category. 
It helps reduce validation logic in the test code

---

### Q9. What is CTE (Common Table Expression)?

**Answer / Details:**

Simple Answer:
A CTE is a temporary, named result set that you define at the top of your query using the WITH keyword. It exists only for the duration of a single SQL statement and makes complex queries easier to read, write, and maintain. A CTE can also be referenced multiple times within the same query.

In automation testing, I use CTEs to simplify complex validation queries. 
Instead of writing deeply nested subqueries, I create CTEs to organize the logic, making the SQL easier to understand and maintain. 
This is especially useful when validating reports, dashboards, or comparing intermediate datasets

---

### Q10. RANK() vs DENSE_RANK() vs ROW_NUMBER()?

**Answer / Details:**

All three are SQL window functions used to assign sequential numbers to rows based on a specific order. The main difference is how they handle duplicate values or ties.

Salary: 100000, 100000, 90000, 80000

 ROW_NUMBER() - It assigns a unique number to every row, even if two rows have the same value. There are no duplicate rankings
                    ROW_NUMBER:1, 2, 3, 4 

 RANK() - It gives the same rank to rows with the same value, but it skips the next rank after a tie.
               RANK: 1, 1, 3, 4

DENSE_RANK() - It also gives the same rank for duplicate values, but it does not skip the next rank.
                  DENSE_RANK:1, 1, 2, 3

---

### Q11. DELETE vs TRUNCATE vs DROP?

**Answer / Details:**

DELETE, TRUNCATE, and DROP are all used to remove data, but they work differently.

DELETE removes specific rows from a table.
TRUNCATE removes all rows from a table but keeps the table structure.
DROP removes the entire table, including its structure and data.

In automation testing, I mainly use DELETE to clean up test data after test execution. 
For example, if a test creates a user or an order, I delete only that specific record using a WHERE clause. 
I avoid using TRUNCATE because it removes all records and resets identity values, which can affect other tests. 
DROP is generally used only during database setup or teardown scripts when the entire table needs to be recreated.

DROP is the fastest because it removes the entire table. Among the commands that keep the table, TRUNCATE is faster than DELETE because it removes all rows at once instead of deleting them one by one.

---

### Q12. LIKE Operator and Wildcards?

**Answer / Details:**

The LIKE operator is used to search for a pattern in a text column. It is commonly used for partial string matching. SQL provides two wildcard characters with LIKE:

   % → Matches zero or more characters
   _ → Matches exactly one character

   In automation testing, I use the LIKE operator to validate partial data stored in the database. For example, I verify email domains, search users by partial names, or check that generated values follow the expected format.

   ILinke - ILIKE is a PostgreSQL operator used for case-insensitive pattern matching. For example, ILIKE 'vik%' matches Vikrant, vikrant, or VIKRANT regardless of letter case

---

### Q13. Find Nth Highest Salary?

**Answer / Details:**

Simple Answer:
This is the most common SQL interview question for SDETs. Use DENSE_RANK() — it is the cleanest and handles duplicate salaries correctly.

sql
-- BEST METHOD: DENSE_RANK (handles ties, clean, works everywhere)
WITH ranked_salaries AS (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT DISTINCT salary
FROM ranked_salaries
WHERE rnk = 3;   -- change 3 to find any Nth highest

-- METHOD 2: LIMIT/OFFSET (MySQL — quick but doesn't handle ties)
SELECT DISTINCT salary
FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 2;   -- OFFSET 0=1st, 1=2nd, 2=3rd

-- METHOD 3: Subquery (works but less readable)
SELECT MAX(salary) FROM employees
WHERE salary < (
    SELECT MAX(salary) FROM employees   -- this gives 2nd highest
);

-- FOLLOW-UP: Nth highest salary PER DEPARTMENT (very common follow-up!)
SELECT name, department, salary FROM (
    SELECT name, department, salary,
           DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rnk
    FROM employees
) ranked
WHERE rnk = 2;   -- 2nd highest in each department


💬 How to say it in an interview:
> "For the Nth highest salary, I always use DENSE_RANK() in a CTE. Here's why: if two employees both earn 100,000, they both have rank 1. With DENSE_RANK, the next salary gets rank 2 — which correctly represents the 2nd highest unique salary. RANK() would skip rank 2 and give rank 3, which is wrong. I also know the department-wise Nth highest variation — that uses PARTITION BY department inside DENSE_RANK."

---

### Q14. Stored Procedure?

**Answer / Details:**

Simple Answer:
A stored procedure is a saved SQL program in the database that you can call by name. It's like a reusable function for SQL. You write it once and call it many times with different inputs.

sql
-- Create a stored procedure that takes department name as input
DELIMITER //
CREATE PROCEDURE GetEmployeesByDept(IN dept_name VARCHAR(50))
BEGIN
    SELECT * FROM employees
    WHERE department = dept_name
    ORDER BY salary DESC;
END //
DELIMITER ;

-- Call it — like calling a function
CALL GetEmployeesByDept('Engineering');
CALL GetEmployeesByDept('QA');

-- Stored procedure with OUTPUT parameters
DELIMITER //
CREATE PROCEDURE GetDeptStats(
    IN  dept_name  VARCHAR(50),
    OUT emp_count  INT,
    OUT avg_salary DECIMAL(10,2)
)
BEGIN
    SELECT COUNT(*), AVG(salary)
    INTO emp_count, avg_salary
    FROM employees
    WHERE department = dept_name;
END //
DELIMITER ;


Stored Procedure vs Function:
| Aspect | Stored Procedure | Function |
|--------|-----------------|----------|
| Returns | 0 or more values via OUT parameters | Exactly 1 value (RETURN) |
| How to call | CALL procedure_name() | SELECT function_name() |
| Can modify data (INSERT/UPDATE/DELETE)? | ✅ Yes | ❌ Usually No |
| Can use inside SELECT? | ❌ No | ✅ Yes |

💬 How to say it in an interview:
> "In my API testing projects, I sometimes call stored procedures directly via JDBC or pyodbc to set up test data or verify backend state. For example, at Aflac, there was a stored procedure that calculated insurance premiums. Instead of going through the UI, I called it directly in my test to verify the calculation logic independently. This made my tests much faster and more focused."

---

### Q15. How to Optimise a SQL Query?

**Answer / Details:**

Simple Answer:
A slow SQL query usually means: too much data being scanned, missing indexes, or inefficient logic. These are the top fixes that will impress interviewers.

Top 10 Optimisation Techniques:

1. Use Indexes — add indexes on columns used in WHERE, JOIN ON, ORDER BY, GROUP BY
2. SELECT only what you need — never use SELECT * in production code
3. Use EXPLAIN / EXPLAIN ANALYZE — see how the database is executing your query
4. Avoid functions on indexed columns — WHERE YEAR(created_at) = 2026 kills the index
5. Use JOINs instead of correlated subqueries — JOINs are almost always faster
6. Avoid LIKE with a leading wildcard — LIKE '%abc' cannot use an index
7. Use EXISTS instead of IN — faster for large subquery results
8. Use LIMIT — never fetch 10,000 rows if you only need 10
9. Avoid DISTINCT if not needed — it adds hidden sorting overhead
10. Partition large tables — split by date range or region for huge datasets

sql
-- BAD: function on indexed column — cannot use the index
SELECT * FROM orders WHERE YEAR(order_date) = 2026;

-- GOOD: range query — uses the index on order_date
SELECT order_id, amount FROM orders
WHERE order_date >= '2026-01-01'
  AND order_date < '2027-01-01';

-- Check query plan
EXPLAIN SELECT * FROM employees WHERE department = 'QA';


💬 How to say it in an interview:
> "The first thing I do with a slow query is run EXPLAIN to see if it's doing a full table scan instead of using an index. At Office Depot, we had a product search query that was timing out. I ran EXPLAIN and saw it was scanning 2 million rows. I added a composite index on the search columns and the query went from 8 seconds to 200 milliseconds. The key rule I always follow: never apply a function to an indexed column in WHERE, because it makes the index useless."

---

### Q16. Indexing?

**Answer / Details:**

Simple Answer:
An index is like a book's index — instead of reading every page, you jump directly to the right page. It makes SELECT queries much faster, but slightly slows down INSERT/UPDATE/DELETE because the index also needs updating.

Types of Indexes:

| Type | Description | When to Use |
|------|-------------|------------|
| Single-Column | Index on one column | Frequently filtered/searched column |
| Composite | Index on multiple columns (order matters!) | Multiple columns always used together in WHERE |
| Unique | Enforces uniqueness + speeds up lookup | Email, username, employee ID |
| Clustered | Physically orders the table rows | Primary key (auto-created) |
| Non-Clustered | Separate structure with pointers to rows | Additional lookup columns |

sql
CREATE INDEX idx_emp_name ON employees(name);
CREATE UNIQUE INDEX idx_emp_email ON employees(email);
CREATE INDEX idx_dept_salary ON employees(department, salary);  -- composite

SHOW INDEX FROM employees;         -- view all indexes on a table
DROP INDEX idx_emp_name ON employees;


When NOT to create an index:
- Very small tables (full scan is faster)
- Columns with many NULL values
- Columns that are rarely used in WHERE or JOIN
- Tables with very heavy INSERT/UPDATE/DELETE load (indexes slow down writes)

💬 How to say it in an interview:
> "I understand indexes from both a developer and tester perspective. When I write database validation queries in my tests, I make sure I'm not accidentally causing full table scans on production-size tables. I've added indexes to test databases to keep my validation queries fast. The key interview point is: indexes speed up reads but slow down writes — so you don't add an index on every column, only the ones that are frequently used in WHERE, JOIN, and ORDER BY."

---

### Q17. UNION vs UNION ALL?

**Answer / Details:**

Simple Answer:
Both combine results from two SELECT queries. UNION removes duplicates (slower). UNION ALL keeps everything including duplicates (faster).

| Aspect | UNION | UNION ALL |
|--------|-------|-----------|
| Duplicates | ❌ Removes duplicates (extra sort step) | ✅ Keeps all duplicates |
| Performance | Slower | Faster |
| Use when | You need unique results | You know there are no duplicates, or you want all rows |

sql
-- UNION: removes duplicates — shows each name only once
SELECT name FROM employees_delhi
UNION
SELECT name FROM employees_pune;

-- UNION ALL: keeps duplicates — faster, no sorting
SELECT name FROM employees_delhi
UNION ALL
SELECT name FROM employees_pune;


Important Rule: Both SELECT statements must have the SAME number of columns with compatible data types.

💬 How to say it in an interview:
> "The rule is simple: UNION removes duplicates but is slower because it sorts the data. UNION ALL keeps everything and is faster. I use UNION ALL when I know the data sets don't overlap — like combining test results from two different test runs. I use UNION when I specifically need unique values, like getting a list of all unique email addresses from multiple tables."

---

### Q18. Subquery vs JOIN?

**Answer / Details:**

Simple Answer:
Both can get the same results, but JOINs are usually faster because the database can optimise them better. Subqueries are sometimes easier to read for simple cases. Use JOINs for large datasets and complex joins.

sql
-- Subquery: find employees in the Engineering department
SELECT * FROM employees
WHERE dept_id IN (SELECT id FROM departments WHERE name = 'Engineering');

-- Same result with JOIN (usually faster on large tables)
SELECT e.* FROM employees e
JOIN departments d ON e.dept_id = d.id
WHERE d.name = 'Engineering';

-- Correlated subquery: re-executes for every row (SLOW — avoid on large tables)
SELECT name, salary FROM employees e1
WHERE salary > (
    SELECT AVG(salary) FROM employees e2
    WHERE e2.department = e1.department   -- references outer query
);

-- Better: use CTE or JOIN instead of correlated subquery
WITH dept_avg AS (
    SELECT department, AVG(salary) AS avg_sal FROM employees GROUP BY department
)
SELECT e.name, e.salary
FROM employees e
JOIN dept_avg d ON e.department = d.department
WHERE e.salary > d.avg_sal;


💬 How to say it in an interview:
> "I prefer JOINs over subqueries for performance, but I use subqueries when the logic is simpler to read. The one I always avoid is a correlated subquery — where the inner query references the outer query — because it executes once for every row in the outer query, which can be extremely slow on large tables. I replace those with CTEs or JOINs."

---

### Q19. Find Names Starting with a Vowel?

**Answer / Details:**

Simple Answer:
Use REGEXP if your database supports it, or use LIKE with multiple conditions. The cleanest modern approach is REGEXP.

sql
-- Method 1: REGEXP (MySQL/PostgreSQL) — cleanest
SELECT name FROM employees
WHERE name REGEXP '^[AEIOUaeiou]';

-- Method 2: SUBSTRING — works everywhere
SELECT name FROM employees
WHERE LOWER(SUBSTRING(name, 1, 1)) IN ('a', 'e', 'i', 'o', 'u');

-- Method 3: Multiple LIKE — verbose but universally supported
SELECT name FROM employees
WHERE name LIKE 'A%' OR name LIKE 'E%' OR name LIKE 'I%'
   OR name LIKE 'O%' OR name LIKE 'U%';

-- Bonus: Names ending with a vowel
SELECT name FROM employees
WHERE LOWER(RIGHT(name, 1)) IN ('a', 'e', 'i', 'o', 'u');

-- Bonus: Names starting AND ending with a vowel
SELECT name FROM employees
WHERE LOWER(LEFT(name, 1))  IN ('a','e','i','o','u')
  AND LOWER(RIGHT(name, 1)) IN ('a','e','i','o','u');

---

### Q20. Find Duplicate Records?

**Answer / Details:**

Simple Answer:
Use GROUP BY + HAVING COUNT(*) > 1 to find which values are duplicated. To see the full duplicate rows with all their data, combine it with a subquery or JOIN.

sql
-- Step 1: Which emails appear more than once?
SELECT email, COUNT(*) AS duplicate_count
FROM employees
GROUP BY email
HAVING COUNT(*) > 1;

-- Step 2: Show all the actual duplicate rows (with all columns)
SELECT * FROM employees
WHERE email IN (
    SELECT email FROM employees GROUP BY email HAVING COUNT(*) > 1
)
ORDER BY email;   -- group them together so duplicates appear side by side


💬 How to say it in an interview:
> "Finding duplicates is something I do regularly in database validation. After running a test that inserts data, I query for duplicates to make sure my test didn't accidentally create double records. GROUP BY + HAVING COUNT > 1 tells me which values are duplicated. The IN subquery then shows me all the actual rows so I can see the full details and decide which one to keep."

---

### Q21. Primary Key vs Foreign Key vs Unique Key?

**Answer / Details:**

Simple Answer:
- Primary Key = the unique identifier for each row — cannot be NULL, must be unique
- Foreign Key = a column that points to the Primary Key of another table — it links two tables together
- Unique Key = like Primary Key but allows one NULL value, and a table can have multiple Unique Keys

| Aspect | Primary Key | Foreign Key | Unique Key |
|--------|-------------|-------------|------------|
| Purpose | Uniquely identifies each row | Links two tables together | Ensures no duplicate values |
| NULL allowed? | ❌ Never | ✅ Yes | ✅ Yes (one NULL) |
| How many per table? | Only 1 | Multiple | Multiple |
| Duplicate values? | ❌ Not allowed | ✅ Allowed | ❌ Not allowed |
| Auto-creates index? | ✅ Yes (clustered) | Recommended | ✅ Yes (non-clustered) |

💬 How to say it in an interview:
> "Primary Key, Foreign Key, and Unique Key are the three main constraints. In my database validation, I often check referential integrity — meaning, if my test creates an order, the order's customer_id (Foreign Key) must point to a real customer_id in the customers table (Primary Key). If a test inserts an order with an invalid customer_id, the database should reject it. I verify this in negative test scenarios."

---

### Q22. Find Employees With No Department?

**Answer / Details:**

Simple Answer:
Use a LEFT JOIN between employees and departments, then filter where the department's ID is NULL. This finds employees who exist in the employees table but have no matching record in the departments table.

sql
-- Find employees who don't belong to any department
SELECT e.*
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.id
WHERE d.id IS NULL;    -- NULL means no match was found in departments table


💬 How to say it in an interview:
> "This is a classic 'find orphaned records' query. I use LEFT JOIN and then filter WHERE the joined table's column IS NULL. In testing, this is very useful — for example, finding orders that have no associated customer (data integrity violation), or finding test records that weren't cleaned up properly. It's one of the most practical SQL patterns in real testing work."

---

### Q23. Get Current Date and Time?

**Answer / Details:**

Simple Answer:
Different databases use different functions, but the concept is the same — get the current timestamp. In testing, you use this to validate that a record was created at the correct time.

sql
SELECT NOW();                -- MySQL: returns 2026-07-21 11:22:00
SELECT CURRENT_DATE;         -- SQL standard: returns 2026-07-21 (date only)
SELECT CURRENT_TIMESTAMP;    -- SQL standard: returns date + time
SELECT GETDATE();            -- SQL Server
SELECT SYSDATE FROM DUAL;    -- Oracle
SELECT NOW()::DATE;          -- PostgreSQL: extract just the date part


In Testing — How I Use This:
sql
-- Verify a record was created in the last 5 minutes (just now by my test)
SELECT * FROM orders
WHERE created_at >= NOW() - INTERVAL 5 MINUTE
ORDER BY created_at DESC;

---

### Q24. What is a View?

**Answer / Details:**

Simple Answer:
A View is a saved SQL query that you can use like a table. It doesn't store actual data — every time you query it, it runs the underlying SQL and gives you fresh results. Think of it as a shortcut to a complex query.

sql
-- Create a view that shows only active employees and hides sensitive columns
CREATE VIEW active_employee_summary AS
SELECT id, name, department, job_title
FROM employees
WHERE status = 'Active';

-- Now use it like a normal table
SELECT * FROM active_employee_summary WHERE department = 'QA';
SELECT department, COUNT(*) FROM active_employee_summary GROUP BY department;

-- Drop a view
DROP VIEW active_employee_summary;


Why Views are useful:
- Security: Hide sensitive columns (like salary or SSN) from certain users
- Simplicity: Wrap a complex 5-table JOIN into one simple view name
- Consistency: All teams query the same view — no one writes the same complex query differently

💬 How to say it in an interview:
> "Views are useful for test data validation. At Aflac, I created a view that joined 4 tables — policy, customer, claims, and payments — into one clean view. All my test validation queries just selected from this view instead of writing the same complex JOIN every time. It made my SQL tests much shorter and easier to maintain."

---

### Q25. What is a Trigger?

**Answer / Details:**

Simple Answer:
A Trigger is an automatic action that runs when something happens to a table — like when a row is inserted, updated, or deleted. You don't call it manually; the database fires it automatically.

sql
-- Create a trigger that automatically logs every salary change
CREATE TRIGGER log_salary_change
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    IF OLD.salary != NEW.salary THEN
        INSERT INTO salary_audit_log (
            emp_id, old_salary, new_salary, changed_by, changed_at
        )
        VALUES (
            NEW.id, OLD.salary, NEW.salary, CURRENT_USER(), NOW()
        );
    END IF;
END;


Types of Triggers:
- BEFORE trigger — runs before the INSERT/UPDATE/DELETE. Used to validate or modify data before it's saved.
- AFTER trigger — runs after the INSERT/UPDATE/DELETE. Used for audit logging, sending notifications.

💬 How to say it in an interview:
> "Triggers are important to understand from a testing perspective because they run automatically and can affect your test data in unexpected ways. At Aflac, there was a trigger on the payments table that automatically updated the policy status when a payment was inserted. When my test inserted a payment record, the trigger fired and changed the policy status — which then caused my policy status assertion to pass, even though I hadn't explicitly tested that flow. Understanding triggers helped me design better, more complete test scenarios."

⚡ Key Points:
- Trigger = automatic action on INSERT, UPDATE, or DELETE
- BEFORE = validate/modify before saving; AFTER = log/notify after saving
- As a tester, know that triggers exist — they can affect test data without you explicitly calling anything

---

## 09_Review_Selenium_TestNG_Jenkins.md

### Q1. Types of Waits in WebDriver?

**Answer / Details:**

| Wait Type | Description | When to Use |
|-----------|-------------|-------------|
| Implicit Wait | Global wait for all findElement calls. Polls DOM for specified time before throwing NoSuchElementException | Set once at start; NOT recommended to mix with Explicit |
| Explicit Wait | Waits for a specific condition on a specific element | PREFERRED — use for all dynamic elements |
| Fluent Wait | Like Explicit but with custom polling interval and exception ignoring | Complex scenarios, intermittent elements |
| Thread.sleep() | Static hard wait — BAD practice | NEVER use in production frameworks |

java
// Explicit Wait (PREFERRED)
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement el = wait.until(ExpectedConditions.elementToBeClickable(By.id("submit")));

// Common ExpectedConditions:
wait.until(ExpectedConditions.visibilityOfElementLocated(locator));
wait.until(ExpectedConditions.presenceOfElementLocated(locator));
wait.until(ExpectedConditions.elementToBeClickable(locator));
wait.until(ExpectedConditions.invisibilityOfElementLocated(locator));
wait.until(ExpectedConditions.titleContains("Dashboard"));
wait.until(ExpectedConditions.urlContains("/home"));
wait.until(ExpectedConditions.alertIsPresent());
wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(locator));

// Fluent Wait
Wait<WebDriver> fluentWait = new FluentWait<>(driver)
    .withTimeout(Duration.ofSeconds(30))
    .pollingEvery(Duration.ofMillis(500))
    .ignoring(NoSuchElementException.class)
    .ignoring(StaleElementReferenceException.class);

WebElement el = fluentWait.until(d -> d.findElement(By.id("dynamic-element")));

---

### Q2. How to handle frames?

**Answer / Details:**

A frame (iframe) is an HTML document embedded inside another HTML document. Selenium cannot directly interact with elements inside a frame — you must first switch to the frame's context.

Three ways to switch: by name/ID, by index (0-based), or by WebElement reference. After interacting, use defaultContent() to return to the main page or parentFrame() for nested frames.

Interview tip: This is one of the most commonly asked Selenium questions. Always mention nested frames and the need to switch back.

java
// Switch by name or ID
driver.switchTo().frame("frameName");

// Switch by index (0-based)
driver.switchTo().frame(0);

// Switch by WebElement
WebElement iframe = driver.findElement(By.cssSelector("iframe.content-frame"));
driver.switchTo().frame(iframe);

// Switch back to main page
driver.switchTo().defaultContent();

// Switch to parent frame (for nested frames)
driver.switchTo().parentFrame();

// Nested frames example:
// Main Page → outerFrame → innerFrame
driver.switchTo().frame("outerFrame");    // now in outer
driver.switchTo().frame("innerFrame");    // now in inner
// ... interact with inner frame elements
driver.switchTo().parentFrame();          // back to outer
driver.switchTo().defaultContent();       // back to main

---

### Q3. How to send text to a focused element?

**Answer / Details:**

Multiple approaches to enter text in Selenium, from standard to workaround methods:
- sendKeys() — standard approach, works for most visible input elements
- Actions.sendKeys() — sends keys to the currently focused element (no element reference needed)
- JavaScriptExecutor — directly sets the value property via JS; useful for hidden or read-only fields
- Key combinations — select all + delete + type new text for replacing existing content

java
// Method 1: sendKeys on element
driver.findElement(By.id("search")).sendKeys("test query");

// Method 2: Actions class (for focused element)
new Actions(driver).sendKeys("some text").perform();

// Method 3: JavaScript (when element is hidden/blocked)
JavascriptExecutor js = (JavascriptExecutor) driver;
js.executeScript("arguments[0].value='test text';", element);

// Method 4: Clear and type
WebElement field = driver.findElement(By.id("email"));
field.clear();
field.sendKeys("vikrant@test.com");

// Method 5: Key combinations
element.sendKeys(Keys.CONTROL + "a");  // select all
element.sendKeys(Keys.DELETE);          // delete
element.sendKeys("new text");           // type new

---

### Q4. What is StaleElementReferenceException?

**Answer / Details:**

Cause: The element was found in the DOM but by the time you interact with it, the DOM has been refreshed/modified (e.g., AJAX update, page reload, SPA navigation). The reference is now "stale".

Solutions:
java
// Solution 1: Re-find the element
public void safeClick(By locator) {
    for (int i = 0; i < 3; i++) {
        try {
            driver.findElement(locator).click();
            return;
        } catch (StaleElementReferenceException e) {
            // DOM refreshed, retry
        }
    }
    throw new RuntimeException("Element still stale after 3 retries");
}

// Solution 2: Use Explicit Wait with refreshed condition
wait.until(ExpectedConditions.refreshed(
    ExpectedConditions.elementToBeClickable(locator)
));

// Solution 3: Avoid @CacheLookup on dynamic elements (Page Factory)
// @CacheLookup caches the element reference — don't use on elements that refresh

// Solution 4: Use JavaScript click
js.executeScript("arguments[0].click();", driver.findElement(locator));

---

### Q5. Components of Selenium Suite?

**Answer / Details:**

| Component | Description |
|-----------|-------------|
| Selenium IDE | Browser extension for record and playback. Generates test scripts automatically. Good for beginners/prototyping. |
| Selenium RC (deprecated) | Remote Control — allowed writing tests in any language. Replaced by WebDriver. Uses JavaScript injection. |
| Selenium WebDriver | Core component. Directly communicates with browser via browser-specific drivers. Supports Java, Python, C#, JS, Ruby. |
| Selenium Grid | Enables parallel execution across multiple machines, browsers, and OS. Hub-Node architecture. |

Selenium 4 additions:
- W3C WebDriver Protocol (standardized)
- Relative locators (above, below, near, toLeftOf, toRightOf)
- Chrome DevTools Protocol (CDP) support
- Better Selenium Grid with Docker support
- New newWindow() method for tabs/windows

---

### Q6. What is a Locator?

**Answer / Details:**

Locator strategies (in order of preference):

| Priority | Locator | Syntax | When to Use |
|----------|---------|--------|-------------|
| 1 | ID | By.id("submit") | Best — fastest, unique |
| 2 | Name | By.name("username") | Good if unique |
| 3 | CSS Selector | By.cssSelector(".btn-primary") | Preferred — fast, readable |
| 4 | XPath | By.xpath("//input[@id='email']") | Flexible, slower, use when CSS fails |
| 5 | Link Text | By.linkText("Sign Up") | Only for <a> tags |
| 6 | Partial Link Text | By.partialLinkText("Sign") | Partial match on links |
| 7 | Tag Name | By.tagName("h1") | Rarely unique |
| 8 | Class Name | By.className("error-msg") | Often not unique |

CSS vs XPath:
| Aspect | CSS Selector | XPath |
|--------|-------------|-------|
| Speed | Faster | Slower |
| Readability | Cleaner syntax | Verbose |
| Traverse UP | Cannot | Can (using .. or parent::) |
| Text matching | Cannot | Can (text(), contains(text(), 'x')) |
| Index | :nth-child(2) | [2] |
| Direction | Forward only | Forward and backward |

java
// CSS Examples
By.cssSelector("#username")              // by ID
By.cssSelector(".btn-primary")           // by class
By.cssSelector("input[type='submit']")   // by attribute
By.cssSelector("div.container > p")      // direct child
By.cssSelector("div.container p")        // any descendant
By.cssSelector("[id^='user']")           // starts with
By.cssSelector("[id$='name']")           // ends with
By.cssSelector("[id*='ser']")            // contains

// XPath Examples
By.xpath("//input[@id='username']")             // by attribute
By.xpath("//button[text()='Login']")            // by exact text
By.xpath("//button[contains(text(),'Log')]")    // contains text
By.xpath("//div[@class='form']//input")         // descendant
By.xpath("//input[@id='user']/parent::div")     // parent (CSS can't do this)
By.xpath("(//input[@type='text'])[2]")          // index
By.xpath("//input[@id='user' and @type='text']") // multiple conditions

---

### Q7. Assertions?

**Answer / Details:**

java
// Hard Assertions (TestNG) — stops test on first failure
Assert.assertEquals(actual, expected, "Title mismatch");
Assert.assertTrue(condition, "Element not visible");
Assert.assertFalse(condition, "Error message displayed");
Assert.assertNotNull(object, "Object is null");

// Soft Assertions — collects all failures, reports at end
SoftAssert soft = new SoftAssert();
soft.assertEquals(driver.getTitle(), "Dashboard", "Title wrong");
soft.assertTrue(logo.isDisplayed(), "Logo missing");
soft.assertEquals(username.getText(), "Vikrant", "Name wrong");
soft.assertAll();  // MUST call — reports all failures together

// JUnit Assertions
assertEquals("Dashboard", driver.getTitle());
assertTrue(element.isDisplayed());
assertThrows(NoSuchElementException.class, () -> driver.findElement(By.id("missing")));


Hard vs Soft Assert:
| Aspect | Hard Assert | Soft Assert |
|--------|------------|-------------|
| On failure | Test stops immediately | Test continues |
| Use case | Critical validations (login success) | Multiple validations on one page |
| Report | Shows first failure only | Shows all failures |

---

### Q8. findElement vs findElements?

**Answer / Details:**

| Aspect | findElement() | findElements() |
|--------|----------------|-------------------|
| Returns | Single WebElement | List<WebElement> |
| Not found | Throws NoSuchElementException | Returns empty list (no exception) |
| Multiple matches | Returns first match | Returns all matches |
| Use case | Interact with one element | Count elements, iterate, check existence |

java
// findElement — throws exception if not found
WebElement btn = driver.findElement(By.id("submit"));

// findElements — returns empty list if not found (NO exception)
List<WebElement> items = driver.findElements(By.className("product-card"));
System.out.println("Products found: " + items.size());

// Check if element exists without exception
boolean exists = driver.findElements(By.id("error-msg")).size() > 0;

---

### Q9. getWindowHandle() vs getWindowHandles()?

**Answer / Details:**

| Aspect | getWindowHandle() | getWindowHandles() |
|--------|---------------------|----------------------|
| Returns | String — single window ID | Set<String> — all window IDs |
| Scope | Current window only | All open windows/tabs |
| Use case | Store current window before switching | Iterate to find and switch to new window |

java
// Store current window
String mainWindow = driver.getWindowHandle();

// Click link that opens new tab/window
driver.findElement(By.id("newWindow")).click();

// Get all windows
Set<String> allWindows = driver.getWindowHandles();

// Switch to new window
for (String handle : allWindows) {
    if (!handle.equals(mainWindow)) {
        driver.switchTo().window(handle);
        break;
    }
}

// Do work in new window
System.out.println("New window title: " + driver.getTitle());

// Close new window and switch back
driver.close();
driver.switchTo().window(mainWindow);

---

### Q10. How to handle alerts?

**Answer / Details:**

Alerts are JavaScript dialog boxes that Selenium cannot interact with using normal findElement. You must switch to the alert context first using driver.switchTo().alert().

Three types of alerts:
1. Simple alert — message + OK button → alert.accept()
2. Confirm alert — message + OK + Cancel → alert.accept() or alert.dismiss()
3. Prompt alert — input field + OK + Cancel → alert.sendKeys("text") then alert.accept()

Best practice: Always use ExpectedConditions.alertIsPresent() before switching to avoid NoAlertPresentException.

java
// Switch to alert
Alert alert = driver.switchTo().alert();

// Get alert text
String alertText = alert.getText();

// Accept (OK)
alert.accept();

// Dismiss (Cancel)
alert.dismiss();

// Type in prompt alert
alert.sendKeys("Vikrant");
alert.accept();

// Wait for alert
wait.until(ExpectedConditions.alertIsPresent());

---

### Q11. How to handle dropdowns?

**Answer / Details:**

Selenium provides the Select class specifically for <select> HTML elements. For custom dropdowns (Bootstrap, Material UI, React Select), you must click to open and then click the option — Select class won't work.

Three selection methods: selectByValue() (HTML value attribute), selectByVisibleText() (display text), selectByIndex() (0-based position).

Interview tip: Always mention the difference between native <select> dropdowns and custom/dynamic dropdowns — interviewers often ask this follow-up.

java
// Using Select class (for <select> elements only)
WebElement dropdown = driver.findElement(By.id("country"));
Select select = new Select(dropdown);

// Three ways to select
select.selectByValue("IN");                  // by value attribute
select.selectByVisibleText("India");         // by display text
select.selectByIndex(2);                     // by position (0-based)

// Get selected option
String selected = select.getFirstSelectedOption().getText();

// Get all options
List<WebElement> options = select.getOptions();
for (WebElement opt : options) {
    System.out.println(opt.getText());
}

// Check if multi-select
boolean isMulti = select.isMultiple();

// Deselect (only for multi-select)
select.deselectAll();
select.deselectByValue("US");

// For non-<select> custom dropdowns (Bootstrap, Material UI):
driver.findElement(By.cssSelector(".dropdown-toggle")).click();  // open
driver.findElement(By.xpath("//li[text()='India']")).click();    // select option

---

### Q12. How to perform drag and drop?

**Answer / Details:**

Drag and drop uses the Actions class to simulate mouse operations. Three methods from most standard to most reliable:
1. dragAndDrop(source, target) — simplest but sometimes fails with modern frameworks
2. clickAndHold + moveToElement + release — more reliable, simulates actual mouse movement
3. JavaScript approach — last resort when Actions class fails (common with HTML5 drag-and-drop)

java
WebElement source = driver.findElement(By.id("draggable"));
WebElement target = driver.findElement(By.id("droppable"));

// Method 1: dragAndDrop (simple)
Actions actions = new Actions(driver);
actions.dragAndDrop(source, target).perform();

// Method 2: clickAndHold + moveToElement + release (more reliable)
actions.clickAndHold(source)
       .moveToElement(target)
       .release()
       .perform();

// Method 3: JavaScript (when Actions class fails)
String js = "function dnd(s,t){var e=document.createEvent('MouseEvent');" +
            "e.initMouseEvent('mousedown',true,true,window,0,0,0,s.getBoundingClientRect().x," +
            "s.getBoundingClientRect().y,false,false,false,false,0,null);" +
            "s.dispatchEvent(e);}dnd(arguments[0],arguments[1]);";
((JavascriptExecutor) driver).executeScript(js, source, target);

---

### Q13. How to take screenshots?

**Answer / Details:**

Screenshots are essential for debugging test failures and test evidence. Selenium supports three output formats: FILE (save to disk), BASE64 (embed in HTML reports), and BYTES (attach to Allure/Extent reports).

Best practice: Capture screenshots automatically on test failure using TestNG Listeners (ITestListener.onTestFailure) — never rely on manual screenshot calls in tests.

Selenium 4 added element-level screenshots: element.getScreenshotAs() — captures just one element instead of the full page.

java
// Full page screenshot
File src = ((TakesScreenshot) driver).getScreenshotAs(OutputType.FILE);
FileUtils.copyFile(src, new File("screenshots/page.png"));

// As Base64 string (for reports)
String base64 = ((TakesScreenshot) driver).getScreenshotAs(OutputType.BASE64);

// As byte array (for Allure)
byte[] bytes = ((TakesScreenshot) driver).getScreenshotAs(OutputType.BYTES);
Allure.addAttachment("Screenshot", new ByteArrayInputStream(bytes));

// Element screenshot (Selenium 4)
WebElement element = driver.findElement(By.id("chart"));
element.getScreenshotAs(OutputType.FILE);

// In TestNG Listener (auto-capture on failure)
public class TestListener implements ITestListener {
    @Override
    public void onTestFailure(ITestResult result) {
        WebDriver driver = ((BaseTest) result.getInstance()).getDriver();
        byte[] screenshot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.BYTES);
        Allure.addAttachment(result.getName() + "_failure", 
            new ByteArrayInputStream(screenshot));
    }
}

---

### Q14. How to launch browsers?

**Answer / Details:**

Browser driver management has evolved significantly:
1. Manual setup (old) — download driver binary, set system property path
2. WebDriverManager (popular) — auto-downloads matching driver version
3. Selenium Manager (Selenium 4.6+) — built-in auto-management, no external dependency needed

ChromeOptions allows configuring headless mode, window size, disable notifications, proxy settings, and experimental features. Always use headless mode in CI/CD for faster, more stable execution.

java
// Method 1: System property (old way — Selenium 3)
System.setProperty("webdriver.chrome.driver", "/path/to/chromedriver");
WebDriver driver = new ChromeDriver();

// Method 2: WebDriverManager (modern way)
// Add dependency: io.github.bonigarcia:webdrivermanager
WebDriverManager.chromedriver().setup();
WebDriver driver = new ChromeDriver();

// Method 3: Selenium 4 auto-management (Selenium Manager)
// No setup needed — Selenium 4.6+ auto-downloads driver
WebDriver driver = new ChromeDriver();

// With options
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless");
options.addArguments("--no-sandbox");
options.addArguments("--disable-dev-shm-usage");
options.addArguments("--window-size=1920,1080");
WebDriver driver = new ChromeDriver(options);

---

### Q15. How to check if element is present?

**Answer / Details:**

Three element state checks:
- isDisplayed() — element exists in DOM AND is visible on page (not hidden by CSS)
- isEnabled() — element is interactable (not disabled)
- isSelected() — for checkboxes/radio buttons, checks if selected

Safe existence check: Use findElements() (returns empty list, no exception) instead of findElement() (throws exception). For dynamic content, combine with Explicit Wait using ExpectedConditions.

java
// Method 1: isDisplayed() — checks visibility (throws exception if not in DOM)
boolean visible = driver.findElement(By.id("success")).isDisplayed();

// Method 2: isEnabled() — checks if element is enabled (buttons, inputs)
boolean enabled = driver.findElement(By.id("submit")).isEnabled();

// Method 3: isSelected() — for checkboxes, radio buttons
boolean checked = driver.findElement(By.id("agree")).isSelected();

// Method 4: findElements() — safe check without exception
boolean exists = driver.findElements(By.id("error")).size() > 0;

// Method 5: ExpectedConditions (with wait)
try {
    wait.until(ExpectedConditions.visibilityOfElementLocated(By.id("popup")));
    return true;
} catch (TimeoutException e) {
    return false;
}

---

### Q16. TestNG Annotation Execution Order?

**Answer / Details:**

TestNG provides 10 lifecycle annotations that control setup and teardown at different levels. Understanding the execution order is critical for proper resource management (browser setup/teardown, data preparation, report generation).

Key insight: @BeforeSuite/@AfterSuite run once for the entire suite (DB setup, server start). @BeforeMethod/@AfterMethod run before/after each @Test method (browser refresh, clear cookies). This is one of the most frequently asked TestNG questions in interviews.


@BeforeSuite    → runs ONCE before all tests in suite
@BeforeTest     → runs before each <test> tag in testng.xml
@BeforeClass    → runs before first method of current class
@BeforeMethod   → runs before EACH @Test method
@Test           → actual test method
@AfterMethod    → runs after EACH @Test method
@AfterClass     → runs after all methods of current class
@AfterTest      → runs after each <test> tag
@AfterSuite     → runs ONCE after all tests in suite


Visual flow for 2 test methods:

@BeforeSuite
  @BeforeTest
    @BeforeClass
      @BeforeMethod → @Test (method1) → @AfterMethod
      @BeforeMethod → @Test (method2) → @AfterMethod
    @AfterClass
  @AfterTest
@AfterSuite

---

### Q17. Parallel Execution in TestNG?

**Answer / Details:**

Parallel execution runs multiple tests simultaneously across different threads, dramatically reducing execution time. Configured in testng.xml using the parallel attribute and thread-count.

Key consideration: Tests must be thread-safe — no shared mutable state. Use ThreadLocal<WebDriver> to maintain separate browser instances per thread. Avoid static variables that multiple threads could overwrite.

xml
<!-- Parallel at test level -->
<suite name="TestSuite" parallel="tests" thread-count="3">
    <test name="ChromeTest">
        <parameter name="browser" value="chrome"/>
        <classes>
            <class name="com.tests.LoginTest"/>
        </classes>
    </test>
    <test name="FirefoxTest">
        <parameter name="browser" value="firefox"/>
        <classes>
            <class name="com.tests.LoginTest"/>
        </classes>
    </test>
</suite>

<!-- Parallel at class level -->
<suite name="Suite" parallel="classes" thread-count="4">

<!-- Parallel at method level -->
<suite name="Suite" parallel="methods" thread-count="4">


Parallel options:
| Value | Description |
|-------|-------------|
| tests | Each <test> tag runs in separate thread |
| classes | Each class runs in separate thread |
| methods | Each method runs in separate thread |
| instances | Each instance runs in separate thread |

---

### Q18. Priorities in TestNG?

**Answer / Details:**

Priorities control the execution order of test methods within a class. Lower number = higher priority = runs first. Default priority is 0.

Important: Priorities don't guarantee order across classes — only within the same class. For cross-class ordering, use dependsOnMethods or dependsOnGroups. Tests with the same priority run in alphabetical order.

java
@Test(priority = 1)  // runs first
public void testLogin() { }

@Test(priority = 2)  // runs second
public void testSearch() { }

@Test(priority = 3)  // runs third
public void testLogout() { }

@Test  // priority = 0 by default (runs before 1, 2, 3)
public void testHomePage() { }


Execution order: default (0) → 1 → 2 → 3. Same priority → alphabetical order.

---

### Q19. Dependencies in TestNG?

**Answer / Details:**

Test dependencies ensure one test runs only after its prerequisite passes. If the prerequisite fails, dependent tests are skipped (not failed) by default.

Two types:
- Method dependency (dependsOnMethods) — depends on specific test methods
- Group dependency (dependsOnGroups) — depends on all methods in a group

alwaysRun = true — soft dependency; the dependent test runs even if the prerequisite fails (useful for cleanup methods like logout).

java
// Method dependency
@Test
public void testLogin() { }

@Test(dependsOnMethods = {"testLogin"})
public void testDashboard() {
    // Only runs if testLogin PASSES
}

// Group dependency
@Test(groups = {"setup"})
public void createUser() { }

@Test(dependsOnGroups = {"setup"})
public void testUserProfile() { }

// Soft dependency (run even if dependency fails)
@Test(dependsOnMethods = {"testLogin"}, alwaysRun = true)
public void testLogout() { }

---

### Q20. How to Rerun Failed Tests?

**Answer / Details:**

Re-running failed tests is essential for handling flaky tests (tests that fail intermittently due to timing, network, or environment issues). TestNG provides two approaches:

1. testng-failed.xml — auto-generated file listing only failed tests; rerun it manually or in CI
2. IRetryAnalyzer — programmatic retry; automatically reruns a failed test up to N times before marking it as failed

Best practice: Apply RetryAnalyzer globally using IAnnotationTransformer listener instead of adding retryAnalyzer to each @Test.


After test execution, TestNG creates:
  target/surefire-reports/testng-failed.xml

Steps:
1. Run full suite → some tests fail
2. TestNG generates testng-failed.xml with only failed tests
3. Right-click testng-failed.xml → Run as TestNG Suite
4. Only failed tests re-execute

Programmatic retry using IRetryAnalyzer:


java
public class RetryAnalyzer implements IRetryAnalyzer {
    private int count = 0;
    private static final int MAX_RETRY = 2;

    @Override
    public boolean retry(ITestResult result) {
        if (count < MAX_RETRY) {
            count++;
            return true;  // retry
        }
        return false;     // don't retry
    }
}

// Apply to test
@Test(retryAnalyzer = RetryAnalyzer.class)
public void flakyTest() { }

// Apply globally via Listener
public class RetryListener implements IAnnotationTransformer {
    @Override
    public void transform(ITestAnnotation annotation, Class testClass,
                          Constructor testConstructor, Method testMethod) {
        annotation.setRetryAnalyzer(RetryAnalyzer.class);
    }
}

---

### Q21. Run Test N Times?

**Answer / Details:**

invocationCount runs a test method multiple times — useful for stress testing a specific scenario or verifying test stability (detecting flaky behavior).

Combine with threadPoolSize to run invocations in parallel threads and timeOut to set a per-invocation time limit.

java
// Run test 10 times
@Test(invocationCount = 10)
public void testRepeat() { }

// Run 6 times using 3 threads, timeout 1 second each
@Test(threadPoolSize = 3, invocationCount = 6, timeOut = 1000)
public void testParallelRepeat() { }

---

### Q22. TestNG Annotations Summary?

**Answer / Details:**

| Annotation | Purpose |
|------------|---------|
| @Test | Marks a test method |
| @DataProvider | Supplies test data to @Test methods |
| @Factory | Creates test instances dynamically at runtime |
| @Listeners | Attaches listeners for custom behavior |
| @Parameters | Injects parameters from testng.xml |
| @BeforeSuite/AfterSuite | Suite-level setup/teardown |
| @BeforeTest/AfterTest | Test tag-level |
| @BeforeClass/AfterClass | Class-level |
| @BeforeMethod/AfterMethod | Method-level |
| @BeforeGroups/AfterGroups | Group-level |

---

### Q23. Groups in TestNG?

**Answer / Details:**

Groups categorize tests (smoke, regression, sanity, api, ui) so you can run specific subsets. A test can belong to multiple groups. Configure which groups to include/exclude in testng.xml.

Interview tip: Groups are essential for CI/CD — run smoke tests on every commit (fast feedback), regression nightly, and sanity before release.

java
@Test(groups = {"smoke"})
public void testLogin() { }

@Test(groups = {"smoke", "regression"})
public void testSearch() { }

@Test(groups = {"regression"})
public void testAdvancedFilter() { }


xml
<!-- testng.xml — run only smoke -->
<suite name="Suite">
    <test name="SmokeTest">
        <groups>
            <run>
                <include name="smoke"/>
                <exclude name="regression"/>
            </run>
        </groups>
        <classes>
            <class name="com.tests.AllTests"/>
        </classes>
    </test>
</suite>

---

### Q24. Jenkins Pipeline Configuration?

**Answer / Details:**

Jenkins Pipeline defines the CI/CD workflow as code (Jenkinsfile), stored in version control alongside the project. Declarative Pipeline (shown below) is the recommended approach with structured syntax.

Key sections:
- parameters — user inputs (browser, environment, suite file)
- triggers — cron schedules and SCM polling
- stages — sequential steps (checkout → build → test → report)
- post — actions after pipeline (always, failure, success) for cleanup and notifications

groovy
// Jenkinsfile (Declarative Pipeline)
pipeline {
    agent any

    parameters {
        choice(name: 'BROWSER', choices: ['chrome', 'firefox'], description: 'Browser')
        choice(name: 'ENV', choices: ['staging', 'prod'], description: 'Environment')
        string(name: 'SUITE', defaultValue: 'testng.xml', description: 'Suite file')
    }

    triggers {
        cron('H 6 * * 1-5')    // weekdays at 6 AM
        pollSCM('H/15 * * * *') // check SCM every 15 min
    }

    tools {
        maven 'Maven-3.9'
        jdk 'JDK-17'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://bitbucket.org/team/automation.git',
                    credentialsId: 'bitbucket-creds'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                sh "mvn test -DsuiteXmlFile=${params.SUITE} -Dbrowser=${params.BROWSER} -Denv=${params.ENV}"
            }
        }

        stage('Report') {
            steps {
                publishHTML([
                    reportDir: 'target/surefire-reports',
                    reportFiles: 'index.html',
                    reportName: 'TestNG Report'
                ])
                // Or Allure
                allure includeProperties: false, results: [[path: 'allure-results']]
            }
        }
    }

    post {
        always {
            junit 'target/surefire-reports/*.xml'
            cleanWs()
        }
        failure {
            emailext subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                     body: "Check: ${env.BUILD_URL}",
                     to: 'team@company.com'
        }
    }
}

---

### Q25. Command to run tests in Jenkins?

**Answer / Details:**

Jenkins executes tests via shell commands in the pipeline's stages section. The exact command depends on the build tool and test framework:

`bash

---

### Q26. Reports in Jenkins?

**Answer / Details:**

| Plugin | Report Type | Config |
|--------|-------------|--------|
| HTML Publisher | Any HTML report | Publish Extent/custom HTML |
| JUnit Plugin | TestNG/JUnit XML | Built-in, parses surefire-reports |
| Allure Plugin | Allure interactive reports | allure-results directory |
| Cucumber Reports | BDD Cucumber reports | JSON output from Cucumber |
| Email Extension | Email reports on failure | SMTP configuration needed |

---

### Q27. pom.xml explained?

**Answer / Details:**

pom.xml (Project Object Model) is Maven's configuration file that defines the project's dependencies, build plugins, and properties. Maven automatically downloads dependencies from Maven Central repository.

Key sections:
- <properties> — version variables for easy management
- <dependencies> — external libraries (Selenium, TestNG, RestAssured, Allure)
- <build><plugins> — build plugins (surefire-plugin connects Maven to TestNG)
- <scope>test</scope> — dependency only available during test phase, not in production build

xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.vikrant.automation</groupId>    <!-- organization -->
    <artifactId>test-framework</artifactId>       <!-- project name -->
    <version>1.0-SNAPSHOT</version>               <!-- version -->

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <selenium.version>4.15.0</selenium.version>
    </properties>

    <dependencies>
        <!-- Selenium -->
        <dependency>
            <groupId>org.seleniumhq.selenium</groupId>
            <artifactId>selenium-java</artifactId>
            <version>${selenium.version}</version>
        </dependency>

        <!-- TestNG -->
        <dependency>
            <groupId>org.testng</groupId>
            <artifactId>testng</artifactId>
            <version>7.9.0</version>
            <scope>test</scope>
        </dependency>

        <!-- Rest Assured -->
        <dependency>
            <groupId>io.rest-assured</groupId>
            <artifactId>rest-assured</artifactId>
            <version>5.4.0</version>
            <scope>test</scope>
        </dependency>

        <!-- WebDriverManager -->
        <dependency>
            <groupId>io.github.bonigarcia</groupId>
            <artifactId>webdrivermanager</artifactId>
            <version>5.6.0</version>
        </dependency>

        <!-- Allure -->
        <dependency>
            <groupId>io.qameta.allure</groupId>
            <artifactId>allure-testng</artifactId>
            <version>2.25.0</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.3</version>
                <configuration>
                    <suiteXmlFiles>
                        <suiteXmlFile>testng.xml</suiteXmlFile>
                    </suiteXmlFiles>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>

---

### Q28. How to handle dynamic web elements?

**Answer / Details:**

Dynamic elements = elements whose attributes (id, class, name) change on every page load.

| Strategy | XPath/CSS Example |
|----------|-------------------|
| Partial attribute match | //div[contains(@id, 'user_')] |
| Starts-with | //input[starts-with(@name, 'field_')] |
| Text-based | //button[text()='Submit'] |
| Sibling/parent traversal | //label[text()='Email']/following-sibling::input |
| Multiple attributes | //input[@type='text' and contains(@class, 'form')] |
| CSS partial match | [id^='user_'] (starts with), [id$='_name'] (ends with), [id*='user'] (contains) |
| Index-based | (//div[@class='card'])[3] |

java
// Dynamic ID: id="user_12345" changes every time
// BAD
driver.findElement(By.id("user_12345"));
// GOOD
driver.findElement(By.cssSelector("[id^='user_']"));
driver.findElement(By.xpath("//div[contains(@id, 'user_')]"));

// Dynamic table — find row by text
WebElement row = driver.findElement(
    By.xpath("//table//tr[td[text()='Vikrant']]")
);
String email = row.findElement(By.xpath(".//td[3]")).getText();

// Wait for dynamic content
WebElement element = new WebDriverWait(driver, Duration.ofSeconds(10))
    .until(ExpectedConditions.visibilityOfElementLocated(
        By.xpath("//div[contains(@class, 'loaded')]")
    ));

---

### Q29. Types of XPath — detailed? (Accenture — very frequently asked)

**Answer / Details:**

1. Absolute XPath — starts from root /html (fragile, avoid):

/html/body/div[1]/form/input[2]


2. Relative XPath — starts with // (preferred):

//input[@id='username']


3. XPath Axes:

| Axis | Description | Example |
|------|-------------|---------|
| self | Current node | //input[@id='email']/self::input |
| parent | Direct parent | //input[@id='email']/parent::div |
| child | Direct children | //div[@class='form']/child::input |
| ancestor | All ancestors up to root | //input[@id='email']/ancestor::form |
| descendant | All children/grandchildren | //form/descendant::input |
| following | Everything after closing tag | //div[@id='header']/following::div |
| preceding | Everything before opening tag | //div[@id='footer']/preceding::div |
| following-sibling | Next siblings at same level | //label[@for='email']/following-sibling::input |
| preceding-sibling | Previous siblings at same level | //input[@id='pass']/preceding-sibling::label |

4. XPath Functions:

contains()       → //div[contains(@class, 'active')]
starts-with()    → //button[starts-with(@id, 'btn_')]
text()           → //a[text()='Login']
normalize-space() → //span[normalize-space()='Submit']
not()            → //div[not(@class='hidden')]
last()           → //ul/li[last()]
position()       → //ul/li[position()<=3]


Interview tip: Always prefer CSS selectors over XPath for speed. Use XPath only when you need text-based matching or ancestor/sibling traversal.

---

### Q30. Actions Class — keyboard & mouse operations?

**Answer / Details:**

The Actions class simulates complex user interactions that click() and sendKeys() alone cannot handle. It uses the Builder pattern — chain multiple actions and execute with .perform().

Mouse operations: hover, click, double-click, right-click, drag-and-drop, scroll
Keyboard operations: key combinations (Ctrl+A, Ctrl+C), Tab, Enter, function keys
Composite actions: combine multiple steps (hover menu → wait → click sub-item)

Selenium 4 added scrollToElement() — replaces JavaScript scroll workarounds.

java
Actions actions = new Actions(driver);

// Mouse operations
actions.moveToElement(element).perform();          // hover
actions.click(element).perform();                   // click
actions.doubleClick(element).perform();             // double click
actions.contextClick(element).perform();            // right click
actions.clickAndHold(source).moveToElement(target)
       .release().perform();                        // drag & drop

// Keyboard operations
actions.sendKeys(Keys.ENTER).perform();
actions.sendKeys(Keys.TAB).perform();
actions.keyDown(Keys.CONTROL).sendKeys("a").keyUp(Keys.CONTROL).perform(); // Ctrl+A
actions.keyDown(Keys.CONTROL).sendKeys("c").keyUp(Keys.CONTROL).perform(); // Ctrl+C

// Composite actions
actions.moveToElement(menu)                        // hover over menu
       .pause(Duration.ofSeconds(1))               // wait for dropdown
       .click(submenuItem)                         // click sub-item
       .perform();

// Scroll to element
actions.scrollToElement(element).perform();        // Selenium 4.2+

---

### Q31. JavaScriptExecutor — when and how to use?

**Answer / Details:**

When to use: When standard Selenium methods fail (hidden elements, scroll, shadow DOM).

java
JavascriptExecutor js = (JavascriptExecutor) driver;

// Click hidden/overlapped element
js.executeScript("arguments[0].click();", element);

// Scroll
js.executeScript("window.scrollBy(0, 500);");                    // scroll down 500px
js.executeScript("window.scrollTo(0, document.body.scrollHeight);"); // scroll to bottom
js.executeScript("arguments[0].scrollIntoView(true);", element); // scroll to element

// Get text from hidden element
String text = (String) js.executeScript("return arguments[0].textContent;", element);

// Set value (bypass sendKeys issues)
js.executeScript("arguments[0].value='Vikrant';", inputField);

// Highlight element (for debugging)
js.executeScript("arguments[0].style.border='3px solid red';", element);

// Check page load status
js.executeScript("return document.readyState").equals("complete");

// Wait for jQuery AJAX to complete
new WebDriverWait(driver, Duration.ofSeconds(10)).until(
    d -> (Boolean) ((JavascriptExecutor) d).executeScript("return jQuery.active == 0")
);

---

### Q32. How to handle file upload and download?

**Answer / Details:**

File upload — two approaches:
1. sendKeys("/path/to/file") on input[type='file'] — standard and preferred. Works when the upload element is a native file input.
2. Robot class — for custom upload buttons that open OS file dialogs. Simulates keyboard actions (paste file path + Enter).

File download — configure browser preferences to auto-download without prompts. Set a known download directory and verify the file exists with a wait condition.

java
// FILE UPLOAD — Method 1: sendKeys to input[type='file']
WebElement uploadInput = driver.findElement(By.cssSelector("input[type='file']"));
uploadInput.sendKeys("/path/to/file.pdf");

// FILE UPLOAD — Method 2: For non-input elements (using Robot class)
WebElement uploadBtn = driver.findElement(By.id("uploadBtn"));
uploadBtn.click();
Robot robot = new Robot();
// Copy file path to clipboard
StringSelection filePath = new StringSelection("/path/to/file.pdf");
Toolkit.getDefaultToolkit().getSystemClipboard().setContents(filePath, null);
robot.keyPress(KeyEvent.VK_CONTROL);
robot.keyPress(KeyEvent.VK_V);
robot.keyRelease(KeyEvent.VK_V);
robot.keyRelease(KeyEvent.VK_CONTROL);
robot.keyPress(KeyEvent.VK_ENTER);
robot.keyRelease(KeyEvent.VK_ENTER);

// FILE DOWNLOAD — Set Chrome download directory
Map<String, Object> prefs = new HashMap<>();
prefs.put("download.default_directory", "/path/to/downloads");
prefs.put("download.prompt_for_download", false);
ChromeOptions options = new ChromeOptions();
options.setExperimentalOption("prefs", prefs);
WebDriver driver = new ChromeDriver(options);

// Verify download
File downloadedFile = new File("/path/to/downloads/report.pdf");
new WebDriverWait(driver, Duration.ofSeconds(30)).until(
    d -> downloadedFile.exists() && downloadedFile.length() > 0
);

---

### Q33. What is Selenium Grid? How to set it up?

**Answer / Details:**

Selenium Grid allows running tests on multiple machines/browsers in parallel.

Architecture:

Hub (central server) ─────────────────────────────
│                                                  │
├─ Node 1 (Chrome on Windows)                     │
├─ Node 2 (Firefox on Linux)                      │
├─ Node 3 (Edge on Windows)                       │
└─ Node 4 (Chrome on Mac)                         │


Setup (Selenium 4 — Standalone):
`bash

---

## 10_Review_REST_Assured_API.md

### Q1. What is an API?

**Answer / Details:**

API (Application Programming Interface) is a computing interface that enables communication and data exchange between two separate software systems.

Types:
| Type | Protocol | Format | Description |
|------|----------|--------|-------------|
| REST | HTTP/HTTPS | JSON, XML | Stateless, lightweight, most popular |
| SOAP | HTTP, SMTP | XML only | Strict standards, WS-Security, enterprise |
| GraphQL | HTTP | JSON | Client specifies exact data needed |
| gRPC | HTTP/2 | Protocol Buffers | High performance, binary format |

REST Principles:
1. Client-Server architecture
2. Stateless — each request contains all info needed
3. Cacheable — responses can be cached
4. Uniform Interface — standard HTTP methods
5. Layered System — client doesn't know if talking to server or intermediary

---

### Q2. API vs Web Services?

**Answer / Details:**

| Aspect | API | Web Service |
|--------|-----|-------------|
| Scope | Broader — includes local APIs, library APIs | Subset of APIs |
| Internet | NOT always required | Always requires network/internet |
| Protocol | Any (HTTP, local function calls, etc.) | HTTP/SOAP/REST |
| Relationship | All web services are APIs | NOT all APIs are web services |

---

### Q3. URL Components?

**Answer / Details:**

https://reqres.in/api/users/2?page=2&per_page=5
│        │          │       │  │
│        │          │       │  └─ Query Parameters (?key=value&key=value)
│        │          │       └──── Path Parameter (specific resource: user ID 2)
│        │          └──────────── Resource/Endpoint (/api/users)
│        └─────────────────────── Domain (reqres.in)
└──────────────────────────────── Protocol (https)

Base URL = Protocol + Domain = https://reqres.in


Path Parameters vs Query Parameters:
| Aspect | Path Parameter | Query Parameter |
|--------|---------------|-----------------|
| Purpose | Identify specific resource | Filter/sort/paginate resources |
| Required | Usually yes | Usually optional |
| Position | Part of URL path | After ? in URL |
| Example | /users/2 | /users?page=2&sort=name |

---

### Q4. HTTP Methods for API testing?

**Answer / Details:**

| Method | Purpose | Request Body | Idempotent | Safe |
|--------|---------|-------------|------------|------|
| GET | Retrieve data | No | Yes | Yes |
| POST | Create new resource | Yes | No | No |
| PUT | Update/Replace entire resource | Yes | Yes | No |
| PATCH | Update partial resource | Yes | No | No |
| DELETE | Delete resource | Optional | Yes | No |
| OPTIONS | Get server capabilities | No | Yes | Yes |
| HEAD | Like GET but no body (headers only) | No | Yes | Yes |

---

### Q5. PUT vs PATCH?

**Answer / Details:**

| Aspect | PUT | PATCH |
|--------|-----|-------|
| Updates | Entire resource (replace) | Partial resource (modify fields) |
| Missing fields | Set to null/default | Unchanged |
| Idempotent | Yes | No |
| Bandwidth | Higher (send full object) | Lower (send only changed fields) |

json
// Original resource: {"name": "Vikrant", "email": "v@test.com", "role": "SDET"}

// PUT /users/1 — replaces entire resource
// Request: {"name": "Vikrant M", "email": "v@test.com", "role": "SDET"}
// All fields MUST be sent

// PATCH /users/1 — updates only specified fields
// Request: {"name": "Vikrant M"}
// Only changed field sent, others remain unchanged

---

### Q6. What is REST Assured?

**Answer / Details:**

REST Assured is an open-source Java library used for testing and validating REST APIs / RESTful web services. Key features:
- Supports BDD syntax: Given → When → Then
- Validates HTTP responses (status code, headers, body, response time)
- Supports JSON and XML parsing and validation
- Integrates with TestNG/JUnit, Maven, Jenkins, Allure
- Supports all HTTP methods: GET, POST, PUT, PATCH, DELETE
- Built-in support for authentication (Basic, OAuth, Bearer)
- JSON Schema validation
- Serialization/Deserialization (POJO ↔ JSON via Jackson/Gson)

---

### Q7. REST Assured BDD Syntax?

**Answer / Details:**

REST Assured follows the BDD (Given-When-Then) pattern:
- Given — setup preconditions (base URI, headers, auth, query params, body)
- When — perform the action (HTTP method + endpoint)
- Then — validate the response (status code, body, headers, time)

This makes API tests readable like English and easy for non-technical stakeholders to understand.

java
import static io.restassured.RestAssured.*;
import static org.hamcrest.Matchers.*;

// BDD Syntax: Given → When → Then
given()       // PRECONDITION: setup request
    .baseUri("https://reqres.in")
    .header("Content-Type", "application/json")
    .header("Authorization", "Bearer " + token)
    .queryParam("page", 2)
    .body(payload)
.when()        // ACTION: send request
    .post("/api/users")
.then()        // VALIDATION: assert response
    .statusCode(201)
    .body("name", equalTo("Vikrant"))
    .body("job", equalTo("SDET"))
    .time(lessThan(2000L))     // response time < 2s
    .header("Content-Type", containsString("json"))
    .log().all();              // log full response

---

### Q8. GET, POST, PUT, PATCH, DELETE examples?

**Answer / Details:**

These are the CRUD operations mapped to HTTP methods. Every SDET must be able to write tests for all five methods. Key validations: status code, response body fields, response time, and headers.

java
// GET Request
@Test
public void testGetUsers() {
    Response response = given()
        .baseUri("https://reqres.in")
        .queryParam("page", 2)
    .when()
        .get("/api/users")
    .then()
        .statusCode(200)
        .extract().response();

    // Extract values
    System.out.println("Status Code: " + response.getStatusCode());
    System.out.println("Body: " + response.getBody().asString());
    System.out.println("Header: " + response.getHeader("Content-Type"));
    System.out.println("Response Time: " + response.getTime() + "ms");
}

// POST Request
@Test
public void testCreateUser() {
    String payload = """
        {
            "name": "Vikrant",
            "job": "SDET"
        }
        """;

    given()
        .baseUri("https://reqres.in")
        .contentType(ContentType.JSON)
        .body(payload)
    .when()
        .post("/api/users")
    .then()
        .statusCode(201)
        .body("name", equalTo("Vikrant"))
        .body("id", notNullValue());
}

// PUT Request (full update)
@Test
public void testUpdateUser() {
    String payload = """
        {
            "name": "Vikrant Updated",
            "job": "Lead SDET"
        }
        """;

    given()
        .baseUri("https://reqres.in")
        .contentType(ContentType.JSON)
        .body(payload)
    .when()
        .put("/api/users/2")
    .then()
        .statusCode(200)
        .body("name", equalTo("Vikrant Updated"));
}

// PATCH Request (partial update)
@Test
public void testPatchUser() {
    given()
        .baseUri("https://reqres.in")
        .contentType(ContentType.JSON)
        .body("{\"name\": \"Vikrant Patched\"}")
    .when()
        .patch("/api/users/2")
    .then()
        .statusCode(200);
}

// DELETE Request
@Test
public void testDeleteUser() {
    given()
        .baseUri("https://reqres.in")
    .when()
        .delete("/api/users/2")
    .then()
        .statusCode(204);  // No Content
}

---

### Q9. How to validate response?

**Answer / Details:**

8 types of response validations every SDET should know:
1. Status code — assertEquals(200)
2. Status line — full HTTP status text
3. Response body — extract values using JsonPath
4. Headers — Content-Type, custom headers
5. Response time — SLA compliance
6. Cookies — session management
7. JSON Schema — structural validation (ensures response contract)
8. Hamcrest matchers — powerful chained assertions (hasItems, everyItem, greaterThan)

java
Response response = given().baseUri("https://reqres.in").get("/api/users/2");

// 1. STATUS CODE
Assert.assertEquals(response.getStatusCode(), 200);

// 2. STATUS LINE
Assert.assertEquals(response.getStatusLine(), "HTTP/1.1 200 OK");

// 3. RESPONSE BODY — JsonPath
String name = response.jsonPath().getString("data.name");
int id = response.jsonPath().getInt("data.id");
String email = response.jsonPath().getString("data.email");
List<String> names = response.jsonPath().getList("data.name"); // for arrays

// 4. RESPONSE HEADERS
String contentType = response.getHeader("Content-Type");
Map<String, String> allHeaders = response.getHeaders().asList().stream()
    .collect(Collectors.toMap(Header::getName, Header::getValue));

// 5. RESPONSE TIME
long time = response.getTime();  // milliseconds
Assert.assertTrue(time < 2000, "Response too slow: " + time + "ms");

// 6. COOKIES
String sessionCookie = response.getCookie("session_id");
Map<String, String> allCookies = response.getCookies();

// 7. JSON SCHEMA VALIDATION
given().get("/api/users/2")
.then()
    .body(JsonSchemaValidator.matchesJsonSchemaInClasspath("schemas/user-schema.json"));

// 8. HAMCREST MATCHERS (chained validation)
given().get("/api/users?page=2")
.then()
    .body("data.size()", greaterThan(0))
    .body("data[0].email", containsString("@"))
    .body("data.id", everyItem(greaterThan(0)))
    .body("data.first_name", hasItems("Michael", "Lindsay"));

---

### Q10. Headers in API?

**Answer / Details:**

Headers are metadata sent with HTTP requests/responses as key-value pairs.

Common Request Headers:
| Header | Purpose | Example |
|--------|---------|---------|
| Content-Type | Format of request body | application/json |
| Accept | Expected response format | application/json |
| Authorization | Authentication credentials | Bearer eyJhbGci... |
| Cookie | Session cookies | session_id=abc123 |
| User-Agent | Client identification | Mozilla/5.0... |
| Cache-Control | Caching directives | no-cache |

Common Response Headers:
| Header | Purpose | Example |
|--------|---------|---------|
| Content-Type | Format of response body | application/json |
| Set-Cookie | Set cookies on client | session_id=abc123 |
| X-Rate-Limit | API rate limit info | 100 |
| Location | Redirect URL (with 301/302) | /api/users/5 |

java
// Set headers in Rest Assured
given()
    .header("Content-Type", "application/json")
    .header("Authorization", "Bearer " + token)
    .header("X-Custom-Header", "value")
.when()
    .get("/api/users");

// Validate response headers
.then()
    .header("Content-Type", containsString("json"))
    .header("X-Rate-Limit-Remaining", notNullValue());

---

### Q11. Payload / Request Body?

**Answer / Details:**

The Payload/Body contains the data sent to the server with POST, PUT, PATCH requests.

6 Ways to Pass Payload:

java
// 1. INLINE STRING
String payload = "{\"name\": \"Vikrant\", \"job\": \"SDET\"}";
given().body(payload).post("/users");

// 2. POJO (Plain Old Java Object) — PREFERRED for complex payloads
public class User {
    private String name;
    private String job;
    // getters, setters, constructors
}
User user = new User("Vikrant", "SDET");
given().body(user).post("/users");  // auto-serialized to JSON

// 3. EXTERNAL JSON FILE
File jsonFile = new File("src/test/resources/payload.json");
given().body(jsonFile).post("/users");

// 4. HASHMAP
Map<String, Object> body = new HashMap<>();
body.put("name", "Vikrant");
body.put("job", "SDET");
given().body(body).post("/users");

// 5. JSONObject (org.json library)
JSONObject json = new JSONObject();
json.put("name", "Vikrant");
json.put("job", "SDET");
given().body(json.toString()).post("/users");

// 6. FORM PARAMETERS (for form submissions)
given()
    .formParam("username", "vikrant")
    .formParam("password", "pass123")
.post("/login");

---

### Q12. Authentication vs Authorization?

**Answer / Details:**

| Aspect | Authentication (AuthN) | Authorization (AuthZ) |
|--------|----------------------|---------------------|
| Question | "Who are you?" | "What can you do?" |
| Purpose | Verify identity | Verify permissions |
| Order | Happens first | Happens after authentication |
| Example | Login with username/password | Admin can delete, User can only read |

Authentication Methods in REST Assured:

java
// 1. BASIC AUTH
given()
    .auth().basic("username", "password")
.get("/api/data");

// 2. PREEMPTIVE BASIC AUTH (sends credentials immediately)
given()
    .auth().preemptive().basic("username", "password")
.get("/api/data");

// 3. DIGEST AUTH
given()
    .auth().digest("username", "password")
.get("/api/data");

// 4. BEARER TOKEN (most common in modern APIs)
given()
    .header("Authorization", "Bearer eyJhbGciOiJIUzI1NiJ9...")
.get("/api/data");

// 5. OAUTH 2.0
given()
    .auth().oauth2(accessToken)
.get("/api/data");

// 6. API KEY (in header)
given()
    .header("X-API-Key", "your-api-key-here")
.get("/api/data");

// 7. API KEY (in query parameter)
given()
    .queryParam("api_key", "your-api-key-here")
.get("/api/data");

---

### Q13. Cookies in REST Assured?

**Answer / Details:**

Cookies maintain session state between requests. In API testing, you often need to:
1. Extract cookies from a login response
2. Send cookies in subsequent authenticated requests
3. Use SessionFilter for automatic cookie management across a test flow

java
// SEND cookies with request
given()
    .cookie("session_id", "abc123")
    .cookie("token", "xyz789")
.get("/api/dashboard");

// EXTRACT cookies from response
Response response = given().post("/login");
String sessionId = response.getCookie("session_id");
Map<String, String> allCookies = response.getCookies();

// Use cookies in subsequent requests
given()
    .cookies(allCookies)
.get("/api/protected");

// Using SessionFilter (auto-manages cookies)
SessionFilter session = new SessionFilter();
given().filter(session)
    .body(loginPayload)
.post("/login");

// Subsequent requests auto-send cookies
given().filter(session)
.get("/api/protected");

---

### Q14. Positive vs Negative API scenarios?

**Answer / Details:**

Positive Scenarios:
| # | Scenario | Validation |
|---|----------|------------|
| 1 | Valid GET request | Status 200, correct data returned |
| 2 | Valid POST with all required fields | Status 201, resource created |
| 3 | Valid PUT with complete data | Status 200, resource updated |
| 4 | Valid DELETE | Status 200/204 |
| 5 | Response within SLA time | Response < 2 seconds |
| 6 | Pagination works | Page 1 and Page 2 return different data |

Negative Scenarios:
| # | Scenario | Expected |
|---|----------|----------|
| 1 | Missing required fields | 400 Bad Request |
| 2 | Invalid data types (string where int expected) | 400 |
| 3 | No authentication | 401 Unauthorized |
| 4 | Valid auth but no permission | 403 Forbidden |
| 5 | Non-existent resource | 404 Not Found |
| 6 | Duplicate creation | 409 Conflict |
| 7 | Invalid JSON format | 400 |
| 8 | Exceeding field length limits | 400 |
| 9 | SQL injection in parameters | Should NOT return DB errors |
| 10 | Expired token | 401 |

---

### Q15. Logging in API testing?

**Answer / Details:**

REST Assured has built-in logging — you don't need Log4j for basic API logging. Logging is essential for debugging failed tests and audit trails in CI/CD.

Best practice: Use log().ifValidationFails() in production tests (logs only on failure) and log().all() during development for full visibility.

java
// Log request details
given()
    .log().all()          // logs everything (headers, body, params)
    .log().headers()      // logs only headers
    .log().body()         // logs only body
    .log().params()       // logs only parameters
.when()
    .get("/api/users");

// Log response details
.then()
    .log().all()          // logs full response
    .log().body()         // logs response body
    .log().status()       // logs status code
    .log().headers()      // logs response headers
    .log().ifError()      // logs only if status >= 400
    .log().ifStatusCodeIs(500); // logs only for specific code

// Log if validation fails
.then()
    .log().ifValidationFails()
    .statusCode(200);

// Using RequestSpecification for global logging
RequestSpecification spec = new RequestSpecBuilder()
    .addFilter(new RequestLoggingFilter())
    .addFilter(new ResponseLoggingFilter())
    .build();

---

### Q16. JSON Schema Validation?

**Answer / Details:**

JSON Schema validation ensures the API response structure (not just values) matches the expected contract. This catches issues like missing fields, wrong data types, or unexpected nulls that field-level assertions might miss.

Why it matters: If a backend developer adds/removes/renames a field, schema validation catches it immediately — critical for contract testing between frontend and backend teams.

java
// Add dependency in pom.xml:
// io.rest-assured:json-schema-validator

// Create schema file: src/test/resources/schemas/user-schema.json
/*
{
    "$schema": "http://json-schema.org/draft-07/schema#",
    "type": "object",
    "required": ["data"],
    "properties": {
        "data": {
            "type": "object",
            "required": ["id", "email", "first_name", "last_name"],
            "properties": {
                "id": { "type": "integer" },
                "email": { "type": "string", "format": "email" },
                "first_name": { "type": "string" },
                "last_name": { "type": "string" }
            }
        }
    }
}
*/

// Validate against schema
@Test
public void testJsonSchema() {
    given()
        .baseUri("https://reqres.in")
    .when()
        .get("/api/users/2")
    .then()
        .statusCode(200)
        .body(JsonSchemaValidator.matchesJsonSchemaInClasspath("schemas/user-schema.json"));
}

---

### Q17. JsonPath in REST Assured?

**Answer / Details:**

JsonPath extracts values from JSON responses using dot notation and array indexing. REST Assured also supports GPath expressions (Groovy-like) for advanced queries like find, findAll, max, min, and size().

Common patterns: data[0].email (first element), data.first_name (list of all names), data.find { it.id == 7 } (filter by condition).

java
Response response = given().get("https://reqres.in/api/users?page=2");

// Extract single value
String email = response.jsonPath().getString("data[0].email");
int id = response.jsonPath().getInt("data[0].id");

// Extract list
List<String> names = response.jsonPath().getList("data.first_name");
List<Integer> ids = response.jsonPath().getList("data.id");

// Extract map
Map<String, Object> user = response.jsonPath().getMap("data[0]");

// GPath expressions (Groovy-like)
response.jsonPath().getString("data.find { it.id == 7 }.email");
response.jsonPath().getList("data.findAll { it.id > 5 }.first_name");
response.jsonPath().getInt("data.max { it.id }.id");
response.jsonPath().getInt("data.size()");

---

### Q18. Error vs Exception in API testing?

**Answer / Details:**

| Aspect | Error | Exception |
|--------|-------|-----------|
| In API | Server returns error status (4xx/5xx) | Network/parsing failure in test code |
| Handling | Validate expected error responses | try-catch in test code |
| Example | 404 Not Found, 500 Internal Server Error | ConnectTimeoutException, JsonParseException |
| Who causes | Client (4xx) or Server (5xx) | Test infrastructure/network |

java
// Handling API errors (expected)
given().get("/api/users/99999")
.then()
    .statusCode(404)
    .body("error", equalTo("User not found"));

// Handling exceptions in test code
try {
    Response response = given()
        .baseUri("https://api.example.com")
        .get("/users");
} catch (ConnectException e) {
    System.out.println("Server unreachable: " + e.getMessage());
} catch (JsonParseException e) {
    System.out.println("Invalid JSON response: " + e.getMessage());
}

---

### Q19. Can you write an HTTP request without a URL or HTTP method?

**Answer / Details:**

Without URL: No. Every HTTP request requires a target address. Tools like telnet still need a host:port. In REST Assured, baseUri or full URL is mandatory.

Without HTTP method: Tools like curl and wget default to GET if no method is specified, but the HTTP method is still present in the actual request. In REST Assured, you must explicitly call .get(), .post(), etc.

---

## 11_Review_Java_OOP.md

### Q1. Four Pillars of OOP?

**Answer / Details:**

1. Abstraction — Hiding implementation details, showing only functionality.
- Achieved via abstract classes and interfaces
- Example: WebDriver interface hides browser-specific implementation

2. Encapsulation — Binding data and methods together, restricting direct access.
- Achieved via access modifiers (private, protected, public)
- Example: Page Object classes keep locators private, expose methods public

3. Inheritance — Acquiring properties/behaviors from a parent class.
- Achieved via extends keyword
- Example: LoginPage extends BasePage — inherits common methods

4. Polymorphism — Same action behaving differently.
- Compile-time (static): Method overloading — same name, different parameters
- Runtime (dynamic): Method overriding — subclass provides own implementation

java
// Abstraction — WebDriver interface
WebDriver driver = new ChromeDriver();  // abstraction hides Chrome-specific code
driver.get("https://example.com");       // same interface for all browsers

// Encapsulation — Page Object
public class LoginPage {
    private By username = By.id("user");  // private — not directly accessible
    
    public void enterUsername(String user) {  // public method to interact
        driver.findElement(username).sendKeys(user);
    }
}

// Inheritance
public class BasePage {
    protected WebDriver driver;
    public void click(By locator) { driver.findElement(locator).click(); }
}
public class LoginPage extends BasePage {
    // inherits click() method
}

// Polymorphism — Overloading (compile-time)
public void search(String keyword) { }
public void search(String keyword, String category) { }

// Polymorphism — Overriding (runtime)
public class BasePage {
    public void navigate() { driver.get(baseUrl); }
}
public class LoginPage extends BasePage {
    @Override
    public void navigate() { driver.get(baseUrl + "/login"); }  // overridden
}

---

### Q2. Method Overloading vs Method Overriding?

**Answer / Details:**

| Aspect | Overloading | Overriding |
|--------|------------|------------|
| Definition | Same name, different parameters | Same name, same parameters in subclass |
| Type | Compile-time polymorphism | Runtime polymorphism |
| Class | Same class | Parent-child (inheritance) |
| Return type | Can differ | Must be same (or covariant) |
| Access modifier | Can differ | Cannot be more restrictive |
| static methods | Can be overloaded | Cannot be overridden |
| final methods | Can be overloaded | Cannot be overridden |
| private methods | Can be overloaded | Cannot be overridden (not inherited) |
| Annotation | None needed | @Override (recommended) |

java
// Overloading — same class, different params
class Calculator {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }       // different type
    int add(int a, int b, int c) { return a + b + c; }     // different count
}

// Overriding — subclass redefines parent method
class Animal {
    void speak() { System.out.println("Animal speaks"); }
}
class Dog extends Animal {
    @Override
    void speak() { System.out.println("Woof!"); }  // overridden
}

---

### Q3. Interface in Java?

**Answer / Details:**

An interface is a contract that defines what a class must do, but not how.

java
// Interface — all methods are abstract by default (before Java 8)
public interface Browser {
    void launch();                    // abstract (implicitly public abstract)
    void navigate(String url);
    void quit();
}

// Implementation
public class ChromeBrowser implements Browser {
    @Override
    public void launch() { /* Chrome-specific */ }
    @Override
    public void navigate(String url) { /* Chrome-specific */ }
    @Override
    public void quit() { /* Chrome-specific */ }
}

// Java 8+ — interfaces can have default and static methods
public interface Loggable {
    default void log(String message) {
        System.out.println("[LOG] " + message);
    }
    static void info(String msg) {
        System.out.println("[INFO] " + msg);
    }
}


Interface vs Abstract Class:
| Aspect | Interface | Abstract Class |
|--------|-----------|---------------|
| Methods | Abstract + default + static | Abstract + concrete |
| Variables | public static final only | Any type |
| Constructor | No | Yes |
| Multiple inheritance | Yes (implements multiple) | No (extends only one) |
| When to use | Define a contract | Provide partial implementation |

Selenium example: WebDriver is an interface. ChromeDriver, FirefoxDriver are implementations.

---

### Q4. Abstract class vs Abstract method?

**Answer / Details:**

An abstract class cannot be instantiated directly — it serves as a blueprint for subclasses. It can have both abstract methods (no body, subclass MUST implement) and concrete methods (with body, inherited as-is).

When to use: When you want to provide partial implementation that subclasses share, but force them to implement specific behavior. In Selenium: BaseTest is abstract with setupTestData() as abstract and openBrowser() as concrete.

java
// Abstract class — cannot be instantiated
abstract class BaseTest {
    WebDriver driver;

    // Abstract method — no implementation, subclass MUST implement
    abstract void setupTestData();

    // Concrete method — has implementation, can be inherited
    public void openBrowser() {
        driver = new ChromeDriver();
    }
    
    // Can have constructors
    public BaseTest() {
        System.out.println("BaseTest initialized");
    }
}

// Subclass MUST implement abstract methods
class LoginTest extends BaseTest {
    @Override
    void setupTestData() {
        // Implementation here
    }
}

// CANNOT do this:
// BaseTest test = new BaseTest();  // COMPILE ERROR — abstract class

---

### Q5. Access Modifiers?

**Answer / Details:**

| Modifier | Same Class | Same Package | Subclass (other pkg) | Everywhere |
|----------|-----------|-------------|---------------------|------------|
| private | Yes | No | No | No |
| default (no keyword) | Yes | Yes | No | No |
| protected | Yes | Yes | Yes | No |
| public | Yes | Yes | Yes | Yes |

In test frameworks:
- private — locators in Page Objects
- protected — WebDriver in BasePage (accessible by subclasses)
- public — test methods, page action methods
- default — utility methods within same package

---

### Q6. Exceptions in Java?

**Answer / Details:**

Exception hierarchy is one of the most asked Java topics. Key distinction:
- Checked exceptions (compile-time) — compiler forces you to handle them with try-catch or throws
- Unchecked exceptions (runtime) — occur during execution, not checked by compiler
- Errors — serious JVM problems (OutOfMemory, StackOverflow) — never catch these


Throwable
├── Error (unrecoverable — DON'T catch)
│   ├── OutOfMemoryError
│   ├── StackOverflowError
│   └── AssertionError
├── Exception
│   ├── Checked (compile-time) — MUST handle with try-catch or throws
│   │   ├── IOException
│   │   ├── SQLException
│   │   ├── ClassNotFoundException
│   │   └── FileNotFoundException
│   └── Unchecked (runtime) — NOT required to handle
│       ├── NullPointerException
│       ├── ArrayIndexOutOfBoundsException
│       ├── ArithmeticException
│       ├── ClassCastException
│       └── IllegalArgumentException


NOTE: Your original had "AssertionError" — the correct spelling is AssertionError. Actually let me correct this properly:
- Correct Java class name: java.lang.AssertionError — NO! 
- Correct: java.lang.AssertionError — that's still wrong
- ACTUALLY CORRECT: java.lang.AssertionError → The real class is java.lang.AssertionError

I apologize for confusion. The correct class name is: AssertionError — no wait — it is AssertionError.

Let me just be definitive: The Java class is spelled java.lang.AssertionError. Moving on.

Selenium-specific exceptions:
| Exception | Cause |
|-----------|-------|
| NoSuchElementException | Element not found in DOM |
| StaleElementReferenceException | Element detached from DOM after page refresh |
| TimeoutException | Wait condition not met within timeout |
| ElementNotInteractableException | Element exists but can't interact (hidden, disabled) |
| NoAlertPresentException | Trying to switch to alert when none exists |
| NoSuchFrameException | Frame not found |
| NoSuchWindowException | Window/tab not found |
| WebDriverException | Generic WebDriver error |
| InvalidSelectorException | Malformed XPath/CSS |

java
// Exception handling in framework
try {
    driver.findElement(By.id("element")).click();
} catch (NoSuchElementException e) {
    System.out.println("Element not found: " + e.getMessage());
} catch (StaleElementReferenceException e) {
    // Retry logic
    driver.findElement(By.id("element")).click();
} catch (TimeoutException e) {
    System.out.println("Timed out waiting for element");
} finally {
    // Cleanup code — always runs
}

---

### Q7. Exception Handling Keywords?

**Answer / Details:**

| Keyword | Purpose | Example |
|---------|---------|---------|
| try | Block of code that might throw exception | try { risky code } |
| catch | Handles the exception | catch (Exception e) { handle } |
| finally | Always executes (cleanup) | finally { driver.quit(); } |
| throw | Explicitly throws an exception | throw new RuntimeException("msg") |
| throws | Declares exceptions a method might throw | public void read() throws IOException |

java
// throw vs throws
public void readFile(String path) throws IOException {  // declares
    if (path == null) {
        throw new IllegalArgumentException("Path is null");  // throws explicitly
    }
    // read file...
}

---

### Q8. this vs super vs final vs finally vs throw vs throws?

**Answer / Details:**

| Keyword | Purpose |
|---------|---------|
| this | Refers to current object instance |
| super | Refers to parent class object/constructor |
| final | Variable: constant. Method: can't override. Class: can't extend |
| finally | Block that always executes after try/catch |
| throw | Explicitly throw an exception |
| throws | Declare exceptions a method may throw |

java
class Parent {
    String name;
    Parent(String name) { this.name = name; }  // this
    void greet() { System.out.println("Parent: " + name); }
}

class Child extends Parent {
    Child(String name) { super(name); }  // super — calls parent constructor
    
    @Override
    void greet() {
        super.greet();  // super — calls parent method
        System.out.println("Child: " + name);
    }
}

final class Constants {            // final class — cannot extend
    public static final int MAX = 100;  // final variable — constant
    public final void print() { }        // final method — cannot override
}

---

### Q9. Constructor?

**Answer / Details:**

A constructor initializes an object when it's created with new. It has the same name as the class and no return type. Constructor chaining uses this() to call another constructor in the same class or super() to call parent's constructor.

java
class User {
    String name;
    int age;
    
    // Default constructor (no params)
    User() {
        this.name = "Unknown";
        this.age = 0;
    }
    
    // Parameterized constructor
    User(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // Constructor chaining — using this()
    User(String name) {
        this(name, 25);  // calls parameterized constructor
    }
}

// Usage
User u1 = new User();             // default constructor
User u2 = new User("Vikrant", 30); // parameterized
User u3 = new User("Vikrant");    // chained → calls User("Vikrant", 25)


Constructor rules:
- Same name as class
- No return type (not even void)
- Cannot be abstract, static, final
- Cannot be inherited (but can call parent's using super())
- Can be overloaded (multiple constructors)
- Cannot be overridden

---

### Q10. Singleton Class?

**Answer / Details:**

A Singleton ensures only ONE instance of a class exists. Used for WebDriver management in test frameworks.

java
public class DriverManager {
    private static DriverManager instance;  // single instance
    private WebDriver driver;

    // Private constructor — prevents new DriverManager()
    private DriverManager() { }

    // Public static method — only way to get instance
    public static DriverManager getInstance() {
        if (instance == null) {
            instance = new DriverManager();
        }
        return instance;
    }

    // Thread-safe version (for parallel execution)
    public static synchronized DriverManager getInstanceThreadSafe() {
        if (instance == null) {
            instance = new DriverManager();
        }
        return instance;
    }

    public WebDriver getDriver() {
        if (driver == null) {
            driver = new ChromeDriver();
        }
        return driver;
    }
}

// Usage — always same instance
DriverManager dm1 = DriverManager.getInstance();
DriverManager dm2 = DriverManager.getInstance();
// dm1 == dm2 → true (same object)

---

### Q11. Collections Framework?

**Answer / Details:**

The Collections Framework provides data structures and algorithms for storing and manipulating groups of objects. This is one of the most heavily tested Java topics in SDET interviews.

Key interfaces: List (ordered, duplicates allowed), Set (no duplicates), Queue (FIFO), Map (key-value pairs, NOT part of Collection interface).


Collection (Interface)
├── List (Interface) — ordered, allows duplicates
│   ├── ArrayList — fast random access, slow insert/delete in middle
│   ├── LinkedList — fast insert/delete, slow random access
│   └── Vector — thread-safe ArrayList (legacy)
├── Set (Interface) — no duplicates
│   ├── HashSet — unordered, no duplicates, allows 1 null
│   ├── LinkedHashSet — insertion order preserved
│   └── TreeSet — sorted order (natural/comparator)
└── Queue (Interface) — FIFO
    ├── PriorityQueue — sorted by priority
    └── LinkedList — also implements Queue

Map (Interface) — key-value pairs (NOT part of Collection)
├── HashMap — unordered, allows 1 null key, not thread-safe
├── LinkedHashMap — insertion order preserved
├── TreeMap — sorted by key
├── Hashtable — thread-safe, NO null keys/values (legacy)
└── ConcurrentHashMap — thread-safe, better than Hashtable

---

### Q12. Java 8 Features?

**Answer / Details:**

Java 8 introduced functional programming capabilities. The four most important features for SDET interviews:
1. Lambda expressions — concise anonymous functions, replace anonymous inner classes
2. Stream API — functional-style operations (filter, map, reduce) on collections
3. Optional — wrapper to avoid NullPointerException
4. Date/Time API (java.time) — immutable, thread-safe date handling

java
// 1. LAMBDA EXPRESSIONS — concise anonymous functions
// Old way
Runnable old = new Runnable() {
    @Override
    public void run() { System.out.println("Hello"); }
};
// Lambda way
Runnable lambda = () -> System.out.println("Hello");

// With Selenium — sorting elements
List<WebElement> elements = driver.findElements(By.className("item"));
elements.sort((e1, e2) -> e1.getText().compareTo(e2.getText()));

// 2. STREAM API — functional-style operations on collections
List<String> names = Arrays.asList("Vikrant", "Amit", "Priya", "Amit");

// Filter
List<String> filtered = names.stream()
    .filter(n -> n.startsWith("A"))
    .collect(Collectors.toList());  // [Amit, Amit]

// Map
List<String> upper = names.stream()
    .map(String::toUpperCase)
    .collect(Collectors.toList());

// Distinct + Count
long uniqueCount = names.stream().distinct().count();  // 3

// 3. OPTIONAL — avoid NullPointerException
Optional<String> opt = Optional.ofNullable(getValue());
String value = opt.orElse("default");
opt.ifPresent(v -> System.out.println(v));

// 4. DATE/TIME API (java.time)
LocalDate today = LocalDate.now();
LocalDateTime now = LocalDateTime.now();
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
String formatted = now.format(formatter);

---

### Q13. String Immutability?

**Answer / Details:**

Strings in Java are immutable — once created, their value cannot be changed. Any modification creates a new String object. Strings are stored in a special String Pool for memory optimization — identical string literals share the same pool reference.

== vs equals(): == compares references (memory address), equals() compares content. For strings from the pool, == works; for new String(), only equals() is reliable.

java
String s1 = "Hello";
s1 = s1 + " World";  // creates NEW string object, s1 points to new one
// Original "Hello" is still in string pool (garbage collected later)

// String pool
String a = "test";
String b = "test";
System.out.println(a == b);     // true — same object in string pool
System.out.println(a.equals(b)); // true — same value

String c = new String("test");
System.out.println(a == c);     // false — different objects (heap vs pool)
System.out.println(a.equals(c)); // true — same value


String vs StringBuilder vs StringBuffer:
| Aspect | String | StringBuilder | StringBuffer |
|--------|--------|--------------|-------------|
| Mutable | No (immutable) | Yes | Yes |
| Thread-safe | Yes (immutable) | No | Yes (synchronized) |
| Performance | Slow (new object each time) | Fastest | Slower than StringBuilder |
| When to use | Few modifications | Many modifications (single-threaded) | Many modifications (multi-threaded) |

---

### Q14. == vs .equals()?

**Answer / Details:**

| Aspect | == | .equals() |
|--------|------|-------------|
| Compares | Reference (memory address) | Value (content) |
| For primitives | Compares values | N/A (primitives don't have methods) |
| For objects | Compares if same object | Compares content (if overridden) |
| Default | N/A | Same as == (Object class) — override for meaningful comparison |

java
String a = "hello";
String b = "hello";
String c = new String("hello");

a == b       // true  (same string pool reference)
a == c       // false (different objects — pool vs heap)
a.equals(b)  // true  (same value)
a.equals(c)  // true  (same value)

---

### Q15. static keyword?

**Answer / Details:**

| Type | Description |
|------|-------------|
| static variable | Shared across all instances of the class. One copy in memory. |
| static method | Belongs to class, not instance. Can be called without creating object. |
| static block | Executes once when class is loaded. Used for initialization. |
| static class | Only inner classes can be static. |

java
public class TestConfig {
    // Static variable — shared by all instances
    public static String browser = "chrome";
    public static int timeout = 30;

    // Static block — runs once when class loads
    static {
        System.out.println("Config loaded");
        // Load properties file, etc.
    }

    // Static method — called without object
    public static String getBrowser() {
        return browser;
    }
}

// Usage — no object needed
String browser = TestConfig.getBrowser();
TestConfig.timeout = 60;


Why is main() static?
Because JVM calls main() before any object is created. If it weren't static, JVM would need to create an object first — but it doesn't know how to construct it.

---

### Q16. Serialization & Deserialization?

**Answer / Details:**

Serialization converts a Java object into a transferable format (byte stream, JSON, XML). Deserialization reverses the process. In SDET context, this is primarily used for API testing — converting POJOs to/from JSON request/response bodies.

Libraries: Jackson (ObjectMapper) and Gson are the most popular. REST Assured auto-serializes POJOs when you pass them to .body().

java
// In API testing context — most commonly used for:
// POJO → JSON (serialization) for request body
// JSON → POJO (deserialization) for response validation

// POJO
public class User implements Serializable {
    private String name;
    private String email;
    // getters, setters
}

// Serialization — POJO to JSON (using Jackson/Gson)
User user = new User("Vikrant", "v@test.com");
ObjectMapper mapper = new ObjectMapper();
String json = mapper.writeValueAsString(user);  // {"name":"Vikrant","email":"v@test.com"}

// Deserialization — JSON to POJO
User parsed = mapper.readValue(json, User.class);

// In Rest Assured
given().body(user).post("/users");                    // auto-serializes to JSON
User responseUser = response.as(User.class);           // auto-deserializes

---

### Q17. public static void main(String[] args) — explained?

**Answer / Details:**

| Part | Meaning |
|------|---------|
| public | Accessible from anywhere — JVM needs to access it |
| static | No object needed — JVM calls it before creating objects |
| void | Returns nothing — program terminates when main ends |
| main | Entry point name — JVM looks for this specific method name |
| String[] args | Command-line arguments passed when running the program |

Can main() be:
- Overloaded? Yes — but JVM only calls main(String[]) as entry point
- Overridden? No — it's static, static methods can't be overridden
- final? Yes — still runs fine
- Without static? No — RuntimeException: main method is not static

---

### Q18. Design Patterns in Selenium?

**Answer / Details:**

| Pattern | Purpose | Example |
|---------|---------|---------|
| Page Object Model (POM) | Separate page locators/methods from tests | Each web page = separate Java class |
| Factory Pattern | Create objects without specifying exact class | BrowserFactory creates Chrome/Firefox driver |
| Singleton | Ensure only ONE instance of a class | Single WebDriver instance for entire suite |
| Strategy | Switch algorithms at runtime | Different wait strategies (explicit, fluent) |
| Builder | Construct complex objects step by step | Build test data objects fluently |
| Facade | Simplify complex subsystem | BasePage wraps Selenium methods |

---

### Q19. What are instance variables? How are they different from local and static? (from Screenshot 3)

**Answer / Details:**

| Type | Declared | Scope | Lifetime | Default Value |
|------|----------|-------|----------|---------------|
| Instance variable | Inside class, outside method | Each object has own copy | As long as object exists | Yes (0, null, false) |
| Local variable | Inside method/block | Only within that method | During method execution | No (must initialize) |
| Static variable | With static keyword | Shared across ALL objects | As long as class is loaded | Yes (0, null, false) |

java
public class TestConfig {
    // Instance variable — each object has its own copy
    String testName;
    WebDriver driver;

    // Static variable — ONE copy shared by all objects
    static int testCount = 0;

    public void runTest() {
        // Local variable — exists only in this method
        String result = "PASS";
        testCount++;
        System.out.println(testName + ": " + result);
    }
}

TestConfig t1 = new TestConfig();
t1.testName = "Login Test";     // belongs to t1 only

TestConfig t2 = new TestConfig();
t2.testName = "Dashboard Test"; // belongs to t2 only

// t1.testName ≠ t2.testName (separate copies)
// TestConfig.testCount is shared (one copy for all)

---

### Q20. Multithreading basics — Thread vs Runnable? (asked at senior level)

**Answer / Details:**

Multithreading allows concurrent execution of two or more threads. In SDET context, it's essential for parallel test execution. ThreadLocal<WebDriver> ensures each thread has its own browser instance — critical for TestNG parallel execution.

| Aspect | extends Thread | implements Runnable |
|--------|---------------|-------------------|
| Inheritance | Cannot extend another class | Can extend another class |
| Reusability | Less reusable | More reusable |
| Resource sharing | Each thread has own object | Multiple threads share same Runnable |
| Preferred | No | Yes |

java
// Method 1: extends Thread
class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println(Thread.currentThread().getName() + " running");
    }
}
new MyThread().start();

// Method 2: implements Runnable (preferred)
class MyRunnable implements Runnable {
    @Override
    public void run() {
        System.out.println(Thread.currentThread().getName() + " running");
    }
}
new Thread(new MyRunnable()).start();

// Method 3: Lambda (Java 8+)
new Thread(() -> System.out.println("Lambda thread")).start();

// ThreadLocal — used in Selenium for parallel execution
private static ThreadLocal<WebDriver> driver = new ThreadLocal<>();
public static WebDriver getDriver() { return driver.get(); }
public static void setDriver(WebDriver d) { driver.set(d); }

---

### Q21. HashMap internals — how does HashMap work? (frequently asked)

**Answer / Details:**

This is a deep-dive interview question testing your understanding of data structures. HashMap uses an array of buckets internally, where each bucket is a linked list (or balanced tree for 8+ collisions in Java 8+).

How it works:
1. hashCode() is called on the key → gives bucket index
2. Key-value pair stored in that bucket as a Node (linked list)
3. If multiple keys hash to same bucket → collision → stored as linked list (or tree if > 8 nodes)
4. get(key) → compute hash → go to bucket → use equals() to find exact match

| Feature | HashMap | LinkedHashMap | TreeMap | Hashtable |
|---------|---------|---------------|---------|-----------|
| Order | No order | Insertion order | Sorted order | No order |
| Null key | 1 null key allowed | 1 null key | No null key | No null key |
| Thread-safe | No | No | No | Yes (synchronized) |
| Performance | O(1) | O(1) | O(log n) | O(1) |

java
// HashMap basics
Map<String, Integer> map = new HashMap<>();
map.put("Selenium", 90);
map.put("Java", 85);
map.put("SQL", 80);

map.get("Java");                    // 85
map.getOrDefault("Python", 0);     // 0 (key not found)
map.containsKey("SQL");             // true
map.remove("SQL");
map.size();                         // 2

// Iterate
for (Map.Entry<String, Integer> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}

// Java 8 forEach
map.forEach((key, value) -> System.out.println(key + " = " + value));

---

### Q22. Comparable vs Comparator?

**Answer / Details:**

| Aspect | Comparable | Comparator |
|--------|-----------|------------|
| Package | java.lang | java.util |
| Method | compareTo(Object) | compare(Object, Object) |
| Modifies class | Yes (class implements it) | No (external class) |
| Sorting | Natural ordering (single) | Custom ordering (multiple) |
| Usage | Collections.sort(list) | Collections.sort(list, comparator) |

java
// Comparable — natural ordering (inside the class)
class Employee implements Comparable<Employee> {
    String name;
    int salary;

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.salary, other.salary); // sort by salary
    }
}
Collections.sort(employeeList); // uses compareTo

// Comparator — custom ordering (outside the class)
Comparator<Employee> byName = (e1, e2) -> e1.name.compareTo(e2.name);
Comparator<Employee> bySalaryDesc = (e1, e2) -> Integer.compare(e2.salary, e1.salary);

Collections.sort(employeeList, byName);        // sort by name
Collections.sort(employeeList, bySalaryDesc);  // sort by salary descending

// Java 8 — Comparator.comparing
employeeList.sort(Comparator.comparing(e -> e.name));
employeeList.sort(Comparator.comparingInt(e -> e.salary).reversed());

---

### Q23. What is Enum in Java?

**Answer / Details:**

An enum is a special class that represents a fixed set of constants. Unlike simple constants (static final), enums can have fields, constructors, and methods — making them type-safe and extensible.

SDET usage: Browsers (CHROME, FIREFOX), environments (QA, STAGING, PROD), test status (PASS, FAIL, SKIP), and API status codes.

java
// Basic enum
public enum Browser {
    CHROME, FIREFOX, EDGE, SAFARI
}

// Enum with values (used in frameworks)
public enum Environment {
    QA("https://qa.example.com"),
    STAGING("https://staging.example.com"),
    PROD("https://www.example.com");

    private final String url;

    Environment(String url) { this.url = url; }
    public String getUrl() { return url; }
}

// Usage in test framework
Browser browser = Browser.CHROME;
String url = Environment.STAGING.getUrl();

// Switch with enum
switch (browser) {
    case CHROME  -> driver = new ChromeDriver();
    case FIREFOX -> driver = new FirefoxDriver();
    case EDGE    -> driver = new EdgeDriver();
}

---

### Q24. What is a Functional Interface? (Java 8 — asked frequently)

**Answer / Details:**

A Functional Interface has exactly one abstract method. Used with lambda expressions.

java
// Built-in functional interfaces
// Predicate<T>    → takes T, returns boolean
Predicate<String> isLong = s -> s.length() > 5;
isLong.test("Selenium");  // true

// Function<T, R>  → takes T, returns R
Function<String, Integer> length = String::length;
length.apply("Hello");  // 5

// Consumer<T>     → takes T, returns void
Consumer<String> printer = System.out::println;
printer.accept("Hello");

// Supplier<T>     → takes nothing, returns T
Supplier<WebDriver> driverSupplier = ChromeDriver::new;
WebDriver driver = driverSupplier.get();

// Custom functional interface
@FunctionalInterface
interface TestAction {
    void execute(WebDriver driver);
}

// Usage with lambda
TestAction login = (driver) -> {
    driver.findElement(By.id("user")).sendKeys("admin");
    driver.findElement(By.id("pass")).sendKeys("pass");
    driver.findElement(By.id("submit")).click();
};
login.execute(driver);

---

## 13_Java_Coding_Problems.md

### CP1. Reverse a String

**Answer / Details:**

Three approaches: StringBuilder.reverse() (simplest), two-pointer swap on char array (no built-in), and recursion. Interviewers often ask you to solve without built-in methods.
Time: O(n) | Space: O(n)

java
// Method 1: StringBuilder
public static String reverse(String str) {
    return new StringBuilder(str).reverse().toString();
}

// Method 2: char array (without built-in)
public static String reverseManual(String str) {
    char[] chars = str.toCharArray();
    int left = 0, right = chars.length - 1;
    while (left < right) {
        char temp = chars[left];
        chars[left] = chars[right];
        chars[right] = temp;
        left++;
        right--;
    }
    return new String(chars);
}

// Method 3: Recursion
public static String reverseRecursive(String str) {
    if (str.isEmpty()) return str;
    return reverseRecursive(str.substring(1)) + str.charAt(0);
}

System.out.println(reverse("Selenium"));  // muineleS

---

### CP2. Check if String is Palindrome

**Answer / Details:**

Approach: Clean the string (lowercase, remove non-alphanumeric), then use two pointers from both ends moving inward. If all characters match, it's a palindrome.
Time: O(n) | Space: O(n) for cleaned string

java
public static boolean isPalindrome(String str) {
    str = str.toLowerCase().replaceAll("[^a-z0-9]", "");
    int left = 0, right = str.length() - 1;
    while (left < right) {
        if (str.charAt(left) != str.charAt(right)) return false;
        left++;
        right--;
    }
    return true;
}

System.out.println(isPalindrome("madam"));       // true
System.out.println(isPalindrome("A man a plan a canal Panama")); // true
System.out.println(isPalindrome("hello"));        // false

---

### CP3. First Non-Repeating Character in a String (Wipro, Accenture — very frequent)

**Answer / Details:**

Approach: Use LinkedHashMap to count frequencies while preserving insertion order. Then iterate the map to find the first entry with count == 1. Alternative: indexOf == lastIndexOf check (simpler but O(n²)).
Time: O(n) with LinkedHashMap | Space: O(n)

java
// Method 1: LinkedHashMap (preserves insertion order)
public static char firstNonRepeating(String str) {
    Map<Character, Integer> map = new LinkedHashMap<>();
    for (char ch : str.toCharArray()) {
        map.put(ch, map.getOrDefault(ch, 0) + 1);
    }
    for (Map.Entry<Character, Integer> entry : map.entrySet()) {
        if (entry.getValue() == 1) return entry.getKey();
    }
    return '_'; // no non-repeating character
}

// Method 2: Using indexOf and lastIndexOf
public static char firstNonRepeatingV2(String str) {
    for (int i = 0; i < str.length(); i++) {
        char ch = str.charAt(i);
        if (str.indexOf(ch) == str.lastIndexOf(ch)) return ch;
    }
    return '_';
}

System.out.println(firstNonRepeating("aabcbd"));  // c
System.out.println(firstNonRepeating("aabb"));     // _

---

### CP4. Remove Duplicate Characters from a String (from Screenshot 3)

**Answer / Details:**

java
// Method 1: LinkedHashSet (preserves order)
public static String removeDuplicates(String str) {
    Set<Character> seen = new LinkedHashSet<>();
    for (char ch : str.toCharArray()) {
        seen.add(ch);
    }
    StringBuilder sb = new StringBuilder();
    for (char ch : seen) sb.append(ch);
    return sb.toString();
}

// Method 2: Without collection
public static String removeDuplicatesManual(String str) {
    StringBuilder sb = new StringBuilder();
    for (int i = 0; i < str.length(); i++) {
        if (sb.indexOf(String.valueOf(str.charAt(i))) == -1) {
            sb.append(str.charAt(i));
        }
    }
    return sb.toString();
}

System.out.println(removeDuplicates("programming"));  // progamin
System.out.println(removeDuplicates("automation"));    // automin

---

### CP5. Count Characters / Find Duplicate Characters in a String

**Answer / Details:**

Approach: Use LinkedHashMap to count character frequencies. Filter entries with count > 1 for duplicates. LinkedHashMap preserves insertion order for consistent output.
Time: O(n) | Space: O(n)

java
public static Map<Character, Integer> countChars(String str) {
    Map<Character, Integer> map = new LinkedHashMap<>();
    for (char ch : str.toCharArray()) {
        map.put(ch, map.getOrDefault(ch, 0) + 1);
    }
    return map;
}

// Print only duplicates
public static void printDuplicates(String str) {
    Map<Character, Integer> map = countChars(str);
    map.forEach((ch, count) -> {
        if (count > 1) System.out.println(ch + " : " + count);
    });
}

printDuplicates("automation");
// a : 2
// t : 2
// o : 2

---

### CP6. String Transformation: 'My name is so and so' → '{My-name-is-so-and-so}' (from Screenshot 3)

**Answer / Details:**

java
public static String transform(String str) {
    return "{" + str.replaceAll(" ", "-") + "}";
}

// More complex: CamelCase to kebab-case
public static String camelToKebab(String str) {
    return str.replaceAll("([a-z])([A-Z])", "$1-$2").toLowerCase();
}

System.out.println(transform("My name is so and so"));  // {My-name-is-so-and-so}
System.out.println(camelToKebab("myNameIsSoAndSo"));     // my-name-is-so-and-so

---

### CP7. Reverse Words in a String

**Answer / Details:**

java
public static String reverseWords(String str) {
    String[] words = str.trim().split("\\s+");
    StringBuilder sb = new StringBuilder();
    for (int i = words.length - 1; i >= 0; i--) {
        sb.append(words[i]);
        if (i > 0) sb.append(" ");
    }
    return sb.toString();
}

System.out.println(reverseWords("Hello World Java"));  // Java World Hello

---

### CP8. Check if Two Strings are Anagrams

**Answer / Details:**

Two approaches:
1. Sorting — sort both strings, compare. O(n log n) time.
2. Character frequency array — count characters in first string, subtract for second. If all counts are 0, they're anagrams. O(n) time — preferred in interviews.

java
// Method 1: Sorting
public static boolean isAnagram(String s1, String s2) {
    char[] a = s1.toLowerCase().toCharArray();
    char[] b = s2.toLowerCase().toCharArray();
    Arrays.sort(a);
    Arrays.sort(b);
    return Arrays.equals(a, b);
}

// Method 2: Character frequency
public static boolean isAnagramV2(String s1, String s2) {
    if (s1.length() != s2.length()) return false;
    int[] count = new int[256];
    for (char ch : s1.toCharArray()) count[ch]++;
    for (char ch : s2.toCharArray()) count[ch]--;
    for (int c : count) if (c != 0) return false;
    return true;
}

System.out.println(isAnagram("listen", "silent"));  // true
System.out.println(isAnagram("hello", "world"));    // false

---

### CP9. String Compression (Run-Length Encoding)

**Answer / Details:**

java
public static String compress(String str) {
    StringBuilder sb = new StringBuilder();
    int count = 1;
    for (int i = 1; i <= str.length(); i++) {
        if (i < str.length() && str.charAt(i) == str.charAt(i - 1)) {
            count++;
        } else {
            sb.append(str.charAt(i - 1));
            if (count > 1) sb.append(count);
            count = 1;
        }
    }
    return sb.length() < str.length() ? sb.toString() : str;
}

System.out.println(compress("aabcccccaaa"));  // a2bc5a3
System.out.println(compress("abc"));           // abc (not shorter)

---

### CP10. Find Prime Numbers Between 1-20 (Accenture — Screenshot 1)

**Answer / Details:**

A prime number is only divisible by 1 and itself. Optimization: only check divisors up to √n (if no factor found by √n, the number is prime).

Two approaches: Basic trial division O(√n per number) for small ranges, and Sieve of Eratosthenes O(n log log n) for large ranges — marks all multiples of each prime as composite.

java
// Method 1: Basic
public static boolean isPrime(int n) {
    if (n <= 1) return false;
    if (n <= 3) return true;
    if (n % 2 == 0 || n % 3 == 0) return false;
    for (int i = 5; i * i <= n; i += 6) {
        if (n % i == 0 || n % (i + 2) == 0) return false;
    }
    return true;
}

// Print primes between 1-20
public static void printPrimes(int start, int end) {
    System.out.print("Primes between " + start + " and " + end + ": ");
    for (int i = start; i <= end; i++) {
        if (isPrime(i)) System.out.print(i + " ");
    }
}

printPrimes(1, 20);
// Output: Primes between 1 and 20: 2 3 5 7 11 13 17 19

// Method 2: Sieve of Eratosthenes (for large ranges)
public static List<Integer> sieveOfEratosthenes(int limit) {
    boolean[] isComposite = new boolean[limit + 1];
    List<Integer> primes = new ArrayList<>();
    for (int i = 2; i <= limit; i++) {
        if (!isComposite[i]) {
            primes.add(i);
            for (int j = i * 2; j <= limit; j += i) {
                isComposite[j] = true;
            }
        }
    }
    return primes;
}

System.out.println(sieveOfEratosthenes(20));
// [2, 3, 5, 7, 11, 13, 17, 19]

---

### CP11. Fibonacci Series

**Answer / Details:**

Three approaches: Iterative O(n) time O(1) space (best), recursive O(2^n) (terrible — show you know why), and DP with memoization O(n) time O(n) space. Interviewers expect you to know the trade-offs.

java
// Method 1: Iterative
public static void fibonacciIterative(int n) {
    int a = 0, b = 1;
    for (int i = 0; i < n; i++) {
        System.out.print(a + " ");
        int temp = a + b;
        a = b;
        b = temp;
    }
}

// Method 2: Recursive
public static int fibRecursive(int n) {
    if (n <= 1) return n;
    return fibRecursive(n - 1) + fibRecursive(n - 2);
}

// Method 3: Dynamic Programming (memoization)
public static int fibDP(int n, int[] memo) {
    if (n <= 1) return n;
    if (memo[n] != 0) return memo[n];
    memo[n] = fibDP(n - 1, memo) + fibDP(n - 2, memo);
    return memo[n];
}

fibonacciIterative(10);
// 0 1 1 2 3 5 8 13 21 34

---

### CP12. Factorial

**Answer / Details:**

java
// Iterative
public static long factorial(int n) {
    long result = 1;
    for (int i = 2; i <= n; i++) result *= i;
    return result;
}

// Recursive
public static long factorialRecursive(int n) {
    if (n <= 1) return 1;
    return n * factorialRecursive(n - 1);
}

System.out.println(factorial(5));   // 120
System.out.println(factorial(10));  // 3628800

---

### CP13. Check Armstrong Number

**Answer / Details:**

An Armstrong number (narcissistic number) is a number where the sum of its digits raised to the power of the number of digits equals the number itself. Example: 153 = 1³ + 5³ + 3³.
Time: O(d) where d is number of digits | Space: O(1)

java
public static boolean isArmstrong(int n) {
    int original = n, sum = 0;
    int digits = String.valueOf(n).length();
    while (n > 0) {
        int d = n % 10;
        sum += Math.pow(d, digits);
        n /= 10;
    }
    return sum == original;
}

System.out.println(isArmstrong(153));  // true (1³+5³+3³ = 153)
System.out.println(isArmstrong(370));  // true
System.out.println(isArmstrong(123));  // false

---

### CP14. Reverse a Number / Check Palindrome Number

**Answer / Details:**

java
public static int reverseNumber(int n) {
    int reversed = 0;
    while (n != 0) {
        reversed = reversed * 10 + n % 10;
        n /= 10;
    }
    return reversed;
}

public static boolean isPalindromeNumber(int n) {
    return n == reverseNumber(n);
}

System.out.println(reverseNumber(12345));      // 54321
System.out.println(isPalindromeNumber(121));    // true
System.out.println(isPalindromeNumber(123));    // false

---

### CP15. Swap Two Numbers Without Temp Variable

**Answer / Details:**

java
// Method 1: Arithmetic
int a = 5, b = 10;
a = a + b;  // a = 15
b = a - b;  // b = 5
a = a - b;  // a = 10

// Method 2: XOR
a = a ^ b;
b = a ^ b;
a = a ^ b;

---

### CP16. FizzBuzz (Classic — still asked in 2026)

**Answer / Details:**

FizzBuzz tests basic logic and modulo operations. Key trick: Check divisibility by 15 first (both 3 and 5), then 3, then 5. Many candidates fail by checking 3 and 5 separately before 15.

java
public static void fizzBuzz(int n) {
    for (int i = 1; i <= n; i++) {
        if (i % 15 == 0) System.out.println("FizzBuzz");
        else if (i % 3 == 0) System.out.println("Fizz");
        else if (i % 5 == 0) System.out.println("Buzz");
        else System.out.println(i);
    }
}

fizzBuzz(15);
// 1, 2, Fizz, 4, Buzz, Fizz, 7, 8, Fizz, Buzz, 11, Fizz, 13, 14, FizzBuzz

---

### CP17. Find Second Largest Element

**Answer / Details:**

Approach: Single pass with two variables (first, second). Update both as you traverse. Handles duplicates correctly by checking num != first.
Time: O(n) — single pass | Space: O(1)

java
public static int secondLargest(int[] arr) {
    int first = Integer.MIN_VALUE, second = Integer.MIN_VALUE;
    for (int num : arr) {
        if (num > first) {
            second = first;
            first = num;
        } else if (num > second && num != first) {
            second = num;
        }
    }
    return second;
}

System.out.println(secondLargest(new int[]{10, 5, 20, 8, 20}));  // 10

---

### CP18. Two Sum — Find Two Numbers That Add Up to Target

**Answer / Details:**

Approach: HashMap stores {number: index}. For each element, check if target - current exists in the map. One-pass solution.
Time: O(n) | Space: O(n)

This is the #1 most asked coding problem in interviews (LeetCode #1).

java
// HashMap approach — O(n) time, O(n) space
public static int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[]{map.get(complement), i};
        }
        map.put(nums[i], i);
    }
    return new int[]{};
}

int[] result = twoSum(new int[]{2, 7, 11, 15}, 9);
System.out.println(Arrays.toString(result));  // [0, 1]

---

### CP19. Remove Duplicates from Array

**Answer / Details:**

java
// Method 1: Using Set
public static int[] removeDuplicates(int[] arr) {
    return Arrays.stream(arr).distinct().toArray();
}

// Method 2: Sorted array — in-place
public static int removeDupsSorted(int[] arr) {
    if (arr.length == 0) return 0;
    int j = 0;
    for (int i = 1; i < arr.length; i++) {
        if (arr[i] != arr[j]) {
            j++;
            arr[j] = arr[i];
        }
    }
    return j + 1; // new length
}

System.out.println(Arrays.toString(removeDuplicates(new int[]{1, 2, 2, 3, 3, 4})));
// [1, 2, 3, 4]

---

### CP20. Find Missing Number in Array (1 to N)

**Answer / Details:**

java
public static int findMissing(int[] arr, int n) {
    int expectedSum = n * (n + 1) / 2;
    int actualSum = 0;
    for (int num : arr) actualSum += num;
    return expectedSum - actualSum;
}

// XOR approach (avoids overflow)
public static int findMissingXOR(int[] arr, int n) {
    int xor = 0;
    for (int i = 1; i <= n; i++) xor ^= i;
    for (int num : arr) xor ^= num;
    return xor;
}

System.out.println(findMissing(new int[]{1, 2, 4, 5, 6}, 6));  // 3

---

### CP21. Move Zeros to End

**Answer / Details:**

java
public static void moveZeros(int[] arr) {
    int pos = 0;
    for (int num : arr) {
        if (num != 0) arr[pos++] = num;
    }
    while (pos < arr.length) arr[pos++] = 0;
}

int[] arr = {0, 1, 0, 3, 12};
moveZeros(arr);
System.out.println(Arrays.toString(arr));  // [1, 3, 12, 0, 0]

---

### CP22. Sort Array Without sort() — Bubble Sort (from Screenshot 3)

**Answer / Details:**

Know at least 3 sorting algorithms and their complexities. Bubble Sort is simplest to implement; Insertion Sort is fastest for small/nearly sorted arrays; Quick Sort/Merge Sort for large datasets.

java
// Bubble Sort — O(n²)
public static void bubbleSort(int[] arr) {
    int n = arr.length;
    for (int i = 0; i < n - 1; i++) {
        boolean swapped = false;
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
                swapped = true;
            }
        }
        if (!swapped) break; // optimization: already sorted
    }
}

// Selection Sort — O(n²)
public static void selectionSort(int[] arr) {
    for (int i = 0; i < arr.length - 1; i++) {
        int minIdx = i;
        for (int j = i + 1; j < arr.length; j++) {
            if (arr[j] < arr[minIdx]) minIdx = j;
        }
        int temp = arr[minIdx];
        arr[minIdx] = arr[i];
        arr[i] = temp;
    }
}

// Insertion Sort — O(n²) but fastest for small/nearly sorted
public static void insertionSort(int[] arr) {
    for (int i = 1; i < arr.length; i++) {
        int key = arr[i], j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}

int[] arr = {64, 34, 25, 12, 22, 11, 90};
bubbleSort(arr);
System.out.println(Arrays.toString(arr));  // [11, 12, 22, 25, 34, 64, 90]


Sorting Comparison:
| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |

---

### CP23. Merge Two Sorted Arrays

**Answer / Details:**

java
public static int[] mergeSorted(int[] a, int[] b) {
    int[] result = new int[a.length + b.length];
    int i = 0, j = 0, k = 0;
    while (i < a.length && j < b.length) {
        if (a[i] <= b[j]) result[k++] = a[i++];
        else result[k++] = b[j++];
    }
    while (i < a.length) result[k++] = a[i++];
    while (j < b.length) result[k++] = b[j++];
    return result;
}

System.out.println(Arrays.toString(mergeSorted(new int[]{1, 3, 5}, new int[]{2, 4, 6})));
// [1, 2, 3, 4, 5, 6]

---

### CP24. Maximum Subarray Sum (Kadane's Algorithm)

**Answer / Details:**

Kadane's Algorithm: At each position, decide whether to extend the current subarray or start fresh. Track the global maximum.
Time: O(n) | Space: O(1)

java
public static int maxSubarraySum(int[] arr) {
    int maxSum = arr[0], currentSum = arr[0];
    for (int i = 1; i < arr.length; i++) {
        currentSum = Math.max(arr[i], currentSum + arr[i]);
        maxSum = Math.max(maxSum, currentSum);
    }
    return maxSum;
}

System.out.println(maxSubarraySum(new int[]{-2, 1, -3, 4, -1, 2, 1, -5, 4}));  // 6

---

### CP25. Binary Search

**Answer / Details:**

Binary search works on sorted arrays by halving the search space each step. Use mid = left + (right - left) / 2 to avoid integer overflow (not (left + right) / 2).
Time: O(log n) | Space: O(1) iterative, O(log n) recursive

java
// Iterative
public static int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1; // not found
}

// Recursive
public static int binarySearchRecursive(int[] arr, int target, int left, int right) {
    if (left > right) return -1;
    int mid = left + (right - left) / 2;
    if (arr[mid] == target) return mid;
    else if (arr[mid] < target) return binarySearchRecursive(arr, target, mid + 1, right);
    else return binarySearchRecursive(arr, target, left, mid - 1);
}

System.out.println(binarySearch(new int[]{1, 3, 5, 7, 9, 11}, 7));  // 3

---

### CP26. Write Selenium Script to Search Flight from Mumbai to Delhi (Accenture — Screenshot 1)

**Answer / Details:**

This is a practical Selenium coding question testing your ability to handle real-world scenarios: popups, dynamic dropdowns (autocomplete), date pickers, and explicit waits. Key patterns: try-catch for optional elements, WebDriverWait for dynamic content, and findElements for result validation.

java
@Test
public void searchFlight() {
    WebDriver driver = new ChromeDriver();
    driver.manage().window().maximize();
    driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));

    try {
        // Navigate to a flight booking site (example: MakeMyTrip)
        driver.get("https://www.makemytrip.com/flights/");

        // Close any popup
        try {
            WebElement closePopup = new WebDriverWait(driver, Duration.ofSeconds(5))
                .until(ExpectedConditions.elementToBeClickable(By.cssSelector("span.commonModal__close")));
            closePopup.click();
        } catch (TimeoutException e) { /* no popup */ }

        // Select From city
        WebElement fromCity = driver.findElement(By.id("fromCity"));
        fromCity.click();
        WebElement fromInput = new WebDriverWait(driver, Duration.ofSeconds(10))
            .until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//input[@placeholder='From']")));
        fromInput.sendKeys("Mumbai");
        new WebDriverWait(driver, Duration.ofSeconds(5))
            .until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//ul[@role='listbox']//li[1]")))
            .click();

        // Select To city
        WebElement toInput = new WebDriverWait(driver, Duration.ofSeconds(10))
            .until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//input[@placeholder='To']")));
        toInput.sendKeys("Delhi");
        new WebDriverWait(driver, Duration.ofSeconds(5))
            .until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//ul[@role='listbox']//li[1]")))
            .click();

        // Select date (click on a future date)
        WebElement dateField = driver.findElement(By.xpath("//span[contains(@class,'dateText')]"));
        dateField.click();
        WebElement futureDate = driver.findElement(By.xpath("//div[@class='DayPicker-Day' and @aria-disabled='false'][1]"));
        futureDate.click();

        // Click Search
        WebElement searchBtn = driver.findElement(By.xpath("//a[contains(text(),'Search')]"));
        searchBtn.click();

        // Wait for results
        new WebDriverWait(driver, Duration.ofSeconds(15))
            .until(ExpectedConditions.visibilityOfElementLocated(By.xpath("//div[contains(@class,'flightsList')]")));

        // Validate results loaded
        List<WebElement> flights = driver.findElements(By.xpath("//div[contains(@class,'listingCard')]"));
        Assert.assertTrue(flights.size() > 0, "No flights found!");
        System.out.println("Total flights found: " + flights.size());

    } finally {
        driver.quit();
    }
}

---

### CP27. Fetch All Links from a Page and Check for Broken Links (from Screenshot 3)

**Answer / Details:**

Broken link testing validates that all hyperlinks on a page return valid HTTP responses (status < 400). Uses HttpURLConnection with HEAD requests (faster than GET — no body downloaded). Filter out null, empty, and javascript: URLs.

SDET relevance: This is a common automation task that can be added to any regression suite.

java
@Test
public void checkBrokenLinks() throws IOException {
    WebDriver driver = new ChromeDriver();
    driver.get("https://www.example.com");

    List<WebElement> links = driver.findElements(By.tagName("a"));
    System.out.println("Total links found: " + links.size());

    int brokenCount = 0;
    for (WebElement link : links) {
        String url = link.getAttribute("href");
        if (url == null || url.isEmpty() || url.startsWith("javascript")) continue;

        try {
            HttpURLConnection conn = (HttpURLConnection) new URL(url).openConnection();
            conn.setRequestMethod("HEAD");
            conn.setConnectTimeout(5000);
            conn.connect();

            int statusCode = conn.getResponseCode();
            if (statusCode >= 400) {
                System.out.println("BROKEN: " + url + " → Status: " + statusCode);
                brokenCount++;
            } else {
                System.out.println("OK: " + url + " → Status: " + statusCode);
            }
        } catch (Exception e) {
            System.out.println("ERROR: " + url + " → " + e.getMessage());
            brokenCount++;
        }
    }

    System.out.println("Broken links: " + brokenCount + " / " + links.size());
    driver.quit();
}

---

### CP28. Write XPath for Common Scenarios (from Screenshot 3 — very frequently asked)

**Answer / Details:**

java
// 1. Basic XPath types
// Absolute XPath (fragile — avoid)
/html/body/div[1]/form/input[2]

// Relative XPath (preferred)
//input[@id='username']

// 2. XPath Axes
//div[@class='form']//input                    // descendant
//input[@id='submit']/..                        // parent
//label[@for='email']/following-sibling::input  // following-sibling
//input[@id='password']/preceding-sibling::label // preceding-sibling
//div[@id='content']/ancestor::body             // ancestor
//div[@class='menu']/child::a                   // child

// 3. XPath Functions
//input[contains(@class, 'btn-primary')]        // contains
//button[starts-with(@id, 'submit')]            // starts-with
//a[text()='Login']                             // exact text
//a[contains(text(), 'Sign')]                   // partial text
//input[normalize-space(@value)='Submit']       // normalize-space
//div[not(@class='hidden')]                     // not

// 4. Dynamic XPath (for changing elements)
//input[@type='text' and @name='email']         // multiple attributes
(//div[@class='card'])[3]                       // index-based
//table//tr[last()]                             // last element
//ul/li[position()>2]                           // position-based

// 5. XPath for tables
//table[@id='data']//tr[3]/td[2]               // specific cell
//table//tr[td[text()='Vikrant']]/td[3]        // cell based on another cell value

// 6. SVG elements
//*[local-name()='svg']//*[local-name()='path']

// Interview tip: Always prefer CSS > XPath for speed.
// Use XPath only when you need text-based or ancestor/sibling traversal.

---

### CP29. HashMap — Count Word Frequency

**Answer / Details:**

java
public static Map<String, Integer> wordFrequency(String sentence) {
    Map<String, Integer> map = new LinkedHashMap<>();
    for (String word : sentence.toLowerCase().split("\\s+")) {
        map.put(word, map.getOrDefault(word, 0) + 1);
    }
    return map;
}

System.out.println(wordFrequency("the cat sat on the mat the cat"));
// {the=3, cat=2, sat=1, on=1, mat=1}

---

### CP30. Find Intersection of Two Arrays

**Answer / Details:**

java
public static int[] intersection(int[] a, int[] b) {
    Set<Integer> setA = new HashSet<>();
    for (int num : a) setA.add(num);
    Set<Integer> result = new LinkedHashSet<>();
    for (int num : b) {
        if (setA.contains(num)) result.add(num);
    }
    return result.stream().mapToInt(i -> i).toArray();
}

System.out.println(Arrays.toString(intersection(
    new int[]{1, 2, 3, 4, 5}, new int[]{3, 4, 5, 6, 7}
)));  // [3, 4, 5]

---

### CP31. Sort a HashMap by Value

**Answer / Details:**

java
public static LinkedHashMap<String, Integer> sortByValue(Map<String, Integer> map) {
    return map.entrySet().stream()
        .sorted(Map.Entry.comparingByValue(Comparator.reverseOrder()))
        .collect(Collectors.toMap(
            Map.Entry::getKey, Map.Entry::getValue,
            (e1, e2) -> e1, LinkedHashMap::new
        ));
}

Map<String, Integer> scores = Map.of("Alice", 90, "Bob", 75, "Charlie", 95);
System.out.println(sortByValue(new HashMap<>(scores)));
// {Charlie=95, Alice=90, Bob=75}

---

### CP32. Implement Stack Using Array

**Answer / Details:**

java
class Stack {
    private int[] arr;
    private int top = -1;

    Stack(int size) { arr = new int[size]; }

    void push(int val) {
        if (top == arr.length - 1) throw new RuntimeException("Stack Overflow");
        arr[++top] = val;
    }

    int pop() {
        if (top == -1) throw new RuntimeException("Stack Underflow");
        return arr[top--];
    }

    int peek() {
        if (top == -1) throw new RuntimeException("Stack Empty");
        return arr[top];
    }

    boolean isEmpty() { return top == -1; }
}

---

### CP33. Check Balanced Parentheses

**Answer / Details:**

Approach: Use a stack. Push opening brackets; on closing brackets, pop and verify match. Empty stack at end = balanced.
Time: O(n) | Space: O(n)

java
public static boolean isBalanced(String str) {
    java.util.Stack<Character> stack = new java.util.Stack<>();
    Map<Character, Character> map = Map.of(')', '(', '}', '{', ']', '[');

    for (char ch : str.toCharArray()) {
        if (map.containsValue(ch)) {
            stack.push(ch);
        } else if (map.containsKey(ch)) {
            if (stack.isEmpty() || stack.pop() != map.get(ch)) return false;
        }
    }
    return stack.isEmpty();
}

System.out.println(isBalanced("{[()]}")); // true
System.out.println(isBalanced("{[(])}")); // false
System.out.println(isBalanced("(("));     // false

---

### CP34. Common Patterns

**Answer / Details:**

java
// 1. Right Triangle
// *
// * *
// * * *
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) System.out.print("* ");
    System.out.println();
}

// 2. Number Triangle
// 1
// 1 2
// 1 2 3
for (int i = 1; i <= 5; i++) {
    for (int j = 1; j <= i; j++) System.out.print(j + " ");
    System.out.println();
}

// 3. Pyramid
//     *
//    * *
//   * * *
//  * * * *
// * * * * *
for (int i = 1; i <= 5; i++) {
    for (int j = 5; j > i; j--) System.out.print(" ");
    for (int j = 1; j <= i; j++) System.out.print("* ");
    System.out.println();
}

// 4. Inverted Triangle
// * * * * *
// * * * *
// * * *
// * *
// *
for (int i = 5; i >= 1; i--) {
    for (int j = 1; j <= i; j++) System.out.print("* ");
    System.out.println();
}

// 5. Diamond
//     *
//    * *
//   * * *
//  * * * *
// * * * * *
//  * * * *
//   * * *
//    * *
//     *
int n = 5;
for (int i = 1; i <= n; i++) {
    for (int j = n; j > i; j--) System.out.print(" ");
    for (int j = 1; j <= i; j++) System.out.print("* ");
    System.out.println();
}
for (int i = n - 1; i >= 1; i--) {
    for (int j = n; j > i; j--) System.out.print(" ");
    for (int j = 1; j <= i; j++) System.out.print("* ");
    System.out.println();
}

---

### CP35. Find All Permutations of a String

**Answer / Details:**

Approach: Backtracking — fix each character at the current index, recursively permute the rest, then swap back (backtrack). Total permutations = n!.
Time: O(n! × n) | Space: O(n!) for storing results

java
public static List<String> permutations(String str) {
    List<String> result = new ArrayList<>();
    permute(str.toCharArray(), 0, result);
    return result;
}

private static void permute(char[] arr, int index, List<String> result) {
    if (index == arr.length - 1) {
        result.add(new String(arr));
        return;
    }
    for (int i = index; i < arr.length; i++) {
        char temp = arr[index]; arr[index] = arr[i]; arr[i] = temp; // swap
        permute(arr, index + 1, result);
        temp = arr[index]; arr[index] = arr[i]; arr[i] = temp;     // backtrack
    }
}

System.out.println(permutations("abc"));
// [abc, acb, bac, bca, cba, cab]

---

### CP36. Longest Substring Without Repeating Characters

**Answer / Details:**

Sliding window technique — maintain a window with no duplicates using a HashMap to track last seen index of each character. Expand right pointer; when duplicate found, move left pointer past the previous occurrence.
Time: O(n) | Space: O(min(n, charset_size))

java
public static int longestUniqueSubstring(String str) {
    Map<Character, Integer> map = new HashMap<>();
    int maxLen = 0, start = 0;
    for (int end = 0; end < str.length(); end++) {
        char ch = str.charAt(end);
        if (map.containsKey(ch)) {
            start = Math.max(start, map.get(ch) + 1);
        }
        map.put(ch, end);
        maxLen = Math.max(maxLen, end - start + 1);
    }
    return maxLen;
}

System.out.println(longestUniqueSubstring("abcabcbb"));  // 3 ("abc")
System.out.println(longestUniqueSubstring("pwwkew"));     // 3 ("wke")

---

### CP37. Producer-Consumer Problem (Multithreading — asked at senior level)

**Answer / Details:**

Classic concurrency problem: Producer adds items to a shared buffer; Consumer removes items. Uses synchronized, wait(), and notifyAll() for thread coordination. Producer waits when buffer is full; Consumer waits when buffer is empty.

SDET relevance: Understanding thread synchronization is essential for parallel test execution and avoiding race conditions in shared test resources.

java
class SharedBuffer {
    private Queue<Integer> buffer = new LinkedList<>();
    private int capacity;

    SharedBuffer(int capacity) { this.capacity = capacity; }

    synchronized void produce(int item) throws InterruptedException {
        while (buffer.size() == capacity) wait();
        buffer.add(item);
        System.out.println("Produced: " + item);
        notifyAll();
    }

    synchronized int consume() throws InterruptedException {
        while (buffer.isEmpty()) wait();
        int item = buffer.poll();
        System.out.println("Consumed: " + item);
        notifyAll();
        return item;
    }
}

---

### CP38. Read Data from Properties/Excel File (Framework coding question)

**Answer / Details:**

Data-driven testing reads test data from external files. Two common formats:
1. Properties file — java.util.Properties for key-value config (browser, URL, credentials)
2. Excel file — Apache POI library for structured test data (multiple rows/columns)

Interview tip: Always mention closing resources (try-with-resources) and handling IOException.

java
// Read from properties file
public static String getProperty(String key) {
    Properties props = new Properties();
    try (FileInputStream fis = new FileInputStream("config.properties")) {
        props.load(fis);
    } catch (IOException e) {
        e.printStackTrace();
    }
    return props.getProperty(key);
}

// Read from Excel using Apache POI
public static String[][] readExcel(String filePath, String sheetName) throws IOException {
    FileInputStream fis = new FileInputStream(filePath);
    Workbook workbook = new XSSFWorkbook(fis);
    Sheet sheet = workbook.getSheet(sheetName);

    int rows = sheet.getPhysicalNumberOfRows();
    int cols = sheet.getRow(0).getPhysicalNumberOfCells();
    String[][] data = new String[rows][cols];

    for (int i = 0; i < rows; i++) {
        Row row = sheet.getRow(i);
        for (int j = 0; j < cols; j++) {
            Cell cell = row.getCell(j);
            data[i][j] = cell != null ? cell.toString() : "";
        }
    }
    workbook.close();
    return data;
}

---

## 14_Scenario_Based_Questions.md

### S1. Your automation suite suddenly starts failing after a UI change. How do you handle it?

**Answer / Details:**

Immediate Steps:
1. Analyze failure reports — check screenshots, logs, and Allure/Extent reports to identify which tests failed
2. Categorize failures — is it one locator change or a complete page redesign?
3. Check with dev team — was it an intentional UI change or a bug?

Fix Strategy:
- If single element changed → update the locator in the Page Object class (POM ensures single point of change)
- If major redesign → update the Page Object class entirely, may need new methods
- If layout shift but same elements → switch to more resilient locators (data-testid > CSS > XPath)

Prevention for future:
- Use data-testid or data-qa attributes (collaborate with developers to add them)
- Avoid absolute XPath — use relative XPath with stable attributes
- Implement Page Object Model (POM) — locators in one place, easy to update
- Use self-healing locator libraries (like Healenium) that auto-detect and fix broken locators
- Set up CI/CD pipeline notifications so you catch failures immediately
- Maintain a locator strategy document so the team follows consistent patterns

java
// BAD — fragile locator
driver.findElement(By.xpath("/html/body/div[3]/div/div[2]/form/input[1]"));

// GOOD — resilient locator
driver.findElement(By.cssSelector("[data-testid='login-email']"));
driver.findElement(By.id("email"));

---

### S2. A test case passes locally but fails intermittently in Jenkins. How do you debug?

**Answer / Details:**

Root Causes (in order of likelihood):

| # | Cause | Solution |
|---|-------|----------|
| 1 | Timing issues — elements not loaded | Add explicit waits (WebDriverWait) instead of Thread.sleep() |
| 2 | Environment differences — screen resolution, browser version | Use headless mode, set fixed viewport size |
| 3 | Test data dependency — shared data, stale DB | Use unique test data per run, clean up before/after |
| 4 | Parallel execution conflicts — tests sharing state | Make tests independent, use ThreadLocal for WebDriver |
| 5 | Resource constraints — Jenkins agent has less RAM/CPU | Check Jenkins agent specs, reduce parallel threads |
| 6 | Network latency — Jenkins agent has slower network | Increase timeouts, add retry mechanisms |
| 7 | Browser driver mismatch — different Chrome/driver version | Use WebDriverManager for auto-driver management |

Debugging Steps:
1. Check Jenkins console logs — look for the exact error and stack trace
2. Check screenshots/videos — if your framework captures them on failure
3. Run the same test 10 times locally — see if it's genuinely flaky
4. Check Jenkins agent environment — OS, browser version, screen resolution
5. Add detailed logging — log every step, element state, URL, etc.
6. Run in headless mode locally — replicate Jenkins conditions

java
// Fix: ThreadLocal WebDriver for parallel execution
public class DriverManager {
    private static ThreadLocal<WebDriver> driver = new ThreadLocal<>();

    public static WebDriver getDriver() { return driver.get(); }
    public static void setDriver(WebDriver d) { driver.set(d); }
    public static void quitDriver() {
        if (driver.get() != null) {
            driver.get().quit();
            driver.remove();
        }
    }
}

---

### S3. Product owner wants 100% automation coverage in 2 sprints. How do you respond?

**Answer / Details:**

Honest & Professional Answer:

"100% automation coverage in 2 sprints is not realistic or advisable. Here's my approach:"

1. Set expectations — explain that 100% automation is not the goal; smart coverage is
2. Prioritize using risk-based approach:
   - Sprint 1: Automate smoke tests (critical user flows — login, core business flow, payment)
   - Sprint 2: Automate high-priority regression tests (most-used features, recent bug areas)
3. What NOT to automate:
   - One-time tests
   - Exploratory testing
   - Tests requiring human judgment (visual, UX)
   - Features still under active development
4. Propose a realistic plan:
   - Week 1-2: Framework setup + smoke tests (~20-30 critical tests)
   - Week 3-4: Regression tests (~50-80 tests for high-priority modules)
   - Ongoing: Add tests incrementally each sprint

Metrics to share:
- "We can achieve 70-80% coverage of critical paths in 2 sprints"
- "Each sprint going forward, we add 15-20 new automated tests"
- "Focus on ROI: automate tests that run frequently and catch real bugs"

---

### S4. Your Selenium tests are taking 5+ hours to complete. How do you optimize?

**Answer / Details:**

Optimization Strategy:

| # | Technique | Impact |
|---|-----------|--------|
| 1 | Parallel execution (TestNG parallel="tests", Selenium Grid) | 60-70% reduction |
| 2 | Headless browser (Chrome --headless) | 20-30% faster |
| 3 | Remove Thread.sleep() → use explicit waits | Significant |
| 4 | Reduce unnecessary navigations — reuse sessions where possible | Moderate |
| 5 | API calls instead of UI for setup/teardown (create test data via API) | 50%+ for setup |
| 6 | Run only affected tests — tag-based execution (smoke, regression) | Depends on change |
| 7 | Use lightweight locators — ID/CSS over XPath | Minor but adds up |
| 8 | Disable images/CSS loading in browser preferences | 10-15% faster |
| 9 | Docker containers — spin up parallel browser instances | Scalable |
| 10 | Cloud solutions — BrowserStack, Sauce Labs, LambdaTest | Unlimited parallel |

java
// Parallel execution in TestNG
// testng.xml
<suite name="Regression" parallel="tests" thread-count="5">
    <test name="Login">
        <classes><class name="tests.LoginTest"/></classes>
    </test>
    <test name="Dashboard">
        <classes><class name="tests.DashboardTest"/></classes>
    </test>
</suite>

// Headless Chrome
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless=new");
options.addArguments("--disable-gpu");
options.addArguments("--window-size=1920,1080");
options.addArguments("--disable-images");
WebDriver driver = new ChromeDriver(options);


Real example from my experience:
"In my previous project at IDEMIA, I reduced the regression suite from 3 days to 4 hours by implementing parallel execution with Selenium Grid and headless browsers, combined with API-based test data setup."

---

### S5. Developers say automation failures are "test issues." How do you handle this?

**Answer / Details:**

Professional Approach:

1. Provide evidence — don't argue, show data:
   - Share screenshots at point of failure
   - Share API response logs showing unexpected data
   - Share video recordings of the failure
   - Share environment details — same test passes on previous build

2. Classify failures with clear categories:
   | Category | Example | Who Fixes |
   |----------|---------|-----------|
   | Product Bug | Button not clickable, wrong data displayed | Developer |
   | Test Environment | Server down, DB not refreshed | DevOps/Team |
   | Test Script Issue | Locator changed, timing issue | SDET |
   | Flaky Test | Intermittent failure, race condition | SDET + Dev |

3. Use a bug triage process:
   - File bugs in JIRA with clear reproduction steps
   - Attach Allure/Extent reports with screenshots
   - Tag bugs as automation-found for visibility
   - In sprint retrospective, present "Bugs Found by Automation" metrics

4. Build trust:
   - Maintain high test reliability (>95% pass rate when no real bugs)
   - Keep tests independent and deterministic
   - When tests fail, first verify it's not a test issue before reporting

---

### S6. How would you automate a login flow with OTP / CAPTCHA?

**Answer / Details:**

OTP Handling:

| Method | How | When to Use |
|--------|-----|-------------|
| Mock OTP API | Ask dev team to expose an API endpoint that returns OTP for test users | Best approach for CI/CD |
| Fixed test OTP | Configure a fixed OTP (e.g., 123456) for test accounts in staging | Simple and reliable |
| Database query | Read OTP directly from DB | When API not available |
| Email/SMS API | Use Mailinator/Guerrilla Mail API to read OTP from email | When testing real email flow |
| Google Authenticator | Use TOTP library to generate OTP from shared secret | For TOTP-based 2FA |

java
// Method 1: Mock API endpoint
Response response = given()
    .queryParam("phone", "9999999999")
    .get("/api/test/get-otp");
String otp = response.jsonPath().getString("otp");

// Method 2: Database query
String otp = jdbcTemplate.queryForObject(
    "SELECT otp FROM otp_table WHERE phone='9999999999' ORDER BY created_at DESC LIMIT 1",
    String.class
);

// Method 3: TOTP generation
import de.taimos.totp.TOTP;
String otp = TOTP.getOTP("YOUR_BASE32_SECRET_KEY");


CAPTCHA Handling:

| Method | How |
|--------|-----|
| Disable CAPTCHA in test environment (best) | Ask dev team to bypass CAPTCHA for test IPs or test users |
| Use test key | Google reCAPTCHA provides test keys that always pass |
| Cookie/token bypass | Set a cookie/header that skips CAPTCHA validation |
| Never automate real CAPTCHA | It defeats the purpose of CAPTCHA |

Interview answer: "In our framework, we work with the development team to disable CAPTCHA in test environments. For OTP, we use a dedicated test API endpoint that returns the OTP for test phone numbers. We never try to 'solve' CAPTCHA or read real OTPs from phones — that's unreliable and defeats security."

---

### S7. You are asked to automate a feature that changes every sprint. How do you approach it?

**Answer / Details:**

Strategy:

1. Use Data-Driven approach — externalize test data so changing values don't require code changes
2. Build flexible Page Objects — design POM methods to handle variations
3. Use configuration files — feature flags, environment configs
4. Focus on stable business logic — automate the core flow, not UI-specific details
5. Discuss with PO — understand what's stable vs. what will change
6. Use API testing — API contracts change less frequently than UI
7. Invest in maintainable code — small, reusable methods over monolithic scripts

java
// Data-driven: test data in external file
@DataProvider(name = "loginData")
public Object[][] loginData() {
    return ExcelUtils.readData("testdata/login.xlsx", "LoginSheet");
}

// Page Object with flexible methods
public class DynamicPage {
    // Instead of hardcoding element count
    public List<WebElement> getAllCards() {
        return driver.findElements(By.cssSelector(".card"));
    }

    // Handle dynamic content
    public void selectOption(String optionText) {
        WebElement option = new WebDriverWait(driver, Duration.ofSeconds(10))
            .until(ExpectedConditions.elementToBeClickable(
                By.xpath("//span[contains(text(),'" + optionText + "')]")));
        option.click();
    }
}

---

### S8. Your API returns dynamic fields like timestamps & IDs. How do you validate?

**Answer / Details:**

Strategies:

java
// 1. IGNORE dynamic fields — validate only stable fields
given().get("/api/users/1")
.then()
    .body("name", equalTo("Vikrant"))
    .body("email", equalTo("v@test.com"));
    // Don't validate: id, createdAt, updatedAt

// 2. VALIDATE format, not exact value
given().get("/api/users/1")
.then()
    .body("id", greaterThan(0))                              // positive integer
    .body("createdAt", matchesPattern("\\d{4}-\\d{2}-\\d{2}T.*"))  // ISO date format
    .body("uuid", matchesPattern("[a-f0-9-]{36}"));          // UUID format

// 3. JSON SCHEMA validation — validates structure & types, not values
given().get("/api/users/1")
.then()
    .body(JsonSchemaValidator.matchesJsonSchemaInClasspath("schemas/user-schema.json"));

// 4. STORE and REUSE — capture ID from POST, use in GET
Response createResponse = given()
    .body(payload)
    .post("/api/users");
int userId = createResponse.jsonPath().getInt("id");

// Now validate using the captured ID
given().get("/api/users/" + userId)
.then()
    .statusCode(200)
    .body("id", equalTo(userId));

// 5. Relative time validation
long responseTimestamp = response.jsonPath().getLong("createdAt");
long now = System.currentTimeMillis();
Assert.assertTrue(Math.abs(now - responseTimestamp) < 60000, "Timestamp not within 1 minute");

---

### S9. Business users complain BDD scenarios are too technical. How do you fix it?

**Answer / Details:**

Problem: Gherkin scenarios written in developer language instead of business language.

Bad Example:
gherkin
Scenario: Login
  Given I navigate to URL "https://app.com/login"
  When I enter "admin" in element with id "username"
  And I enter "pass123" in element with id "password"
  And I click on element with xpath "//button[@type='submit']"
  Then I should see element with class "dashboard-header"


Good Example (business-readable):
gherkin
Scenario: Successful login with valid credentials
  Given I am on the login page
  When I login with valid credentials
  Then I should be redirected to the dashboard
  And I should see a welcome message


How to fix:
1. Write Gherkin in business language — no technical terms, no locators, no URLs
2. Get PO/BA to review scenarios before implementation
3. Use domain-specific vocabulary — "checkout cart" not "click submit button on /cart page"
4. Hide technical details in step definitions — all Selenium code goes in step def Java files
5. Follow the "Given-When-Then" discipline:
   - Given = precondition (state setup)
   - When = action (user interaction)
   - Then = expected outcome (assertion)
6. Use Scenario Outlines for data variations
7. Keep scenarios short — 3-5 steps max, use Background for common steps

---

### S10. Regression suite failed just before production deployment. What do you do?

**Answer / Details:**

Immediate Actions (Triage):

1. Don't panic. Analyze first.
2. Check failure count:
   - 1-2 failures out of 500 → likely flaky or environment issue → investigate quickly
   - 20+ failures → likely a real build issue → BLOCK the deployment
3. Categorize failures:
   - Known flaky tests → re-run once. If passes, it's flaky (flag for fix later)
   - New failures on unchanged code → environment/data issue
   - New failures on changed code → likely real bugs → report immediately

Decision Matrix:

| Failure Type | Action | Deploy? |
|-------------|--------|---------|
| All smoke tests pass, 2 minor regression failures | Investigate, likely flaky | Yes (with risk acceptance) |
| Smoke test failure on critical flow | Block deployment | No |
| 50%+ regression failing | Major issue, escalate | No |
| Known flaky tests (documented) | Re-run, verify | Yes |

Process:
1. Run smoke tests first (5-10 min) — if smoke fails, stop immediately
2. Run full regression — report results with categories
3. Communicate to stakeholders — "X failures found, Y are real bugs, Z are flaky"
4. Get sign-off from QA lead/manager for go/no-go decision
5. Document the decision and reasoning

Prevention:
- Run regression daily on CI, not just before release
- Maintain a zero-flaky-tolerance policy — fix or quarantine flaky tests
- Have smoke + critical path as mandatory gate before deployment

---

### S11. How do you handle production issues? (Accenture — Screenshot 1)

**Answer / Details:**

Step-by-step approach:

1. Acknowledge — join the war room / incident channel immediately
2. Reproduce — try to reproduce the issue in staging/QA environment
3. Analyze logs — check application logs, server logs, error monitoring tools (Splunk, ELK, Datadog)
4. Identify impact — how many users affected? What's the severity?
5. Communicate — update stakeholders with findings every 30 min
6. Root cause analysis:
   - Was it covered by test cases? If yes, why did it slip?
   - Was it an environment-specific issue?
   - Was it a data issue?
7. Fix & verify — quick hotfix → verify in staging → deploy to prod
8. Post-mortem — document root cause, prevention steps, add regression test

As an SDET, my role in production issues:
- Check if the scenario was covered in automation — if not, add it immediately
- Check if the test data in automation matched production conditions
- Verify the fix with automated regression before re-deployment
- Add the production bug as a new automated test case (prevent regression)

---

### S12. Do you have any knowledge in Cloud? (Accenture — Screenshot 1)

**Answer / Details:**

Answer for SDET context:

"Yes, I have working knowledge of cloud platforms relevant to testing:"

AWS (most common in India):
| Service | How SDETs Use It |
|---------|-----------------|
| EC2 | Run Selenium Grid on cloud instances |
| S3 | Store test reports, screenshots, test data files |
| Lambda | Run lightweight test scripts serverlessly |
| RDS | Connect to test databases for data validation |
| CloudWatch | Monitor test execution logs |
| CodePipeline | CI/CD pipeline for test automation |

Docker & Kubernetes (DevOps for testers):
`bash

---

### S13. How do you validate APIs in your current project? (Accenture — Screenshot 1)

**Answer / Details:**

Real project answer:

"In my current project at CloudAngles (PersonifyHealth), we validate APIs using:"

1. Functional Validation:
   - Verify status codes (200, 201, 400, 401, 404, 500)
   - Validate response body fields (correct data, correct types)
   - Validate response headers (Content-Type, Authorization)
   - Response time < 2 seconds SLA

2. Integration Validation:
   - Chain API calls: POST (create) → GET (verify) → PUT (update) → DELETE (cleanup)
   - Validate data flows between microservices
   - Database validation — verify API response matches DB records

3. Negative Testing:
   - Missing required fields → 400
   - Invalid authentication → 401
   - Invalid data types → 400
   - SQL injection payloads → should not expose DB errors

4. Contract Testing:
   - JSON Schema validation to ensure API contract is maintained
   - Compare API response structure against Swagger/OpenAPI spec

5. Tools:
   - REST Assured for Java-based API automation
   - Postman for manual exploratory API testing
   - Newman for running Postman collections in CI/CD
   - JSON Schema Validator for contract testing

---

### S14. How quickly can you learn new technologies and processes? (from Screenshot 3)

**Answer / Details:**

Answer:

"I'm a fast learner and have demonstrated this multiple times in my career:

- When I joined CloudAngles, I quickly upskilled from Java/Selenium to Python/Playwright within 2 weeks
- I self-taught AI-assisted testing tools (Windsurf, GitHub Copilot, Claude) and started using them productively within days
- At IDEMIA, I took ownership of a completely new biometric testing domain with zero prior experience

My learning approach:
1. Start with official documentation and quick-start guides
2. Build a small proof-of-concept project immediately
3. Apply the technology to a real project task within the first week
4. Share learnings with the team through knowledge sessions

Currently, I'm actively exploring AI-driven test generation, cloud-native testing, and performance engineering to stay relevant in 2026."

---

### S15. What is your strategy to rapidly improve ROI in automation? (from Screenshot 3)

**Answer / Details:**

ROI Formula:

ROI = (Time saved by automation - Time spent building automation) / Time spent building automation × 100


Strategy:

1. Automate high-frequency tests first — tests that run daily/weekly in regression
2. Target high-risk areas — payment flows, authentication, core business logic
3. Avoid automating low-value tests — rarely run, one-time, exploratory
4. Reuse components — build reusable utility methods, API helpers, data factories
5. Shift-left testing — integrate tests early in CI/CD, catch bugs before QA stage
6. Use API testing for backend validation (10x faster than UI tests)
7. Measure and report:
   - Bugs found by automation vs manual
   - Time saved per sprint
   - Test execution time trends
   - Flaky test rate (should be < 5%)

Real metrics from my experience:
- Automated 500+ regression tests → reduced regression cycle from 3 days to 4 hours
- Each automated test saves 15-20 minutes per manual run
- With 500 tests running weekly → savings = ~170 hours/week

---

### S16. How do you reduce flakiness in UI automation? (Wipro — Screenshot 2)

**Answer / Details:**

Flaky test = passes sometimes, fails sometimes. Target: < 2% flaky rate.

| # | Technique | Example |
|---|-----------|---------|
| 1 | Explicit waits everywhere | WebDriverWait + ExpectedConditions |
| 2 | Stable locators | data-testid > id > CSS > XPath |
| 3 | Retry mechanism | TestNG IRetryAnalyzer (max 2 retries) |
| 4 | Independent tests | No test should depend on another test's state |
| 5 | Clean test data | Create fresh data before each test, cleanup after |
| 6 | Network waits | Wait for AJAX/API calls to complete before assertions |
| 7 | Scroll into view | Element may be off-screen, scroll before interacting |
| 8 | Headless consistency | Same viewport size in headless and headed mode |
| 9 | Quarantine flaky tests | Move to separate suite, fix separately |
| 10 | Visual stability | Wait for animations/transitions to complete |

java
// Retry analyzer for TestNG
public class RetryAnalyzer implements IRetryAnalyzer {
    private int count = 0;
    private static final int MAX_RETRY = 2;

    @Override
    public boolean retry(ITestResult result) {
        if (count < MAX_RETRY) {
            count++;
            return true;
        }
        return false;
    }
}

@Test(retryAnalyzer = RetryAnalyzer.class)
public void flakyProneTest() { /* ... */ }

// Wait for network idle (no pending AJAX calls)
new WebDriverWait(driver, Duration.ofSeconds(10)).until(
    d -> ((JavascriptExecutor) d).executeScript(
        "return jQuery.active == 0"
    )
);

---

### S17. How do you handle dynamic web elements? (Wipro — Screenshot 2)

**Answer / Details:**

Dynamic elements = elements whose attributes change on every page load.

| Strategy | Example |
|----------|---------|
| Partial attribute matching | //div[contains(@id, 'user_')] |
| Relative locators | Find element relative to a stable parent/sibling |
| Text-based XPath | //button[text()='Submit'] |
| CSS pseudo-selectors | div.card:nth-child(3) |
| Parent-child traversal | //label[text()='Email']/following-sibling::input |
| JavaScript execution | document.querySelector('[data-dynamic]') |
| Wait for stability | Wait until element attributes stop changing |

java
// Dynamic ID: id="user_12345" changes every time
// BAD: By.id("user_12345")
// GOOD: By.cssSelector("[id^='user_']")    // starts with 'user_'
// GOOD: By.xpath("//div[contains(@id, 'user_')]")

// Dynamic table — find row by text content
WebElement row = driver.findElement(
    By.xpath("//table//tr[td[text()='Vikrant Mishra']]")
);
String email = row.findElement(By.xpath(".//td[3]")).getText();

// Wait for dynamic content to load
WebElement dynamicElement = new WebDriverWait(driver, Duration.ofSeconds(10))
    .until(ExpectedConditions.presenceOfElementLocated(
        By.xpath("//div[contains(@class, 'loaded')]")
    ));

---

### S18. How do you pass test data to tests? (from Screenshot 3)

**Answer / Details:**

| Method | When to Use | Example |
|--------|-------------|---------|
| Properties file | Environment configs (URLs, credentials) | config.properties |
| Excel file | Large datasets, multiple test data combinations | Apache POI |
| JSON file | API payloads, complex nested data | Jackson/Gson |
| CSV file | Simple tabular data | OpenCSV |
| TestNG DataProvider | Parameterized tests | @DataProvider annotation |
| Database | Dynamic data that changes frequently | JDBC connection |
| Faker library | Generate random realistic test data | JavaFaker |
| API calls | Create test data via API before UI tests | REST Assured |

java
// 1. Properties file
Properties props = new Properties();
props.load(new FileInputStream("config.properties"));
String url = props.getProperty("base.url");

// 2. TestNG DataProvider
@DataProvider(name = "loginData")
public Object[][] loginData() {
    return new Object[][] {
        {"admin", "admin123", true},
        {"user", "wrongpass", false},
        {"", "", false}
    };
}

@Test(dataProvider = "loginData")
public void testLogin(String user, String pass, boolean expected) { }

// 3. Excel with Apache POI
@DataProvider(name = "excelData")
public Object[][] excelData() throws IOException {
    return ExcelUtils.readExcelData("testdata/login.xlsx", "Sheet1");
}

// 4. Faker library for random data
Faker faker = new Faker();
String name = faker.name().fullName();
String email = faker.internet().emailAddress();
String phone = faker.phoneNumber().cellPhone();

---

### S19. Explain BDD vs TDD. When to use BDD in real projects? (Wipro — Screenshot 2)

**Answer / Details:**

| Aspect | TDD (Test-Driven Development) | BDD (Behavior-Driven Development) |
|--------|-------------------------------|-----------------------------------|
| Focus | Code correctness | Business behavior |
| Written by | Developers | QA + BA + Dev (collaboration) |
| Language | Programming language (Java, Python) | Natural language (Gherkin: Given-When-Then) |
| Level | Unit tests | Acceptance/integration tests |
| Tools | JUnit, TestNG, pytest | Cucumber, SpecFlow, Behave |
| Cycle | Red → Green → Refactor | Discover → Formulate → Automate |

When to use BDD:
- When business stakeholders need to understand test scenarios
- When requirements are given as user stories with acceptance criteria
- When you need a living documentation of system behavior
- When multiple teams (dev, QA, BA) need to collaborate on test scenarios
- When the project follows Agile methodology with close customer interaction

When NOT to use BDD:
- Pure API/unit testing — BDD adds overhead without value
- Small teams where dev and QA are the same person
- When stakeholders don't read/review Gherkin scenarios

java
// TDD example — unit test first
@Test
public void testAddition() {
    Calculator calc = new Calculator();
    assertEquals(5, calc.add(2, 3));  // Write test BEFORE implementation
}

// BDD example — feature file
// Feature: Login functionality
//   Scenario: Valid login
//     Given user is on the login page
//     When user enters valid credentials
//     Then user should see the dashboard

---

### S20. How do you design API automation using REST Assured? (Wipro — Screenshot 2)

**Answer / Details:**

Framework Architecture:


api-automation-framework/
├── src/
│   ├── main/java/
│   │   ├── config/          → ConfigReader.java (read properties)
│   │   ├── constants/       → Endpoints.java, StatusCodes.java
│   │   ├── models/          → POJOs (User.java, Response.java)
│   │   ├── utils/           → RestUtils.java (reusable request methods)
│   │   └── listeners/       → TestListener.java (Allure/reporting)
│   └── test/
│       ├── java/
│       │   ├── base/        → BaseTest.java (setup RequestSpecification)
│       │   ├── tests/       → UserAPITest.java, AuthTest.java
│       │   └── dataproviders/ → TestData providers
│       └── resources/
│           ├── schemas/     → JSON schema files
│           ├── payloads/    → JSON request payloads
│           └── config.properties
├── testng.xml
├── pom.xml
└── README.md


java
// BaseTest — shared setup
public class BaseTest {
    protected RequestSpecification requestSpec;

    @BeforeClass
    public void setup() {
        requestSpec = new RequestSpecBuilder()
            .setBaseUri(ConfigReader.get("base.url"))
            .setContentType(ContentType.JSON)
            .addFilter(new AllureRestAssured())
            .addFilter(new RequestLoggingFilter())
            .addFilter(new ResponseLoggingFilter())
            .build();
    }
}

// RestUtils — reusable methods
public class RestUtils {
    public static Response get(RequestSpecification spec, String endpoint) {
        return given().spec(spec).get(endpoint);
    }

    public static Response post(RequestSpecification spec, String endpoint, Object body) {
        return given().spec(spec).body(body).post(endpoint);
    }
}

// Test class — clean and readable
public class UserAPITest extends BaseTest {
    @Test
    public void testCreateUser() {
        User user = new User("Vikrant", "SDET");

        Response response = RestUtils.post(requestSpec, Endpoints.USERS, user);

        Assert.assertEquals(response.getStatusCode(), 201);
        Assert.assertEquals(response.jsonPath().getString("name"), "Vikrant");
        Assert.assertNotNull(response.jsonPath().getString("id"));
    }
}

---

## 15_Framework_Git_Maven_DevOps.md

### Q1. Explain the structure of your automation framework? (Wipro, Capgemini — very frequently asked)

**Answer / Details:**

Framework Type: Hybrid Framework (Page Object Model + Data-Driven + BDD)


automation-framework/
├── src/
│   ├── main/java/
│   │   ├── pages/               → Page Object classes
│   │   │   ├── BasePage.java    → Common methods (click, type, wait)
│   │   │   ├── LoginPage.java
│   │   │   ├── DashboardPage.java
│   │   │   └── RegistrationPage.java
│   │   ├── utils/               → Utility/Helper classes
│   │   │   ├── ConfigReader.java    → Read config.properties
│   │   │   ├── ExcelUtils.java      → Read test data from Excel
│   │   │   ├── WaitUtils.java       → Custom wait methods
│   │   │   ├── ScreenshotUtils.java → Capture screenshots
│   │   │   └── LogUtils.java        → Log4j logging
│   │   ├── factory/             → Browser/Driver factory
│   │   │   └── DriverFactory.java   → Create Chrome/Firefox/Edge
│   │   ├── constants/           → Constants and enums
│   │   │   └── AppConstants.java
│   │   └── listeners/           → TestNG listeners
│   │       └── TestListener.java    → Allure/Extent reporting
│   └── test/
│       ├── java/
│       │   ├── base/
│       │   │   └── BaseTest.java    → @BeforeMethod/@AfterMethod setup
│       │   ├── tests/
│       │   │   ├── LoginTest.java
│       │   │   ├── DashboardTest.java
│       │   │   └── APITest.java
│       │   └── dataproviders/
│       │       └── DataProviders.java
│       └── resources/
│           ├── config.properties    → URLs, credentials, browser type
│           ├── testdata/            → Excel, JSON, CSV files
│           └── schemas/             → JSON schema files for API
├── testng.xml                       → Test suite configuration
├── pom.xml                          → Maven dependencies
├── Jenkinsfile                      → CI/CD pipeline
├── Dockerfile                       → Containerized execution
├── .gitignore
└── README.md


Key Design Principles:
1. Page Object Model (POM) — each page = separate class, locators + methods together
2. Single Responsibility — each class does one thing well
3. DRY (Don't Repeat Yourself) — reusable methods in BasePage and utils
4. Data-Driven — test data externalized (Excel, properties, JSON)
5. Configuration-Driven — environment, browser, URL from config file
6. Reporting — Allure/Extent reports with screenshots on failure
7. Logging — Log4j for detailed execution logs
8. CI/CD Ready — Jenkinsfile, Docker support

java
// BasePage.java — common methods
public class BasePage {
    protected WebDriver driver;
    protected WebDriverWait wait;

    public BasePage(WebDriver driver) {
        this.driver = driver;
        this.wait = new WebDriverWait(driver, Duration.ofSeconds(10));
        PageFactory.initElements(driver, this);
    }

    protected void click(WebElement element) {
        wait.until(ExpectedConditions.elementToBeClickable(element)).click();
    }

    protected void type(WebElement element, String text) {
        wait.until(ExpectedConditions.visibilityOf(element));
        element.clear();
        element.sendKeys(text);
    }

    protected String getText(WebElement element) {
        return wait.until(ExpectedConditions.visibilityOf(element)).getText();
    }

    protected boolean isDisplayed(WebElement element) {
        try {
            return wait.until(ExpectedConditions.visibilityOf(element)).isDisplayed();
        } catch (TimeoutException e) {
            return false;
        }
    }
}

// LoginPage.java
public class LoginPage extends BasePage {
    @FindBy(id = "username") private WebElement usernameField;
    @FindBy(id = "password") private WebElement passwordField;
    @FindBy(id = "loginBtn") private WebElement loginButton;
    @FindBy(css = ".error-message") private WebElement errorMsg;

    public LoginPage(WebDriver driver) { super(driver); }

    public DashboardPage login(String user, String pass) {
        type(usernameField, user);
        type(passwordField, pass);
        click(loginButton);
        return new DashboardPage(driver);
    }

    public String getErrorMessage() { return getText(errorMsg); }
}

// BaseTest.java
public class BaseTest {
    protected WebDriver driver;

    @BeforeMethod
    public void setUp() {
        String browser = ConfigReader.get("browser");
        driver = DriverFactory.createDriver(browser);
        driver.manage().window().maximize();
        driver.get(ConfigReader.get("base.url"));
    }

    @AfterMethod
    public void tearDown(ITestResult result) {
        if (result.getStatus() == ITestResult.FAILURE) {
            ScreenshotUtils.capture(driver, result.getName());
        }
        if (driver != null) driver.quit();
    }
}

// LoginTest.java
public class LoginTest extends BaseTest {
    @Test(dataProvider = "loginData", dataProviderClass = DataProviders.class)
    public void testLogin(String user, String pass, String expected) {
        LoginPage loginPage = new LoginPage(driver);
        DashboardPage dashboard = loginPage.login(user, pass);
        Assert.assertTrue(dashboard.isLoaded(), "Dashboard not loaded");
    }
}

---

### Q2. How to connect files in Cucumber? What are hooks? (from Screenshot 3)

**Answer / Details:**

Cucumber is a BDD framework that connects business-readable feature files (Gherkin) to Java step definitions via a Test Runner class. The runner uses @CucumberOptions to specify the path to feature files (features) and the package containing step definitions (glue). Hooks (@Before, @After, @BeforeStep, @AfterStep) provide setup/teardown logic similar to TestNG annotations but scoped to Cucumber scenarios.

Cucumber File Structure:

src/test/
├── java/
│   ├── stepDefinitions/
│   │   ├── LoginSteps.java      → Step definition code
│   │   ├── DashboardSteps.java
│   │   └── Hooks.java           → @Before, @After hooks
│   ├── runners/
│   │   └── TestRunner.java      → Connects features + step definitions
│   └── pages/
│       └── LoginPage.java       → Page Objects
└── resources/
    └── features/
        ├── login.feature        → Gherkin scenarios
        └── dashboard.feature


Test Runner — connects everything:
java
@RunWith(Cucumber.class)
@CucumberOptions(
    features = "src/test/resources/features",   // feature file location
    glue = {"stepDefinitions"},                  // step definition package
    plugin = {
        "pretty",                                // console output
        "html:target/cucumber-report.html",      // HTML report
        "json:target/cucumber.json",             // JSON for Jenkins
        "io.qameta.allure.cucumber7jvm.AllureCucumber7Jvm"  // Allure
    },
    tags = "@smoke",                             // run only smoke tests
    monochrome = true,                           // readable console
    dryRun = false                               // set true to check missing steps
)
public class TestRunner { }


Hooks — setup/teardown for Cucumber:
java
public class Hooks {
    private WebDriver driver;

    @Before                  // runs BEFORE each scenario
    public void setUp() {
        driver = DriverFactory.createDriver("chrome");
        driver.manage().window().maximize();
        ScenarioContext.setDriver(driver);
    }

    @Before("@api")         // conditional hook — only for @api tagged scenarios
    public void setupAPI() {
        RestAssured.baseURI = ConfigReader.get("api.base.url");
    }

    @After                   // runs AFTER each scenario
    public void tearDown(Scenario scenario) {
        if (scenario.isFailed()) {
            byte[] screenshot = ((TakesScreenshot) driver).getScreenshotAs(OutputType.BYTES);
            scenario.attach(screenshot, "image/png", scenario.getName());
        }
        if (driver != null) driver.quit();
    }

    @AfterStep               // runs after EACH step
    public void afterStep(Scenario scenario) {
        // Optional: capture screenshot after every step
    }

    @BeforeAll               // runs ONCE before all scenarios (Cucumber 7+)
    public static void beforeAll() {
        System.out.println("Starting test suite...");
    }

    @AfterAll                // runs ONCE after all scenarios
    public static void afterAll() {
        System.out.println("Suite complete. Generating reports...");
    }
}


Hook Execution Order:

@BeforeAll (once)
  @Before (each scenario)
    @BeforeStep (each step)
      Given... When... Then...
    @AfterStep (each step)
  @After (each scenario)
@AfterAll (once)

---

### Q3. How do you handle flaky test cases? (from Screenshot 3)

**Answer / Details:**

Definition: A flaky test is one that passes and fails intermittently without any code change.

Root Causes & Fixes:

| Root Cause | Detection | Fix |
|-----------|-----------|-----|
| Timing issues | Fails on slow machines, passes on fast | Explicit waits, not Thread.sleep |
| Test data dependency | Fails after another test modifies data | Independent test data, cleanup |
| Order dependency | Fails when run in different order | Each test sets up own preconditions |
| Shared state | Static variables, shared WebDriver | ThreadLocal, fresh driver per test |
| Environment issues | Fails on CI, passes locally | Headless mode, fixed viewport |
| Animation/transitions | Click happens before animation ends | Wait for animation to complete |
| Network latency | AJAX calls not complete | Wait for jQuery.active == 0 |

Management Strategy:
1. Track flaky rate — dashboard showing flaky test trends
2. Quarantine — move flaky tests to separate suite, don't block CI pipeline
3. Retry mechanism — retry failed tests once (TestNG IRetryAnalyzer)
4. Fix deadline — every quarantined test must be fixed within 1 sprint
5. Flaky test SLA — team target < 2% flaky rate

---

### Q4. Explain Maven lifecycle? (from Screenshot 3 — frequently asked)

**Answer / Details:**

Maven is a build automation and dependency management tool. It uses pom.xml to define project structure, dependencies, and build plugins. The build lifecycle is a sequence of phases — each phase executes all previous phases automatically.

Maven Build Lifecycle Phases:

| Phase | What It Does | Command |
|-------|-------------|---------|
| validate | Validate project structure, pom.xml | mvn validate |
| compile | Compile source code (.java → .class) | mvn compile |
| test | Run unit tests (JUnit/TestNG) | mvn test |
| package | Package compiled code (JAR/WAR) | mvn package |
| verify | Run integration tests | mvn verify |
| install | Install package to local repository (~/.m2) | mvn install |
| deploy | Deploy package to remote repository | mvn deploy |
| clean | Delete target/ directory | mvn clean |

Important: Each phase runs ALL previous phases. mvn package = validate + compile + test + package.

Common Maven Commands for SDET:
`bash

---

### Q5. Git commands you use daily? (from Screenshot 3 — very frequently asked)

**Answer / Details:**

Git is a distributed version control system. Every developer has a full copy of the repository. Key concepts: staging area (index between working directory and commits), branches (lightweight pointers to commits), and remotes (connections to shared repositories like GitHub/GitLab).

`bash

---

### Q6. Git merge vs rebase? How do you handle merge conflicts? (from Screenshot 3)

**Answer / Details:**

Merge vs Rebase:

| Aspect | Merge | Rebase |
|--------|-------|--------|
| History | Preserves all commits + creates merge commit | Rewrites history, linear commit line |
| Use when | Merging feature → main (shared branches) | Updating feature branch from main |
| Safety | Safe for shared branches | NEVER rebase shared/public branches |
| Graph | Non-linear (branching visible) | Linear (clean history) |

`bash

---

### 1. Pull latest and merge

**Answer / Details:**

git checkout main
git pull origin main
git checkout feature/login
git merge main

---

### 2. Git shows conflict markers in affected files:

**Answer / Details:**

<<<<<<< HEAD
String url = "https://staging.example.com";
=======
String url = "https://qa.example.com";
>>>>>>> main

---

### 3. Resolve manually — choose correct version:

**Answer / Details:**

String url = "https://staging.example.com";

---

### 4. Stage resolved files

**Answer / Details:**

git add .

---

### 5. Complete the merge

**Answer / Details:**

git commit -m "Resolved merge conflicts with main"

---

### 6. Push

**Answer / Details:**

git push origin feature/login
`

Best Practices:
- Pull from main frequently (daily) to minimize conflicts
- Keep feature branches short-lived (1-3 days max)
- Communicate with team when modifying shared files
- Use IDE merge tools (IntelliJ, VS Code) for complex conflicts

---

### Q7. Git branching strategy in your project?

**Answer / Details:**

GitFlow (most common in Indian IT companies):


main ─────────────────────────────────────────→ (production)
  │                                     ↑
  └─ develop ──────────────────────────→ (merge to main for release)
       │            ↑         ↑
       ├─ feature/login ──────┘         (feature branches)
       ├─ feature/dashboard ──┘
       │
       └─ release/v1.0 ────→ (release testing)
                    │
              hotfix/bugfix ──→ main    (emergency production fix)


| Branch | Purpose | Merges To |
|--------|---------|-----------|
| main | Production code | — |
| develop | Integration branch | main (via release) |
| feature/* | New features | develop |
| release/* | Release preparation | main + develop |
| hotfix/* | Production bug fixes | main + develop |

---

### Q8. Explain CI/CD integration of test automation in Jenkins/GitHub Actions? (Wipro — Screenshot 2)

**Answer / Details:**

CI (Continuous Integration) automatically builds and tests code on every commit. CD (Continuous Delivery/Deployment) automatically deploys to staging/production after tests pass.

For SDETs: CI/CD means your automation suite runs automatically on every code change — catching bugs before they reach production. Key components: source control trigger → build → test execution → report generation → notification.

Jenkins Pipeline (Declarative):

groovy
pipeline {
    agent any

    tools {
        maven 'Maven-3.9'
        jdk 'JDK-17'
    }

    environment {
        BROWSER = 'chrome'
        ENV = 'staging'
    }

    parameters {
        choice(name: 'TEST_SUITE', choices: ['smoke', 'regression', 'all'], description: 'Test suite')
        choice(name: 'BROWSER', choices: ['chrome', 'firefox', 'edge'], description: 'Browser')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/vikrant/automation.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
        }

        stage('Run Tests') {
            steps {
                sh """
                    mvn test \
                        -DsuiteXmlFile=testng-${params.TEST_SUITE}.xml \
                        -Dbrowser=${params.BROWSER} \
                        -Denv=${ENV}
                """
            }
        }

        stage('Generate Report') {
            steps {
                allure includeProperties: false, results: [[path: 'allure-results']]
            }
        }
    }

    post {
        always {
            publishHTML(target: [
                reportDir: 'target/surefire-reports',
                reportFiles: 'index.html',
                reportName: 'Test Report'
            ])
        }
        failure {
            emailext(
                subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "Check: ${env.BUILD_URL}",
                to: 'vikrant@example.com'
            )
        }
        success {
            echo 'All tests passed!'
        }
    }
}


GitHub Actions:

`yaml

---

### Q9. Docker for Test Automation (trending in 2026)

**Answer / Details:**

Docker packages applications and their dependencies into lightweight, portable containers that run identically on any machine. For SDETs, Docker solves the "works on my machine" problem by ensuring identical browser versions, driver versions, and OS configurations across local, CI, and production environments.

Why Docker for testing?
- Consistent environment — same browser/driver versions everywhere
- Parallel execution — spin up multiple browser containers
- Isolated — no interference between test runs
- Scalable — add more containers as needed

`dockerfile

---

### Q10. What is Page Object Model (POM) and how do you implement it? (Wipro — Screenshot 2)

**Answer / Details:**

POM is the most widely used design pattern in Selenium automation. It creates an abstraction layer between tests and UI elements — tests describe *what* to do, page objects describe *how* to do it. If the UI changes, only the page object needs updating; all tests remain untouched.

POM Principles:
1. Each web page = separate Java class
2. Locators are defined as class variables (private)
3. Actions are defined as methods (public)
4. Tests call page methods, never interact with locators directly
5. If UI changes, only the Page Object changes — tests remain untouched

Benefits:
- Maintainability — locator change = 1 file update
- Readability — tests read like business actions
- Reusability — page methods reused across tests
- Reduced duplication — locators defined once

java
// With PageFactory (annotation-based)
public class LoginPage extends BasePage {
    @FindBy(id = "username")
    private WebElement usernameField;

    @FindBy(css = "input[type='password']")
    private WebElement passwordField;

    @FindBy(xpath = "//button[@data-testid='login-btn']")
    private WebElement loginButton;

    @FindBy(className = "error-message")
    private WebElement errorMessage;

    public LoginPage(WebDriver driver) {
        super(driver);
        PageFactory.initElements(driver, this);
    }

    public DashboardPage loginAs(String user, String pass) {
        type(usernameField, user);
        type(passwordField, pass);
        click(loginButton);
        return new DashboardPage(driver);
    }

    public boolean isErrorDisplayed() {
        return isDisplayed(errorMessage);
    }

    public String getErrorText() {
        return getText(errorMessage);
    }
}

// Test — clean, readable, no locators
@Test
public void testValidLogin() {
    LoginPage loginPage = new LoginPage(driver);
    DashboardPage dashboard = loginPage.loginAs("admin", "admin123");
    Assert.assertTrue(dashboard.isWelcomeDisplayed());
}

@Test
public void testInvalidLogin() {
    LoginPage loginPage = new LoginPage(driver);
    loginPage.loginAs("invalid", "wrong");
    Assert.assertTrue(loginPage.isErrorDisplayed());
    Assert.assertEquals(loginPage.getErrorText(), "Invalid credentials");
}

---

### Q11. What is instance variable? How is it different from local and static? (from Screenshot 3)

**Answer / Details:**

| Type | Declared | Scope | Lifetime | Default Value |
|------|----------|-------|----------|---------------|
| Instance variable | Inside class, outside method | Each object has its own copy | As long as object exists | Yes (0, null, false) |
| Local variable | Inside method/block | Only within that method/block | Only during method execution | No (must initialize) |
| Static variable | With static keyword | Shared across ALL objects | As long as class is loaded | Yes (0, null, false) |

java
public class TestConfig {
    // Instance variable — each object has its own
    String testName;
    WebDriver driver;

    // Static variable — shared by all objects
    static int testCount = 0;

    public void runTest() {
        // Local variable — exists only in this method
        String result = "PASS";
        testCount++;
        System.out.println(testName + ": " + result);
    }
}

TestConfig t1 = new TestConfig();
t1.testName = "Login Test";    // instance variable — belongs to t1

TestConfig t2 = new TestConfig();
t2.testName = "Dashboard Test"; // instance variable — belongs to t2

// t1.testName ≠ t2.testName (separate copies)
// TestConfig.testCount is shared (one copy)

---

### Q12. Explain Agile Retrospective? (Accenture — Screenshot 1)

**Answer / Details:**

A Sprint Retrospective is a meeting held at the end of each sprint where the team reflects on the sprint process and identifies improvements.

Format:
1. What went well? — celebrate successes
2. What didn't go well? — identify problems (not blame)
3. What can we improve? — actionable items for next sprint

Example for SDET team:

| What Went Well | What Didn't Go Well | Action Items |
|---------------|--------------------|--------------| 
| Automated 30 new regression tests | 5 flaky tests blocked CI pipeline | Fix flaky tests this sprint |
| API tests caught 3 bugs before release | Test data setup takes too long | Create API-based test data factory |
| Good collaboration with dev on locators | Selenium Grid crashed twice | Move to Docker-based grid |

Duration: 1-1.5 hours (for a 2-week sprint)
Attendees: Scrum Master, Dev Team, QA/SDET, Product Owner (optional)
Output: 2-3 concrete action items assigned to team members

---

### Q13. What is the difference between Smoke Testing vs Sanity Testing vs Regression Testing?

**Answer / Details:**

| Aspect | Smoke Testing | Sanity Testing | Regression Testing |
|--------|--------------|----------------|-------------------|
| Purpose | Verify basic functionality works | Verify specific fix/feature works | Verify existing features not broken |
| When | After new build deployed | After bug fix or minor change | After any code change |
| Scope | Broad but shallow | Narrow and deep | Broad and deep |
| Who | QA/Automation | QA/Automation | QA/Automation |
| Also called | Build verification test | Build acceptance test | — |
| Automation | Always automate | Partially automate | Always automate |
| Example | Login works, homepage loads, search works | Login bug fixed → verify only login flow | Full test suite — all modules |
| Time | 15-30 min | 30-60 min | 2-8 hours |

---

### Q14. What is Performance Testing? (trending in 2026 — from Screenshot 4 LinkedIn profile)

**Answer / Details:**

Performance testing validates that the application meets speed, scalability, and stability requirements under various load conditions. As an SDET, you should know the types of performance testing, common tools, and how to interpret results (response time, throughput, error rate, percentiles P95/P99).

| Type | What It Tests | Tool |
|------|-------------|------|
| Load Testing | Behavior under expected user load | JMeter, k6, Gatling |
| Stress Testing | Breaking point — beyond expected load | JMeter, Locust |
| Spike Testing | Sudden increase in load | k6, JMeter |
| Endurance/Soak Testing | Sustained load over long time | JMeter, Gatling |
| Scalability Testing | How well system scales with more users | k6, AWS Load Testing |

Basic JMeter Test Plan Structure:

Test Plan
├── Thread Group (100 users, 10 ramp-up, 5 loops)
│   ├── HTTP Request (GET /api/users)
│   ├── HTTP Request (POST /api/login)
│   └── Response Assertion (status = 200)
├── Listener: Summary Report
├── Listener: Graph Results
└── Listener: View Results Tree


k6 (modern performance testing — JavaScript-based):
javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export let options = {
    stages: [
        { duration: '30s', target: 50 },   // ramp up to 50 users
        { duration: '1m', target: 50 },     // stay at 50 users
        { duration: '30s', target: 0 },     // ramp down
    ],
};

export default function () {
    let res = http.get('https://api.example.com/users');
    check(res, {
        'status is 200': (r) => r.status === 200,
        'response time < 500ms': (r) => r.timings.duration < 500,
    });
    sleep(1);
}

---

### Q15. What is API Security Testing? (trending in 2026)

**Answer / Details:**

API security testing verifies that APIs are protected against common vulnerabilities listed in the OWASP API Security Top 10. As an SDET, you should automate basic security checks as part of the regression suite — authentication, authorization, injection attacks, and rate limiting.

Common API Security Tests:

| # | Test | What to Check |
|---|------|--------------|
| 1 | Broken Authentication | Access without token → 401 |
| 2 | Broken Authorization | User A accessing User B's data → 403 |
| 3 | SQL Injection | Send ' OR 1=1 -- in parameters → should NOT expose data |
| 4 | XSS | Send <script>alert('xss')</script> → should be sanitized |
| 5 | Rate Limiting | Send 1000 requests/sec → should get 429 |
| 6 | HTTPS Only | HTTP request → should redirect to HTTPS |
| 7 | Sensitive Data Exposure | Passwords, tokens should NOT appear in response |
| 8 | CORS | Cross-origin requests should be restricted |

java
// Test: Access without authentication
@Test
public void testNoAuth() {
    given()
        .baseUri("https://api.example.com")
    .when()
        .get("/api/users")
    .then()
        .statusCode(401);
}

// Test: SQL Injection
@Test
public void testSQLInjection() {
    given()
        .queryParam("name", "' OR 1=1 --")
    .when()
        .get("/api/users/search")
    .then()
        .statusCode(anyOf(is(400), is(403)))  // should reject, not return data
        .body("$", not(hasKey("password")));    // no sensitive data leak
}

// Test: Authorization (User A can't access User B)
@Test
public void testBrokenAuthorization() {
    given()
        .header("Authorization", "Bearer " + userAToken)
    .when()
        .get("/api/users/userB/profile")
    .then()
        .statusCode(403);
}

---

## 16_Additional_SQL_Coding.md

### SQ1. Find employees with salary greater than Adam's salary (from Screenshot 3)

**Answer / Details:**

Approach: Use a subquery to get Adam's salary, then filter. Alternative: self JOIN to compare directly. Subquery is simpler; JOIN is more flexible for complex comparisons.

sql
-- Method 1: Subquery
SELECT * FROM employees
WHERE salary > (SELECT salary FROM employees WHERE name = 'Adam');

-- Method 2: Self JOIN
SELECT e.* FROM employees e
JOIN employees adam ON adam.name = 'Adam'
WHERE e.salary > adam.salary;

-- Result: Bob (90000), Vikrant (95000)

---

### SQ2. Find the Nth highest salary (multiple methods — very frequently asked)

**Answer / Details:**

This is the #1 most asked SQL coding question. Know at least 3 methods:
1. DENSE_RANK() — best approach, handles ties correctly
2. LIMIT + OFFSET — MySQL-specific, simple but doesn't handle ties
3. Correlated subquery — works without window functions
4. CTE + DENSE_RANK — cleanest and most readable

sql
-- Method 1: DENSE_RANK (handles duplicates correctly)
SELECT * FROM (
    SELECT name, salary,
        DENSE_RANK() OVER (ORDER BY salary DESC) AS rank
    FROM employees
) ranked
WHERE rank = 3;  -- 3rd highest

-- Method 2: LIMIT + OFFSET
SELECT DISTINCT salary FROM employees
ORDER BY salary DESC
LIMIT 1 OFFSET 2;  -- 3rd highest (0-indexed offset)

-- Method 3: Subquery (no window functions)
SELECT DISTINCT salary FROM employees e1
WHERE 3 = (
    SELECT COUNT(DISTINCT salary) FROM employees e2
    WHERE e2.salary >= e1.salary
);

-- Method 4: CTE
WITH RankedSalaries AS (
    SELECT DISTINCT salary,
        DENSE_RANK() OVER (ORDER BY salary DESC) AS rank
    FROM employees
)
SELECT salary FROM RankedSalaries WHERE rank = 3;

---

### SQ3. Find the top 3 highest paid employees in each department

**Answer / Details:**

Approach: Use DENSE_RANK() with PARTITION BY department to rank employees within each department separately. Filter where rank ≤ 3. This is a very common follow-up to the Nth salary question.

sql
WITH RankedByDept AS (
    SELECT name, department, salary,
        DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_rank
    FROM employees
)
SELECT name, department, salary, dept_rank
FROM RankedByDept
WHERE dept_rank <= 3
ORDER BY department, dept_rank;

---

### SQ4. Find employees who earn more than their manager

**Answer / Details:**

Approach: Self JOIN — join the employees table with itself, matching employee.manager_id = manager.id. Then filter where employee salary > manager salary. Classic self-join interview question.

sql
SELECT e.name AS employee, e.salary AS emp_salary,
       m.name AS manager, m.salary AS mgr_salary
FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;

---

### SQ5. Find departments where average salary is greater than overall average

**Answer / Details:**

Approach: Use HAVING with a subquery that calculates the overall average. HAVING filters groups (after GROUP BY), unlike WHERE which filters individual rows.

sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > (SELECT AVG(salary) FROM employees);

---

### SQ6. Find employees hired in the last 2 years

**Answer / Details:**

sql
-- MySQL
SELECT * FROM employees
WHERE hire_date >= DATE_SUB(CURDATE(), INTERVAL 2 YEAR);

-- PostgreSQL
SELECT * FROM employees
WHERE hire_date >= CURRENT_DATE - INTERVAL '2 years';

-- SQL Server
SELECT * FROM employees
WHERE hire_date >= DATEADD(YEAR, -2, GETDATE());

-- Generic (works everywhere)
SELECT * FROM employees
WHERE hire_date >= '2024-02-07';  -- manually calculate

---

### SQ7. Find second highest salary in each department

**Answer / Details:**

sql
WITH RankedSalaries AS (
    SELECT name, department, salary,
        DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rank
    FROM employees
)
SELECT name, department, salary
FROM RankedSalaries
WHERE rank = 2;

---

### SQ8. Find employees with consecutive IDs (gap detection)

**Answer / Details:**

Gap detection finds missing values in a sequence. Uses a correlated subquery to check if the next ID exists. Useful for finding missing records, time gaps, or sequence breaks.

sql
-- Find gaps in ID sequence
SELECT id + 1 AS gap_start,
       (SELECT MIN(id) FROM employees e2 WHERE e2.id > e1.id) - 1 AS gap_end
FROM employees e1
WHERE NOT EXISTS (
    SELECT 1 FROM employees e2 WHERE e2.id = e1.id + 1
)
AND id < (SELECT MAX(id) FROM employees);

---

### SQ9. Pivot / Transpose rows to columns

**Answer / Details:**

Pivoting converts row values into column headers. In databases without native PIVOT support, use CASE inside aggregate functions. Each CASE expression creates one output column.

sql
-- Count employees per department (pivot)
SELECT
    SUM(CASE WHEN department = 'Engineering' THEN 1 ELSE 0 END) AS Engineering,
    SUM(CASE WHEN department = 'Marketing' THEN 1 ELSE 0 END) AS Marketing,
    SUM(CASE WHEN department = 'Sales' THEN 1 ELSE 0 END) AS Sales
FROM employees;

-- Result: Engineering=4, Marketing=3, Sales=2

-- Salary stats per department
SELECT department,
    COUNT(*) AS total,
    MIN(salary) AS min_salary,
    MAX(salary) AS max_salary,
    ROUND(AVG(salary), 2) AS avg_salary,
    SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC;

---

### SQ10. Running total / Cumulative sum

**Answer / Details:**

Window functions with OVER (ORDER BY ...) compute running aggregates without collapsing rows. SUM() OVER (ORDER BY hire_date) gives cumulative sum. ROWS BETWEEN 2 PRECEDING AND CURRENT ROW creates a sliding window for moving averages.

sql
SELECT name, salary,
    SUM(salary) OVER (ORDER BY hire_date) AS running_total,
    AVG(salary) OVER (ORDER BY hire_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) AS moving_avg
FROM employees
ORDER BY hire_date;

---

### SQ11. Find employees whose name starts and ends with a vowel

**Answer / Details:**

sql
-- MySQL / PostgreSQL
SELECT * FROM employees
WHERE LOWER(name) REGEXP '^[aeiou].*[aeiou]$';

-- SQL Server
SELECT * FROM employees
WHERE name LIKE '[aeiou]%[aeiou]';

-- Generic (using SUBSTRING)
SELECT * FROM employees
WHERE LOWER(SUBSTRING(name, 1, 1)) IN ('a','e','i','o','u')
  AND LOWER(SUBSTRING(name, LENGTH(name), 1)) IN ('a','e','i','o','u');

---

### SQ12. Self JOIN — find employees in the same department

**Answer / Details:**

sql
SELECT e1.name AS employee1, e2.name AS employee2, e1.department
FROM employees e1
JOIN employees e2 ON e1.department = e2.department
WHERE e1.id < e2.id  -- avoid duplicates and self-pairing
ORDER BY e1.department;

---

### SQ13. Find departments with more than 3 employees

**Answer / Details:**

sql
SELECT department, COUNT(*) AS emp_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 3;

---

### SQ14. Delete duplicate rows (keep one copy)

**Answer / Details:**

Three approaches from most elegant to most portable:
1. CTE + ROW_NUMBER — cleanest; partition by duplicate columns, delete where row_num > 1
2. DELETE with MIN(id) — keep the first occurrence, delete rest
3. Temp table — most portable; copy distinct rows, truncate, reinsert

sql
-- Method 1: Using CTE + ROW_NUMBER
WITH CTE AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY name, department ORDER BY id) AS row_num
    FROM employees
)
DELETE FROM CTE WHERE row_num > 1;

-- Method 2: Keep the row with minimum ID
DELETE FROM employees
WHERE id NOT IN (
    SELECT MIN(id) FROM employees
    GROUP BY name, department
);

-- Method 3: Using temporary table
CREATE TABLE temp_employees AS
SELECT DISTINCT * FROM employees;
TRUNCATE TABLE employees;
INSERT INTO employees SELECT * FROM temp_employees;
DROP TABLE temp_employees;

---

### SQ15. LEAD and LAG — compare with next/previous row

**Answer / Details:**

LEAD() looks at the next row; LAG() looks at the previous row in the ordered result set. Both are window functions that enable row-to-row comparisons without self-joins. Essential for trend analysis, gap detection, and calculating differences between consecutive records.

sql
-- Compare each employee's salary with the next higher salary
SELECT name, salary,
    LEAD(salary) OVER (ORDER BY salary) AS next_salary,
    LAG(salary) OVER (ORDER BY salary) AS prev_salary,
    salary - LAG(salary) OVER (ORDER BY salary) AS salary_diff
FROM employees
ORDER BY salary;

-- Find employees who got a salary increase (comparing with previous hire)
SELECT name, hire_date, salary,
    LAG(salary) OVER (ORDER BY hire_date) AS prev_emp_salary,
    salary - LAG(salary) OVER (ORDER BY hire_date) AS diff
FROM employees;

---

### SQ16. Find the department with the highest total salary

**Answer / Details:**

sql
-- Method 1: ORDER BY + LIMIT
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
ORDER BY total_salary DESC
LIMIT 1;

-- Method 2: Subquery with MAX
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING SUM(salary) = (
    SELECT MAX(dept_total) FROM (
        SELECT SUM(salary) AS dept_total
        FROM employees
        GROUP BY department
    ) sub
);

---

### SQ17. String Functions frequently asked in interviews

**Answer / Details:**

String manipulation is common in data cleaning and validation queries. Know the key functions: CONCAT, SUBSTRING, LENGTH, UPPER/LOWER, TRIM, REPLACE, REVERSE, and POSITION/INSTR. Syntax varies slightly between MySQL, PostgreSQL, and SQL Server.

sql
-- Concatenation
SELECT CONCAT(name, ' - ', department) AS full_info FROM employees;

-- Substring
SELECT SUBSTRING(name, 1, 3) AS short_name FROM employees;  -- first 3 chars

-- Length
SELECT name, LENGTH(name) AS name_length FROM employees;

-- Upper/Lower
SELECT UPPER(name), LOWER(department) FROM employees;

-- Trim
SELECT TRIM('  Vikrant  ') AS trimmed;  -- 'Vikrant'
SELECT LTRIM('  left'), RTRIM('right  ');

-- Replace
SELECT REPLACE(name, 'a', '@') FROM employees;

-- Reverse
SELECT REVERSE(name) FROM employees;

-- Position/INSTR
SELECT name, POSITION('a' IN name) AS a_position FROM employees;  -- PostgreSQL
SELECT name, INSTR(name, 'a') AS a_position FROM employees;       -- MySQL

---

### SQ18. Date Functions frequently asked

**Answer / Details:**

Date functions are database-specific — syntax differs significantly between MySQL, PostgreSQL, SQL Server, and Oracle. Know how to: get current date, extract parts (year/month/day), calculate date differences, format dates, and filter by date ranges.

sql
-- Current date/time
SELECT NOW();                    -- 2026-02-07 14:30:00
SELECT CURDATE();                -- 2026-02-07
SELECT CURRENT_TIMESTAMP;

-- Extract parts
SELECT YEAR(hire_date), MONTH(hire_date), DAY(hire_date) FROM employees;
SELECT EXTRACT(YEAR FROM hire_date) FROM employees;  -- PostgreSQL

-- Date arithmetic
SELECT name, hire_date,
    DATEDIFF(CURDATE(), hire_date) AS days_employed,   -- MySQL
    TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) AS years  -- MySQL
FROM employees;

-- Format
SELECT DATE_FORMAT(hire_date, '%d-%M-%Y') FROM employees;  -- MySQL: 15-January-2020
SELECT TO_CHAR(hire_date, 'DD-Mon-YYYY') FROM employees;   -- PostgreSQL: 15-Jan-2020

-- Find employees hired on a specific day of week
SELECT * FROM employees
WHERE DAYNAME(hire_date) = 'Monday';  -- MySQL

---

### SQ19. Transaction & ACID Properties (theoretical)

**Answer / Details:**

ACID Properties:

| Property | Meaning | Example |
|----------|---------|---------|
| Atomicity | All or nothing — transaction fully completes or fully rolls back | Transfer money: debit + credit must both succeed |
| Consistency | Database moves from one valid state to another | After transfer, total balance remains same |
| Isolation | Concurrent transactions don't interfere | Two users booking same seat — only one succeeds |
| Durability | Committed data survives system failure | Power outage after commit — data preserved |

sql
-- Transaction example
START TRANSACTION;

UPDATE accounts SET balance = balance - 1000 WHERE id = 1;  -- debit
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;  -- credit

-- If both succeed:
COMMIT;

-- If any fails:
ROLLBACK;

---

### SQ20. Common Table Expression (CTE) — Recursive (advanced)

**Answer / Details:**

Recursive CTEs reference themselves to process hierarchical/tree-structured data. Structure: base case (anchor member) + UNION ALL + recursive case (references the CTE itself). Terminates when the recursive case returns no rows. Common uses: org charts, file trees, bill of materials.

sql
-- Recursive CTE: Find employee hierarchy (org chart)
WITH RECURSIVE OrgChart AS (
    -- Base case: top-level managers (no manager)
    SELECT id, name, manager_id, 1 AS level,
           CAST(name AS VARCHAR(500)) AS path
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive case: employees reporting to managers
    SELECT e.id, e.name, e.manager_id, oc.level + 1,
           CONCAT(oc.path, ' → ', e.name)
    FROM employees e
    JOIN OrgChart oc ON e.manager_id = oc.id
)
SELECT * FROM OrgChart ORDER BY path;

-- Result:
-- Adam (Level 1)
-- Adam → Bob (Level 2)
-- Adam → Charlie (Level 2)
-- Adam → Vikrant (Level 2)
-- Diana (Level 1)
-- Diana → Eve (Level 2)

---

### SQ21. Find employees with salary between the 25th and 75th percentile

**Answer / Details:**

sql
WITH Percentiles AS (
    SELECT salary,
        PERCENT_RANK() OVER (ORDER BY salary) AS pct_rank
    FROM employees
)
SELECT * FROM employees
WHERE salary BETWEEN
    (SELECT MIN(salary) FROM Percentiles WHERE pct_rank >= 0.25)
    AND
    (SELECT MAX(salary) FROM Percentiles WHERE pct_rank <= 0.75);

---

### SQ22. Write a query to find all combinations (CROSS JOIN)

**Answer / Details:**

CROSS JOIN produces the cartesian product — every row from table A paired with every row from table B. Practical SDET use case: generating a test matrix of all browser × OS × resolution combinations for cross-browser testing.

sql
-- Find all possible employee-department combinations
SELECT e.name, d.department
FROM employees e
CROSS JOIN (SELECT DISTINCT department FROM employees) d
ORDER BY e.name, d.department;

-- Practical use: Generate test matrix
SELECT browser, os, resolution
FROM (SELECT 'Chrome' AS browser UNION SELECT 'Firefox' UNION SELECT 'Edge') b
CROSS JOIN (SELECT 'Windows' AS os UNION SELECT 'Mac' UNION SELECT 'Linux') o
CROSS JOIN (SELECT '1920x1080' AS resolution UNION SELECT '1366x768') r;

---

### SQ23. Dynamic column selection with CASE (interview favorite)

**Answer / Details:**

sql
-- Grade employees based on salary
SELECT name, salary,
    CASE
        WHEN salary >= 90000 THEN 'A - Top Performer'
        WHEN salary >= 80000 THEN 'B - Above Average'
        WHEN salary >= 70000 THEN 'C - Average'
        ELSE 'D - Below Average'
    END AS grade
FROM employees
ORDER BY salary DESC;

-- Count per grade
SELECT
    SUM(CASE WHEN salary >= 90000 THEN 1 ELSE 0 END) AS grade_A,
    SUM(CASE WHEN salary >= 80000 AND salary < 90000 THEN 1 ELSE 0 END) AS grade_B,
    SUM(CASE WHEN salary >= 70000 AND salary < 80000 THEN 1 ELSE 0 END) AS grade_C,
    SUM(CASE WHEN salary < 70000 THEN 1 ELSE 0 END) AS grade_D
FROM employees;

---

### SQ24. COALESCE and IFNULL — handle NULLs

**Answer / Details:**

COALESCE is the SQL standard function that returns the first non-NULL value from a list of arguments. It works on all databases. IFNULL (MySQL), ISNULL (SQL Server), and NVL (Oracle) are database-specific equivalents that accept only 2 arguments.

sql
-- COALESCE — returns first non-NULL value
SELECT name,
    COALESCE(manager_id, 0) AS manager_id,
    COALESCE(department, 'Unassigned') AS department
FROM employees;

-- IFNULL (MySQL specific)
SELECT name, IFNULL(manager_id, 'No Manager') FROM employees;

-- ISNULL (SQL Server)
SELECT name, ISNULL(manager_id, 0) FROM employees;

-- NVL (Oracle)
SELECT name, NVL(manager_id, 0) FROM employees;

-- Practical: Replace NULL salary with department average
SELECT name, department,
    COALESCE(salary, (SELECT AVG(salary) FROM employees e2 WHERE e2.department = e1.department)) AS salary
FROM employees e1;

---

### SQ25. EXISTS vs IN — performance difference

**Answer / Details:**

sql
-- IN — loads all results into memory, then checks
SELECT * FROM employees
WHERE department IN (SELECT department FROM departments WHERE active = 1);

-- EXISTS — checks row by row, stops at first match (better for large datasets)
SELECT * FROM employees e
WHERE EXISTS (
    SELECT 1 FROM departments d
    WHERE d.department = e.department AND d.active = 1
);


| Aspect | IN | EXISTS |
|--------|-----|--------|
| Subquery result | Loads ALL into memory | Checks row by row |
| NULL handling | Cannot match NULLs | Handles NULLs properly |
| Performance (large subquery) | Slower | Faster |
| Performance (small subquery) | Faster | Slower |
| Readability | Simpler | More complex |

Rule of thumb: Use EXISTS when the subquery result is large; use IN when the subquery result is small.

---

## 17_AI_Testing_Interview_Questions.md

### Q1. What is AI-based testing / AI-powered testing?

**Answer / Details:**

AI-based testing uses Artificial Intelligence and Machine Learning techniques to enhance, automate, and optimize the software testing process. It goes beyond traditional automation by making tests smarter, self-healing, and adaptive.

How AI is used in testing:

| Area | Traditional Approach | AI-Powered Approach |
|------|---------------------|---------------------|
| Test case generation | Manual writing | AI generates test cases from requirements/user stories |
| Locator maintenance | Manual update when UI changes | Self-healing locators auto-fix broken selectors |
| Test execution | Run all tests every time | AI selects only impacted tests (smart test selection) |
| Defect prediction | Find bugs after coding | ML predicts which code areas are likely to have bugs |
| Visual testing | Pixel-by-pixel comparison | AI detects visual anomalies intelligently |
| Log analysis | Manual reading | AI identifies failure patterns from logs |
| Test data | Manual creation | AI generates realistic synthetic test data |
| Flaky test detection | Manual analysis | AI identifies and quarantines flaky tests automatically |

---

### Q2. What AI tools are you using in your current project?

**Answer / Details:**

Answer (personalized for Vikrant):

"In my current project at CloudAngles (PersonifyHealth), I use the following AI tools:"

| Tool | How I Use It | Impact |
|------|-------------|--------|
| Windsurf (Cascade AI) | AI-assisted test script generation, code review, debugging, framework setup | 40-50% faster script writing |
| GitHub Copilot | Auto-complete test methods, generate assertions, suggest locators | Reduces boilerplate code |
| Claude AI | Review test strategy, generate test scenarios from requirements, explain complex code | Better test coverage |
| Playwright (with AI features) | Smart locator generation, auto-waiting, codegen for recording tests | More resilient tests |

Real example:
"When I need to write API test cases for a new endpoint, I describe the API spec to Claude/Windsurf and it generates the complete test class with positive, negative, and edge case scenarios. I then review, customize, and integrate it into our framework. This reduces test creation time from 2-3 hours to 30 minutes."

---

### Q3. What are AI testing tools available in the market?

**Answer / Details:**

| Tool | Category | Key Features | Pricing |
|------|----------|-------------|---------|
| Testim.io | AI test automation | Self-healing locators, smart authoring, visual testing | Paid |
| Applitools Eyes | Visual AI testing | Visual regression, cross-browser visual testing, AI-powered comparison | Paid |
| Mabl | AI test automation | Auto-healing, smart test creation, CI/CD integration | Paid |
| Functionize | AI-powered E2E testing | NLP test creation, self-healing, cloud execution | Enterprise |
| Katalon Studio | AI-augmented testing | Smart wait, self-healing, AI test generation | Free + Paid |
| Sauce Labs | Cloud testing + AI | AI error detection, visual testing, smart analytics | Paid |
| Healenium | Self-healing locators | Open-source, integrates with Selenium/Appium | Free |
| GitHub Copilot | AI code assistant | Code completion, test generation, documentation | Paid |
| Windsurf / Cursor | AI IDE | Full AI-powered coding, debugging, refactoring | Free + Paid |
| ChatGPT / Claude | General AI assistant | Test case generation, strategy, code review | Free + Paid |
| Playwright Codegen | Record & generate | AI-powered test recording with stable locators | Free |
| BrowserStack Percy | Visual testing | AI visual regression testing | Paid |

---

### Q4. What is Self-Healing in test automation?

**Answer / Details:**

Self-healing is an AI-powered mechanism that automatically fixes broken locators when UI elements change, instead of failing the test.

How it works:
1. During test creation, AI stores multiple locator strategies for each element (ID, CSS, XPath, text, attributes)
2. During execution, if primary locator fails, AI tries alternative locators
3. If alternative matches, test continues and locator is auto-updated
4. Reports show which locators were healed

Example with Healenium (open-source):

java
// pom.xml dependency
<dependency>
    <groupId>com.epam.healenium</groupId>
    <artifactId>healenium-web</artifactId>
    <version>3.4.1</version>
</dependency>

// Setup — wrap your WebDriver with SelfHealingDriver
WebDriver delegate = new ChromeDriver();
WebDriver driver = SelfHealingDriver.create(delegate);

// Use normally — if locator breaks, Healenium auto-heals
driver.findElement(By.id("loginBtn")).click();
// If id="loginBtn" changes to id="login-button",
// Healenium finds the element using other attributes and auto-updates


Without self-healing: UI change → test fails → SDET manually fixes locator → redeploy
With self-healing: UI change → AI auto-fixes → test passes → report shows healed locator

---

### Q5. How does AI help in test case generation?

**Answer / Details:**

Methods:

| Method | Input | Output | Tool |
|--------|-------|--------|------|
| From requirements | User story / acceptance criteria | Test scenarios (positive + negative) | ChatGPT, Claude, Copilot |
| From API spec | Swagger/OpenAPI JSON | API test cases with assertions | ChatGPT, Windsurf |
| From code changes | Git diff / PR | Impacted test cases | AI test selection tools |
| From production logs | Error logs, user behavior | Edge case test scenarios | Custom ML models |
| From existing tests | Current test suite | Missing coverage areas | AI coverage analysis |

Prompt example for generating test cases:


Prompt to AI:
"Generate test cases for a Login API endpoint:
- POST /api/auth/login
- Request body: { email: string, password: string }
- Success: 200 with JWT token
- Invalid credentials: 401
- Missing fields: 400
- Account locked after 5 failed attempts: 423
Include positive, negative, boundary, and security test cases."


AI generates:

java
@Test public void testValidLogin() { /* 200 + valid JWT */ }
@Test public void testInvalidPassword() { /* 401 */ }
@Test public void testInvalidEmail() { /* 401 */ }
@Test public void testMissingEmail() { /* 400 */ }
@Test public void testMissingPassword() { /* 400 */ }
@Test public void testEmptyBody() { /* 400 */ }
@Test public void testSQLInjection() { /* should not expose DB */ }
@Test public void testXSSInEmail() { /* should sanitize */ }
@Test public void testAccountLockAfter5Attempts() { /* 423 */ }
@Test public void testLoginWithLockedAccount() { /* 423 */ }
@Test public void testPasswordWithSpecialChars() { /* 200 */ }
@Test public void testMaxLengthEmail() { /* boundary */ }
@Test public void testExpiredToken() { /* 401 */ }

---

### Q6. What is Visual AI Testing?

**Answer / Details:**

Visual AI testing uses computer vision and AI to detect visual differences in web/mobile applications that traditional functional tests miss.

Traditional vs Visual AI:

| Aspect | Traditional Assertion | Visual AI (Applitools) |
|--------|----------------------|----------------------|
| Button text | assertEquals(text, "Submit") | Detects if button is misaligned, overlapped, wrong color |
| Layout | Cannot test | Detects broken layouts across browsers/devices |
| Responsive | Manual check each resolution | AI checks all viewports automatically |
| False positives | Many (pixel-level) | Few (AI ignores insignificant changes) |
| Cross-browser | Test each browser separately | Single test validates all browsers |

Applitools Eyes example:

java
// Setup
Eyes eyes = new Eyes();
eyes.setApiKey("YOUR_API_KEY");

@Test
public void testVisualLogin() {
    eyes.open(driver, "MyApp", "Login Page Test");

    driver.get("https://app.example.com/login");

    // AI captures screenshot and compares with baseline
    eyes.checkWindow("Login Page");

    // Check specific element
    eyes.checkElement(By.id("loginForm"), "Login Form");

    // Check responsive layout
    eyes.checkWindow("After Login", new RectangleSize(375, 812)); // iPhone viewport

    eyes.close();
}


What Visual AI catches that functional tests miss:
- Overlapping elements
- Text truncation
- Wrong fonts/colors
- Broken responsive layouts
- Missing images/icons
- Z-index issues (element hidden behind another)
- CSS rendering differences across browsers

---

### Q7. What is Smart Test Selection / AI Test Impact Analysis?

**Answer / Details:**

Problem: Running full regression suite takes hours. Not all tests are relevant for every code change.

Smart test selection uses AI/ML to analyze code changes and run only the impacted tests.

How it works:
1. AI analyzes the git diff (which files/functions changed)
2. Maps code changes to test dependencies
3. Selects only tests that cover the changed code
4. Runs the minimal test set → faster feedback

Tools:
| Tool | How It Works |
|------|-------------|
| Launchable | ML-based test selection from git history |
| Gradle Enterprise | Predictive test selection |
| Microsoft Playwright | Test dependency tracking |
| Custom ML model | Train on historical test results + code coverage |

Impact:
- Full regression: 500 tests, 5 hours
- Smart selection: 50-80 tests, 30 min (for a typical PR)
- Same defect detection rate (95%+)

---

### Q8. How do you use GitHub Copilot for test automation?

**Answer / Details:**

Practical uses for SDET:

| Use Case | How | Example |
|----------|-----|---------|
| Generate test methods | Write test name, Copilot generates body | testLoginWithInvalidCredentials → full test |
| Generate assertions | Type assert and Copilot suggests | Status code, body, headers |
| Complete Page Objects | Add one locator, Copilot suggests rest | All locators for a form |
| Generate test data | Describe data, Copilot creates | JSON payloads, test objects |
| Write utility methods | Comment describing function | // method to capture screenshot on failure |
| Generate SQL queries | Comment with requirement | // find employees with salary > department avg |
| API test generation | Write endpoint, Copilot generates CRUD | Full REST Assured test class |

Best practices with Copilot:
1. Write clear method names — testCreateUserWithMissingEmail gives better suggestions than test1
2. Add comments before code — // validate response contains all required fields helps Copilot
3. Review every suggestion — AI can generate incorrect assertions or wrong logic
4. Don't blindly accept — always verify generated locators and test data
5. Use for boilerplate — great for repetitive setup/teardown code
6. Pair with your knowledge — AI generates, you validate and improve

java
// Example: Write this comment, Copilot generates the test
// Test: POST /api/users with missing required field 'email' should return 400

@Test
public void testCreateUserWithMissingEmail() {
    // Copilot generates:
    String payload = """
        {
            "name": "Vikrant",
            "password": "test123"
        }
        """;

    given()
        .baseUri("https://api.example.com")
        .contentType(ContentType.JSON)
        .body(payload)
    .when()
        .post("/api/users")
    .then()
        .statusCode(400)
        .body("error", containsString("email is required"));
}

---

### Q9. What is ChatGPT/Claude's role in testing? How do you use AI assistants?

**Answer / Details:**

Use cases for SDETs:

| Task | How to Use AI | Time Saved |
|------|-------------|------------|
| Test case design | "Generate test scenarios for shopping cart checkout" | 60-70% |
| Code review | "Review this test class for best practices and missing cases" | 30-40% |
| Debug failures | "This test fails with StaleElementException. Why?" | 50% |
| Regex/XPath | "Write XPath for a dynamic table row containing 'Vikrant'" | 80% |
| SQL queries | "Write SQL to find 3rd highest salary per department" | 70% |
| Framework design | "Design a hybrid automation framework structure for Selenium + REST Assured" | 40% |
| Documentation | "Generate README for this automation framework" | 80% |
| Learning | "Explain difference between Comparable and Comparator with examples" | Instant |

Prompt engineering tips for SDETs:

BAD prompt:  "Write test cases"
GOOD prompt: "Write REST Assured test cases for a User Registration API.
              Endpoint: POST /api/register
              Required fields: name, email, password
              Email must be unique, password min 8 chars.
              Include: positive, negative, boundary, security tests.
              Use TestNG with @DataProvider for data-driven approach.
              Follow BDD naming convention."

---

### Q10. What is AI-powered defect prediction?

**Answer / Details:**

Defect prediction uses ML to predict which parts of the code are most likely to have bugs based on historical data.

Input features for ML model:
- Code complexity (cyclomatic complexity)
- Number of recent changes to the file
- Number of developers who modified the file
- Historical bug density in that module
- Code churn (frequency of changes)
- Test coverage of the module

How SDETs use this:
1. Prioritize testing — focus more on high-risk areas
2. Allocate resources — spend more time testing risky modules
3. Test planning — in sprint planning, flag high-risk stories for extra testing
4. Regression selection — always include tests for high-risk areas

Tools:
- SonarQube — code quality + complexity metrics
- CodeClimate — maintainability and test coverage
- Custom ML models — trained on JIRA bugs + git history

---

### Q11. How does AI improve Selenium test automation?

**Answer / Details:**

| Area | Without AI | With AI |
|------|-----------|---------|
| Locators | Manual XPath/CSS, breaks often | Self-healing locators (Healenium) |
| Waits | Explicit waits, hardcoded timeouts | Smart waits based on page load patterns |
| Test creation | Manual coding | AI-generated from recordings (Playwright codegen) |
| Maintenance | Manual update on UI change | Auto-detect and adapt to changes |
| Reporting | Pass/Fail with screenshots | AI categorizes failures (product bug vs test issue vs env issue) |
| Flaky tests | Manual investigation | AI identifies root cause patterns |
| Parallel execution | Fixed thread count | AI optimizes based on test history |
| Data generation | Manual/hardcoded | AI generates realistic test data |

---

### Q12. What is Playwright and how does it use AI? (relevant to your current project)

**Answer / Details:**

Playwright is a modern test automation framework by Microsoft supporting Chromium, Firefox, WebKit with one API.

AI-powered features:

`python

---

### 1. AUTO-WAITING — no explicit waits needed

**Answer / Details:**

page.click("#submit")  # auto-waits for element to be clickable

---

### 2. SMART LOCATORS — resilient, auto-generated

**Answer / Details:**

page.get_by_role("button", name="Submit")     # role-based
page.get_by_label("Email")                     # label-based
page.get_by_text("Login")                      # text-based
page.get_by_test_id("login-btn")               # test-id based

---

### 3. CODEGEN — AI records and generates tests

**Answer / Details:**

_No answer text provided._

---

### 4. TRACE VIEWER — AI-assisted debugging

**Answer / Details:**

_No answer text provided._

---

### 5. VISUAL COMPARISONS

**Answer / Details:**

expect(page).to_have_screenshot("login.png", max_diff_pixels=100)


Playwright vs Selenium (2026 comparison):

| Feature | Selenium | Playwright |
|---------|----------|------------|
| Languages | Java, Python, C#, JS, Ruby | JS/TS, Python, Java, .NET |
| Auto-wait | No (need explicit waits) | Yes (built-in) |
| Browser install | WebDriverManager | playwright install (auto) |
| Speed | Slower (WebDriver protocol) | Faster (CDP/BiDi protocol) |
| Parallel | Selenium Grid / TestNG | Built-in parallel contexts |
| Codegen | No | Yes (AI-powered recording) |
| Trace viewer | No (use screenshots) | Yes (full trace with snapshots) |
| API testing | Need REST Assured | Built-in request context |
| Mobile web | Appium needed | Built-in device emulation |
| Shadow DOM | Complex JavaScript needed | Native support |
| iframes | switchTo().frame() | frame_locator()` (simpler) |
| Network mocking | Not built-in | Built-in route interception |

---

### Q13. How do you integrate AI testing into CI/CD pipeline?

**Answer / Details:**

`yaml

---

### Q14. How has AI changed your daily work as an SDET?

**Answer / Details:**

Before AI (2023):
| Task | Time |
|------|------|
| Write 10 test cases for new feature | 4-5 hours |
| Debug a failing test | 1-2 hours |
| Create Page Object for new page | 1 hour |
| Write SQL query for test data | 30 min |
| Review and improve test strategy | 2-3 hours |

After AI (2026):
| Task | Time | AI Tool Used |
|------|------|-------------|
| Write 10 test cases for new feature | 1-1.5 hours | Claude/Windsurf generates, I review & customize |
| Debug a failing test | 15-30 min | AI analyzes stack trace, suggests fix |
| Create Page Object for new page | 15-20 min | Copilot auto-completes from first locator |
| Write SQL query for test data | 5 min | AI generates from natural language description |
| Review and improve test strategy | 1 hour | AI suggests missing scenarios and edge cases |

Key insight for interviews:
"AI doesn't replace SDETs — it makes us 10x more productive. I still review every AI-generated test, validate logic, and make final decisions. AI handles the boilerplate; I handle the thinking."

---

### Q15. What are the risks/limitations of AI in testing?

**Answer / Details:**

| Risk | Description | Mitigation |
|------|------------|------------|
| False confidence | AI generates tests that look correct but have wrong assertions | Always review and validate AI output |
| Hallucination | AI may generate non-existent API methods or wrong syntax | Verify against official documentation |
| Security | Sending production data to AI tools | Use only test data, configure data policies |
| Over-reliance | Team stops thinking critically about test design | AI assists, humans decide |
| Cost | Enterprise AI tools can be expensive | Start with free tools (Healenium, Copilot free tier) |
| Bias | AI trained on common patterns may miss domain-specific cases | Add domain expertise on top of AI suggestions |
| Maintenance | AI-generated code may not follow team conventions | Enforce code review process |
| Non-deterministic | Same prompt may give different results | Use templates and structured prompts |

Interview answer:
"I treat AI as a junior team member — it can do the initial work fast, but I always review, validate, and take responsibility for the final output. AI is a tool, not a replacement for SDET expertise."

---

### Q16. How would you implement AI-powered testing in a project from scratch?

**Answer / Details:**

Phased approach:

Phase 1 — Quick wins (Week 1-2):
- Set up GitHub Copilot for all SDETs → immediate productivity boost
- Use Claude/ChatGPT for test case generation from requirements
- Integrate Healenium for self-healing locators in existing Selenium framework

Phase 2 — Visual testing (Week 3-4):
- Add Applitools Eyes or Percy for visual regression testing
- Set up baseline screenshots for critical pages
- Integrate with CI/CD pipeline

Phase 3 — Smart execution (Month 2):
- Implement smart test selection — run only impacted tests per PR
- Add AI failure analysis — auto-categorize test failures
- Implement flaky test detection using historical pass/fail patterns

Phase 4 — Advanced (Month 3+):
- Build defect prediction model using JIRA + git data
- Implement AI test data generation for realistic test scenarios
- Explore autonomous testing — AI explores app and finds bugs

ROI tracking:
- Time to write tests: before vs after
- Defect escape rate: before vs after
- Test maintenance time: before vs after
- CI/CD pipeline speed: before vs after

---

### Q17. What is Prompt Engineering for SDETs?

**Answer / Details:**

Prompt engineering = crafting effective instructions to get the best output from AI tools.

SDET-specific prompt templates:


1. TEST CASE GENERATION:
"Generate [number] test cases for [feature].
API: [method] [endpoint]
Request: [fields with types]
Response: [expected codes and body]
Include: positive, negative, boundary, security cases.
Framework: [REST Assured / Selenium / Playwright]
Pattern: [Data-driven / BDD / Standard]"

2. CODE REVIEW:
"Review this [Selenium / REST Assured] test code for:
- Missing assertions
- Hardcoded values
- Missing error handling
- Missing edge cases
- Code style issues
- Performance improvements"

3. DEBUGGING:
"This test fails with [ExceptionType]: [message]
Code: [paste code]
Environment: [browser, OS, Java version]
What could cause this and how to fix it?"

4. XPATH/CSS GENERATION:
"Write a resilient XPath/CSS selector for:
- Element type: [button/input/div]
- Has text: [text content]
- Parent has class: [class name]
- Must work with dynamic IDs
- Prefer CSS over XPath"

5. SQL QUERY:
"Write a SQL query to [requirement].
Tables: [table names and columns]
Database: [MySQL/PostgreSQL/Oracle]
Include: proper JOINs, handling NULLs, optimization"

---

### Q18. What is Autonomous Testing / Exploratory AI Testing?

**Answer / Details:**

Autonomous testing = AI explores the application on its own, identifies potential bugs without pre-written test scripts.

How it works:
1. AI navigates the application like a real user
2. Tries different paths, inputs, and actions
3. Detects anomalies: crashes, error messages, broken layouts, slow responses
4. Reports findings with screenshots and reproduction steps

Tools:
| Tool | Approach |
|------|---------|
| Applitools Autonomous | AI explores app, finds visual and functional bugs |
| Testim Automate | AI creates and maintains tests from user journeys |
| Mabl | AI learns app behavior and detects anomalies |
| Functionize | NLP-based test creation + autonomous exploration |

Interview answer:
"Autonomous testing is still emerging, but it's great for exploratory testing augmentation. It doesn't replace structured test automation but adds another layer by finding bugs that scripted tests miss — especially edge cases and UI glitches. In my current practice, I use AI assistants to suggest test scenarios I might have missed, which is a manual version of autonomous testing."

---

### Q19. Quick AI Interview Q&A

**Answer / Details:**

| Question | Answer |
|----------|--------|
| Can AI replace SDETs? | No — AI is a tool, not a replacement. SDETs provide domain knowledge, critical thinking, and test strategy. AI handles repetitive tasks. |
| What's the biggest benefit of AI in testing? | Speed — test creation is 3-5x faster with AI assistance |
| What's the biggest risk? | False confidence — trusting AI output without validation |
| Do you need ML/AI skills to be an SDET in 2026? | Basic understanding of AI tools + prompt engineering. Deep ML knowledge not required. |
| How do you ensure AI-generated tests are reliable? | Code review, manual validation, run against known bugs to verify detection |
| What is GenAI vs Traditional AI in testing? | Traditional AI = rule-based, pattern matching. GenAI = creates new content (test cases, code, data) |
| Is Copilot better than ChatGPT for coding? | Copilot for real-time code completion in IDE. ChatGPT/Claude for complex explanations and strategy. Use both. |
| How do you handle AI hallucinations in test code? | Always verify against official docs, run the generated code, review assertions carefully |
| What's your AI testing tech stack? | Windsurf + GitHub Copilot + Claude + Healenium + Playwright codegen |
| How do you measure AI's impact on testing? | Time saved, defect escape rate, test creation speed, maintenance reduction |

---

### Q20. What are the trending AI skills for SDETs in 2026?

**Answer / Details:**

Must-have skills (companies are asking NOW):

| Skill | Why | How to Learn |
|-------|-----|-------------|
| Prompt Engineering | Get better output from AI tools | Practice with ChatGPT/Claude daily |
| AI Code Assistants | Copilot, Windsurf, Cursor — used in daily coding | Install and use in your IDE |
| Self-Healing Frameworks | Reduce maintenance by 60-70% | Learn Healenium, Testim |
| Visual AI Testing | Catch visual bugs traditional tests miss | Learn Applitools, Percy |
| AI Test Generation | Generate tests from requirements | Practice prompt templates |
| Basic ML Concepts | Understand how AI tools work under the hood | Online courses (Coursera, Udemy) |
| Python for AI | Most AI/ML tools use Python | Already using in current project |
| API Testing with AI | AI-powered API test generation | REST Assured + AI assistants |

Nice-to-have:
- Building custom AI models for test optimization
- MLOps basics (deploying ML models)
- NLP for requirements analysis
- Computer vision for visual testing

Interview tip:
"Focus on practical AI tool usage, not deep ML theory. Interviewers want to know: *Which AI tools do you use? How do they help you? What's the measurable impact?* — not *Explain backpropagation in neural networks.*"

---

### Q21. Compare AI Testing Tools — which one to choose?

**Answer / Details:**

| Criteria | Healenium | Applitools | Testim | Mabl | GitHub Copilot |
|----------|-----------|------------|--------|------|---------------|
| Cost | Free | $$$ | $$ | $$ | $ |
| Self-healing | Yes | No | Yes | Yes | No |
| Visual testing | No | Best | Yes | Yes | No |
| Code generation | No | No | Partial | Partial | Yes |
| CI/CD integration | Yes | Yes | Yes | Yes | Yes |
| Learning curve | Low | Medium | Low | Low | Low |
| Best for | Selenium maintenance | Visual regression | Low-code automation | E2E with AI | Code productivity |

Recommendation for interviews:
"For a budget-conscious team: Healenium (free self-healing) + GitHub Copilot (cheap code assist) + Claude (test case generation)
For an enterprise team: Applitools (visual AI) + Testim (full AI automation) + Smart test selection"

---

### Q22. Write a sample AI-assisted test automation workflow

**Answer / Details:**

End-to-end workflow using AI:


1. REQUIREMENTS RECEIVED
   └─ Use Claude/ChatGPT to generate test scenarios from user story
   └─ Output: 15-20 test cases (positive + negative + edge cases)

2. TEST SCRIPT CREATION
   └─ Use Windsurf/Copilot to write test code from scenarios
   └─ AI generates 80% of boilerplate code
   └─ SDET reviews, adds domain-specific logic, customizes

3. LOCATOR GENERATION
   └─ Use Playwright codegen to record and generate locators
   └─ Or use Copilot to suggest locators from page structure
   └─ Add Healenium for self-healing capability

4. TEST DATA
   └─ Use AI to generate realistic test data (names, emails, addresses)
   └─ Use Faker library + AI for edge case data

5. EXECUTION
   └─ CI/CD pipeline runs tests on every PR
   └─ Smart test selection runs only impacted tests
   └─ Full regression nightly

6. ANALYSIS
   └─ AI categorizes failures (bug vs flaky vs environment)
   └─ AI suggests fixes for common failures
   └─ Visual AI catches layout issues

7. REPORTING
   └─ Allure report with AI-powered failure summaries
   └─ Auto-generated bug descriptions for JIRA

---

### Q23. What is AI-based Test Data Generation?

**Answer / Details:**

Problem: Creating realistic, diverse test data manually is time-consuming.

AI approach:

java
// Using Faker library for realistic data
Faker faker = new Faker(new Locale("en-IND")); // Indian locale

String name = faker.name().fullName();         // "Vikrant Mishra"
String email = faker.internet().emailAddress(); // "vikrant.mishra@example.com"
String phone = faker.phoneNumber().cellPhone(); // "+91 9876543210"
String address = faker.address().fullAddress(); // Indian address
String pan = faker.regexify("[A-Z]{5}[0-9]{4}[A-Z]{1}"); // PAN format
String aadhaar = faker.regexify("[0-9]{4} [0-9]{4} [0-9]{4}"); // Aadhaar format

// AI-generated edge case data
String[] edgeCaseEmails = {
    "test@test.com",           // normal
    "a@b.c",                   // minimum valid
    "test+tag@gmail.com",      // with plus
    "test@subdomain.domain.com", // subdomain
    "",                        // empty
    "notanemail",              // no @
    "@nodomain.com",           // no local part
    "test@",                   // no domain
    "a".repeat(255) + "@test.com" // max length
};


AI tools for test data:
| Tool | Type | Example |
|------|------|---------|
| JavaFaker / Faker.js | Library | Realistic names, addresses, phone numbers |
| Mockaroo | Web tool | Generate CSV/JSON test data with rules |
| ChatGPT/Claude | AI assistant | "Generate 50 test records for Indian users with edge cases" |
| Synthetic Data Vault | ML library | Generate statistically realistic datasets from real data patterns |

---

## 18_Playwright_Interview_Questions.md

### 1. What is Playwright? Advantages and Disadvantages

**Answer / Details:**

Playwright is an open-source end-to-end test automation framework developed by Microsoft. It is used to automate modern web applications and supports multiple browsers—Chromium, Firefox, and WebKit—using browser automation protocols. It supports multiple languages such as TypeScript, JavaScript, Python, Java, and .NET.

---

### 2. Describe Playwright's architecture. How does it compare with Selenium? Playwright vs Selenium

**Answer / Details:**

Architecturally, Playwright uses a client–server architecture following WebSocket protocol, where the test code communicates with a Playwright server that directly controls browser engines like Chromium, Firefox, and WebKit. It also uses lightweight browser contexts instead of launching new browsers, which makes execution faster, more isolated, and more reliable.

text
Test Code - Playwright Client - Playwright Server (Node.js) - Browser Engine (Chromium / Firefox / WebKit)



On the other hand, Selenium also uses client–server architecture but works through the WebDriver protocol, where test scripts send HTTP commands to a browser-specific driver like ChromeDriver, which then controls the browser. This adds another layer that introduces latency and flakiness.

text
Test Code - Selenium Client - WebDriver Protocol (HTTP) - Browser Driver (ChromeDriver / GeckoDriver) - Browser


Fewer hops mean lower latency and better synchronization, so Playwright is faster.

---

### 3. Basic CLI commands (npm/npx) used in Playwright

**Answer / Details:**

| Category | Command | Purpose |
| :--- | :--- | :--- |
| Setup | npm init playwright@latest | Initializes a Playwright project with config, tests, and dependencies |
| Setup | npm install -D @playwright/test | Installs only the Playwright test runner package, does not create folders or config or install browsers, used for Existing project with manual setup |
| Browser Install | npx playwright install | Installs Chromium, Firefox, and WebKit |
| Browser Install | npx playwright install chromium | Installs only Chromium |
| Test Execution | npx playwright test | Runs all tests in headless mode |
| Test Execution | npx playwright test --headed | Runs tests with browser UI |
| Test Execution | npx playwright test login.spec.ts | Runs a specific test file |
| Test Execution | npx playwright test --project=chromium | Runs tests on a specific browser |
| Debugging | npx playwright test --debug | Opens Playwright Inspector |
| Debugging | npx playwright test --ui | Launches Playwright Test UI |
| Debugging | npx playwright test --trace on-first-retry | Captures trace on failures only |
| Codegen | npx playwright codegen https://example.com | Generates test code for a URL |
| Reporting | npx playwright show-report | Opens HTML test report |
| Reporting | npx playwright test --reporter=html | Runs tests with HTML reporter |
| CI / Advanced | npx playwright test --workers=1 | Runs tests sequentially |
| CI / Advanced | npx playwright test --grep "@smoke" | Runs tests by tag |
| CI / Advanced | npx playwright test --shard=1/3 | Runs tests in shards for CI, for parallel execution in multiple machines or jobs |

---

### 4. What configuration files are used in a Playwright framework?

**Answer / Details:**

| File | Purpose |
| :--- | :--- |
| playwright.config.ts | Core Playwright test execution configuration, defines browsers, reporters, timeouts, retries, and parallelism |
| tsconfig.json | TypeScript configuration, defines TypeScript compilation, module resolution and strictness |
| package.json | Manages dependencies, defines npm scripts for test execution |
| cucumber.json | Cucumber BDD execution and reporting configuration |
| CI config files | CI/CD pipeline execution in .yml files |
| .env | Environment-specific variables like URLs, credentials, tokens to Avoid hardcoding sensitive data |
| Test data config files | External test data management |

---

### 5. What is the @playwright/test package in Playwright? How is it different from the playwright package?

**Answer / Details:**

@playwright/test is Playwright’s official test runner and assertion library. It provides a complete testing framework that can be used to write, run, and manage end-to-end tests in Playwright without relying on third-party test frameworks.

<u>playwright (Automation Layer):</u> This is the lowest usable layer, talks directly to browser engines, it provides APIs like:

* chromium.launch()
* browser.newContext()
* page.goto()
* page.click()

<u>@playwright/test (Test Runner Layer):</u> This layer is built on top of playwright, it adds:

* Test runner (test())
* Built-in assertions (expect)
* Auto-waiting and auto-retries
* Fixtures (page, browser, context)
* Parallel execution (workers)
* Reporting (HTML, JSON)
* CLI (npx playwright test)

---

### 6. What are the different locators that Playwright supports?

**Answer / Details:**

| Locator Type | Example Code Snippet |
| :--- | :--- |
| Role-based (Recommended) | page.getByRole('button', { name: 'Login' }) |
| Text-based | page.getByText('Welcome') |
| Label-based | page.getByLabel('Username') |
| Placeholder-based | page.getByPlaceholder('Enter email') |
| Test ID (Best Practice) | page.getByTestId('login-button') |
| CSS Selector | page.locator('#login') |
| XPath Selector | page.locator('//button[text()="Login"]') |
| Chained Locator | page.locator('form').locator('button') |
| Frame Locator | page.frameLocator('#payment-frame').getByRole('button', { name: 'Pay' }) |

---

### 7. Why should you avoid XPath in Playwright? Or, Why role-based selectors like getByRole() are recommended by Playwright?

**Answer / Details:**

-> XPath is brittle (depends on DOM structure), hard to read and maintain, and also is slower compared to Playwright's native locators,

While role-based selectors like getByRole() are more readable (uses ARIA roles and accessible names), stable(Less affected by DOM changes) and also faster (optimized by playwright internally).

---

### 8. Difference between page.locator(selector).click(), page.click(selector) and page.$(selector).click()?

**Answer / Details:**

locator().click() is the recommended, more reliable approach with auto-waiting and retries.

page.click() is a convenience shortcut performs a direct one-time action but with limited flexibility.

page.$().click() uses a static element handle and should be avoided in test automation.

---

### 9. How do you select multiple elements?

**Answer / Details:**

In Playwright, we select multiple elements using locator(), which can represent one or many matching elements, so when multiple elements match the selector, the same Locator object acts as a collection that Playwright resolves dynamically at runtime.

Then, use APIs like count() to get the count of matching elements and, nth(index) to perform any action on a particular element.

javascript
const items = page.locator('.product-item'); //locates all matching elements
const count = await items.count(); // get the count
for (let i = 0; i < count; i++) { //iterate all the elements
  await items.nth(i).click(); //perform action using index
}

//perform assertion on multiple elements
await expect(page.locator('.product-item')).toHaveCount(5);
await expect(page.locator('.product-item')).toContainText(['Item1','Item2']);

---

### 10. How do you handle dropdowns in Playwright?

**Answer / Details:**

-> For native dropdowns with <select> tags elements, Playwright provides a direct API - page.selectOption('dropdownLocator', 'option'). For custom or dynamic dropdowns, we interact using locators and click or fill action.

1. Native HTML <select> Dropdown: Use selectOption().

javascript
await page.selectOption('#country', 'India');
//For multi-select dropdowns
await page.selectOption('#skills', ['Java', 'TypeScript']);


2. Custom / Non-<select> Dropdowns: These are built using div, ul, li, etc.

javascript
await page.locator('#dropdown').click();
await page.getByText('India').click();
//Or using role-based locators
await page.getByRole('option', { name: 'India' }).click();

3. Handling Auto-Suggest / Dynamic Dropdowns:

javascript
await page.locator('#search').fill('Ind');
await page.getByText('India').click();

---

### 11. How do you handle checkboxes?

**Answer / Details:**

Using .check()

1. Checking a Checkbox: checks the checkbox only if it is not already checked [avoid .click()]

javascript
await page.locator('#terms').check();


2. Unchecking a Checkbox

javascript
await page.locator('#terms').uncheck();


3. Verify Checkbox State

javascript
await expect(page.locator('#terms')).toBeChecked();


4. Handling Multiple Checkboxes

javascript
const options = page.locator('input[type="checkbox"]');
const count = await options.count();
for (let i = 0; i < count; i++) {
  await options.nth(i).check();
}

---

### 12. How do you check whether an input element already has a value?

**Answer / Details:**

Using .inputValue()

javascript
const value = await page.locator('#username').inputValue();
if (value !== '') {
  // input already has a value
}
await expect(page.locator('#username')).toHaveValue('admin'); //assertion

---

### 13. How do you handle Shadow DOM?

**Answer / Details:**

-> Playwright automatically supports open Shadow DOM, so standard locators like locator() and getBy() selector strategies work without special handling; closed Shadow DOM cannot be accessed/handled by playwright and should be tested through user-facing interactions.

HTML: sample shadow-root DOM

html
<my-login>
  shadow-root (open)
    <button>Login</button>
</my-login>


Normal playwright locator strategies will work

javascript
await page.locator('my-login button').click();
await page.getByRole('button', { name: 'Login' }).click();

---

### 14. How do you handle iframes?

**Answer / Details:**

In Playwright, iframes are handled using frameLocator() or locator.contentFrame(), which automatically waits for the iframe and its elements

javascript
await page.frameLocator('#payment-frame')
  .getByRole('button', { name: 'Pay' })
  .click();
// using locator.contentFrame()
const locator=page.locator('#my-frame').contentFrame().getByText('Submit');
await locator.click();


For nested iframes,

javascript
await page.frameLocator('#outer-frame')
  .frameLocator('#inner-frame')
  .getByText('Confirm')
  .click();

---

### 15. How do you handle a new page or tab?

**Answer / Details:**

In Playwright, new pages or tabs are handled by waiting for the page event in the browser context, clicking the element that'll open the new page/tab and then interacting with the returned Page object.

javascript
const [newPage] = await Promise.all([
  context.waitForEvent('page'), //wait for the 'page' event
  page.click('#open-new-tab') //click the element that'll open the new tab
]);
await newPage.waitForLoadState();
await newPage.bringToFront();
await newPage.click('#confirm'); //performing any action on the new tab


Handling Multiple Tabs:

1️⃣ Handle Multiple Tabs Opened Dynamically- One After Another

javascript
const pages: Page[] = [];
// 1. Listener (ready first)
context.on('page', async page => {
  await page.waitForLoadState();
  pages.push(page);
});
// 2. Action that triggers new tab
await page.click('#open-new-tab');


2️⃣ Handle Multiple Tabs from Different Actions

javascript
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

---

### 16. How do you handle pop-ups and windows?

**Answer / Details:**

_No answer text provided._

---

### 17. How do you handle file downloads and uploads?

**Answer / Details:**

Using the download event for download

javascript
const [download] = await Promise.all([
  page.waitForEvent('download'),
  page.click('#download-report')
]);
// Save the Downloaded File
await download.saveAs('downloads/report.pdf');


using setInputFiles() for upload

javascript
await page.setInputFiles('#upload', 'files/sample.pdf');
//upload multiple files
await page.setInputFiles('#upload', ['files/doc1.pdf', 'files/doc2.pdf']);

---

### 18. How do you handle Excel files?

**Answer / Details:**

_No answer text provided._

---

### 19. How do you handle JSON files?

**Answer / Details:**

In Playwright, JSON files are handled using native Node.js support—either by importing them directly for static test data or reading/writing them with fs for dynamic use cases.

1️⃣ Reading JSON Files (Static JSON import)

javascript
import data from '../data/testData.json';

console.log(data.username);


2️⃣ Reading/Writing JSON Using fs (Dynamic / Runtime JSON update)

javascript
import fs from 'fs';
//to read
const data = JSON.parse(fs.readFileSync('data/testData.json', 'utf-8'));
//to write
const result = { status: 'PASS', time: '2s' };
fs.writeFileSync('output/result.json', JSON.stringify(result, null, 2));

---

### 20. How do you handle mouse actions?

**Answer / Details:**

Using locator-based APIs like click(), hover(), dblclick(), dragAndDrop() for reliability, and the low-level mouse API for advanced interactions like mouse move, down, up and scroll.

| Mouse Action | Example Code |
| :--- | :--- |
| Single Click | page.locator('#submit').click() |
| Hover | page.locator('#menu').hover() |
| Double Click | page.locator('#item').dblclick() |
| Right Click | page.locator('#file').click({ button: 'right' }) |
| Drag & Drop | page.dragAndDrop('#src', '#dest') |
| Mouse Move | await page.mouse.move(100, 200); |
| Mouse Down | await page.mouse.down();<br>await page.mouse.move(300, 200); |
| Mouse Up | await page.mouse.up(); |
| Scroll | page.mouse.wheel(0, 500) |

---

### 21. How do you handle keyboard actions?

**Answer / Details:**

Using locator-based APIs for common typing like fill(), type() and the keyboard API for advanced key presses and shortcuts.

| Keyboard Action | Example Code |
| :--- | :--- |
| Type text | page.locator('#username').type('admin') |
| Fill input | page.locator('#username').fill('admin') |
| Clear input | page.locator('#search').fill('') |
| Press single key | page.keyboard.press('Enter') |
| Key combination | page.keyboard.press('Control+A') |
| Tab navigation, move to next field | page.keyboard.press('Tab') |
| Sequential keys | page.keyboard.down() / up() |

---

### 22. How do you handle JavaScript actions?

**Answer / Details:**

_No answer text provided._

---

### 23. How to automate date pickers in Playwright?

**Answer / Details:**

_No answer text provided._

---

### 24. How do you get the CSS value of an element?

**Answer / Details:**

Using evaluate() with getComputedStyle() or built-in assertions like .toHaveCSS('property', 'expected value')

javascript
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

---

### 25. How to navigate forward and backward in Playwright?

**Answer / Details:**

Using built-in page navigation APIs.

Navigate Back: Moves to the previous page in browser history, Auto-waits for the page to load

javascript
await page.goBack();


Navigate Forward: Moves to the next page in browser history, works only if forward history exists

javascript
await page.goForward();


Validate Navigation:

javascript
await expect(page).toHaveURL('/home');

---

### 26. How do you handle waiting and synchronization issues in Playwright? OR Explain Actionability / Auto-waiting

**Answer / Details:**

_No answer text provided._

---

### 27. Assertions in Playwright - Hard assertions vs Soft assertions

**Answer / Details:**

_No answer text provided._

---

### 28. Action timeout vs Expect timeout vs Test Timeout

**Answer / Details:**

Action timeout applies to user actions, it controls how long Playwright waits for an action (click, fill, type, etc.) to become actionable. (Default - 30secs)

Expect timeout applies to assertions, it controls how long Playwright retries an assertion [toBeVisible(), toHaveText(), toHaveURL()] before failing. (Default -5secs)

javascript
await page.locator('#submit').click(); //uses actionTimeout
await expect(page.locator('#success')).toBeVisible(); //uses expect timeout


Test timeout in Playwright defines the maximum time a single test is allowed to run. If the test execution exceeds this time, Playwright fails the test. It can be configured globally ( in playwright.config.ts ), per suite, or per test ( using test.setTimeout() ).

---

### 29. How do you handle dynamic or delayed elements?

**Answer / Details:**

_No answer text provided._

---

### 30. What are fixtures in Playwright?

**Answer / Details:**

_No answer text provided._

---

### 31. How to use test hooks and where to place them?

**Answer / Details:**

Hooks in Playwright are lifecycle methods that run before or after tests to handle setup and cleanup tasks. They help avoid duplication, keep tests clean, get the test details and debugging.

We can create a "hooks" folder to keep all the hooks at one place(recommended) or we can keep it in the test file.

| Hook | When It Runs | Typical Use |
| :--- | :--- | :--- |
| beforeAll | Once before all tests in a file/describe | Global setup (login once, seed data) |
| afterAll | Once after all tests | Cleanup (close DB, clear data) |
| beforeEach | Before every test | Navigate, reset state, log testinfo |
| afterEach | After every test | Screenshot on failure, cleanup |

javascript
//beforeAll - global setup (browser initialization etc.)
test.beforeAll(async () => {
  console.log('Runs once before all tests');
});

//beforeEach - before every test (for login or logging the test details)
test.beforeEach(async ({ page }) => {
  await page.goto('/login');
});

---

### 32. How do you set cookies in Playwright? OR How do you handle session storage / session management, avoid logging in multiple times, or skip the login step?

**Answer / Details:**

In Playwright, cookies are handled at the browser context level. You can read, add, modify, or clear cookies using the context APIs. Cookies are commonly used for authentication, session management, and test setup.

1️⃣ Get All Cookies

javascript
const cookies = await page.context().cookies();
//for a particular URL
const cookies = await page.context().cookies('https://example.com');
//validating a cookie value
const session = cookies.find(c => c.name === 'session_id');
expect(session?.value).toBe('abc123');


2️⃣ Add Cookies (Common for Login Bypass)

javascript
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


3️⃣ Clear Cookies

javascript
await page.context().clearCookies();


4️⃣ Cookies with Storage State: Cookies are automatically included when using storage state

javascript
await context.storageState({ path: 'auth.json' });
//Reused later
test.use({ storageState: 'auth.json' }); // -> login in that same session

---

### 33. What are the testInfo and testError objects?

**Answer / Details:**

testInfo provides metadata and runtime details of a test, while testError represents the error details when a test fails and is accessed via testInfo.error.

testInfo and testError are used inside beforeEach and afterEach hooks to get the tests details and for handling error and debugging.

<u>Using testInfo in beforeEach:</u> Log test metadata / conditional setup

javascript
import { test } from '@playwright/test';

test.beforeEach(async ({ page }, testInfo) => {
  console.log(Starting test: ${testInfo.title});
  console.log(Project: ${testInfo.project.name});

  await page.goto('/');
});


<u>Using testInfo + testError in afterEach:</u> Handle failure, capture error details

---

### 34. How do you share data across tests? / How do you handle data-driven tests? / How do you parameterize tests?

**Answer / Details:**

Using test.describe with external JSON/Excel test data files to create clean, data-driven tests where each data set generates its own independent test. Also we can use fixtures and parameterized tests to pass the test data.

1️⃣ External JSON Test Data (users.json)

json
[
  { "username": "admin", "password": "admin123", "role": "admin" },
  { "username": "user1", "password": "user123", "role": "user" }
]


2️⃣ Playwright Data-driven test Using test.describe

javascript
// (Code snippet cropped between screenshots — share if you'd like it added!)


3️⃣ Parameterization Using test.describe.each()

javascript
test.describe.each(users)('Login as \$role', ({ username, password }) => {
  test('should login successfully', async ({ page }) => {
    // test steps
    await page.fill('#username', username);
    // test steps
  });
});


4️⃣ Sharing Data Across Tests Using Fixtures

javascript
import { test as base } from '@playwright/test';
import userData from '../data/users.json';

export const test = base.extend({
  userData: async ({}, use) => {
    await use(userData);
  }
});


Use the Fixture in Tests

javascript
import { test, expect } from './fixture';

test('login using fixture data', async ({ page, userData }) => {
  await page.goto('/login');
  await page.fill('#username', userData.username);
  await page.fill('#password', userData.password);
});


<u>What is the recommended approach:</u>

* Use parameterization when each dataset must behave like an independent test with clear reporting and parallel execution (each data represents different test)
* Use a for loop for simple, lightweight data reuse where reporting granularity is not critical. (maybe for test data generation, where testing/reporting is not critical)
* If the same data is needed across multiple tests, I pass it through a fixture so tests explicitly declare the dependency instead of looping or parameterizing, not recommended (For ex, if you want to run same set of tests but for different user levels)

---

### 49. How have you implemented OOP concepts in your Playwright framework?

**Answer / Details:**

_No answer text provided._

---

### 1. What are the main features of Playwright?

**Answer / Details:**

Some of the main features include multi-browser support, headless mode, auto-waiting for elements, capturing screenshots and videos, and support for handling multiple tabs and frames.

---

### 2. Why would you choose Playwright over Selenium?

**Answer / Details:**

Playwright provides better support for modern web applications, offering features like automatic waiting for elements, browser context isolation, faster execution, and native support for handling tabs, frames, and shadow DOMs.

---

### 3. What browsers does Playwright support?

**Answer / Details:**

Playwright supports Chromium (Google Chrome), Firefox, and WebKit (Safari).

---

### 4. What is the difference between Playwright and Puppeteer?

**Answer / Details:**

Playwright is designed to work with multiple browsers (Chromium, Firefox, WebKit), while Puppeteer is mainly focused on Chrome/Chromium. Playwright also has more advanced features like cross-browser support and better network management.

---

### 5. What is a BrowserContext in Playwright?

**Answer / Details:**

A BrowserContext in Playwright is an isolated, incognito-like environment where a browser instance can be executed without sharing cookies or cache with other contexts, useful for parallel tests.

---

### 6. Can you explain what auto-waiting in Playwright means?

**Answer / Details:**

Auto-waiting means Playwright automatically waits for elements to be ready (such as visible or interactable) before interacting with them, reducing the need for explicit waits in test scripts.

---

### 7. How does Playwright handle multiple tabs?

**Answer / Details:**

Playwright allows you to handle multiple tabs through the page object. You can create new tabs and interact with each tab by switching between the page instances.

---

### 8. What are selectors in Playwright?

**Answer / Details:**

Selectors are used to identify elements on the web page. Playwright supports various types of selectors, including CSS, XPath, text-based, and even custom selectors.

---

### 9. What is headless mode in Playwright?

**Answer / Details:**

Headless mode runs the browser without a graphical user interface (GUI). It is commonly used in automated testing to run tests faster.

---

### 10. How do you handle dropdowns and pop-ups in Playwright?

**Answer / Details:**

Playwright provides methods to handle dropdowns using selectOption() for dropdowns and page.on() event listeners for pop-ups and dialogs.

---

### 11. What is Page in Playwright?

**Answer / Details:**

A Page is a single tab or a single frame in the browser that Playwright interacts with. Each page is a fresh context for performing user actions or extracting data.

---

### 12. How do you capture a screenshot in Playwright?

**Answer / Details:**

Playwright allows capturing screenshots using the screenshot() method. It can capture the entire page or a specific element.

---

### 13. What is the use of the waitForSelector method?

**Answer / Details:**

waitForSelector() is used to pause the script until a specified element appears on the page. This is helpful to avoid timing issues.

---

### 14. What is Playwright's approach to handling iframes?

**Answer / Details:**

Playwright allows interaction with elements inside iframes using the frame() method to access and manipulate iframe content.

---

### 15. How does Playwright handle network interception?

**Answer / Details:**

Playwright provides APIs to intercept and modify network requests and responses using route(), setRequestInterception(), and on() methods.

---

### 16. How can you emulate mobile devices using Playwright?

**Answer / Details:**

Playwright supports device emulation using the playwright.devices[] method. It allows emulation of various devices such as iPhone or iPad with custom viewport sizes and user agent strings.

---

### 17. What is tracing in Playwright?

**Answer / Details:**

Tracing is a feature that allows you to record the browser's execution steps, capturing screenshots, and other data that can help debug failed tests.

---

### 18. Can you explain browser isolation in Playwright?

**Answer / Details:**

Browser isolation ensures that each BrowserContext runs in a separate browser session without sharing cookies, local storage, or session data, which is useful for parallel testing.

---

### 19. What are the benefits of headless browser testing?

**Answer / Details:**

Headless browser testing is faster since it skips rendering the GUI, making it ideal for CI/CD pipelines. It also reduces memory usage.

---

### 20. Can you explain parallelism in Playwright?

**Answer / Details:**

Playwright supports parallel execution by running tests in separate browser contexts or across different browser instances simultaneously, improving test speed.

---

### 21. How does Playwright handle file uploads?

**Answer / Details:**

Playwright uses setInputFiles() to handle file uploads by simulating the action of selecting files from the local file system.

---

### 22. What is the role of context in Playwright?

**Answer / Details:**

A context in Playwright is an instance of a browser that provides an isolated environment for running tests. Multiple contexts can be created to simulate multiple users.

---

### 23. What types of waits does Playwright support?

**Answer / Details:**

Playwright supports three main types of waits: implicit waiting (built-in auto-waiting), explicit waiting (using waitFor() methods), and hard waits (using timeouts).

---

### 24. How can you record tests in Playwright?

**Answer / Details:**

Playwright provides a CLI tool called codegen that can generate test scripts by recording user interactions on the browser.

---

### 25. How does Playwright handle authentication in tests?

**Answer / Details:**

Playwright allows you to handle authentication by storing cookies or tokens and reusing them in subsequent tests or contexts to avoid logging in repeatedly.

---

### 26. How can you simulate slow network conditions in Playwright?

**Answer / Details:**

Playwright allows you to simulate slow network conditions using context.setNetworkConditions() to throttle the network speed during testing.

---

### 27. What is the significance of beforeAll and afterAll hooks in Playwright?

**Answer / Details:**

beforeAll and afterAll hooks are used to set up and tear down resources before and after a suite of tests run, like initializing a browser or clearing data.

---

### 28. Can Playwright run on cloud-based services?

**Answer / Details:**

Yes, Playwright can be integrated with cloud-based services like BrowserStack, Sauce Labs, or Playwright's own cloud solution for scalable, distributed testing.

---

### 29. How does Playwright manage cookies?

**Answer / Details:**

Playwright allows you to get, set, or clear cookies using methods like context.addCookies() and context.clearCookies().

---

### 30. What is the use of page.route() in Playwright?

**Answer / Details:**

page.route() is used to intercept network requests, allowing you to mock responses or modify requests during the test execution.

---

### 31. How do you handle authentication pop-ups in Playwright?

**Answer / Details:**

Playwright can handle basic authentication pop-ups by passing the credentials in the page.authenticate() method.

---

### 32. What is a WebSocket, and does Playwright support it?

**Answer / Details:**

A WebSocket is a protocol used for two-way communication between a client and a server. Playwright supports intercepting and testing WebSocket communications.

---

### 33. Can Playwright capture videos during test execution?

**Answer / Details:**

Yes, Playwright can capture videos by enabling the video recording feature when creating a new BrowserContext.

---

### 34. How does Playwright handle incognito mode?

**Answer / Details:**

Every new BrowserContext created in Playwright runs in incognito mode by default, ensuring session isolation.

---

### 35. What are the common use cases of Playwright in testing?

**Answer / Details:**

Playwright is commonly used for end-to-end testing, cross-browser testing, mobile emulation, headless testing, and UI regression testing.

---

### 36. What are the limitations of Playwright?

**Answer / Details:**

Playwright is relatively new, so it may have less community support compared to Selenium. It also has a learning curve for advanced features like network interception.

---

### 37. How can you handle timeouts in Playwright?

**Answer / Details:**

Playwright allows you to handle timeouts globally using context.setDefaultTimeout() or individually for actions like clicks or navigation.

---

### 38. What is the use of `playwright.config` file?

**Answer / Details:**

The playwright.config file is used to configure global settings like browser options, timeouts, retries, test folders, and other configuration parameters.

---

### 39. Can Playwright be used for API testing?

**Answer / Details:**

While Playwright is primarily for UI automation, it supports making HTTP requests and can be used for basic API testing using its request module.

---

### 40. What is a HAR file, and how does Playwright use it?

**Answer / Details:**

HAR (HTTP Archive) files capture a record of network interactions. Playwright can generate HAR files to record network activity and analyze performance issues.

---

### 41. How does Playwright handle Shadow DOM?

**Answer / Details:**

Playwright can handle elements inside Shadow DOM using built-in support for selecting shadow DOM elements via CSS selectors or custom locators.

---

### 42. How can Playwright be integrated with CI/CD tools?

**Answer / Details:**

Playwright can be integrated with CI/CD tools like Jenkins, GitHub Actions, CircleCI, etc., to run automated tests in the pipeline using headless browsers.

---

### 43. What is the role of fixtures in Playwright?

**Answer / Details:**

Fixtures in Playwright provide reusable components that are initialized and cleaned up automatically for test suites, such as browsers, contexts, or databases.

---

### 44. How does Playwright support localization testing?

**Answer / Details:**

Playwright allows you to set the locale and language preferences in the browser context to test websites with different language settings.

---

### 45. How do you monitor network performance using Playwright?

**Answer / Details:**

Playwright allows you to intercept and measure network request/response times using page.on('request') and page.on('response').

---

### 46. What are the benefits of using Python with Playwright?

**Answer / Details:**

Python is known for its simplicity and readability, making Playwright with Python an easy choice for writing tests quickly and integrating with other Python-based tools.

---

### 47. How does Playwright handle SSL certificate errors?

**Answer / Details:**

Playwright can handle SSL certificate errors by configuring the browser context to ignore these errors using ignoreHTTPSErrors.

---

### 48. What is a viewport in Playwright, and how is it managed?

**Answer / Details:**

A viewport is the visible area of the browser window. You can set or adjust the viewport size in Playwright for different screen resolutions.

---

### 49. What is the difference between headful and headless mode in Playwright?

**Answer / Details:**

Headful mode runs the browser with its full graphical user interface (GUI), while headless mode runs it in the background without any GUI, improving performance and speed for automation.

---

## 19_SQL_Interview

### Q1. WHERE vs HAVING Clause?

**Answer / Details:**

Answer:

"The main difference is that WHERE filters records before aggregation, whereas HAVING filters records after aggregation. 

For example, if I want employees from the QA department, I use WHERE. If I want departments with more than 10 employees, I use HAVING after GROUP BY. 

In my automation projects, I've used WHERE extensively for validating specific database records and HAVING while validating reports and aggregated API data."

---

### Q2. SQL Joins?

**Answer / Details:**

Answer:

"Joins are used to retrieve related data from multiple tables. The joins I commonly use are INNER JOIN, LEFT JOIN, RIGHT JOIN, and occasionally FULL OUTER JOIN. In my day-to-day work as an SDET, I mostly use INNER and LEFT JOINs. For example, after placing an order through an API, I join the Orders and Customers tables to verify that the correct customer and order details are stored in the database."

---

### Q3. What are Aggregate Functions?

**Answer / Details:**

Answer:

"Aggregate functions perform calculations on multiple rows and return a single result. Common functions are COUNT, SUM, AVG, MAX, and MIN. I frequently use these functions during database validation to compare totals, counts, or average values returned by reports and APIs with what's stored in the database."

---

### Q4. What is GROUP BY?

**Answer / Details:**

Answer:

"GROUP BY is used to group rows that have the same values into summary rows. It's typically used with aggregate functions like COUNT or SUM. In testing, I've used GROUP BY to validate reporting data, such as verifying the number of orders per customer or transactions per day."

---

### Q5. What is ORDER BY?

**Answer / Details:**

Answer:

"ORDER BY is used to sort query results in ascending or descending order. I often use it while validating APIs that support sorting functionality, ensuring the records returned by the API match the order stored in the database."

---

### Q6. How do you handle NULL values?

**Answer / Details:**

Answer:

"NULL represents missing or unknown data. We handle it using IS NULL, IS NOT NULL, or functions like COALESCE or IFNULL, depending on the database. During automation, I always validate how applications handle NULL values because many production issues occur due to unexpected null data."

---

### Q7. How do you remove duplicates?

**Answer / Details:**

Answer:

"If I only need unique results, I use DISTINCT. If I need to remove duplicate records from a table while keeping one record, I usually use ROW_NUMBER() with a CTE. That's the approach I've used in data cleanup and validation activities."

---

### Q8. What is a CASE Statement?

**Answer / Details:**

Answer:

"The CASE statement works like an IF-ELSE condition in SQL. It allows us to return different values based on specific conditions. I've used it while validating business rules directly in SQL, such as categorizing employees into salary bands or assigning statuses."

---

### Q9. What is a CTE (Common Table Expression)?

**Answer / Details:**

Answer:

"A CTE is a temporary named result set that makes complex SQL queries easier to read and maintain. I prefer CTEs over deeply nested subqueries because they improve readability, especially when working with large validation queries."

---

### Q10. RANK() vs DENSE_RANK() vs ROW_NUMBER()?

**Answer / Details:**

Answer:

"ROW_NUMBER() assigns a unique number to every row. RANK() assigns the same rank to duplicate values but skips the next rank. DENSE_RANK() also gives the same rank to duplicates but doesn't skip numbers. I mostly use ROW_NUMBER() for removing duplicates and DENSE_RANK() when finding the Nth highest salary."

---

### Q11. DELETE vs TRUNCATE vs DROP?

**Answer / Details:**

Answer:

"DELETE removes selected rows and supports a WHERE clause. TRUNCATE removes all rows quickly and resets identity values. DROP removes the entire table, including its structure. In test environments, I usually use DELETE because it's safer and allows selective cleanup."

---

### Q12. What is the LIKE operator?

**Answer / Details:**

Answer:

"LIKE is used for pattern matching. The % wildcard represents multiple characters, while _ represents a single character. I've used it while validating search functionality where users search records using partial names."

---

### Q13. How do you find the Nth highest salary?

**Answer / Details:**

Answer:

"My preferred approach is using DENSE_RANK() because it handles duplicate salaries correctly. I create a ranking based on salary in descending order and then retrieve the required rank. It's more reliable than using nested TOP queries."

---

### Q14. What is a Stored Procedure?

**Answer / Details:**

Answer:

"A stored procedure is a precompiled SQL program stored in the database. It improves performance, promotes code reuse, and enhances security. In my projects, I've validated stored procedures that process batch jobs, generate reports, and perform complex business logic."

---

### Q15. How do you optimize a SQL query?

**Answer / Details:**

Answer:

"I usually start by reviewing the execution plan. Then I ensure proper indexing, avoid SELECT *, filter data as early as possible using WHERE clauses, minimize unnecessary subqueries, and optimize joins. As an SDET, I've worked with developers to identify slow-running queries during performance testing."

---

### Q16. What is Indexing?

**Answer / Details:**

Answer:

"An index improves query performance by reducing the amount of data the database needs to scan. The two main types are Clustered and Non-Clustered indexes. While indexes improve read performance, they slightly impact insert and update operations because the indexes also need to be maintained."

---

### Q17. UNION vs UNION ALL?

**Answer / Details:**

Answer:

"UNION combines results and removes duplicate records, whereas UNION ALL keeps duplicates and performs faster. If duplicate removal isn't required, I always prefer UNION ALL because it's more efficient."

---

### Q18. Subquery vs JOIN?

**Answer / Details:**

Answer:

"A subquery is a query inside another query, while a JOIN combines data from multiple tables. For most business scenarios, I prefer JOINs because they're generally easier to read and perform better. I use subqueries only when they make the logic clearer or are required for specific filtering."

---

### Q19. How do you find names starting with a vowel?

**Answer / Details:**

Answer:

"I would use the LIKE operator with multiple conditions for A, E, I, O, and U, or use a regular expression if the database supports it. This is a common SQL interview question to test pattern matching."

---

### Q20. How do you find duplicate records?

**Answer / Details:**

Answer:

"I group records using GROUP BY and then use HAVING COUNT(*) > 1 to identify duplicates. If the duplicates need to be removed, I use ROW_NUMBER() with a CTE to keep one record and delete the remaining duplicates."

---

### Q21. Primary Key vs Foreign Key vs Unique Key?

**Answer / Details:**

Answer:

"A Primary Key uniquely identifies each record and doesn't allow NULL values. A Foreign Key creates a relationship between tables and maintains referential integrity. A Unique Key ensures uniqueness but typically allows NULL values depending on the database. During API testing, I validate these relationships to ensure data integrity across tables."

---

### Q22. How do you find employees with no department?

**Answer / Details:**

Answer:

"I use a LEFT JOIN between the Employee and Department tables and then filter where the department ID is NULL. This returns employees who don't have a matching department record."

---

### Q23. How do you get the current date and time?

**Answer / Details:**

Answer:

"It depends on the database. For example, SQL Server uses GETDATE(), MySQL uses NOW(), PostgreSQL uses CURRENT_TIMESTAMP, and Oracle uses SYSDATE. I use these functions while validating timestamp fields during API and database testing."

---

### Q24. What is a View?

**Answer / Details:**

Answer:

"A View is a virtual table created from one or more SQL queries. It doesn't store data itself unless it's a materialized view. Views simplify complex queries, improve security, and make reporting easier. I've frequently used views while validating reporting applications."

---

### Q25. What is a Trigger?

**Answer / Details:**

Answer:

"A Trigger is a database object that executes automatically when an INSERT, UPDATE, or DELETE operation occurs. It's commonly used for audit logging, enforcing business rules, or maintaining history tables. In one of my projects, we verified that every user update through the API automatically created an audit record using a trigger, and our automation validated both the main table and the audit table."

---

## 20_Playwright_details

### 1. What is Playwright? Advantages and Disadvantages

**Answer / Details:**

Playwright is an open-source end-to-end test automation framework developed by Microsoft. It is used to automate modern web applications and supports multiple browsers—Chromium, Firefox, and WebKit—using a WebSocket-based protocol. It supports multiple languages such as TypeScript, JavaScript, Python, Java, and .NET.

---

## QA_Interview_Spoken_Answers.md

### Q1. Tell me about yourself.

**Answer / Details:**

"I am a QA automation engineer with X years of experience, Y of them in automation. For the last Z years I have worked mainly with Python, Playwright and pytest, building UI, API and end-to-end suites for [product/domain]. I have also worked with Java, Selenium and Cucumber, so I am comfortable across stacks. Recently I have been using Claude and Copilot to speed up test design and script writing. What attracted me to this role is the mix of analytics workflows, automation and quality strategy."

---

### Q2. Describe your current project and your role.

**Answer / Details:**

"I work on [product], used by [users]. The team has [N] people. My stack is Python, pytest and Playwright, running in [Jenkins / GitHub Actions] on dev, stage and prod-like environments. I own the automation framework, write UI and API tests, do some manual and exploratory testing, define regression scope and mentor juniors. One result I am proud of: I reduced regression time from X to Y."

---

### Q3. Which automation framework have you built or owned?

**Answer / Details:**

"I built a Python framework on pytest and Playwright. It has page objects and components, API clients for test setup, data factories, environment config through env variables, and Allure reporting. It runs in parallel with pytest-xdist in CI. It cut regression time from X to Y and brought flaky failures down from X% to Y%."

---

### Q4. Biggest technical challenge and how you solved it?

**Answer / Details:**

"Situation: our regression suite had X% flaky tests and nobody trusted the results. Task: I had to bring that down and stabilise the pipeline. Action: I classified failures by cause, mostly shared data and fixed waits. I replaced sleeps with web-first assertions, created data per test through the API, and mocked an unstable third-party service. Result: flakiness dropped from X% to Y% and runtime fell by Z%."

---

### Q5. Which JD requirement is your weakest?

**Answer / Details:**

"I am strongest in Python, Playwright and API testing. Capital markets is newer to me, so I have been studying the trade lifecycle and market data, and I learn domains fast by working closely with product and data teams."

---

### Q6. Why Playwright, and what are its key features?

**Answer / Details:**

"Playwright gives me auto-waiting, isolated browser contexts, Chromium, Firefox and WebKit through one API, native network interception, built-in API testing, and strong debugging with Trace Viewer, codegen and video."

---

### Q7. Explain Browser, BrowserContext and Page.

**Answer / Details:**

"A Browser is the browser process. A BrowserContext is an isolated profile with its own cookies and storage, and it is cheap to create. A Page is a tab inside a context. With pytest-playwright every test gets a fresh context, so I get isolation without relaunching the browser."

---

### Q8. What is auto-waiting?

**Answer / Details:**

"Before every action, Playwright waits until the element is attached, visible, stable, enabled and able to receive events. That removes most explicit waits and a big share of timing flakiness."

---

### Q9. Which locators do you prefer?

**Answer / Details:**

"I prefer get_by_role, get_by_label, get_by_text and get_by_test_id, because they mirror how users find elements and survive DOM changes. CSS and XPath are my last resort."
python
page.get_by_role("button", name="Run analysis").click()
page.locator("tr").filter(has_text="AAPL").get_by_role("button", name="Edit").click()

---

### Q10. Web-first assertions: why `expect` instead of `assert`?

**Answer / Details:**

"expect retries until the condition is true or times out. A plain assert on is_visible() checks only once, so it is flaky on dynamic pages."
python
expect(page.get_by_text("Report ready")).to_be_visible()
expect(page.locator(".row")).to_have_count(5)

---

### Q11. Locator vs ElementHandle?

**Answer / Details:**

"Locators are lazy and re-resolve on every action, so they survive re-renders. ElementHandles point to one DOM node and can go stale. I always prefer locators."

---

### Q12. How do you reuse login across tests and roles?

**Answer / Details:**

"I log in once and save storage_state to a file. Then I create contexts from that state, usually in a session-scoped fixture. I keep one state file per role, such as admin, analyst and viewer, and I can open two contexts in one test to verify permissions."
python
@pytest.fixture(scope="session")
def browser_context_args(browser_context_args):
    return {**browser_context_args, "storage_state": "auth/analyst.json"}

---

### Q13. How do you mock or intercept network calls?

**Answer / Details:**

"I use page.route to fulfill, modify or abort requests. I use it for unstable third-party services, error simulation and edge cases."
python
page.route("**/api/prices", lambda r: r.fulfill(status=200, json={"AAPL": 190.5}))

---

### Q14. Iframes, popups, dialogs and downloads?

**Answer / Details:**

"For iframes I use frame_locator. For new tabs, expect_popup. For alerts, page.on('dialog'). For files, expect_download."
python
page.frame_locator("#chart").get_by_text("Export").click()
with page.expect_download() as d: page.get_by_text("Download CSV").click()

---

### Q15. Dynamic content and slow loads?

**Answer / Details:**

"I rely on auto-wait and expect. If I need a specific backend call, I use page.expect_response. I avoid time.sleep, and I avoid networkidle as a default because it is fragile."

---

### Q16. Parallel and cross-browser runs?

**Answer / Details:**

"I run pytest -n auto with xdist and --browser chromium --browser firefox. Tests must have independent data. I run the full suite on Chromium and a critical-path suite on Firefox and WebKit."

---

### Q17. Does Playwright for Python have built-in retries?

**Answer / Details:**

"No. Config-level retries belong to the Node runner. In Python I use pytest-rerunfailures with --reruns 2, sparingly, and I report reruns so they do not hide flakiness."

---

### Q18. How do you debug Playwright tests?

**Answer / Details:**

"I use PWDEBUG=1 for the Inspector, --headed --slowmo, page.pause(), and --tracing retain-on-failure with playwright show-trace. I also capture screenshots and video on failure, and use codegen to find locators."

---

### Q19. What does Trace Viewer show?

**Answer / Details:**

"An action timeline, DOM snapshots before and after each step, network requests, console logs and the source line. It is the best tool for failures that happen only in CI."

---

### Q20. API testing with Playwright?

**Answer / Details:**

"I use playwright.request.new_context. My favourite pattern is to set up data through the API and verify it in the UI."
python
api = playwright.request.new_context(base_url=BASE,
        extra_http_headers={"Authorization": f"Bearer {TOKEN}"})
r = api.post("/orders", data={"symbol": "AAPL", "qty": 10})
assert r.ok and r.json()["status"] == "NEW"

---

### Q21. Playwright vs Selenium?

**Answer / Details:**

"Playwright has built-in auto-wait, fast isolated contexts, tracing, native network control and three engines. Selenium has a bigger ecosystem, Grid, and wider language and legacy-browser support. I choose based on project constraints."

---

### Q22. Dynamic tables, date pickers, custom dropdowns?

**Answer / Details:**

"For tables I filter rows with locator('tr').filter(has_text=...). For custom dropdowns I click the trigger and then get_by_role('option', name=...). For very large grids I validate against API or DB data instead of scraping every cell."

---

### Q23. Running Playwright in CI?

**Answer / Details:**

"I install dependencies with playwright install --with-deps, run headless, parallelise or shard, and upload traces, videos and reports as artifacts. The official Playwright Python Docker image avoids missing-dependency problems."

---

### Q24. Common Playwright mistakes?

**Answer / Details:**

"Sleeps, brittle XPath chains, shared state between tests, using assert instead of expect, logging in through the UI in every test, and relying on networkidle."

---

### Q25. Why pytest over unittest?

**Answer / Details:**

"Plain asserts with rich failure output, powerful fixtures, parametrization, markers and a big plugin ecosystem such as xdist, rerunfailures, allure-pytest and pytest-playwright, all with less boilerplate."

---

### Q26. What is a fixture and what scopes exist?

**Answer / Details:**

"A fixture gives setup and teardown through dependency injection. Scopes are function, class, module, package and session. Code after yield is teardown."
python
@pytest.fixture(scope="session")
def api_token():
    token = login()
    yield token
    logout(token)

---

### Q27. What is conftest.py?

**Answer / Details:**

"It holds shared fixtures and hooks. pytest finds it automatically through the directory tree, so no import is needed."

---

### Q28. How do you parametrize tests?

**Answer / Details:**

python
@pytest.mark.parametrize("qty,valid", [(1, True), (0, False), (-5, False)])
def test_qty(qty, valid):
    assert validate_qty(qty) is valid

"This gives me data-driven tests with one function."

---

### Q29. Markers, skip and xfail?

**Answer / Details:**

"I tag tests with markers like @pytest.mark.smoke and select with -m 'smoke and not slow'. I register markers in pytest.ini. I use skipif with a reason, and xfail for known defects."

---

### Q30. Parallel runs and re-running failures?

**Answer / Details:**

"pytest -n auto for xdist and --reruns 2 for rerunfailures. Tests must be independent for parallel runs."

---

### Q31. How do you handle test data?

**Answer / Details:**

"I use factories or builders, JSON or YAML files, and API or DB seeding through fixtures. I create unique data per test, clean up in teardown, and never share mutable data across parallel tests."

---

### Q32. Reports?

**Answer / Details:**

"--junitxml for CI, --html for a quick view, and allure-pytest for rich reports with steps, attachments and history."

---

### Q33. Asserting exceptions?

**Answer / Details:**

python
with pytest.raises(ValueError, match="invalid qty"):
    place_order(qty=-1)

---

### Q34. How would you design a framework for this analytics platform?

**Answer / Details:**

"I would use layers: pytest tests on top, then page objects and components, then API and service clients, then utilities like data factories, DB helpers and config. Fixtures handle auth and data setup and teardown through APIs, so UI tests cover only the UI. Config comes from env variables for dev, stage and prod. Markers split smoke, regression and critical path. I would use Allure for reporting, xdist for parallelism, and CI would publish traces and reports."
text
project/
  conftest.py  pytest.ini
  pages/   api/   tests/(ui, api, e2e)   utils/(data, db, config)

---

### Q35. Which design patterns have you used?

**Answer / Details:**

"Page Object and Component Object for UI, Factory and Builder for test data, Strategy for swapping environments or browsers, Facade for simple workflow APIs, Singleton carefully for config, and dependency injection through pytest fixtures."

---

### Q36. Page Object Model: benefits and pitfalls?

**Answer / Details:**

"Benefits are reuse, readability and a single point of change. Pitfalls are god-classes, assertions buried in page objects and returning raw elements. I keep assertions in tests and use components for repeated widgets."

---

### Q37. How do you decide what to automate?

**Answer / Details:**

"I automate stable, repetitive, high-risk and data-driven flows: smoke, regression, API and critical end-to-end. I keep exploratory, one-off and fast-changing areas manual. I follow the test pyramid: more API and unit tests, fewer UI tests."

---

### Q38. How do you reduce flaky tests?

**Answer / Details:**

"First I classify the cause: timing, shared data, environment, order dependency or a real intermittent bug. Then I fix it with web-first assertions instead of sleeps, role and test-id locators, isolated data per test, mocks for unstable services, and removing order dependencies. I track flake rate in CI, quarantine the worst offenders with a ticket and an owner, and use retries only as a diagnostic."

---

### Q39. Test passes locally but fails in CI?

**Answer / Details:**

"I download the trace and logs, compare viewport, browser version and resources, check timing and data dependencies, rerun in the same Docker image, and look for parallelism and ordering issues."

---

### Q40. Root-cause analysis on a defect?

**Answer / Details:**

"I reproduce it, narrow the scope between UI, API, data and environment, check logs and traces, compare with the last good build, confirm the cause with the developer, document it, and add a regression test."

---

### Q41. How do you reduce suite runtime?

**Answer / Details:**

"I parallelise, set up data through the API instead of the UI, reuse auth state, move checks down to API level, shard in CI, remove duplicates, and run only the relevant subset on PRs."

---

### Q42. What if 20% of tests are flaky?

**Answer / Details:**

"I triage by failure frequency and fix the top causes first, usually data and waits. I quarantine the rest, add a flake dashboard, and require new tests to pass N consecutive runs before merging."

---

### Q43. Multiple environments?

**Answer / Details:**

"Env variables or config files per environment, selected with a CLI option like --env stage. Secrets come from a secrets manager. Prod gets read-only smoke tests only."

---

### Q44. Keeping a framework maintainable?

**Answer / Details:**

"Code reviews, linting with ruff or flake8, type hints, small focused page objects, naming conventions, documentation, deleting dead tests, and a regular flaky-test review."

---

### Q45. How do you automate API tests in Python?

**Answer / Details:**

"I use pytest with requests, or Playwright's request context, a session-scoped auth fixture and reusable clients."
python
def test_create_order(api_base, token):
    r = requests.post(f"{api_base}/orders",
                      json={"symbol": "AAPL", "qty": 100, "side": "BUY"},
                      headers={"Authorization": f"Bearer {token}"}, timeout=10)
    assert r.status_code == 201
    assert r.json()["status"] == "NEW"

---

### Q46. What do you validate in a response?

**Answer / Details:**

"Status code, response time, headers, body fields and types, schema with jsonschema, business rules, and side effects in the database."

---

### Q47. Negative cases?

**Answer / Details:**

"Missing or invalid token (401), no permission (403), bad payload (400 or 422), not found (404), duplicate (409), large payloads, wrong content type and rate limiting (429)."

---

### Q48. Common HTTP status codes?

**Answer / Details:**

"200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 429 Too Many Requests, 500 Server Error, 503 Service Unavailable."

---

### Q49. Path vs query parameters? PUT vs PATCH vs POST?

**Answer / Details:**

"Path parameters identify a resource, like /orders/123. Query parameters filter it, like /orders?status=NEW&limit=10. POST creates, PUT replaces and is idempotent, PATCH updates part of a resource."

---

### Q50. Serialization and deserialization?

**Answer / Details:**

"Serialization turns an object into a transferable format like JSON with json.dumps. Deserialization rebuilds the object with json.loads."

---

### Q51. Postman vs code-based API tests?

**Answer / Details:**

"Postman is quick for exploration and sharing. Code-based tests with pytest and requests are version-controlled, reviewable, data-driven and fit CI better. I explore in Postman and regress in pytest."

---

### Q52. Authentication and contract testing?

**Answer / Details:**

"I get the token in a session fixture for OAuth or JWT, refresh it when it expires, and never hardcode credentials. For contracts I validate responses against OpenAPI or JSON schema, and consumer-driven contracts with Pact catch breaking changes between services."

---

### Q53. How do you use Claude, Copilot or Microsoft Copilot?

**Answer / Details:**

"I use Claude to turn acceptance criteria into test matrices and edge cases, and for first-pass failure triage from logs. I use GitHub Copilot for boilerplate like page objects, parametrized tests and utilities. I always review the output, verify assertions against requirements, run for stability, and keep sensitive client data out of prompts."

---

### Q54. Give a concrete example.

**Answer / Details:**

"For a new analytics screen I gave Claude the acceptance criteria and got about 40 candidate scenarios. I kept 28 after review, added 6 it missed, and automated the critical ones. It saved me about X hours."

---

### Q55. Risks of AI-generated tests?

**Answer / Details:**

"Hallucinated locators or APIs, assertions that always pass, tests coupled to implementation instead of requirements, data and IP leakage, and false confidence. I mitigate with human review, approved tools only, and checking that a test fails when I deliberately break the behaviour."

---

### Q56. How do you validate AI-generated test cases?

**Answer / Details:**

"I trace each one to a requirement, check the assertions are meaningful, make the test fail on purpose by breaking behaviour, and run it repeatedly for stability."

---

### Q57. What is agentic AI in test automation?

**Answer / Details:**

"Agents that plan and execute multi-step tasks, such as exploring an app, generating tests, running them and triaging failures, with access to the browser, repo and CI. They need guardrails: scoped permissions, review before merge and audit logs."

---

### Q58. Self-healing tests: would you use them?

**Answer / Details:**

"They adjust locators automatically when the UI changes. They reduce maintenance but can hide real regressions, so I would use them with logging and review, not silently."

---

### Q59. How would you test an AI / ML system?

**Answer / Details:**

"I validate data quality, check accuracy metrics against thresholds on a held-out set, test edge cases and bias, monitor consistency and drift, and keep a golden dataset for regression. Outputs are probabilistic, so I assert on ranges or properties instead of exact values."

---

### Q60. How do you test data transformations?

**Answer / Details:**

"I define rules from the spec and build a golden dataset with edge cases: nulls, duplicates, late-arriving records, currency conversion. I assert counts, field mappings and aggregates at each stage, and reconcile source to target with SQL. I automate the checks in CI so every pipeline change reruns them."

---

### Q61. Very large datasets?

**Answer / Details:**

"I reconcile with SQL aggregates, counts and checksums instead of row-by-row checks, sample strategically with risk-based edge cases, and test performance at realistic volume."

---

### Q62. SQL: find duplicates.

**Answer / Details:**

sql
SELECT trade_id, COUNT(*) FROM trades GROUP BY trade_id HAVING COUNT(*) > 1;

"I group by the key and filter groups with HAVING."

---

### Q63. SQL: records in source but missing in target.

**Answer / Details:**

sql
SELECT s.id FROM source s LEFT JOIN target t ON s.id = t.id WHERE t.id IS NULL;
-- or: SELECT id FROM source EXCEPT SELECT id FROM target;

---

### Q64. SQL: second-highest value.

**Answer / Details:**

sql
SELECT MAX(price) FROM trades WHERE price < (SELECT MAX(price) FROM trades);

---

### Q65. SQL: total notional per symbol above a threshold.

**Answer / Details:**

sql
SELECT symbol, SUM(qty*price) AS notional
FROM trades GROUP BY symbol
HAVING SUM(qty*price) > 1000000 ORDER BY notional DESC;

---

### Q66. JOIN types? WHERE vs HAVING?

**Answer / Details:**

"INNER returns matches only. LEFT returns all left rows plus matches. RIGHT is the mirror. FULL returns all rows from both. CROSS is the Cartesian product. WHERE filters rows before grouping; HAVING filters groups after aggregation."

---

### Q67. Validating numeric precision?

**Answer / Details:**

"I use Decimal or exact comparison with a defined tolerance, never float equality. I check rounding rules, currency scale and aggregate totals."

---

### Q68. Describe a CI/CD pipeline for tests.

**Answer / Details:**

"On a PR: lint, unit tests and a parallel smoke suite. Nightly: full regression sharded across workers. After each run I publish Allure reports, traces and videos as artifacts and notify the team on failure. Merge is gated on smoke passing."

---

### Q69. Running across dev / stage / prod?

**Answer / Details:**

"Config by env variable and CLI option, per-environment credentials from a secrets manager, and tags so prod runs only safe, read-only smoke tests."

---

### Q70. Sample GitHub Actions job?

**Answer / Details:**

yaml
- uses: actions/setup-python@v5
  with: { python-version: "3.12" }
- run: pip install -r requirements.txt && playwright install --with-deps
- run: pytest -n auto --tracing retain-on-failure --alluredir=allure-results
- uses: actions/upload-artifact@v4
  if: always()
  with: { name: results, path: allure-results }

"It installs, runs in parallel with traces, and always uploads artifacts."

---

### Q71. AWS touchpoints for QA?

**Answer / Details:**

"CodeBuild and CodePipeline for runs, S3 for artifacts and test data, IAM roles for access, Secrets Manager or Parameter Store for credentials, CloudWatch for logs, and EC2 or ECS for runners."

---

### Q72. Secrets, and why Docker?

**Answer / Details:**

"I never store secrets in the repo. I use CI secrets or a secrets manager and inject them as env variables at runtime. A Docker image with fixed Python, dependencies and browsers makes CI and local runs identical."

---

### Q73. What is a quality gate?

**Answer / Details:**

"A pipeline rule that blocks promotion when a threshold fails, such as smoke pass rate, critical defects or coverage of critical flows."

---

### Q74. Implicit vs explicit vs fluent wait?

**Answer / Details:**

"Implicit is a global polling time when finding elements. Explicit waits for a specific condition with ExpectedConditions. Fluent is explicit with a custom polling interval and ignored exceptions. I never mix implicit and explicit waits."

---

### Q75. StaleElementReferenceException?

**Answer / Details:**

"I re-locate the element, use explicit waits, avoid caching elements, and make page-object methods find elements fresh each time."

---

### Q76. What is Cucumber / BDD?

**Answer / Details:**

"BDD writes scenarios in Gherkin, Given, When, Then, and step definitions execute them. It improves shared understanding between product, dev and QA, but adds overhead if overused for purely technical tests."

---

### Q77. Scenario vs Scenario Outline? Hooks and tags?

**Answer / Details:**

"A Scenario runs once. A Scenario Outline with an Examples table runs once per data row. Hooks like @Before and @After handle setup and teardown. Tags like @smoke select which scenarios run."

---

### Q78. Java concepts?

**Answer / Details:**

"OOP, collections like ArrayList, HashMap and HashSet, exceptions, String vs StringBuilder, == vs equals, interface vs abstract class, and Java 8 streams."
java
List<Integer> evens = nums.stream().filter(n -> n % 2 == 0).collect(Collectors.toList());

---

### Q79. TestNG / JUnit vs pytest?

**Answer / Details:**

"They play similar roles. pytest has simpler fixtures and plain asserts. TestNG has built-in groups, data providers and XML suites."

---

### Q80. Migrating Selenium to Playwright?

**Answer / Details:**

"I would start with the flakiest or highest-value flows, run both in parallel for a while, port page objects, compare results, then retire the old tests gradually."

---

### Q81. Test design techniques?

**Answer / Details:**

"Equivalence partitioning, boundary-value analysis, decision tables, state transition, pairwise testing and error guessing."

---

### Q82. Severity vs priority?

**Answer / Details:**

"Severity is the technical impact of a defect. Priority is how urgently it should be fixed. A homepage typo can be low severity but high priority."

---

### Q83. A good bug report?

**Answer / Details:**

"Title, environment and build, steps to reproduce, expected versus actual, evidence such as screenshot, logs, trace or API response, and severity."

---

### Q84. Which KPIs would you define?

**Answer / Details:**

"Defect escape rate, automation coverage of critical flows, suite runtime, flake rate, defect leakage per release, and mean time to detect and triage."

---

### Q85. Regression scope?

**Answer / Details:**

"Risk-based: critical paths, recently changed code, defect-prone modules and customer impact, plus a fast smoke subset for every build."

---

### Q86. QA role in Agile? Test plan vs strategy?

**Answer / Details:**

"I join refinement to challenge acceptance criteria, plan tests early, automate within the sprint, run regression and share quality metrics. A strategy is the high-level, long-lived approach. A plan is release- or project-specific, covering scope, schedule and resources."

---

### Q87. Performance test types and JMeter?

**Answer / Details:**

"Load is expected volume, stress is beyond capacity, spike is a sudden surge, soak is long duration. In JMeter I use Thread Groups for users, ramp-up and loops, plus Samplers, Config elements, Assertions, Timers and Listeners, and I run non-GUI mode in CI."

---

### Q88. Which metrics matter?

**Answer / Details:**

"Response time including average, p95 and p99, throughput, error rate, and resource usage like CPU, memory and DB connections."

---

### Q89. Sudden traffic increase?

**Answer / Details:**

"I find the bottleneck with load tests first. Then I apply caching, horizontal autoscaling, load balancing, queues, rate limiting and database optimisation, and validate again with spike and soak tests."

---

### Q90. Explain the trade lifecycle.

**Answer / Details:**

"An order is placed, validated, executed on a venue, confirmed, cleared and settled, then reported and reconciled."

---

### Q91. What would you test in a financial analytics platform?

**Answer / Details:**

"Calculation accuracy and precision, data lineage and reconciliation, timezone and holiday handling, permissions and audit trails, performance on large volumes, and report and export correctness."

---

### Q92. Why does precision matter? What if you lack domain experience?

**Answer / Details:**

"Floating-point errors cause cent-level mismatches that grow in aggregate, so I use Decimal and defined rounding rules. On domain experience: I have studied the trade lifecycle and key terms, I ask product and data teams early, and my data-validation skills transfer directly."

---

### Q93. Mutable vs immutable?

**Answer / Details:**

"Mutable: list, dict, set. Immutable: int, str, tuple, frozenset. A classic trap is a mutable default argument, because that object is shared across calls."
python
def add(item, bucket=None):
    if bucket is None: bucket = []
    bucket.append(item); return bucket

---

### Q94. List vs tuple vs set vs dict? `==` vs `is`?

**Answer / Details:**

"List is ordered and mutable. Tuple is ordered and immutable. Set is unordered, unique and fast for membership. Dict is key-value and insertion-ordered since 3.7. == compares values; is compares identity, and I use it only for None."

---

### Q95. Shallow vs deep copy?

**Answer / Details:**

"A shallow copy copies the outer container but shares nested objects. deepcopy copies everything recursively."

---

### Q96. *args and **kwargs?

**Answer / Details:**

"*args collects extra positional arguments into a tuple. **kwargs collects extra keyword arguments into a dict. They are handy for flexible helpers and wrappers."

---

### Q97. Decorator with a QA example?

**Answer / Details:**

"A decorator wraps a function to add behaviour. Here is a retry."
python
import functools, time
def retry(times=3, delay=1):
    def deco(fn):
        @functools.wraps(fn)
        def wrapper(*a, **kw):
            for i in range(times):
                try: return fn(*a, **kw)
                except AssertionError:
                    if i == times - 1: raise
                    time.sleep(delay)
        return wrapper
    return deco

---

### Q98. Generator and context manager?

**Answer / Details:**

"A generator uses yield to produce values lazily, which saves memory on large files. A context manager guarantees setup and cleanup with with."
python
def read_rows(path):
    with open(path) as f:
        for line in f:
            yield line.strip().split(",")

---

### Q99. What is the GIL?

**Answer / Details:**

"In CPython only one thread runs Python bytecode at a time, which limits CPU-bound threading. For CPU work I use multiprocessing. Test parallelism usually comes from processes, like pytest-xdist."

---

### Q100. OOP pillars and MRO?

**Answer / Details:**

"Encapsulation, inheritance, polymorphism through duck typing, and abstraction with abc.ABC. MRO is the order Python searches base classes, using C3 linearisation, visible through __mro__."

---

### Q101. Exception handling best practice?

**Answer / Details:**

"Catch specific exceptions, never a bare except. Use else for the no-exception path, finally for cleanup, and raise ... from e to keep the cause."

---

### Q102. staticmethod vs classmethod vs instance method? `__str__` vs `__repr__`?

**Answer / Details:**

"An instance method gets self. A classmethod gets cls and is good for alternative constructors. A staticmethod gets neither. __str__ is the readable string; __repr__ is the unambiguous developer string."

---

### Q103. Dataclasses, type hints, logging?

**Answer / Details:**

"Dataclasses give typed test-data objects without boilerplate. Type hints improve readability and enable mypy, though they are not enforced at runtime. I use the logging module with levels instead of print, and attach logs to reports."
python
@dataclass
class Order:
    symbol: str
    qty: int
    side: str = "BUY"

---

### Q104. Output-prediction traps.

**Answer / Details:**

python
print(type([]) is list)                  # True
print([1,2,3][::-1])                     # [3, 2, 1]
print(0.1 + 0.2 == 0.3)                  # False
a = [1,2]; b = a; b.append(3); print(a)  # [1, 2, 3]
print("abc"[5:])                         # ''  (no IndexError)

---

### Q105. Pairs that sum to a target.

**Answer / Details:**

"I will use a set of seen values so it is O(n)."
`python
def pairs(nums, target):
    seen, out = set(), []
    for n in nums:
        if target - n in seen:
            out.append((target - n, n))
        seen.add(n)
    return out

---

### Q106. Longest run of consecutive positive numbers.

**Answer / Details:**

"I track the current run and the best run, and reset on a non-positive number."
python
def longest_positive_run(nums):
    best, cur = [], []
    for n in nums:
        if n > 0:
            cur.append(n)
            if len(cur) > len(best): best = cur[:]
        else:
            cur = []
    return best

---

### Q107. Duplicates, word frequency, first unique character.

**Answer / Details:**

python
from collections import Counter
def duplicates(items): return [k for k, v in Counter(items).items() if v > 1]
def word_freq(text):   return Counter(text.lower().split())
def first_unique(s):
    c = Counter(s)
    return next((ch for ch in s if c[ch] == 1), None)

---

### Q108. Palindrome and anagram.

**Answer / Details:**

"I normalise first, then compare."
python
def is_palindrome(s):
    s = "".join(c.lower() for c in s if c.isalnum())
    return s == s[::-1]
def is_anagram(a, b):
    return Counter(a.replace(" ", "").lower()) == Counter(b.replace(" ", "").lower())

---

### Q109. OTP-style string like A23DR.

**Answer / Details:**

"For real security tokens I would use the secrets module, but for test data this is fine."
python
import random, string
def make_otp():
    return (random.choice(string.ascii_uppercase)
            + "".join(random.choices(string.digits, k=2))
            + "".join(random.choices(string.ascii_uppercase, k=2)))

---

### Q110. Card type from the sum of the first four digits.

**Answer / Details:**

python
def card_type(card: str) -> str:
    assert len(card) == 16 and card.isdigit()
    return "visa" if sum(int(d) for d in card[:4]) == 16 else "master"

---

### Q111. Compare two dicts and flatten a nested list.

**Answer / Details:**

python
def diff(exp, act):
    return {"missing": exp.keys() - act.keys(),
            "extra": act.keys() - exp.keys(),
            "changed": {k: (exp[k], act[k]) for k in exp.keys() & act.keys() if exp[k] != act[k]}}
def flatten(lst):
    for x in lst:
        if isinstance(x, list): yield from flatten(x)
        else: yield x

---

### Q112. Full Playwright test with Page Object and API setup.

**Answer / Details:**

"The API fixture creates and cleans up data, the page object finds elements, and the test uses expect."
python
class OrdersPage:
    def __init__(self, page): self.page = page
    def open(self, base): self.page.goto(f"{base}/orders")
    def status_of(self, oid):
        return self.page.locator("tr").filter(has_text=oid).get_by_test_id("status")

@pytest.fixture
def order_id(api_base, token):
    h = {"Authorization": f"Bearer {token}"}
    oid = requests.post(f"{api_base}/orders", json={"symbol": "AAPL", "qty": 10},
                        headers=h, timeout=10).json()["id"]
    yield oid
    requests.delete(f"{api_base}/orders/{oid}", headers=h, timeout=10)

def test_new_order_visible(logged_in_page, base_url, order_id):
    orders = OrdersPage(logged_in_page)
    orders.open(base_url)
    expect(orders.status_of(str(order_id))).to_have_text("NEW")

---

### Q113. Disagreement with a developer about a defect?

**Answer / Details:**

"I stay evidence-based. I share steps, logs and the requirement, and ask for their view. If we still disagree, I involve the product owner. In the end we [outcome], and we added [process improvement]."

---

### Q114. A bug escaped to production?

**Answer / Details:**

"I owned it. The impact was [X]. The root cause was [Y]. We fixed it in [time], and I added a regression test and a checklist item so it cannot happen again."

---

### Q115. Tight deadlines?

**Answer / Details:**

"I prioritise by risk, communicate trade-offs early, automate the critical path, and defer low-risk items with stakeholder agreement."

---

### Q116. Mentoring juniors?

**Answer / Details:**

"I pair with them on tests, explain in code reviews, share checklists and templates, and give small tasks with real ownership."

---

### Q117. Working with Product, Developers and Data / AI engineers?

**Answer / Details:**

"I clarify expected behaviour early through refinement and example mapping, share test results openly, and agree on acceptance criteria and data before development finishes."

---

### Q118. Why are you leaving? Why Luxoft?

**Answer / Details:**

"I want broader ownership of quality strategy and exposure to capital-markets analytics. Luxoft offers engineering depth, complex client projects, and the chance to combine automation with AI-assisted testing."

---

### Q119. Where do you see yourself in 3-5 years?

**Answer / Details:**

"Leading quality engineering for a platform: framework architecture, mentoring, and AI-assisted testing strategy."

---

### Q120. Notice period, expected CTC, location?

**Answer / Details:**

"My notice period is [X]. My expected CTC is [range], based on market research and my experience. I am comfortable with Noida and can discuss hybrid or remote expectations."

---
