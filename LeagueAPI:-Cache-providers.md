> Version v3.0.0-rc.1

Cache providers are responsible for keeping data of [[rate limiting|LeagueAPI:-Rate-limiting]] and [[call caching|LeagueAPI:-Call-caching]] within instances of the library.
This feature is automatically enabled, when any of previously mentioned features is used.

When using this feature, you can set `LeagueAPI::SET_CACHE_PROVIDER` to any class, thought it has to implement `Objects\ICacheProvider` interface.
By using `LeagueAPI::SET_CACHE_PROVIDER_PARAMS` option, you can pass any variables to the cache provider.

| Settings key | Data type | Info / Possible values |
| ------------ | --------- | ---------------------- |
| `LeagueAPI::SET_CACHE_PROVIDER` | `ICacheProvider` | `LeagueAPI::CACHE_PROVIDER_FILE`, `LeagueAPI::CACHE_PROVIDER_MEMCACHED`, `ICacheProvider` |
| `LeagueAPI::SET_CACHE_PROVIDER_PARAMS` | `array` | _see example below_ |

## Library initialization

```php
use RiotAPI\LeagueAPI\LeagueAPI;

$api = new LeagueAPI([
	// ...
	LeagueAPI::SET_CACHE_PROVIDER        => $CACHE_PROVIDER_CLASS,
	LeagueAPI::SET_CACHE_PROVIDER_PARAMS => [
		$PARAM1,
		$PARAM2,
		$PARAM3,
	],
	// ...
]);
```

## Built-in providers

### `LeagueAPI::CACHE_PROVIDER_FILE` parameters

| Parameter name | Data type | Defaults | Description |
| -------------- | --------- | -------- | ----------- |
| `directory path` | `string` | `__DIR__ . '/cache/'` | this path will be used to store cache files |

### `LeagueAPI::CACHE_PROVIDER_MEMCACHED` parameters

| Parameter name | Data type | Defaults | Description |
| -------------- | --------- | -------- | ----------- |
| `server list` | `array` | `[ '127.0.0.1', 11211 ]` | this array contains memcached servers to connect to |

`server list` example:
```php
$serverList = [
	[ $SERVER_IP1, $SERVER_PORT1 ],
	[ $SERVER_IP2, $SERVER_PORT2 ],
	[ $SERVER_IP3, $SERVER_PORT3 ],
];
```