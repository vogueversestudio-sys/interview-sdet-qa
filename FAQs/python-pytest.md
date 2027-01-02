# Python — Interview Q&A

## 1. What are pytest fixtures and their scopes?

**Spoken answer**

A fixture is a function that prepares something for a test, like a browser or an API client. I mark it with the pytest.fixture decorator, and the test gets it by writing the fixture name as a parameter. The code before yield is the setup, and the code after yield is the cleanup, which runs even if the test fails. Scope decides how often it runs: function scope runs for every test, and session scope runs once for the whole run.

**Reference / short answer**

Fixtures supply set-up/teardown through dependency injection by argument name. Scopes: function (default), class, module, package, session. Code after yield is teardown. autouse=True applies without being requested.

---

## 2. What is conftest.py?

**Spoken answer**

conftest.py is a special file that pytest finds by itself. I put shared fixtures there, like the browser setup or the base URL. All test files in that folder and the folders below can use those fixtures without any import. I can have one conftest at the root for common things and another inside a sub-folder for things only those tests need. I also add command-line options there, like the environment name.

**Reference / short answer**

A file pytest discovers automatically; fixtures and hooks defined in it are available to all tests in that directory and below without importing. Use it for shared fixtures, command-line options (pytest_addoption) and hooks.

---

## 3. How do you parametrise tests?

**Spoken answer**

When I want to run the same test with different data, I use the parametrize marker. I give the parameter names and a list of values. Pytest runs the test once for each set and shows each one separately in the report. For example, I test login with three wrong passwords using one test function. I add ids so the report shows a clear name for each case. This saves me from writing the same test many times.

**Reference / short answer**

@pytest.mark.parametrize('a, b, expected', [(1, 2, 3), (0, 0, 0)], ids=['positive', 'zeros']) runs the test once per tuple. Fixtures can be parametrised with params=[...]; stack decorators for a cross-product.

---

## 4. How do you run pytest in parallel and rerun failures?

**Spoken answer**

I use the pytest-xdist plugin. With the option minus n and a number, or auto, pytest starts that many worker processes and divides the tests between them. Because tests run at the same time, they must not depend on each other or share data. Each worker has its own copy of session fixtures, so I create unique data per worker. To re-run failed tests, I use the rerunfailures plugin.

**Reference / short answer**

pytest-xdist: pytest -n auto (--dist loadscope or loadfile to keep groups together). pytest-rerunfailures: --reruns 2. Session fixtures run once per worker, so shared resources need file locks or per-worker data.

---

## 5. What are markers?

**Spoken answer**

Markers are labels I put on tests. Pytest has built-in markers like skip, skipif, xfail and parametrize. I also create my own, like smoke or regression, and register them in pytest.ini. Then I run only what I need, for example pytest minus m smoke. I can combine them, like smoke and not slow. This is how I separate the quick smoke run from the full regression run.

**Reference / short answer**

Labels on tests: built-in skip, skipif, xfail, parametrize, usefixtures, plus custom ones such as @pytest.mark.smoke registered in pytest.ini. Select with pytest -m 'smoke and not slow'.

---

## 6. What is a decorator? Write one that retries a flaky call.

**Spoken answer**

A decorator is a function that wraps another function to add extra behaviour without changing its code. I put it above the function with the at symbol. For example, I wrote a retry decorator that runs a flaky API call again if it fails, and a timing decorator that logs how long a step took. A generator is a function that uses yield and returns values one at a time, which saves memory when I read a big test-data file.

**Reference / short answer**

A decorator is a function that takes a function and returns a wrapped one, applied with @name. functools.wraps preserves the original name and docstring.

---

## 7. List vs tuple vs set vs dict.

**Spoken answer**

A list is ordered, I can change it, and it allows duplicates. A tuple is also ordered but cannot be changed after it is created. A set has only unique values and no order, and checking if a value is inside is very fast. A dictionary stores key and value pairs. In my tests I use a list for many items, a dictionary for a JSON body or test data, and a set to remove duplicates or compare two groups.

**Reference / short answer**

list: ordered, mutable, duplicates allowed. tuple: ordered, immutable, hashable if its items are. set: unordered, unique, fast membership. dict: key -> value, insertion-ordered since 3.7, keys must be hashable.

---

## 8. How do you write an API test with requests?

**Spoken answer**

I use the requests library. I call requests.get or post with the URL, headers and a JSON body. Then I check the status code, and I convert the response to a dictionary with the json method and check the fields. I use a Session object so headers like the token are set once. I always pass a timeout so the test does not hang. With pytest, the session and the token come from fixtures.

**Reference / short answer**

Use a Session for shared headers and connection reuse, always pass a timeout, and assert status, body and schema.

---

## 9. How would you structure a Python automation framework?

**Spoken answer**

I use pytest as the runner. I keep separate folders: tests, page classes or API clients, test data, and utilities. Shared fixtures go in conftest.py. Config for each environment is in a file, and I choose the environment with a command-line option. I use markers for smoke and regression, xdist for parallel runs and Allure or pytest-html for reports. The same command runs locally and in the CI pipeline.

**Reference / short answer**

pytest as runner; folders for tests, pages (or API clients), fixtures in conftest.py, config per environment (pydantic-settings or YAML selected by --env), data factories, utilities, reporting (allure) and CI workflow. Typed clients, markers for suites, xdist for parallelism and ruff/mypy in pre-commit.

---

## 10. What does autouse=True do on a fixture, and when is it a bad idea?

**Spoken answer**

Normally a fixture runs only when a test asks for it. If I set autouse to true, it runs automatically for every test in its scope, without being named. I use it for things every test needs, like setting up logging or cleaning a folder. I am careful with it. If an autouse fixture does something slow, like a database call, it makes every test slow, and it is hard to see where that behaviour comes from.

**Reference / short answer**

An autouse fixture runs for every test in its scope without being requested: in the root conftest.py it applies to the whole suite. Use it only for truly cross-cutting set-up such as resetting state or configuring logging. It becomes a problem when it does slow work (network, database) that most tests do not need, or when it silently changes behaviour far from the test. Prefer explicit fixtures or @pytest.mark.usefixtures for anything tied to specific tests.

---
