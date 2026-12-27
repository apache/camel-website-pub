# camel test validate

Check Citrus tests against the test schema and catalog of Citrus, before they run

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test validate [options]
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--json` | Output in JSON format: valid, file, errors, notes, fixes and message of each test, as the MCP tool camel\_validate\_source answers |  | boolean |
| `-h,--help` | Display this help and exit |  | boolean |