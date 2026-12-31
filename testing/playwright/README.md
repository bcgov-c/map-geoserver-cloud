# Playwright testing for Geoserver Cloud

The following is an overview of the installation, configuration and usage of Geoserver Cloud's (GS Cloud) Playwright end-to-end testing infrastructure.

## Relevant links

* The Map team's [Geoserver Cloud](https://dpdd.atlassian.net/wiki/spaces/DevOps/pages/618758184/GeoServer+Cloud)
* [Geoserver](https://geoserver.org/)
* [Geoserver testing strategy](https://dpdd.atlassian.net/wiki/spaces/DevOps/pages/1189183502/GS+Cloud+testing+strategy)
* [Playwright](https://playwright.dev/)
* [End-to-end testing](https://en.wikipedia.org/wiki/System_testing)

## Setting up the test environment

The intention for GS Cloud testing infrastructure is to keep it as close to defaults as possible so that the available Playwright documentation is sufficient for getting started. 

### Geoserver Cloud

Clone the [GS Cloud project](https://github.com/bcgov/map-geoserver-cloud) to a local repo.

### Dependencies

Playwright requires an installation of the [Node.js toolchain](https://nodejs.org/en/download), including node, npm and npx. Install a suitable version on your machine. A package manager such as Homebrew (osx) can be used for this purpose. 

### Playwright

First, install Node Package Manager (NPM) dependencies, and then install Playwright:

```
cd testing/playwright
npm install         
npx playwright install  
```

For more details, see [Install Playwright](https://playwright.dev/docs/intro#installing-playwright).

## GS Cloud testing file structure

`testing`: Playwright (E2E) & Locust (load testing) parent directory

`testing/playwright`: E2E testing

`testing/playwright/fixtures`: URL requests to Geoserver used in test cases. Add a request to include it in testing.

`testing/playwright/tests`: Parent directory for Playwright specs.

### `tests` directory

`envs/`: Contains .spec.js files for base Geoserver tests.

`compare.spec.js`: Tests that compare the responses from paired requests: one from a reference, Windows VM-based GeoServer service, and another from a GeoServer Cloud service.

`gscloud.spec.js`: General tests of requests and responses. ⚠️ Tests that compare image reponses, such as WMS requests, compare response images with the last captured response, and these will fail when first run because there is no last capture. Captured images are stored in the `./testing/playwright/tests/snapshots` directory, which is ephemeral and is not included in this repository.

`failover.gscloud.spec.js`: Tests to ensure Gold and GoldDR are in sync.

`ratelimiting.gscloud.spec.js`: Tests to check configuration of rate limiting plugin for GS Cloud APS routes. Requires resetting environment rate limit to something that the test can hit.

## Configuration

GS Cloud testing uses a fairly standard Playwright configuration, found in the `./testing/playwright/playwright.config.js` file.

The following describes some key configuration considerations.

### Test targets

A Playwright design goal is to provide a comprehensive set of test targets (browsers, browser engines, screen types and devices). Test targets can be configured within the `projects` section of the `playwright.config.js` file. 

For example, this shows chromium devices on desktop Chrome are not a target, while Desktop Firefox is. All tests will be run for Firefox only. Remove the chromium comments to have Playwright run tests for both targets. 

```
// {
//   name: 'chromium',
//   use: { ...devices['Desktop Chrome'] },
// },

{
    name: 'firefox',
    use: { ...devices['Desktop Firefox'] },
},
```

### Screenshots and image comparison tests

Geoserver testing involves a significant amount of image comparison, for WMS map requests, for example. 

Playwright has built-in visual comparison features. Review the [guide](https://playwright.dev/docs/test-snapshots).

The location of base images for comparison can be relative to the grouping/test cases, and can be configured in playwright.config.js: 

```
// Path for snapshots
snapshotPathTemplate: '{testDir}/snapshots/{testFilePath}/{arg}{ext}',
```

This configuration will look for/place base images for comparison at `../playwright/tests/snapshots/{test file path/name}/{test name}`.

### Reporters

Playwright can be configured to generate reports in a variety of different ways, and to different output targets (console, browser etc.).

The default is to generate an HTML report that can be read in the browser - and only in the case that tests fail.

If tests succeed, the result is output to the console, with an associated command to open the HTML report if required. 

All of this behaviour can be configured, [described here](https://playwright.dev/docs/test-reporters).

## Running GS Cloud tests

GS Cloud testing is organized so that [standard Playwright commands](https://playwright.dev/docs/test-cli) can be used to run tests, or a subset of tests. There are many different options for running specific tests, groups of tests, all tests in a single file, or all tests in a directory.

### Run a specific test

`./testing/playwright/tests % npx playwright test <name_of_spec_file>`, for example:
`./testing/playwright/tests % npx playwright test compare.spec.js`

### Run a specific test in the Playwright UI

Add a `--ui` flag, for example:
`./testing/playwright/tests % npx playwright test compare.spec.js --ui`

### Run any/all tests in the Playwright UI

`./testing/playwright/tests % npx playwright test --ui`

## Data Directories
Playwright works with a few directories under `testing/playwright` to generate and read from files that are excluded from change tracking in .gitignore. You may want to delete and refresh the contents of these directories from time to time.

`node_modules` holds Node.js dependency libraries downloaded when running npm install.

`playwright_report` keeps report files generated when running tests.

`test-results` keeps test result files generated when running tests.

`tests/snapshots` keeps artifacts from tests that are used for comparison when running subsequent tests.