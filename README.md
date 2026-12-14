# QA Project – OrangeHRM "My Info" Module

Final project of the **Quality Assurance & Software Testing** programme at Rumos (2025–2026), by **Humberto Carrola** – ISTQB® Certified Tester Foundation Level (CTFL v4.0).

The project covers test analysis and test design for the *My Info* module of [OrangeHRM](https://www.orangehrm.com/), an open-source HR management system. Starting from the functional specification (SRS), I identified the testable requirements, designed a full test suite, traced every test case back to its requirements and analysed the result with quality KPIs.

> 🇵🇹 The test artefacts (test cases, traceability matrix, KPIs and presentation) are written in **Portuguese**.

---

## 📊 Key figures

| KPI | Value |
|---|---|
| Requirements identified (SRS) | **26** |
| Test cases designed | **293** |
| Requirement coverage | **100%** (26/26) |
| Average test cases per requirement | 13.2 |
| User profiles covered | ESS-User, ESS-Admin / Supervisor |
| Priorities (risk-based) | High 13% · Medium 72% · Low 15% |

**Test types:** Functional 64% · Security 15% · Compatibility 11% · Performance 5% · Accessibility / Usability 5%

**Classification:** Positive 41% · Negative 35% · Boundary 17% · Read-only / Non-functional 7%

## 🧪 Test design techniques

| Technique | Test cases |
|---|---|
| Use-case testing | 93 |
| Decision table testing | 57 |
| Boundary value analysis | 42 |
| Equivalence partitioning | 22 |
| Exploratory testing | 18 |
| State transition testing | 9 |
| Static analysis | 9 |
| Other (fault injection, stress, penetration, concurrency, experience-based) | 30 |

## 🔍 Scope – *My Info* module

- Personal details and photograph (upload limited to 1 MB; jpg/png/gif only)
- Contact details, emergency contacts and dependents
- Immigration documents, qualifications and memberships
- Read-only areas for the ESS-User (Job, Report To) and hidden Salary
- Restricted fields (Employee ID, SSN, SIN, Driver License, Date of Birth) – editable only by a supervisor
- Role-based access control
- Non-functional: page load < 2 s, browser compatibility, minimum resolution 640×480, HTML5, WCAG/WAI, SEO

## 📝 Example test case

| Field | Value |
|---|---|
| **ID** | TC-050 |
| **Title** | Upload a photograph in an unsupported format (BMP) |
| **Requirement** | Req. 005 |
| **Type / Technique** | Functional testing / Decision table testing |
| **Classification** | Negative test case |
| **Pre-conditions** | ESS-User logged in; a .bmp file is available |
| **Browser** | Firefox |
| **Priority** | Medium |
| **Test data** | A .bmp file |
| **Steps** | 1. Log in · 2. Click the profile photograph · 3. Select a .bmp file · 4. Click *Upload* |
| **Expected result** | The system shows an error message stating the file format is invalid |

## 📁 Repository contents

| File | Description |
|---|---|
| `03_Test Cases.xlsx` | Full test suite (293 test cases): pre-conditions, test data, steps, expected results, type, technique, priority |
| `04_Traceability matrix.xlsx` | Requirements ↔ test cases traceability matrix |
| `05_KPI.xlsx` | KPI analysis: coverage, priorities, test types, techniques |
| `06_Final_Presentation.pdf` | Final project presentation |

## ⚙️ Approach

1. Analysed the full SRS document
2. Identified and numbered the testable requirements
3. Chose the test strategy and design techniques for each requirement
4. Designed the test cases with risk-based priorities
5. Built the traceability matrix to confirm full coverage
6. Analysed the suite with KPIs and presented the results

## 🚧 Limitations and next steps

This project covers **test analysis and design only**. Planned next steps:

- Run a subset of the suite against the [OrangeHRM demo](https://opensource-demo.orangehrmlive.com/) and record the results
- Log the defects found as structured bug reports
- Automate the most critical scenarios

## 🛠 Tools

Microsoft Excel · Microsoft PowerPoint · ISTQB® Foundation Level methodology

---

📫 [LinkedIn](https://www.linkedin.com/in/humbertocarrola) · humbertocarrola@gmail.com
