# OpenCart E-Commerce Functional Testing 🛒

## 📌 Project Overview
This repository contains the comprehensive manual testing documentation and execution results for the **OpenCart-Frontend** e-commerce platform. The testing process evaluates the platform's core functionalities to ensure a robust and seamless digital merchant and consumer experience as defined in the Functional Requirement Specification (FRS).

**Project Name:** OpenCart-Frontend  
**Conducted By:** Thahir Hussain M  

## 📑 Repository Contents
The repository includes the following key software testing artifacts:
- **Functional Requirement Specification (FRS):** `Thahir FRS(OpenCart).pdf` - System architecture and baseline requirements.
- **Test Scenarios:** `ThahirOpenCart-Test Scenarios.xlsx` - High-level testing scenarios covering the OpenCart features.
- **Test Cases (Executed):** `Test cases_With Result.xlsx` - Detailed test case steps, preconditions, expected results, test data, and execution outcomes across 15 modules.
- **Requirements Traceability Matrix (RTM):** `Thahir RTM (Opencart).xlsx` - Mapping of test cases to requirements and the execution summary report.
- **Bug Report:** `Thahir Bug Report(OpenCart).xlsx` - Detailed bug logs including steps to reproduce, priority, and severity.

## 🛠️ Modules Tested
Comprehensive manual testing was performed across **15 frontend modules**:
- **User Management:** Register, Login, Logout, My Account, Change Password, Forgot Password
- **Product Navigation & Display:** Home Page, Search, Product Display
- **Cart & Checkout:** Add to Cart, Product Compare, Checkout
- **Miscellaneous:** Contact Us, Currencies, Newsletter

## 📊 Test Execution Metrics
A total of **255** test cases were designed and executed across 15 test scenarios, achieving a **98.43%** pass rate.

| Metric | Count | Percentage |
| :--- | :---: | :---: |
| **Total Test Cases** | 255 | 100.00% |
| **Executed** | 255 | 100.00% |
| **Passed** | 251 | 98.43% |
| **Failed** | 4 | 1.57% |
| **Not Executed** | 0 | 0.00% |

## 🐞 Defect Summary
A total of **20** defects were identified, logged, and tracked in the Bug Report across testing cycles (including the **4** failed test cases from the latest execution run: `TC_RF_015`, `TC_RF_017`, `TC_SF_013`, and `TC_PDP_006`).

### Bugs by Severity
- 🔴 **Critical:** 3 
- 🟠 **Major:** 6
- 🟡 **Minor:** 11

### Bugs by Priority
- 🔥 **P0 (High):** 2
- ⚡ **P1 (Medium):** 9
- 🧊 **P2 (Low):** 9

## 💡 Testing Approach
- **Black-Box Testing:** Evaluated the functional behavior of the application without internal code access.
- **UI/UX Testing:** Ensured seamless navigation and interface consistency according to the FRS.
- **Traceability:** Maintained full requirement coverage using an RTM to map scenarios back to the source functional requirements.

---
