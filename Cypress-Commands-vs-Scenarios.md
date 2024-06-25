## Overview

This page provides a detailed explanation of the difference and usage of the Cypress commands and scenarios in the Cypress-Boilerplate project.

* Cypress commands you can find using path: `cypress/support/cy-commands/..`
* Scenarios you can find using path: `cypress/support/scenarios/..`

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

* **Cypress scenarios** in `cypress/e2e/backoffice/backoffice-order-handling.cy.ts` test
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

Although Cypress commands and Cypress Scenarios can be used in the same way, let's look at their main differences and purposes in a testing suite:

* #### Purpose:
  * Cypress Commands: Focus on creating reusable and encapsulated actions (e.g., logging in, adding items to cart).
  * Cypress Scenarios: Focus on structuring and organizing tests into meaningful, high-level user stories or functionalities.

* #### Reusability vs. Organization:
  * Cypress Commands: Enhance reusability of common actions across multiple tests.
  * Cypress Scenarios: Enhance organization and maintainability of the test suite by grouping related tests together.

* #### Implementation:
  * Cypress Commands: Defined once and used wherever needed, abstracting complex actions into simple commands.
  * Cypress Scenarios: Organized into separate files, each representing a specific user story or feature.

* #### Readability:
  * Cypress Commands: Improve readability by abstracting repetitive actions.
  * Cypress Scenarios: Improve readability by logically grouping tests, making the test suite easier to navigate.

By using Cypress Scenarios as separate files, we achieve a well-structured, maintainable, and scalable test suite. Cypress Commands and Scenarios together provide a powerful approach to efficient and effective testing.

## Useful data:
https://docs.cypress.io/api/cypress-api/custom-commands