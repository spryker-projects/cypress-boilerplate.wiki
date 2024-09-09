## Debugging Cypress Tests

There are many ways to debug and investigate the test outputs using Cypress.

### cy.pause() command

`cy.pause()` command should be used when running tests in UI mode. This command can be inserted into the test at any point and when cypress hits this command, it will pause the current test execution. When the execution is paused, you can use the `Resume` or `Next` buttons at the top of the run log window. `Resume` will resume the run until it hits another `cy.pause()` command. `Next` will execute the command that follows the pause command and pause for further inspection, you can continue to step through the command one by one by clicking `Next` repeatedly.

#### Usage:

```typescript
    // to just set a breakpoint
    cy.pause()
```
or

```typescript
    // to pause after the get command yields an object
    cy.get('nav').pause()
```

### cy.debug() command

`cy.debug()` command will output the value returned by the previous command into the Developer Tools Console logs and pause the execution of the test. The execution will pause only if Developer Tools are open in Cypress Runner UI. It allows you to step through the Cypress cunner code on a lower level than the `cy.pause()` command.

#### Usage: 

```typescript
    // to just set a breakpoint
    cy.debug()
```
or

```typescript
    // to set a breakpoint after the get command is executed and to see the returned object in console logs
    cy.get('nav').debug()
```

### cy.log() command

`cy.log()` command allows you to output anything into the test run logs (visible on the left side of the screen when a test is run in UI, or in the console output when a test is run in headless mode). The execution of this command is asynchronous, so the output place in logs may differ slightly. You can use it to output variable values, yielded elements and anything else.

#### Usage:

```typescript
    // to output a string into logs
    cy.log('Checkout start')
    
    // to output a string with embedded variable value
    cy.log(`Item with ID: ${itemId} deleted.`)

    // to output env variable
    cy.log('Env used: ' + (Cypress.env('environment')))

    // and other types of commands
    cy.log('Found element: ' + $element.text())
```
## Cypress time machine

When a test is executed, Cypress Runner UI allows you to go back and forth through the test to see what happened, what was clicked, which value was entered, etc. To do that you can click on any command executed in the test run log on the left side of the screen. Doing so will open a screenshot of the state the system was in when the command was executed on the right.

E.g. if the logs show the following tete on the left:

```typescript
   findinput[id=loginForm_password]
   - clear
   - type change123
```
Clicking on `findinput[id=loginForm_password]` will open the screenshot of the system state when this command was called and will highlight the field Cypress identified by the given id. clicking on `- clear` will show the same identified field and will indicate that an action was executed agains this field with a red dot displayed. clicking on `type change123` will still highlight the same field and will allow you to choose from **before** and **after** options, the **before** option shows the state of the field before the test started to type in the field, the **after** option will show the state of the filled field. This way you can investigate if something went wrong with the process in detail.

## Checking command yields and API requests/responses

Using the test execution logs in UI execution mode it is possible to check whcih command returned what even without the need to pause at breakpoints. After the text execution finished, you can open Developer Tools -> Console and click on any event in the execution log on the left side of the screen. 

### If the command is a `get` or `find` the Console will show:
* **Selector** - the selector that was used for this command
* **Applied to** - the HTML element to which the selector was applied (e.g. a table)
* **Yielded** - the HTML element that was found by Cypress using that selector (e.g. a table cell)

### If the command is an action:
* **Command** - what command was executed (e.g. type, clear or submit)
* **Applied to** - which HTML element was affected
* **Keyboard/Mouse events** - if the command was to type or click

### If the command is an API request:
* **Yielded** - all the information about the request and response

It provides request and response headers, URL, body, parameter values and anything else you may need to know about the request, for example:

```typescript
Yielded:  
  {body: {…}, headers: {…}, status: 201, statusText: 'Created', isOkStatusCode: true, …}
  allRequestResponses: [{…}]
  body: {data: {…}}
  duration: 985
  headers: {date: 'Mon, 09 Sep 2024 09:01:44 GMT', content-type: 'application/vnd.api+json', transfer-encoding: 'chunked', connection: 'keep-alive', server: 'nginx', …}
  isOkStatusCode: true
  requestBody: "{\"data\":{\"type\":\"guest-cart-items\",\"attributes\":{\"sku\":\"012_25904598\",\"quantity\":\"1\"}}}"
  requestHeaders: {Connection: 'keep-alive', X-Anonymous-Customer-Unique-Id: 0.6828321926598329, user-agent: 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Ap…, like Gecko) Chrome/118.0.5993.159 Safari/537.36', accept: '*/*', accept-encoding: 'gzip, deflate', …}
  size: 0
  status: 201
  statusText: "Created"
```
