## Overview

This page provides a detailed explanation of the difference and usage of the Cypress commands and scenarios in the Cypress-Boilerplate project.

* Cypress commands you can find using path: `cypress/support/cy-commands/..`
* Scenarios you can find using path: `cypress/support/scenarios/..`
<img width="319" alt="image" src="https://github.com/spryker-projects/cypress-boilerplate/assets/97114769/20319d41-9b6f-4daf-ace2-f4161b3c377d">

## What is Scenarios?
Scenarios in Cypress refer to the structured and organized representation of end-to-end test cases. These scenarios typically simulate real user interactions and workflows. By using Scenarios, you can create comprehensive and maintainable test suites that reflect real-world usage of the application.

### Key Features of Scenarios

* #### User-Centric Testing:
Scenarios in Cypress focus on how end users interact with the application.
_Example:_ Testing a user logging in, navigating to the catalog, and checkout.

* #### Modular Structure:
Tests are organized into modules or files, each representing specific user stories or functionalities.
_Example:_ Separate files for login, registration, profile management, and other features.

* #### Reusable Components:
Use of reusable commands and functions to streamline the testing process.
_Example:_ Creating custom methods for common actions like logging in or adding items to a cart.

## Usage difference
You can find examples of how to use them in Cypress-Boilerplate project:
* **Cypress commands** in `cypress/e2e/backoffice/backoffice-process-order.cy.ts` test
```
cy.placeOrderViaGlue(
      customerCredentials.email,
      customerCredentials.password,
      productData.availableOffer.concreteSku,
      checkoutData.glueShipment.id,
      checkoutData.gluePayment.providerName,
      checkoutData.gluePayment.methodName,
      productData.availableOffer.offer,
      productData.availableOffer.merchantReference
    ).then((response: string) => {
      orderReference = response
    })
```

* **Scenarios** in `cypress/e2e/backoffice/backoffice-order-handling.cy.ts` test
```
// placing an order for processing
    checkoutScenario
      .checkout(
        customerCredentials.email,
        customerCredentials.password,
        productData.availableOffer.concreteSku,
        checkoutData.glueShipment.id,
        checkoutData.gluePayment.providerName,
        checkoutData.gluePayment.methodName,
        productData.availableOffer.offer,
        productData.availableOffer.merchantReference
      )
      .then((response: string) => {
        orderReference = response
      })
```

Although Cypress commands and Scenarios can be used in the same way, let's look at their main differences and purposes in a testing suite:

* #### Purpose:
  * Cypress Commands: Focus on creating reusable and encapsulated actions (e.g., logging in, adding items to cart).
  * Scenarios: Focus on structuring and organizing tests into meaningful, high-level user stories or functionalities.

* #### Reusability vs. Organization:
  * Cypress Commands: Enhance reusability of common actions across multiple tests.
  * Scenarios: Enhance organization and maintainability of the test suite by grouping related tests together.

* #### Implementation:
  * Cypress Commands: Defined once and used wherever needed, abstracting complex actions into simple commands.
  * Scenarios: Organized into separate files, each representing a specific user story or feature.

* #### Readability:
  * Cypress Commands: Improve readability by abstracting repetitive actions.
  * Scenarios: Improve readability by logically grouping tests, making the test suite easier to navigate.

By using Cypress Scenarios as separate files, we achieve a well-structured, maintainable, and scalable test suite. Cypress Commands and Scenarios together provide a powerful approach to efficient and effective testing.


## Pros and Cons of Cypress Commands vs Scenarios
| Header 1 | Header 2 | Header 3 | Header 4 |
|----------|----------|----------|----------|
| Cell 1.1 | Cell 1.2 | Cell 1.3 | Cell 1.4 |
| Cell 2.1 | Cell 2.2 | Cell 2.3 | Cell 2.4 |
| Cell 3.1 | Cell 3.2 | Cell 3.3 | Cell 3.4 |
| Cell 4.1 | Cell 4.2 | Cell 4.3 | Cell 4.4 |> > 

## Conclusion


## Useful data:
https://docs.cypress.io/api/cypress-api/custom-commands