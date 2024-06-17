# Cypress Boilerplate Project Structure

```
cypress-boilerplate/
├── .envs
│   ├── .env.local
│   ├── .env.production
│   ├── .env.staging
│   └── .env.testing
├── .github
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows
│       ├── ci.yml
│       └── regression.yml
├── cypress
│   ├── e2e
│   │   ├── backoffice
│   │   │   └── process-order.cy.ts
│   │   ├── glue
│   │   │   ├── access-token.cy.ts
│   │   │   └── checkout.cy.ts
│   │   ├── merchant-portal
│   │   │   └── process-merchant-order.cy.ts
│   │   └── storefront
│   │       └── checkout.cy.ts
│   ├── fixtures
│   │   ├── checkout-data.json
│   │   ├── customer-credentials.json
│   │   ├── product-data.json
│   │   └── user-credentials.json
│   └── support
│       ├── api-helper
│       │   ├── api-helper.ts
│       │   └── general-responses
│       │       └── error.response.ts
│       ├── cy-commands
│       │   ├── backoffice
│       │   │   └── oms-transition-commands.ts
│       │   ├── glue
│       │   │   ├── addresses.ts
│       │   │   ├── carts.ts
│       │   │   └── checkout.ts
│       │   └── storefront
│       │       ├── cart-commands.ts
│       │       └── utility-commands.ts
│       ├── e2e.ts
│       ├── glue-endpoints
│       │   ├── authentication
│       │   │   ├── access-token.response.ts
│       │   │   └── access-token.ts
│       │   ├── cart
│       │   │   ├── carts.ts
│       │   │   └── items.ts
│       │   ├── checkout
│       │   │   └── checkout.ts
│       │   └── glue-request.ts
│       ├── index.d.ts
│       └── page-objects
│           ├── abstract-page.ts
│           ├── backoffice
│           │   ├── login
│           │   │   └── login-page.ts
│           │   └── order-management
│           │       ├── order-details-page.ts
│           │       └── order-list-page.ts
│           ├── merchant-portal
│           │   ├── login
│           │   │   └── login-page.ts
│           │   └── order-management
│           │       ├── order-details-page.ts
│           │       └── order-list-page.ts
│           └── storefront
│               ├── cart
│               │   ├── cart-flyout.ts
│               │   ├── cart-page.ts
│               │   └── create-cart-page.ts
│               ├── checkout
│               │   ├── checkout-address-page.ts
│               │   ├── checkout-payment-page.ts
│               │   ├── checkout-shipping-page.ts
│               │   ├── checkout-success-page.ts
│               │   └── checkout-summary-page.ts
│               ├── login
│               │   └── login-page.ts
│               ├── product
│               │   └── product-details-page.ts
│               └── search
│                   ├── search-page.ts
│                   ├── search-results-page.ts
│                   └── search-suggestions-flyout.ts
├── .env.dist
├── .eslintignore
├── .eslintrc
├── .gitignore
├── .prettierignore
├── .prettierrc.json
├── LICENSE
├── README.md
├── cypress.config.ts
├── package.json
└── tsconfig.json
```

## Directory and File Descriptions

### Root Directory
Contains the main configuration files and project information.
- **.env.dist**: Example environment variables file.
- **.eslintignore**: ESLint ignore file.
- **.eslintrc**: ESLint configuration file.
- **.gitignore**: Git ignore file.
- **.prettierignore**: Prettier ignore file.
- **.prettierrc.json**: Prettier configuration file.
- **LICENSE**: License information.
- **README.md**: Project overview and instructions.
- **cypress.config.ts**: Cypress configuration file.
- **package.json**: Project dependencies and scripts.
- **tsconfig.json**: TypeScript configuration file.

### .envs Directory
Contains environment variables for different environments.
- **.env.local**: Local environment variables.
- **.env.production**: Production environment variables.
- **.env.staging**: Staging environment variables.
- **.env.testing**: Testing environment variables.

### .github Directory
Contains GitHub-specific files and workflows.
- **PULL_REQUEST_TEMPLATE.md**: Pull request template.
- **workflows**: GitHub Actions workflows.
  - **ci.yml**: Continuous integration workflow. Checks Code Quality.
  - **regression.yml**: Regression testing workflow. Runs E2E tests vs Spryker B2B Demoshop

### cypress Directory
Contains Cypress-specific files and directories.
- **e2e**: End-to-end test files.
  - **backoffice**: Test files for back office processes.
    - **process-order.cy.ts**: Test for processing orders. Example of CLI commands.
  - **glue**: Test files for glue components.
    - **access-token.cy.ts**: Test for access tokens. Validates API response vs schema.
    - **checkout.cy.ts**: Test for checkout process.
  - **merchant-portal**: Test files for merchant portal.
    - **process-merchant-order.cy.ts**: Test for processing merchant orders in the Merchant Portal.
  - **storefront**: Test files for storefront.
    - **checkout.cy.ts**: Test for checkout process.

### fixtures Directory
Contains test data files.
- **checkout-data.json**: Test data for checkout.
- **customer-credentials.json**: Test data for customer credentials.
- **product-data.json**: Test data for products.
- **user-credentials.json**: Test data for back office user credentials.

### support Directory
Contains support files for Cypress tests.
- **api-helper**: Helper files for API interactions.
  - **api-helper.ts**: General API helper functions.
  - **general-responses**: Common API responses.
    - **error.response.ts**: Error response schema.
- **cy-commands**: Custom Cypress commands.
  - **backoffice**: Custom commands for back office.
    - **oms-transition-commands.ts**: OMS transition commands. Example of CLI commands.
  - **glue**: Custom commands for glue components.
    - **addresses.ts**: Address-related commands.
    - **carts.ts**: Cart-related commands.
    - **checkout.ts**: Checkout-related commands.
  - **storefront**: Custom commands for storefront.
    - **cart-commands.ts**: Cart-related commands.
    - **utility-commands.ts**: Utility commands.
- **e2e.ts**: End-to-end test setup.
- **glue-endpoints**: Endpoints for glue components.
  - **authentication**: Authentication-related endpoints.
    - **access-token.response.ts**: Access token response schema.
    - **access-token.ts**: Access token requests.
  - **cart**: Cart-related endpoints.
    - **carts.ts**: Cart requests.
    - **items.ts**: Cart items requests.
  - **checkout**: Checkout-related endpoints.
    - **checkout.ts**: Checkout requests.
  - **glue-request.ts**: General glue requests.
- **index.d.ts**: TypeScript declaration files.
- **page-objects**: Page object models for application sections.
  - **abstract-page.ts**: Abstract page object.
  - **backoffice**: Page objects for back office.
    - **login**: Page objects for login functionality.
      - **login-page.ts**: Login page object.
    - **order-management**: Page objects for order management.
      - **order-details-page.ts**: Order details page object.
      - **order-list-page.ts**: Order list page object.
  - **merchant-portal**: Page objects for merchant portal.
    - **login**: Page objects for login functionality.
      - **login-page.ts**: Login page object.
    - **order-management**: Page objects for order management.
      - **order-details-page.ts**: Order details page object.
      - **order-list-page.ts**: Order list page object.
  - **storefront**: Page objects for storefront.
    - **cart**: Page objects for cart functionality.
      - **cart-flyout.ts**: Cart flyout page object.
      - **cart-page.ts**: Cart page object.
      - **create-cart-page.ts**: Create cart page object.
    - **checkout**: Page objects for checkout functionality.
      - **checkout-address-page.ts**: Checkout address page object.
      - **checkout-payment-page.ts**: Checkout payment page object.
      - **checkout-shipping-page.ts**: Checkout shipping page object.
      - **checkout-success-page.ts**: Checkout success page object.
      - **checkout-summary-page.ts**: Checkout summary page object.
    - **login**: Page objects for login functionality.
      - **login-page.ts**: Login page object.
    - **product**: Page objects for product functionality.
      - **product-details-page.ts**: Product details page object.
    - **search**: Page objects for search functionality.
      - **search-page.ts**: Search page object.
      - **search-results-page.ts**: Search results page object.
      - **search-suggestions-flyout.ts**: Search suggestions flyout page object.
