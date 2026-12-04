# Functional Test Cases

**Application:** AutomationExercise (https://automationexercise.com)

**Related document:** [Test Plan](../test-plan/test-plan.md)



## Home Page (RQ-001)

| ID | Title | Preconditions | Steps | Expected Result | Priority | Status |
|---|---|---|---|---|---|---|
| TC-001 | Verify home page UI elements | Browser is open | 1. Open https://automationexercise.com | Home page loads with the navigation menu, categories, featured products, and buttons visible | Medium | Pass |
| TC-002 | Verify categories are displayed | User is on the home page | 1. Open the home page<br>2. Check the left category panel | Women, Men, and Kids categories are visible | Medium | Pass |

## User Registration (RQ-002)

| ID | Title | Preconditions | Steps | Expected Result | Priority | Status |
|---|---|---|---|---|---|---|
| TC-003 | Register a new user with valid details | Email is not registered | 1. Open the site and click Signup / Login<br>2. Enter a name and a new email, then click Signup<br>3. Fill in the account details form with valid data<br>4. Click Create Account | User account is created successfully | High | Pass |
| TC-004 | Register with an existing email | An account with this email already exists | 1. Click Signup / Login<br>2. Enter a name and the existing email<br>3. Click Signup | Error message "Email Address already exist!" is displayed | High | Pass |

## Login (RQ-003)

| ID | Title | Preconditions | Steps | Expected Result | Priority | Status |
|---|---|---|---|---|---|---|
| TC-005 | Login with valid credentials | A registered user exists | 1. Click Signup / Login<br>2. Enter the valid email and password<br>3. Click Login | User is logged in successfully | High | Pass |
| TC-006 | Login with an invalid password | A registered user exists | 1. Click Signup / Login<br>2. Enter the valid email and a wrong password<br>3. Click Login | Login fails and an error message is displayed | High | Pass |
| TC-007 | Login with empty fields | User is on the login page | 1. Leave the email and password fields empty<br>2. Click Login | Validation messages are displayed | High | Pass |

## Product Listing and Search (RQ-004)

| ID | Title | Preconditions | Steps | Expected Result | Priority | Status |
|---|---|---|---|---|---|---|
| TC-008 | Verify all products are displayed | User is on the home page | 1. Click Products | Product list is displayed with image, name, and price for each product | Medium | Pass |
| TC-009 | Verify the product detail page | User is on the Products page | 1. Click View Product on any product | Product detail page opens with the full product information | Medium | Pass |
| TC-010 | Search a product using exact letter case | User is on the Products page | 1. Enter a product name in the same case as listed<br>2. Click Search | Matching products are displayed | Medium | Pass |
| TC-011 | Search a product using different letter case | User is on the Products page | 1. Enter a product name in a different case (for example, all lowercase)<br>2. Click Search | Matching products are displayed | Medium | Pass |
| TC-012 | Search a non-existing product | User is on the Products page | 1. Enter a random invalid product name<br>2. Click Search | No matching products are displayed and the page shows a no-results state | Medium | Pass |

## Category Filter (RQ-005)

| ID | Title | Preconditions | Steps | Expected Result | Priority | Status |
|---|---|---|---|---|---|---|
| TC-013 | Filter products by Women category | User is on the home page | 1. Click Women in the category panel<br>2. Select a sub-category | Only Women products are displayed | Medium | Pass |

## Add to Cart (RQ-006)

| ID | Title | Preconditions | Steps | Expected Result | Priority | Status |
|---|---|---|---|---|---|---|
| TC-014 | Add a product to the cart | User is on the Products page | 1. Click Add to Cart on a product | Product is added to the cart successfully | Medium | Pass |
| TC-015 | Verify the cart updates when multiple products are added | User is on the Products page | 1. Add a product to the cart<br>2. Add a second, different product | Cart reflects both products | Medium | Pass |
| TC-016 | Add the same product multiple times | User is on the Products page | 1. Add the same product to the cart repeatedly | Quantity is updated correctly | Medium | Pass |

## Cart Management (RQ-007)

| ID | Title | Preconditions | Steps | Expected Result | Priority | Status |
|---|---|---|---|---|---|---|
| TC-017 | View the cart | At least one product is in the cart | 1. Open the Cart page | Added products are visible | Medium | Pass |
| TC-018 | Remove a product from the cart | At least two products are in the cart | 1. Open the Cart page<br>2. Click remove on one product | The product is removed and the other remains | High | Pass |
| TC-019 | Remove the last product from the cart | Only one product is in the cart | 1. Open the Cart page<br>2. Remove the only product | Empty cart message is displayed | High | Pass |

## Contact Form (RQ-008)

| ID | Title | Preconditions | Steps | Expected Result | Priority | Status |
|---|---|---|---|---|---|---|
| TC-020 | Submit a valid contact form | User is on the Contact Us page | 1. Enter valid name, email, subject, and message<br>2. Click Submit | Success message is displayed | Medium | Pass |
| TC-021 | Submit an empty contact form | User is on the Contact Us page | 1. Leave all fields empty<br>2. Click Submit | Required field validations are displayed | Medium | Pass |
| TC-022 | Submit the contact form with an invalid email | User is on the Contact Us page | 1. Fill the form with an invalid email format<br>2. Click Submit | Email validation error is displayed | Medium | Pass |