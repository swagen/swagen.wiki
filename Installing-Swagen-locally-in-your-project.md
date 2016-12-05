# Installing Swagen locally in your project
If you prefer not have any global dependencies, you can install Swagen locally into your project.

```sh
# Install Swagen CLI
npm install --save-dev swagen

# Install the required generator
npm install --save-dev swagen-ng1-http
```

In your `package.json` file, add the following script:
```json
"scripts": {
  ...
  "swagger": "swagen"
}
```

Execute Swagen by running the following command:
```sh
npm run swagger
```
