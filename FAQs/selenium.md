# Selenium — Interview Q&A

## 1. If an attribute changes dynamically in the DOM, how do you write the XPath?

**Spoken answer**

When an ID or class keeps changing, I do not use the full value. I look for the part that stays the same. So I write a relative XPath with contains or starts-with, or I use the visible text. If nothing is stable on the element, I start from a stable neighbour, like the label, and move to the element with following-sibling. I also add an explicit wait, because dynamic elements often load late. The best fix is to ask developers for a test ID.

**Reference / short answer**

Prefer stable attributes (data-testid, name, aria-label). Otherwise write relative XPath/CSS with contains(), starts-with(), text() or axes (following-sibling, ancestor) anchored to a stable neighbour, and pair it with an explicit wait for the element state.

---

## 2. What is Thread.sleep and why is it discouraged in Selenium?

**Spoken answer**

Thread.sleep stops the test for a fixed time, whether the page is ready or not. So it makes tests slow, and they still fail if the page takes longer. I use waits that check a condition instead. Implicit wait is a global setting: Selenium keeps looking for an element for some seconds. Explicit wait is for one element and one condition, like clickable or visible. Fluent wait is the same idea, but I can set the polling time and ignore exceptions. In my tests I mostly use explicit wait, and I do not mix it with implicit wait.

**Reference / short answer**

Thread.sleep pauses for a fixed time whatever the page state, so it is both slow and flaky. Use explicit waits on a condition instead.

---

## 3. How do you switch between multiple windows or tabs?

**Spoken answer**

Selenium gives every window an ID called a window handle. First I save the current window with getWindowHandle. After the click that opens a new tab, I call getWindowHandles, which returns a set of all IDs. I loop through the set and switch to the one that is not the parent, using switchTo window. I do my checks there, close it, and then switch back to the parent. If I forget to switch back, the next steps fail.

**Reference / short answer**

String parent = driver.getWindowHandle(); for (String h : driver.getWindowHandles()) if (!h.equals(parent)) driver.switchTo().window(h); ... driver.close(); driver.switchTo().window(parent); Selenium 4 adds driver.switchTo().newWindow(WindowType.TAB).

---

## 4. How do you read data from an Excel sheet?

**Spoken answer**

I use Apache POI. I open the file with WorkbookFactory, get the sheet by name, then get the row and the cell. I read the cell with DataFormatter so numbers and dates come back as text without errors. I keep this code in one Excel utility class. In TestNG I connect it to a DataProvider, so each row in the sheet becomes one test run with its own data. I close the workbook at the end.

**Reference / short answer**

Apache POI: try (Workbook wb = WorkbookFactory.create(new File(path))) { Sheet s = wb.getSheet("data"); String v = new DataFormatter().formatCellValue(s.getRow(r).getCell(c)); } - normally wrapped in a utility that feeds a TestNG @DataProvider.

---

## 5. Which exceptions have you faced and how did you handle them?

**Spoken answer**

The ones I see most are NoSuchElementException, when the locator is wrong or the element has not loaded; StaleElementReferenceException, when the page refreshed after I found the element; ElementClickInterceptedException, when something covers the element; and TimeoutException, when my wait condition never became true. I do not hide them with try-catch. I fix the cause: the right wait, a better locator, switching to the frame, or finding the element again. A listener takes a screenshot on failure.

**Reference / short answer**

NoSuchElementException (locator/timing/frame), StaleElementReferenceException (re-locate), ElementClickInterceptedException (wait for overlay, scroll), TimeoutException (wrong condition), ElementNotInteractableException, NoSuchFrame/NoSuchWindow. Fix the cause; do not blanket try/catch.

---

## 6. What is the difference between DesiredCapabilities and System.setProperty? What is Selenium Grid used for?

**Spoken answer**

Selenium Grid lets me run tests on other machines and on many browsers at the same time. There is a hub that receives the tests and nodes that run the browsers. In my code I use RemoteWebDriver with the hub URL instead of ChromeDriver. System.setProperty only told Selenium where the driver file was, and new Selenium versions do not need it. Capabilities, or Options classes in Selenium 4, describe which browser and version I want. Grid is for parallel and cross-browser runs; it has nothing to do with test or production environments.

**Reference / short answer**

System.setProperty("webdriver.chrome.driver", path) only tells the client where the driver binary is (unnecessary since Selenium Manager in 4.6+). Capabilities/Options describe the browser session you want. Grid distributes tests across machines/browsers for parallel and cross-browser runs - it is unrelated to prod vs test environments.

---

## 7. How do you find all the links on a page?

**Spoken answer**

First I collect all links with findElements by tag name 'a'. For each one I read the href attribute. I skip empty, javascript and mailto links. Then I send an HTTP request to each URL, using HttpURLConnection or RestAssured, and read the status code. If the code is 400 or more, the link is broken and I report it. For many links I use a HEAD request, which is faster because it does not download the page.

**Reference / short answer**

List<WebElement> links = driver.findElements(By.tagName("a")); links.size(); link.getAttribute("href").

---

## 8. What is JavaScriptExecutor?

**Spoken answer**

JavaScriptExecutor is an interface in Selenium that lets me run JavaScript inside the browser. I cast the driver to JavascriptExecutor and call executeScript. I use it when normal Selenium actions do not work: to scroll to an element, to click an element that is covered, or to read a value. I use it only as a backup, because a JavaScript click does not behave like a real user click and can hide a real bug.

**Reference / short answer**

JavascriptExecutor runs JS in the page: ((JavascriptExecutor) driver).executeScript("arguments[0].scrollIntoView(true);", el). Used for scrolling, clicking overlapped elements, reading values and shadow DOM. It bypasses real user interaction, so keep it as a fallback.

---

## 9. Write Selenium code to open a browser, enter a username and password read from Excel, select a dropdown value and wait explicitly until it is selected.

**Spoken answer**

I describe the steps while I write. First I create the driver and open the URL. I read the username and password from Excel with Apache POI. I find the two fields and type the values with sendKeys. For the dropdown I use the Select class and select by visible text. Then I use WebDriverWait to wait until the option is selected or the next page element is visible. Last, I add an assertion to confirm the login, and I quit the driver.

**Reference / short answer**

Read cells with POI, sendKeys to both fields, new Select(el).selectByVisibleText(value), then new WebDriverWait(driver, Duration.ofSeconds(10)).until(ExpectedConditions.elementToBeSelected(option)).

---

## 10. How do you handle a stale element exception?

**Spoken answer**

A stale element exception comes when I found an element, then the page refreshed or that part of the page was redrawn, and I tried to use the old reference. The old reference is not valid any more. The fix is to find the element again just before I use it. I also wait for the page update to finish, for example with an explicit wait. I avoid storing web elements in variables for a long time. A small retry is my last option.

**Reference / short answer**

Thrown when a previously located element is no longer attached to the DOM (page refreshed or node re-rendered). Re-locate the element just before use, wait for the refresh to finish (ExpectedConditions.refreshed / stalenessOf) and do not cache WebElements across navigations; a bounded retry is the last resort.

---

## 11. Search results are shown in a web table. How do you read it with Selenium?

**Spoken answer**

A web table has rows in tr tags and cells in td tags. First I get all the rows with findElements. Then for each row I get its cells with findElements by tag name td, and I read the text with getText. To find one value, I loop until the text matches. To get a cell next to a known value, I use an XPath that finds the row containing that text and then takes the column I need. I wait for the table to load first.

**Reference / short answer**

List<WebElement> rows = driver.findElements(By.cssSelector("table#res tbody tr")); for each row, row.findElements(By.tagName("td")) and read getText(); map header names to column indexes for readable lookups.

---
