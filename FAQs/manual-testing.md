# Manual Testing — Interview Q&A

## 1. Give test scenarios for a login page with username and password fields and Login and Cancel buttons.

**Spoken answer**

First I ask what the requirement is, so I do not guess. Then I cover it in groups. Positive cases: valid user and password logs in. Negative cases: wrong password, wrong user, both blank. Boundary cases: minimum and maximum length, special characters. Then security: the password is masked, the account locks after a few wrong tries, and SQL injection text is rejected. Then usability: tab order, Enter key, error messages, and Cancel clears the fields. Last, I check session, back button and different browsers. I test the highest-risk cases first.

**Reference / short answer**

Valid login, each invalid combination, blank fields, boundary lengths, case sensitivity, masking, lockout after N failures, SQL injection/XSS input, session handling and back button, remember me, Cancel clears the form, keyboard/tab order, accessibility, response time.

---

## 2. Explain the principles of testing, the STLC and types such as black box, white box, sanity and regression.

**Spoken answer**

Smoke testing is a quick check of the main functions to see if the build is stable enough to test. Sanity testing is a narrow check of one fixed or changed area. Regression testing is running the old tests again to make sure the new change did not break anything. Retesting is running the failed test again after the bug fix. In my project we run smoke on every build and full regression before a release, and regression is mostly automated.

**Reference / short answer**

Seven principles: testing shows presence of defects, exhaustive testing is impossible, early testing, defect clustering, pesticide paradox, context dependence, absence-of-errors fallacy. STLC: requirement analysis, planning, design, environment setup, execution, closure.

---

## 3. Explain test strategy and test planning.

**Spoken answer**

A test strategy is the high-level approach. It says what types of testing we do, which tools, which environments and how we handle risk. It does not change often. A test plan is for one project or release. It has the scope, what is in and out, the schedule, who does what, entry and exit criteria, and risks. So strategy is how we test in general, and plan is what we will do for this release.

**Reference / short answer**

A test strategy is the organisation- or product-level approach (levels, types, tools, environments, risk approach) and changes rarely. A test plan is project/release specific: scope, schedule, resources, entry and exit criteria, risks and deliverables.

---

## 4. Explain the bug life cycle, severity and priority.

**Spoken answer**

Severity is how badly the bug affects the application. Priority is how soon it must be fixed. The tester usually sets severity, and the product owner or manager sets priority. Example of high severity and low priority: the app crashes on a screen that almost nobody uses. Example of low severity and high priority: the company name is spelled wrong on the home page. The bug life cycle is: new, assigned, open, fixed, retest, then closed, or reopened if it still fails.

**Reference / short answer**

Severity is the technical impact on the product (set by QA); priority is the urgency of the fix (set by product/business). A typo in the home-page logo is low severity but high priority; a crash in a rarely used admin report is high severity but low priority.

---
