To get general help on Swagen:
```sh
swagen help
```

To get help on a specific command:
```sh
swagen help <command>
```

## Generate
```
swagen generate
```
Generates code based on the configuration specified in `swagen.config.json` or `swagen.config.js`. The configuration file should be in the current directory.

**Note**: All Swagen generators specified in the configuration file should be installed on the system.

This is the default command, so you can just run:
```
swagen
```

## Init
```
swagen init
```
Asks you a set of questions and generates a `swagen.config.json` configuration file. The questions include:
* General questions related to the generator, Swagger source, output file and transforms.
* Questions specific to the selected generator. These will vary depending on the generator selected. Read the generator's documentation for more details.

In case a `swagen.config.json` file already exists in the directory, this command will add a new profile to the file based on the answers provided.

## Modes
```
swagen modes <generator>

    <generator>   Name of the Swagen generator package
```
Lists the available generation modes in the specified generator package.

**Note**: The generator package must be installed on the system.

## Definition
```
swagen definition [--file <swagger file>] [--url <swagger url>] <definition file>

    --file   File that contains the Swagger JSON
    --url    URL that contains the Swagger JSON

    <definition file>    File to write the generated definition to.
```
Generates the definition model from the Swagen parser and writes it to the specified file.

## List
```
swagen list
```
Lists all profiles in the Swagen configuration file.

**Note**: The `swagen.config.json` file should be in the current directory.

## Version
```
swagen version
```
Displays the version of the Swagen CLI.
