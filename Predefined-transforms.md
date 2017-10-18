The following transforms are built into Swagen.

Some built-in transforms can accept one or more arguments. Arguments are specified after the transform name, and are separated by colons (`:`).
```
"<transform name>:<arg1>:<arg2>:...:<argn>"
```

| Name | Arguments | Description |
|------|-----------|-------------|
|`camel-case`|_None_|Converts the name to camel-case.<br>For example, `my-variable-name` becomes `myVariableName`.|
|`pascal-case`|_None_|Converts the name to pascal-case or upper camel-case.<br>For example, `my-variable-name` becomes `MyVariableName`.|
|`snake-case`|_None_|Converts the name to snake-case, which uses underscores for separation.<br>For example, `my-variable-name` becomes `my_variable_name`.|
|`kebab-case`|_None_|Converts the name to kebab-case, which uses dashes for separation.<br>For example, `myVariableName` becomes `my-variable-name`.|
