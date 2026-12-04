# Test Plan: AutomationExercise Web Application

**Prepared by:** Binal Ramani, QA Engineer
**Version:** 1.0
**Date:** December 2026

## 1. Introduction

This test plan describes the testing approach for AutomationExercise (automationexercise.com), a public e-commerce practice website. It is an individual portfolio project. The goal is to verify the main user flows, document defects, and build an automated regression suite from the manual test cases.

## 2. Objectives

- Validate the main functional flows of the application
- Verify registration, login, and account management
- Validate product search, cart, and checkout (up to the demo payment form)
- Verify that API endpoints return correct responses
- Document defects with clear steps, severity, and evidence

## 3. Scope

### In scope

- Registration and login (including invalid inputs)
- Product listing, search, and category/brand filters
- Product detail page
- Shopping cart management
- Checkout, using dummy card data
- Account management
- Contact Us form
- Subscription feature
- API endpoint testing

### Out of scope

- Real payment gateway integration (the site is a demo)
- Performance and load testing (public site; covered separately with JMeter)
- Mobile application testing
- Third-party integrations
- Database testing

## 4. Test Approach

Testing will be conducted using both manual and automated approaches. Manual testing will be performed first to validate the functional requirements. The manual test cases are then automated with Playwright (JavaScript) using a page-based structure. API tests are written with Playwright's API testing support.

### Test types

- **Smoke:** verify core features work after each change
- **Functional:** validate features against requirements
- **Regression:** ensure new changes do not break existing features
- **Negative:** validate behavior with invalid inputs
- **API:** validate REST endpoints for correct responses
- **Cross-browser:** Chrome, Firefox, and Edge

## 5. Test Environment

- **OS:** Windows 11
- **Browsers:** Google Chrome, Mozilla Firefox, Microsoft Edge
- **Automation:** Playwright with JavaScript
- **Version control:** GitHub
- **Test cases and bug reports:** Markdown files in this repository
- **Application URL:** https://automationexercise.com
- **API URL:** https://automationexercise.com/api

## 6. Entry and Exit Criteria

### Entry criteria

- The application is accessible
- Test cases are written
- Test data is prepared
- Tools are installed and configured

### Exit criteria

- All planned test cases are executed
- 100% of high-priority requirements are covered by at least one test case
- All defects found are documented with severity and evidence
- Test summary report is completed

## 7. Test Deliverables

- Test plan
- Test cases
- Bug reports
- Requirements traceability matrix
- Playwright automation suite
- Test summary report

## 8. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| The public site changes or goes down without notice | High | High | Keep the automated suite so flows can be re-checked quickly |
| Application changes during testing | Medium | High | Re-run regression tests after every change |
| Shared test data is changed by other users | Medium | Medium | Create unique test data for each run with Faker |
| Defects found late in the cycle | Medium | High | Run smoke tests early and often |

## 9. Schedule

1. Test planning
2. Test case design
3. Test environment setup
4. Manual test execution
5. Automation test execution
6. Bug reporting and retesting
7. Test summary report