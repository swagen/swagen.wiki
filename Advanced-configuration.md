Some aspects of Swagen's configuration can only be set through code, or allow code to provide more complex configurations. By code, we mean using JavaScript functions in the configuration.

To do this, you will need to create a `swagen.config.js` file in the same directory as the `swagen.config.json` file. Swagen will prioritize the `swagen.config.js` file over the `swagen.config.json` file.

## General concept
The general structure of the `swagen.config.js` file is shown below:
```javascript
// Load the existing configuration from swagen.config.json
const swagenConfig = require('./swagen.config.js');

// Load a specific profile from the configuration file
const myApi = swagenConfig['my-api'];

// Update the profile with your custom configuration

// Finally, export the configuration object
module.exports = swagenConfig;
```
Optionally, you can skip the `swagen.config.json` file altogether and just use a `swagen.config.js` file.

## Configuration areas that allow code

### Filters (only code)
Filters allow you to select the Swagger services and definitions to include in the generated output. This can only be done through code.
```javascript
// Excludes all services that are prefixed with the word 'Secure_'
myApi.filters.service = (serviceName, details) => !serviceName.match(/^Secure_/i);
```

### Transforms (code or JSON)
Transforms allow you to change the naming of various areas in the Swagger, including services, operations, models, properties and parameters.
