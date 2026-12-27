# camel test init

Creates a new Citrus test

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test init [options]
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--directory` | Directory where the files will be created | . | String |
| `--example` | Writes a Citrus test that works, with the route it tests, as the test file: http-server, log, kafka or sql (camel test doc examples describes them). Files that exist are kept unless --force is given |  | String |
| `--force` | Overwrite existing files | false | boolean |
| `-h,--help` | Display this help and exit |  | boolean |