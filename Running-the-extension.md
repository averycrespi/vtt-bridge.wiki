This page describes how to run the VTT Bridge extension on your local machine.

Running the extension locally is useful for manual testing.

> Prerequisites: [Building the extension](Building-the-extension)

> Requirements: [Firefox](https://www.mozilla.org/en-CA/firefox/), [Chromium](https://www.chromium.org/)

```sh
# Build the extension package
yarn build

# Start Firefox with the extension loaded
# The `firefox` binary must be in your $PATH
# The Firefox profile will be saved in `.profiles/firefox`
yarn firefox:run

# Start Chromium with the extension loaded
# The `chromium-browser` binary must be in your $PATH
# The Chromium profile will be saved in `.profiles/chromium`
yarn chromium:run
```