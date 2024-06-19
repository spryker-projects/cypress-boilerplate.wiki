## Overview

This page provides a detailed explanation of the difference and usage of the Cypress commands and scenarios in the Cypress-Boilerplate project.

* Cypress commands you can find using path: `cypress/support/cy-commands/..`
* Scenarios you can find using path: `cypress/support/scenarios/..`

## Cypress commands
Using Cypress Commands in our tests brings numerous benefits that enhance the efficiency, readability, and maintainability of our testing framework. Here are some key reasons why we should incorporate Cypress Commands:

* #### Code Reusability:
  * Benefit: Custom commands allow us to re-use common sequences of actions across multiple tests.
  * Example: Instead of repeating login or checkout steps in every test, we can define a login command and use it wherever needed.

* #### Simplified Test Code:
  * Benefit: Custom commands encapsulate complex logic, making test code simpler and easier to read.
  * Example: A single line cy.login('testuser', 'password123'); is much cleaner than multiple lines of code for logging in.

* #### Consistency:
  * Benefit: Using commands ensures consistent implementation of common actions, reducing the risk of errors.
  * Example: All login actions are performed the same way, reducing the chance of missing a step or making mistakes.

* #### Maintainability:
  * Benefit: Updating a custom command in one place applies changes across all tests, making maintenance easier.
  * Example: If the login process changes, we only need to update the login command rather than modifying every test that includes the login steps.

* #### Enhanced Readability:
  * Benefit: Commands make tests more readable by abstracting complex interactions into meaningful, descriptive actions.
  * Example: Commands like cy.addItemToCart(itemName) and cy.checkout() clearly describe the intent of the test without delving into implementation details.

* #### Team Collaboration:
  * Benefit: Custom commands provide a standard way of performing actions, which helps team members write and understand tests more easily.
  * Example: New team members can quickly learn and use existing commands, ensuring consistency and faster onboarding.
By leveraging Cypress Commands, we streamline our testing process, making it more efficient and scalable. This practice ultimately leads to higher quality tests and a more robust application.

Cypress Commands allow you to create and re-use custom commands to simplify testing. You can find the example of how to use them in Cypress-Boilerplate project in the `cypress/e2e/glue/glue-checkout.cy.ts` test.

## Cypress scenarios
Cypress Scenarios allow you to create and re-use custom commands to simplify testing. You can find the example of how to use them in Cypress-Boilerplate project in the `cypress/e2e/backoffice/backoffice-order-handling.cy.ts` test.

While Cypress Commands and Cypress Scenarios serve different purposes, they complement each other in a testing suite:

* #### Purpose:
Focus on structuring and organizing tests into meaningful, high-level user stories or functionalities.
Cypress Commands: Focus on creating reusable and encapsulated actions (e.g., logging in, adding items to cart).

* #### Reusability vs. Organization:
Cypress Scenarios: Enhance organization and maintainability of the test suite by grouping related tests together.
Cypress Commands: Enhance reusability of common actions across multiple tests.

* #### Implementation:
Cypress Scenarios: Organized into separate files, each representing a specific user story or feature.
Cypress Commands: Defined once and used wherever needed, abstracting complex actions into simple commands.

* #### Readability:
Cypress Scenarios: Improve readability by logically grouping tests, making the test suite easier to navigate.
Cypress Commands: Improve readability by abstracting repetitive actions.

By using Cypress Scenarios as separate files, we achieve a well-structured, maintainable, and scalable test suite. Cypress Commands and Scenarios together provide a powerful approach to efficient and effective testing.

## Useful data:
https://docs.cypress.io/api/cypress-api/custom-commands