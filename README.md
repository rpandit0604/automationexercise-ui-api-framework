# Automationexercise-UI-API-Framework

[![CI Pipeline](https://github.com/rpandit0604/automationexercise-ui-api-framework/actions/workflows/ci.yml/badge.svg)](https://github.com/rpandit0604/automationexercise-ui-api-framework/actions/workflows/ci.yml)

Hybrid test automation framework built with **Java 25**, **Selenium WebDriver**, **RestAssured**, and **TestNG** to test core user, product, and cart workflows on AutomationExercise.

## Test Coverage Summary (13 Automated Scenarios)

| Layer | Suite XML | Count | Covered Test Cases |
| :--- | :--- | :---: | :--- |
| **API Tests** | `api-suite.xml` | 8 | `TC_API_01` to `TC_API_08`: Product & brand list retrieval, JSON Schema contract validation (`products-list-schema.json`), product search (positive & 400 negative), user lifecycle (create, valid login, 404 invalid login, delete cleanup) |
| **UI Tests** | `smoke.xml` | 4 | `TC_UI_01` to `TC_UI_04`: Valid & invalid login flows, product search results, add-to-cart & `CartPage` verification |
| **Hybrid E2E** | `Regression.xml` | 1 | `TC_E2E_01`: API user creation (`Datafaker`) → UI login & add-to-cart flow → API account deletion cleanup |

## Tech Stack

* **Language & Build:** Java 25, Apache Maven, Surefire Plugin (`3.5.2`)
* **UI:** Selenium `4.27.0` (Chrome, Firefox, Edge with headless mode support)
* **API:** RestAssured `5.5.0`, Jackson `2.18.2`, JSON Schema Validator
* **Test Runner & Data:** TestNG `7.10.2`, Datafaker `2.4.2`, Apache POI `5.3.0`
* **Reporting & Logs:** ExtentReports `5.1.2` (with failure screenshots), Log4j2 `2.24.3`
* **CI/CD:** GitHub Actions (`.github/workflows/ci.yml`) and Jenkins (`Jenkinsfile`)

## How to Run

**Prerequisites:** JDK 25, Maven 3.9+, and Chrome/Firefox/Edge installed.

```bash
# Run API suite only
mvn clean test -DsuiteXmlFile=api-suite.xml

# Run Smoke suite in headless mode
mvn clean test -DsuiteXmlFile=smoke.xml -Dheadless=true

# Run Smoke suite with visible browser
mvn clean test -DsuiteXmlFile=smoke.xml -Dheadless=false

# Run full Regression suite
mvn clean test -DsuiteXmlFile=Regression.xml -Dheadless=true
```

## Notes & Real-World Handling

* **Google Vignette Ads:** `automationexercise.com` frequently triggers `#google_vignette` interstitial URLs on navigation clicks. `BasePage` detects vignette URLs, refreshes/retries cleanly, and avoids false element-click failures.
* **Public Demo Server Stability:** Because `automationexercise.com` is a shared demo environment, occasional `HTTP 503` responses can occur under rapid consecutive API calls.

## Reports

* **TestNG / Surefire XML & Logs:** `target/surefire-reports/`
* **Extent HTML Report:** Generated automatically after suite completion with embedded failure screenshots.

### Sample Execution Report

![Extent Report Sample](docs/extent-report-sample.png)

## Project Structure

```text
automation-ui-api-framework/
├── .github/
│   └── workflows/
│       └── ci.yml                           # GitHub Actions CI workflow
├── docs/
│   └── extent-report-sample.png             # Sample ExtentReport screenshot
├── src/
│   ├── main/java/com/automationexercise/
│   │   ├── api/
│   │   │   ├── client/                      # RestAssured request/response wrappers
│   │   │   ├── endpoints/                   # API route constants
│   │   │   ├── models/                      # Request/Response POJOs (Jackson)
│   │   │   └── services/                    # Service Object Model classes
│   │   ├── base/                            # DriverFactory (ThreadLocal WebDriver)
│   │   ├── constants/                       # Framework & test constants
│   │   ├── listeners/                       # TestNG & ExtentReports listeners
│   │   ├── pages/                           # Page Objects & vignette ad handling
│   │   └── utils/                           # ConfigReader, test data & helpers
│   └── test/
│       ├── java/com/automationexercise/
│       │   ├── base/                        # BaseTest setup & teardown
│       │   └── tests/
│       │       ├── api/                     # API & JSON schema tests
│       │       ├── hybrid/                  # End-to-end API + UI tests
│       │       └── ui/                      # UI functional tests
│       └── resources/
│           ├── config/
│           │   └── config.properties        # Environment & browser settings
│           ├── schemas/
│           │   └── products-list-schema.json
│           ├── testdata/                    # External test data files
│           ├── testsuites/
│           │   ├── api-suite.xml            # Fast API suite
│           │   ├── Regression.xml           # Full suite
│           │   └── smoke.xml                # Smoke suite
│           └── log4j2.xml                   # Log4j2 configuration
├── Jenkinsfile                              # Declarative Jenkins CI pipeline
└── pom.xml                                  # Maven dependencies & Surefire config
```