A Swagen generator is a Node.js module that is packaged with a specific naming convention and exports a predefined contract that is expected by the Swagen CLI tool.

## Package naming
Generator package names should be prefixed with `swagen-` to be considered a valid Swagen generator.

The package names should not end with `-language` as these are reserved for language helper packages like `swagen-typescript-language`.

## Package contract
A generator package must export a structure defining the generator. Generator packages can specify multiple generators, in which case, the package must export an array of the structures.

Mandatory properties are shown in bold.

|Property|Type|Description|
|--------|----|-----------|
|**`name`**|`string`|Name of the generator. The name needs to be unique within the package (in case the package exports multiple generators), but does not need to be unique globally.|
|**`description`**|`string`|Description of the generator.|
|**`language`**|`string`|The language of the output from the generator. Examples: `csharp`, `java`, `python`, `html`, etc.|
|**`extension`**|`string`|Default file extension for the output created by the generator.|
|`prompts`|`Array`|List of generator-specific questions to ask the user before generating the configuration. These questions can be used to customize the behavior of the generator. Swagen uses [inquirer.js](https://github.com/SBoudrias/Inquirer.js) for handling questions. See their docs for details on how to structure the questions.|
|`defaultTransforms`|`Object`|Default transformations to be set in configuration for the generator. These defaults will typically be based on the language the generator uses.|