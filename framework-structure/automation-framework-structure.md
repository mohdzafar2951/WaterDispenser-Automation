# Water Dispenser – Proposed Automation Framework Structure

Design reference for the connected water dispenser QA assignment. This is not a complete executable automation project.

## Proposed Project Structure

```text
WaterDispenserAutomation/
├── src/main/java/
│   ├── base/                 Driver initialization and common test setup
│   ├── pages/                Page Object Model classes and app actions
│   ├── utilities/            Waits, configuration and logging helpers
│   └── hardware/             External measurement integration helpers
├── src/test/java/tests/      TestNG test classes
├── testdata/                 Test data and environment configuration
├── screenshots/              Failure screenshots
├── logs/                     Appium, Android and application logs
├── reports/                  Test execution reports
└── pom.xml                   Maven dependencies and build configuration
```

## Framework Components

- **Base class:** Initializes the Appium driver before a test and closes it after execution.
- **Page classes:** Keep screen locators and reusable mobile app actions separate from test logic.
- **Test classes:** Contain TestNG test methods, scenario steps and validations.
- **Utilities:** Provide explicit waits, configuration loading and reusable logging.
- **Hardware integration:** Provides an extension point for a calibrated digital scale or approved measurement equipment.
- **Test data:** Stores quantities, expected app states, device settings and approved measurement tolerance.
- **Evidence and reports:** Store screenshots, logs and execution summaries.

## Execution Boundary

Appium can automate mobile-app actions and verify app-visible states. It cannot independently prove the physical volume dispensed; use a calibrated measuring container or digital scale. Power interruption requires controlled hardware interaction unless an approved remote power switch is available.

## Suggested Technology Stack

Java, Appium, TestNG, Maven, Android UiAutomator2, ADB/Logcat, and Allure or Extent Reports.
