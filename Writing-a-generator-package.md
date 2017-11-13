A Swagen generator is a Node.js module that is packaged with a specific naming convention and exports a predefined contract that is expected by the Swagen CLI tool.

## Package naming
Generator package names should be prefixed with `swagen-` to be considered a valid Swagen generator.

The package names should not end with `-language` as these are reserved for language helper packages like `swagen-typescript-language`.

## Package contract
A generator package must export a structure defining the generator. Generator packages can specify multiple generators, in which case, the package must export an array of the structures.

Mandatory properties are shown in bold.

|Property|Type|Description|
|--------|----|-----------|
|**`name`**|`String`|Name of the generator.<br>The name needs to be unique within the package (in case the package exports multiple generators), but does not need to be unique globally.|
|**`description`**|`String`|Description of the generator.|
|**`language`**|`String`|The language of the output from the generator.<br>Examples: `csharp`, `java`, `python`, `html`, etc.|
|**`extension`**|`String`|Default file extension for the output created by the generator.|
|`prompts`|`Array`|List of generator-specific questions to ask the user before generating the configuration. These questions are asked when you run the [[swagen init|Command-line-reference#init]] command and can be used to customize the behavior of the generator based on the answers provided.<br>Swagen uses [inquirer.js](https://github.com/SBoudrias/Inquirer.js) for handling questions. See their docs for details on how to structure the questions.|
|`defaultTransforms`|`Object`|Default transformations to be set in configuration for the generator. These defaults will typically be based on the language the generator uses.<br>More details below.|
|`buildProfile`|`Function`|Function to create a configuration object based on the answers provided to the generator-specific questions.<br>If a function is not provided, Swagen will generate a simple object, where the keys are the questions and values are the answers.<br>More details below.|
|`validateProfile`|`Function`|Function to validate the generator-specific configuration.<br>If a function is not provided, Swagen will assume that the configuration is valid.<br>More details below.|
|**`generate`**|`Function`|Function to generate the output based on the Swagger definition and configuration.<br>More details below.|

Sample code from existing generators:

[Angular 2+ generator for Typescript](https://github.com/swagen/swagen-angular/blob/master/lib/ng-typescript/index.js) - Written in JavaScript

[Empty ASP.NET Web API controllers (C#)](https://github.com/swagen/swagen-dotnet-webapi/blob/master/src/webapi-fx/index.ts) - Written in Typescript

### `generate` function
TBD

### `validateProfile` function
TBD

### `buildProfile` function
TBD

### `defaultTransforms` object
TBD
