> Version v3.1.0

This feature allows you to easily use this library in CLI mode.
Below you can see general examples of library usage in console.

## Options

### Config file
**This option is always required.**

Option `--config PATH` (`-c PATH`) contains path to JSON configuration file.
Configuration file contains JSON object containing settings to be passed to library when initializing it - it looks almost the same, as if you were using it normally in PHP.

Please see [this wiki page](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-How-to-begin) for complete list of library's settings.

#### `config.json`
```json
{
	"SET_KEY"		: "YOUR_API_KEY",
	"SET_REGION"		: "eune",
	"SET_INTERIM"		: true,
	"SET_CACHE_RATELIMIT"	: true
}
```

### Output file
Option `--output PATH` (`-o PATH`) contains path to output file.
Request result will be saved into this file instead of being output to `stdout`.

### Extended format
Option `--extend` (`-x`) modifies format of the output - instead of only request result being returned additional information is also provided:
    - HTTP response headers (in `headers`)
    - Current API key limits (in `limits`)
    - Response data itself (in `response`)
New output format then looks like:

```json
{
    "headers": {},
    "limits": {},
    "result": {},
}
```

### Output formatting
Option `--pretty` forces JSON output to be formatted before saving/printing it.

## General usage
```console
root@localhost:~/riot-api/src/LeagueAPICLI# leagueapicli command [arguments] [options]
```

- `command` - name of the function you want to call (or `namespace:command` identifier).
- `arguments` - are space separated parameters for invoked method.
For more information regarding methods and their parameters see [[LeagueAPI.php|https://github.com/dolejska-daniel/riot-api/blob/master/src/LeagueAPI/LeagueAPI.php]] file.
- `options` - are options for the CLI itself.

## Usage examples

### Initial help

This command provides all the necessary information on CLI usage.

**Console**:
```console
root@localhost:~/riot-api/src/LeagueAPICLI# leagueapicli help
root@localhost:~/riot-api/src/LeagueAPICLI# leagueapicli help command
```

If `command` is specified then command-specific help is shown.

### Command list

List of all available commands and their namespaces can be printed out using:

**Console**:
```console
root@localhost:~/riot-api/src/LeagueAPICLI# leagueapicli list
root@localhost:~/riot-api/src/LeagueAPICLI# leagueapicli list namespace
```

If `namespace` is specified then only commands from the specified namespace are shown.
Available namespaces:

- `champion`
- `champion-mastery`
- `league`
- `league-exp`
- `match`
- `spectator`
- `static-data`
- `status`
- `summoner`
- `third-party-code`
- `tournament`

### Command usage

Library methods are invoked as follows (for full list of available methods see [Command list section](#command-list)):

**Console**:
```console
root@localhost:~/riot-api/src/LeagueAPICLI# leagueapicli summoner:get-by-name "I am TheKronnY" --config ~/path/to/cfg.json
root@localhost:~/riot-api/src/LeagueAPICLI# leagueapicli getSummonerByName "I am TheKronnY" --config ~/path/to/cfg.json
```

Result of successful request is valid JSON string (in specific cases it could be an integer, something else or nothing).
Unsuccessful request results in termination of the script by raising corresponding exception.

More usage examples for LeagueAPICLI can be found [here](https://github.com/dolejska-daniel/riot-api/blob/master/examples/LeagueAPICLI/README.md).