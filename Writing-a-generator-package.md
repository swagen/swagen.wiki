A Swagen generator is a Node.js module that is packaged with a specific naming convention and exports a predefined contract that is expected by the Swagen CLI tool.

## Package naming
Generator package names should be prefixed with `swagen-` to be considered a valid Swagen generator.

The package names should not end with `-language` as these are reserved for language helper packages like `swagen-typescript-language`.

## Package contract
A generator package must export a structure with the following properties:

### `supportedModes`
TBD

### `generate`
TBD

### `validateProfile`
TBD

### `getDefaultOptions`
TBD
