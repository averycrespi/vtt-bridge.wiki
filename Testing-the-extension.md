This page describes how to test the VTT Bridge extension on your local machine.

> Prerequisites: [Building the extension](Building-the-extension)

> Requirements: [Python](https://www.python.org/) 3.6 (or newer), [geckodriver](https://firefox-source-docs.mozilla.org/testing/geckodriver/), [chromedriver](https://chromedriver.chromium.org/)

```sh
# Build the extension package
yarn build

# Run unit tests
yarn parcel:test

# Run automation tests with Firefox
# The `geckodriver` binary must be in your $PATH
yarn firefox:test

# Run automation tests with Chromium
# The `chromedriver` binary must be in your $PATH
yarn chromium:test

# Run all unit and automation tests
yarn test
```

See [tests/README.md](https://github.com/averycrespi/vtt-bridge/blob/master/tests/README.md) for more information about automation tests.