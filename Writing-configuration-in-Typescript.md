Swagen ships with a Typescript definition file. You can use it to write a configuration file in Typescript.

```ts
import { Configuration, GeneratorProfile } from 'swagen';
import { AngularTypescriptOptions } from 'swagen-angular';

const swagenConfig: Configuration = require('./swagen.config.json');

const myApi = swagenConfig['my-api'] as GeneratorProfile<AngularTypescriptOptions>;
myApi.debug.definition = './my-api.definition.json';
myApi.filters = {
    service: (name, details) => !name.match(/^api(\w+)$/i)
};
myApi.options.generation.generateInterfaces = true;

export = swagenConfig;
```
