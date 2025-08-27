## MUST
* MUST use one of these attributes for element selection when available: 
   * `id`
   * `name`
   * `data-qa`
* All locators that belong to one application page and methods that use them MUST be created inside the relevant page object
* Each application page MUST exist as a separate page object in `cypress/support/page-objects`
* Test data MUST be specified in `cypress/fixtures`
* Test assertions MUST be kept short, and concise, and verifying a single specific business case.

## MUST NOT
- Test data MUST NOT be hardcoded inside the test
- Element locators MUST NOT rely on the element position inside the DOM
- Complex actions that use more than one application page MUST NOT be places inside a page object file
- Hardcoded wait times MUST NOT be used in tests to improve reliability and reduce flakiness.

## SHOULD
- Tests SHOULD be organised into logical suites based on feature areas or user workflows.
- Test data SHOULD be reset or cleaned up before each test suite to maintain test independence.
- Complex reusable actions that use more than one application page SHOULD be created as Scenarios in `cypress/support/scenarios`




