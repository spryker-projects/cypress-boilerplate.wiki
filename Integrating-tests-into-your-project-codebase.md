## How to integrate Cypress boilerplate tests into your project

To be able to easily maintain and enhance tests as your project develops it is best to store them inside your Spryker shop project codebase. Let's assume you already cloned a Spryker demoshop repository and Cypress Boilerplate repository as described on [Getting Started page](https://github.com/spryker-projects/cypress-boilerplate/wiki/Getting-Started) and now you have two directories: one with the Cypress tests and another with the demoshop of your choice.

## Integrating tests into the project

1. Copy the complete `cypress-boilerplace` directory 
2. Paste it inside `tests` folder inside your demoshop directory. E.g. you should now have the following directory, if you use B2B Marketplace demoshop: `spryker-b2b-marketplace/tests/cypress-boilerplate`.
3. Inside `spryker-b2b-marketplace/tests/cypress-boilerplate` directory remove `.github` folder.
4. In the `package.json` in the root directory (`spryker-b2b-marketplace/package.json`) add another workspace that leads to the boilerplate workspace - `tests/cypress-boilerplate`. E.g.

```typescript
"workspaces": [
    "vendor/spryker/*",
    "vendor/spryker/*/assets/Zed",
    "tests/cypress-boilerplate"
],
```
4. Install the dependencies and setup the workspaces by running `yarn install` from the root project directory.

## Running integrated tests and using Yarn

When using Cypress boilerplate as a part of your project codebase, you should be using `yarn` instead of `npm`/`npx`. They are interchangeable and Yarn does not need to be installed additionally.

**NOTE:** Use `yarn` command instead of `npx` command for the commands described in this Wiki, if you integrated Cypress boilerplate into your project codebase. You can continue to use `npx` is you are using a standalone Cypress boilerplate repo.

Tests and other commands can be run from the root project folder as well as directly from the boilerplate folder.

### To run commands from the boilerplate folder

You should go to `spryker-b2b-marketplace/tests/cypress-boilerplate` directory. Then the command should consist of two parts:

1. Start with `yarn` command 
2. Followed by the scripts from `package.json` or direct commands. 

For example `yarn cy:open`, `yarn lint:check` or you can run commands directly, e.g. `yarn cypress open`.

### To run commands from the root project directory

When in the root directory, the command should consist of these three parts:

1. Start with `yarn` command 
2. Followed by `workspace cypress-boilerplate` - here 'cypress-boilerplate' is the name of the Cypress boilerplate workspace
3. Followed by the scripts from `package.json` or direct commands. 

For example `yarn workspace cypress-boilerplate cy:open`, `yarn workspace cypress-boilerplate lint:check` or you can run commands directly, e.g. `yarn workspace cypress-boilerplate cypress open`.