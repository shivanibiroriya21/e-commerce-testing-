# Software Requirements Specification (SRS)

## 1. Project Information

**Project Name:** E-commerce Website – QA Portfolio Project

**Application Under Test:** Automation Exercise

**Website URL:** https://automationexercise.com/

**Document Type:** Software Requirements Specification (QA-created)

## 2. Introduction

### 2.1 Purpose

The purpose of this document is to identify and describe the functional requirements of the Automation Exercise e-commerce website.

This document will be used as a reference for preparing test scenarios, test cases, executing tests, and reporting defects.

### 2.2 Project Scope

This project focuses on testing the following application features:

- User registration and login
- Home page and navigation
- Product browsing and searching
- Shopping cart
- Checkout process
- Payment process
- Account management
- Contact Us functionality

### 2.3 Requirement Source

This is an independent QA practice project. Requirements are documented based on exploration of the publicly available website.

This document is not the original SRS provided by the website owner.

Requirements that have not been fully verified will be marked as **To Validate**.

## 3. Functional Requirements

### 3.1 Home Page and Navigation

| Requirement ID | Requirement Description | Status |
|---|---|---|
| FR_HOME_001 | The application should display the home page when the user opens the website. | Observed |
| FR_HOME_002 | The application should provide navigation options such as Home, Products, Cart, Signup/Login and Contact Us. | Observed |
| FR_HOME_003 | The user should be able to navigate to the respective pages using the navigation links. | To Validate |

### 3.2 User Registration

| Requirement ID | Requirement Description | Status |
|---|---|---|
| FR_REG_001 | The application should allow a new user to start registration by entering a name and email address. | Observed |
| FR_REG_002 | The application should display an account information form after the initial signup step. | Observed |
| FR_REG_003 | The registration form should provide fields for title, name, email, password and date of birth. | Observed |
| FR_REG_004 | The user should be able to select newsletter and special-offer preferences. | Observed |
| FR_REG_005 | The user should be able to submit the registration form. | Observed |
| FR_REG_006 | The application should display an account-created confirmation after successful registration. | Observed |
| FR_REG_007 | The application should prevent registration with invalid or incomplete information. | To Validate |
| FR_REG_008 | The application should handle registration attempts using an already registered email address. | To Validate |

### 3.3 Login and Logout

| Requirement ID | Requirement Description | Status |
|---|---|---|
| FR_AUTH_001 | The application should allow registered users to log in using their email and password. | Observed |
| FR_AUTH_002 | The application should display an appropriate error message for invalid login credentials. | Observed |
| FR_AUTH_003 | The application should display the logged-in user's name after successful login. | Observed |
| FR_AUTH_004 | The user should be able to log out of the application. | Observed |
| FR_AUTH_005 | The application should prevent unauthorized access to account-specific features. | To Validate |

### 3.4 Product Browsing

| Requirement ID | Requirement Description | Status |
|---|---|---|
| FR_PROD_001 | The user should be able to open the Products page. | Observed |
| FR_PROD_002 | The application should display available products. | Observed |
| FR_PROD_003 | Product information should include details such as product name and price. | Observed |
| FR_PROD_004 | The user should be able to view product details. | To Validate |
| FR_PROD_005 | The user should be able to search for products. | To Validate |

### 3.5 Shopping Cart

| Requirement ID | Requirement Description | Status |
|---|---|---|
| FR_CART_001 | The user should be able to add a product to the shopping cart. | Observed |
| FR_CART_002 | The application should display added products in the cart. | Observed |
| FR_CART_003 | The cart should display product names and prices. | Observed |
| FR_CART_004 | The cart should display the quantity of each product. | Observed |
| FR_CART_005 | The cart should calculate the total price of added products. | To Validate |
| FR_CART_006 | The user should be able to remove a product from the cart. | Observed |
| FR_CART_007 | The application should update the cart after a product is removed. | Observed |
| FR_CART_008 | The user should be able to update product quantity in the cart. | To Validate |
| FR_CART_009 | The application should display an appropriate message or state when the cart is empty. | To Validate |

### 3.6 Checkout

| Requirement ID | Requirement Description | Status |
|---|---|---|
| FR_CHECK_001 | The user should be able to proceed to checkout from the shopping cart. | Observed |
| FR_CHECK_002 | The application should display relevant checkout information before order placement. | To Validate |

### 3.7 Payment

| Requirement ID | Requirement Description | Status |
|---|---|---|
| FR_PAY_001 | The application should provide a payment process for placing an order. | To Validate |
| FR_PAY_002 | The application should display an appropriate confirmation after successful order placement. | To Validate |

### 3.8 Contact Us

| Requirement ID | Requirement Description | Status |
|---|---|---|
| FR_CONTACT_001 | The application should provide a Contact Us page. | Observed |
| FR_CONTACT_002 | The user should be able to submit a contact form. | To Validate |

### 3.9 Account Management

| Requirement ID | Requirement Description | Status |
|---|---|---|
| FR_ACC_001 | The logged-in user should be able to access account-related options. | Observed |
| FR_ACC_002 | The user should be able to delete their account. | To Validate |

## 4. Non-Functional Testing Areas

The following areas will be considered during testing. These are testing objectives, not verified application guarantees.

| Area | Testing Objective |
|---|---|
| Usability | Verify that the website is easy to navigate and use. |
| Performance | Observe page loading and response behaviour. |
| Compatibility | Check the website on supported browsers and screen sizes. |
| Security | Check authentication, session handling and input validation. |
| Reliability | Verify that application features work consistently. |

## 5. Out of Scope

The following activities are not part of the initial project scope:

- Testing the website's internal source code.
- Testing real production payment transactions.
- Testing internal server infrastructure.
- Performing destructive security or load testing.

## 6. Assumptions and Open Questions

1. The public website will be available during testing.
2. Test accounts and test data will be used for practice.
3. Registration, duplicate email validation and password rules need further verification.
4. Cart quantity changes and total price calculations need further verification.
5. Checkout and payment behaviour need further exploration.
6. Application behaviour may change over time.

## 7. Requirement Status Definitions

- **Observed:** The behaviour has been seen during initial website exploration.
- **To Validate:** The behaviour has not yet been fully tested or confirmed.

## 8. Testing Approach

Testing activities will follow this sequence:

1. Requirement review
2. Test scenario preparation
3. Test case preparation
4. Test execution
5. Defect identification and reporting
6. API testing
7. SQL practice
8. Test summary preparation
