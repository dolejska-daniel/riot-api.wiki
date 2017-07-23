This clever feature will easily prevent exceeding your pre-set call limits. In order
to enable this feature, you have to set `RiotAPI::SET_CACHE_RATELIMIT` to `true`. If you
won't provide `RiotAPI::SET_RATELIMITS` as well, then default development ratelimits will
be used (10/10s, 500/600s).

| Settings key | Data type | Info / Possible values |
| ------------ | --------- | --------------- |
| `RiotAPI::SET_CACHE_RATELIMIT` | `bool` | `true`, `false` |
| `RiotAPI::SET_RATELIMITS` | `array` | _see example below_ |

| Variable | Data type | Info / Possible values |
| -------- | --------- | --------------- |
| `$YOUR_RIOT_API_KEYx` | `string` | _your Riot API key, or tournament API key_ |
| `$TIME_INTERVALx` | `int` | `IRateLimitControl::INTERVAL_1S`, `IRateLimitControl::INTERVAL_10S`, `IRateLimitControl::INTERVAL_10M`, `IRateLimitControl::INTERVAL_1H` |
| `$MAXIMUM_NUMBER_OF_CALLSx` | `int` | _maximum number of calls_ |

**Library initialization**:
```php
use RiotAPI\RiotAPI;

$api = new RiotAPI([
	// ...
	RiotAPI::SET_CACHE_RATELIMIT => true,
	RiotAPI::SET_RATELIMITS => [
		$YOUR_RIOT_API_KEY1 => [
			$TIME_INTERVAL1 => $MAXIMUM_NUMBER_OF_CALLS1,
			$TIME_INTERVAL2 => $MAXIMUM_NUMBER_OF_CALLS2,
		],
		$YOUR_RIOT_API_KEY2 => [
			$TIME_INTERVAL3 => $MAXIMUM_NUMBER_OF_CALLS3,
			$TIME_INTERVAL4 => $MAXIMUM_NUMBER_OF_CALLS4,
		],
	],
	// ...
]);
```