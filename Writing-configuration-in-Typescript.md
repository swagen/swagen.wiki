Swagen ships with a Typescript definition file. You can use it to write a configuration file in Typescript (`swagen.config.ts`).

```ts
import { Configuration, Profile } from 'swagen';

// Add a dev dependency to the @types/node to be able to use require
const swagenConfig: Configuration = require('./swagen.config.json');

// Load a specific profile from the configuration
const myApi: Profile = swagenConfig['my-api'];

// Set general profile options
myApi.debug.definition = './my-api.definition.json';
myApi.filters = {
    service: (name, details) => !name.match(/^api(\w+)$/i)
};

// Generator-specific options are not strongly-typed
myApi.options.generation.generateInterfaces = true;

export = swagenConfig;
```

If the generator package also ships with a Typescript definition file, you can also configure generator-specific options in a strongly-typed fashion.

```ts
import { Configuration, GeneratorProfile } from 'swagen';
import { AngularTypescriptOptions } from 'swagen-angular';

// Add a dev dependency to the @types/node to be able to use require
const swagenConfig: Configuration = require('./swagen.config.json');

// Load a specific profile from the configuration
// Profile needs to be typecast to the specific generator's type
const myApi = swagenConfig['my-api'] as GeneratorProfile<AngularTypescriptOptions>;

// Set general profile options
myApi.debug.definition = './my-api.definition.json';
myApi.filters = {
    service: (name, details) => !name.match(/^api(\w+)$/i)
};

// Generator-specific options are type-safe
myApi.options.generation.generateInterfaces = true;

export = swagenConfig;
```

Swagen cannot use the `swagen.config.ts` directly. You will need to use the Typescript compiler to compile the file to a `swagen.config.js` file.
