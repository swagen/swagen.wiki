If you prefer not have any global dependencies, you can install Swagen locally into your project.

```sh
# Install Swagen CLI
npm install --save-dev swagen

# Install the required generator
npm install --save-dev swagen-angular
```

To run CLI commands, you will need to use the path to the Swagen executable under your `node_modules` folder.
```sh
# Create a configuration file
node_modules/.bin/swagen init

# Generate code
node_modules/.bin/swagen
```

For commonly used commands, add a `script` entry in your `package.json` file.

For example, this code adds a `script` entry to generate the code
```json
"scripts": {
  ...
  "swagger": "swagen"
}
```

Execute Swagen by running the following command. Ensure you have a configuration file in the same directory.
```sh
npm run swagger
```
