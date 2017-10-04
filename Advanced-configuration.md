Some aspects of Swagen's configuration can only be set through code. To do this, you will need to create a `swagen.config.js` file in the same directory as the `swagen.config.json` file. Swagen will prioritize the `swagen.config.js` file over the `swagen.config.json` file.

## General concept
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
