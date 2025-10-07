https://learn.microsoft.com/en-us/training/modules/build-with-playwright/

Playwright is an open-source framework for reliable end-to-end testing for modern web apps.

Why use Playwright?
There are many reasons to choose Playwright as your test automation framework. Here are four key ones:

Unified API: Playwright works across all modern browser engines (Chromium, WebKit, Firefox) and supports device emulation for mobile coverage. It comprises both headed and headless browser options, allowing developers to prioritize between debugging convenience and CI/Cloud execution.

Resilient Testing: Playwright implements "auto-wait" (no artificial timeouts) and "auto-retry" (web assertions), eliminating key causes for flaky tests. Rich tooling options (tracing, time-travel) make it easy to debug and fix issues if failures occur.

Test Isolation: Every test runs in its own BrowserContext, independent of other tests running at the same time. Tests are run in parallel (for optimization) and one test failure doesn't affect others (for reliability).

Powerful Tooling: Playwright streamlines the developer experience from test authoring to execution, debugging, reporting, and profiling, with options to use a CLI or the Visual Studio Code extension.

https://learn.microsoft.com/en-us/training/modules/build-with-playwright/2-introduction-to-playwright

# mkdir playwright-demo

# cd playwright-demo

# node -v

v18.20.4

# npm -v

10.7.0

# npm init playwright@latest

When you run this command, you're asked a few questions to configure the Playwright project:

Select the language you want to use for your tests. We recommend TypeScript.
Select the name of the test directory. We recommend tests.
Add a GitHub Action for automating tests. We recommend Yes. [choose No]
Install Playwright browsers. We recommend selecting the default of True.

✔ Success! Created a Playwright Test project at /Users/rakeshkandpal/interview-project/playwright-demo

Inside that directory, you can run several commands:

npx playwright test
Runs the end-to-end tests.

npx playwright test --ui
Starts the interactive UI mode.

npx playwright test --project=chromium
Runs the tests only on Desktop Chrome.

npx playwright test example
Runs the tests in a specific file.

npx playwright test --debug
Runs the tests in debug mode.

npx playwright codegen
Auto generate tests with Codegen.

We suggest that you begin by typing:

    npx playwright test

And check out the following files:

- ./tests/example.spec.ts - Example end-to-end test
- ./tests-examples/demo-todo-app.spec.ts - Demo Todo App end-to-end tests
- ./playwright.config.ts - Playwright Test configuration
