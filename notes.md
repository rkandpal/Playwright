# Install latest version of playright

npm init playwright@latest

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

# more commands

npx playwright test
npx playwright show-report

# package.json commands

"scripts": {
"test:e2e": "npx playwright test tests/",
"test:e2e:all": "npx playwright test tests --project=all-browsers-and-tests",
"test:e2e:ci": "CI=1 npx playwright test --project=ci --shard=$CI_NODE_INDEX/$CI_NODE_TOTAL",
"test:e2e:dev": "npx playwright test tests-examples/ --project=chromium --headed --retries=0 --reporter=line",
"test:e2e:smoke": "npx playwright test tests-examples/ --grep @smoke --project=chromium",
"test:e2e:non-smoke": "npx playwright test tests-examples/ --grep-invert @smoke --project=firefox",
"test:visual:acme": "npx playwright test example-applitools.spec.ts --project=chromium",
"test:visual:playwright": "npx playwright test example3.spec.ts --project=all-browsers-and-tests"
}

npm run test test:e2e

# playwright.config.ts

/_ Configure projects for major browsers _/
projects: [

    {
      name: 'all-browsers-and-tests',
      use: {
        baseURL: 'https://playwright.dev/',
         ...devices['Desktop Chrome']
      },
    },

    {
      name: 'all-browsers-and-tests',
      use: {
        baseURL: 'https://playwright.dev/',
         ...devices['Desktop Safari']
      },
    },

    {
      name: 'all-browsers-and-tests',
      use: {
        baseURL: 'https://playwright.dev/',
         ...devices['Desktop Firefox']
      },
    },
