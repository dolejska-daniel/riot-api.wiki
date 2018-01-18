This feature can prevent unnecessary calls to API within short timespan
by temporarily saving fetched data from API and using them as the result data.
In order to enable this feature, you have to set `RiotAPI::SET_CACHE_CALLS` to `true`.
You should also provide `RiotAPI::SET_CACHE_CALLS_LENGTH` option or else default
time interval of `60 seconds` will be used.

| Settings key | Data type | Info / Possible values |
| -------- | --------- | --------------- |
| `RiotAPI::SET_CACHE_CALLS` | `bool` | `true`, `false` |
| `RiotAPI::SET_CACHE_CALLS_LENGTH` | `int`&#124;`array` | _see example below_ |

`RiotAPI::SET_CACHE_CALLS_LENGTH` can either be `int` only - in that case, this time interval
will be set onto every `resource-endpoint` or it can be an `array` specifying the time interval
separately for each `resource` - **only specified resources will be cached in this case**, others will remain uncached.

| Variable | Data type |Info / Possible values |
| -------- | --------- | --------------- |
| `$RESOURCEx` | `string` | `RiotAPI::RESOURCE_CHAMPION`, `RiotAPI::RESOURCE_CHAMPIONMASTERY`, `RiotAPI::RESOURCE_LEAGUE`, `RiotAPI::RESOURCE_STATICDATA`, `RiotAPI::RESOURCE_STATUS`, `RiotAPI::RESOURCE_MASTERIES`, `RiotAPI::RESOURCE_MATCH`, `RiotAPI::RESOURCE_RUNES`, `RiotAPI::RESOURCE_SPECTATOR`, `RiotAPI::RESOURCE_SUMMONER`, `RiotAPI::RESOURCE_TOURNAMENT`, `RiotAPI::RESOURCE_TOURNAMENT_STUB` |
| `$TIME_LIMITx` | `int` | _time limit in seconds_ |

```php
$callsLength = [
	$RESOURCE1 => $TIME_LIMIT1,
	$RESOURCE2 => $TIME_LIMIT2,
	$RESOURCE3 => $TIME_LIMIT3,
];
```

## Library initialization

Caching calls on all `resources` for `$TIME_LIMIT0` seconds:

```php
use RiotAPI\RiotAPI;

$api = new RiotAPI([
	// ...
	RiotAPI::SET_CACHE_CALLS        => true,
	RiotAPI::SET_CACHE_CALLS_LENGTH => $TIME_LIMIT0,
	// ...
]);
```

Caching calls __only__ on `RiotAPI::RESOURCE_STATICDATA` `resource` for `$TIME_LIMIT1`
and `RiotAPI::RESOURCE_SUMMONER` `resource` for `$TIME_LIMIT2` seconds (calls on different
`resources` will not be cached at all):

```php
use RiotAPI\RiotAPI;

$api = new RiotAPI([
	// ...
	RiotAPI::SET_CACHE_CALLS         => true,
	RiotAPI::SET_CACHE_CALLS_LENGTH  => [
		RiotAPI::RESOURCE_STATICDATA => $TIME_LIMIT1,
		RiotAPI::RESOURCE_SUMMONER   => $TIME_LIMIT2,
	],
	// ...
]);
```

### Default values

If `RiotAPI::SET_CACHE_CALLS_LENGTH` will be left unset, library will use these default values:

| Resource | Cached time |
| -------- | ----------- |
| `RiotAPI::RESOURCE_CHAMPION` | 10 minutes |
| `RiotAPI::RESOURCE_CHAMPIONMASTERY` | 1 hour |
| `RiotAPI::RESOURCE_LEAGUE` | 10 minutes |
| `RiotAPI::RESOURCE_STATICDATA` | 24 hours |
| `RiotAPI::RESOURCE_STATUS` | 1 minute |
| `RiotAPI::RESOURCE_MATCH` | _uncached_ |
| `RiotAPI::RESOURCE_SPECTATOR` | _uncached_ |
| `RiotAPI::RESOURCE_SUMMONER` | 1 hour |
| `RiotAPI::RESOURCE_TOURNAMENT` | _uncached_ |
| `RiotAPI::RESOURCE_TOURNAMENT_STUB` | _uncached_ |