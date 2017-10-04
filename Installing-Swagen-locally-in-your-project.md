If you prefer not have any global dependencies, you can install Swagen locally into your project.

```sh
# Install Swagen CLI
npm install --save-dev swagen

# Install the required generator
npm install --save-dev swagen-angular
```

In your `package.json` file, add a script entry to run the `swagen` command.

Example:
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
