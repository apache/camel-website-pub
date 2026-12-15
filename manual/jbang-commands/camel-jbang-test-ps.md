# camel test ps

List running Citrus tests

> **Note**
> This command is provided by the `test` plugin. Run the command, and the Camel CLI adds the plugin if it does not have it yet; `camel plugin add test` adds it ahead of time.

## Usage

```bash
camel test ps [options]
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--pid` | List only pid in the output |  | boolean |
| `--sort` | Sort by pid, name or age | pid | String |
| `-h,--help` | Display this help and exit |  | boolean |