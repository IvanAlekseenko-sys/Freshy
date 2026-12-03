# Freshy

## Project Overview

Freshy is a modular UI test automation framework written in Java using Selenium WebDriver, TestNG, and Gradle. It demonstrates a clean Page Object Model (POM) architecture for testing web application login flows and Selenium exception-handling scenarios against `practicetestautomation.com`, with structured logging, Allure reporting, Dockerized execution, and a GitHub Actions workflow.

## Key Features

- **Page Object Model (POM):** Separates page locators and interactions (`BasePage`, `LoginPage`, `LoggedInPage`, `ExceptionsPage`) from test logic (`LoginTest`, `ExceptionsTest`).
- **TestNG Integration:** Structured test suite configuration via `testng.xml` and a custom `TestListener` for lifecycle hooks.
- **Automatic Failure Screenshots:** Captures screenshots automatically on test failure to simplify debugging.
- **Structured Logging:** Configured with SLF4J and Log4j2 (`log4j2.xml`) for traceable test execution logs.
- **Allure Test Reporting:** Integrated with `io.qameta.allure` and `allure-testng` in `build.gradle` for generating interactive HTML test reports.
- **Externalized Configuration:** Reads target settings such as `baseUrl` via `ConfigReader` from `src/test/resources/test.properties`.
- **Docker & CI Support:** Includes a `Dockerfile` (OpenJDK 17 + Google Chrome) and a GitHub Actions workflow (`.github/workflows/main-cy.yml`) for repeatable execution.

## Technology Stack

- **Language:** Java 17
- **Browser Automation:** Selenium WebDriver (`4.33.0`)
- **Test Framework:** TestNG (`7.11.0`)
- **Build Tool:** Gradle (with Gradle Wrapper)
- **Reporting:** Allure (`2.27.0` / `allure-testng 2.29.1`)
- **Logging:** SLF4J (`2.0.17`) + Log4j2 (`2.24.3`)
- **Containerization & CI:** Docker, GitHub Actions

## Architecture / Project Structure

```text
Freshy/
├── .github/workflows/
│   └── main-cy.yml               # CI workflow configuration
├── src/
│   ├── main/java/                # Page Objects (BasePage, LoginPage, LoggedInPage, ExceptionsPage)
│   └── test/
│       ├── java/                 # Tests & helpers (BaseTest, ConfigReader, TestListener, LoginTest, ExceptionsTest)
│       └── resources/            # test.properties, log4j2.xml
├── Dockerfile                    # Containerized OpenJDK 17 + Google Chrome test runner
├── build.gradle                  # Gradle dependencies and Allure tasks
├── testng.xml                    # TestNG suite definition
└── gradlew / gradlew.bat         # Gradle Wrapper scripts
```

## Installation and Setup

### Prerequisites

- Java Development Kit (JDK) 17 or higher
- Google Chrome (latest stable version)
- Optional: Docker (for containerized test execution)

### Running Tests Locally

```bash
git clone https://github.com/IvanAlekseenko-sys/Freshy.git
cd Freshy

# Windows
gradlew.bat test

# Linux / macOS
chmod +x gradlew
./gradlew test
```

### Generating Allure Reports

```bash
# Windows
gradlew.bat allureServe

# Linux / macOS
./gradlew allureServe
```

### Running in Docker

```bash
docker build -t freshy-tests .
docker run --rm freshy-tests
```

## Configuration

Target environment parameters are stored in `src/test/resources/test.properties`:

```properties
baseUrl=https://practicetestautomation.com
```

Logging behavior can be adjusted in `src/test/resources/log4j2.xml`.

## Current Status

**Completed.** Built as a personal QA automation portfolio project to practice maintainable Selenium/TestNG architecture, Allure reporting, and Dockerized test runs.
