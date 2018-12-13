> Version v3.0.0-rc.1

This feature allows you to easily use this library in CLI mode. Below you can see general example of using the library in PHP CLI mode.


## Usage
```bash
php7.0 LeagueAPICLI.php [method name] [method params] [cli opts]
```

`method name` argument is name of the function you want to call, `method params` are space separated parameters for called function. For more information regarding methods and its parameters see [[resources and endpoints|LeagueAPI:-Resources-and-endpoints]] page.

`cli opts` are options for the CLI itself, please see the table below:

| Option           | Parameters    | Description |
| ---------------- | ------------- | ----------- |
| `--config`, `-c` | `string path` | ___Required.___ This parameter specifies path to configuration file. Please see [config argument section](#config-argument) for more details. |
| `--output`, `-o` | `string path` | This parameter specifies path to output file. Please see [output argument section](#output-argument) for more details. |
| `--help`, `-h`   | -             | Using this parameter, usage help will be printed. |


### Config option
This options requires `path` to library configuration file. Configuration file is PHP array in JSON, containing settings to passed to library when initializing it - it looks almost the same, as if you were using it normally in PHP:

config.json:
```json
{
    "SET_KEY"    : "API_KEY",
    "SET_REGION" : "EUNE"
}
```


#### Usage
This example will call getChampions library function and it will output the result to `stdout`. In this case, `config.json` is located in the same directory as `LeagueAPICLI.php` - that won't usually be the case, so you will have to provide an absolute path to it.

```bash
php7.0 LeagueAPICLI.php getChampions --config config.json
```


### Output option
_More details TBA._
