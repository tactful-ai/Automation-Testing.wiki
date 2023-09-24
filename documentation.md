* The structure of the tests:
> 1. we used Cypress to automate our tests.
> 2. we used OOP concepts to avoid repeated code.
***
* We used GitHub actions to implement ci/cd pipeline
> we have an action for 
> 1. Executing all tests in series (reports for all tests are displayed in one artifact)
> 2. Executing a specific test (report for the test is displayed in one artifact)
> 3. Parallel testing using Cypress cloud (report displayed within Cypress cloud) 
> 4. Parallel testing using GitHub action (reports are displayed for each test in its own artifact with the name of the test).
***
* We worked on the following pages:
> 1. Customer page and its sub pages
> 2. Tickets page and its sub pages
> 3. FAQ page and its sub pages
> 4. Channel monitoring page and its sub pages
> 5. Queuing page and its sub pages
> 6. Unified inbox page and its sub pages
> 7. Webchat creation page and its sub pages
> 8. Chatbot
***
* The test reports were generated using the Cypress plugin "Mochawesome".
