# camel plugin add

Add a plugin, such as kubernetes or tui, which adds its own commands to this CLI

## Usage

```bash
camel plugin add [options]
```

## Options

   
| Option | Description | Default | Type |
| --- | --- | --- | --- |
| `--artifactId` | Maven artifactId |  | String |
| `--command` | The command that the plugin uses |  | String |
| `--description` | A short description of the plugin |  | String |
| `--first-version` | First version of this plugin |  | String |
| `--gav` | Maven group and artifact coordinates. |  | String |
| `--groupId` | Maven groupId | org.apache.camel | String |
| `--plugin-config` | Path to a custom plugin configuration file or directory. Only applies to the plugin subcommands; for plugin commands themselves (e.g. 'camel kubernetes'), set CAMEL\_CLI\_PLUGIN\_CONFIG instead. |  | String |
| `--repo,--repos` | Additional maven repositories to use for downloading the plugin (Use commas to separate multiple repositories) |  | String |
| `--version` | Maven artifact version |  | String |
| `-h,--help` | Display this help and exit |  | boolean |