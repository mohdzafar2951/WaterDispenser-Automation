# Water Dispenser QA Automation – Supporting Materials

This repository contains supporting artifacts for a QA take-home assignment covering a connected water dispenser controlled through an Android application and a physical control panel.

## Contents

- `framework-structure/automation-framework-structure.md` – proposed Java/Appium framework structure and design notes.
- `sample-code/BaseTest.java` – illustrative Appium Android driver setup and teardown.
- `testdata/dispenser-test-data.json` – sample test data for dispensing accuracy and device recovery.
- `pom.xml` – Maven project configuration placeholder.

## Important notes

- These files are supporting design examples, not a complete, executable automation project.
- Appium can automate the mobile application, but it cannot independently prove the physical volume of water dispensed.
- Verify physical output with a calibrated measuring container or digital scale, and compare it with the requested quantity and the product-approved tolerance.
- Power interruption and other hardware-level tests require a physical dispenser and an approved, safe test setup.
- Update dependency versions and add the required page objects, test classes, configuration, and reporting integrations before using this as a runnable framework.
