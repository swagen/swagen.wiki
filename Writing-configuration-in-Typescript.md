Swagen ships with a Typescript definition file. You can use it to write a configuration file in Typescript.

If the generator package also ships with a Typescript definition file, you can also configure generator-specific options in a strongly-typed fashion.

```ts
import { Configuration, GeneratorProfile } from 'swagen';
import { AngularTypescriptOptions } from 'swagen-angular';

const swagenConfig: Configuration = require('./swagen.config.json');

const myApi = swagenConfig['my-api'] as GeneratorProfile<AngularTypescriptOptions>;

// Set general profile options
myApi.debug.definition = './my-api.definition.json';
myApi.filters = {
    service: (name, details) => !name.match(/^api(\w+)$/i)
};

// Set generator-specific options
myApi.options.generation.generateInterfaces = true;

export = swagenConfig;
```
