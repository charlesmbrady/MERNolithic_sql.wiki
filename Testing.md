
You can easily run tests against your different environments with these commands. After the tests complete, your browser will automatically open with the test results report. If you ran in the local environment, it will also open a fullstack coverage report of your entire project.

**Local** _\*First make sure you run `yarn build`_

> `yarn test:local:test-and-report`

**Staging** _\*First to add stage database credentials to .env file or ~/backend/config/config.js_

> `yarn test:staging:test-and-report`

**Production** _\*First to add stage database credentials to .env file or ~/backend/config/config.js_

> `yarn test:production:test-and-report`

### Results

- Run tests and generate a test report using mochawesome. From the root, use command `test:create-reports` which will run all `cypress/integration/*-spec.js` files. Then you can open the `cypress/reports/integration/public/report.html` file to view the test report in the browser

### Code Coverage

- run tests using cypress.io. From the root, use command `yarn dev:coverage` which will open the test runner. Then select "run all specs" to run all the tests. Then you can open the `coverage/lcov-report/index.html` file to view the fullstack code coverage report in the browser
- `npx nyc report --reporter=text-summary` will print out a coverage summary in the console
