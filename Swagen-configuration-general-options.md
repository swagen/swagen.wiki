Every Swagen configuration profile has the following properties:

Mandatory properties are shown in **bold**.

| Property | Description |
|----------|-------------|
|**`generator`**| _`String`_ Name of the generator package. The `swagen-` prefix can be omitted.|
|`mode`|_`String`_ Name of the generator mode in the generator package.<br>Typically, this needs to be specified only if the generator has more than one mode.<br>If the property is omitted and the generator has multiple modes, then the first one returned by the generator is used.|
|**`url`**|_`String` (Mandatory if `file` is not specified)_ URL to retrieve the Swagger JSON from.|
|**`file`**|_`String`(Mandatory if `url` is not specified)_ Absolute or relative path to the file to load the Swagger JSON from.|
|**`output`**|_`String`_ Absolute or relative path to the file to save the generated code to.<br>The file does not need to exist.|
|`skip`|_`Boolean`_ If true, the profile is skipped during code generation. _Default: false_|
|[`filters`](#filters)|_`Object`_ Custom functions used to ignore services and models from generation.|
|**[`transforms`](#transforms)**|_`Object`_ Transforms names (service, operations, parameters, models and properties)|

## Filters
TBD

## Transforms
TBD