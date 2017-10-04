Swagen ships with a Typescript definition file. You can use it to write a configuration file in Typescript.

```ts
import { Configuration, Profile } from 'swagen';

const swagenConfig: Configuration = require('./swagen.config.json');

const myApi: Profile = swagenConfig['my-api'];
myApi.filters = {
    service: (name, details) => !name.match(/^api(\w+)$/i)
};

export = swagenConfig;
```
