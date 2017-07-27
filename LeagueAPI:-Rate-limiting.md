This clever feature will easily prevent exceeding your per key 
call limits & method limits. In order to enable this feature, you have to set
`RiotAPI::SET_CACHE_RATELIMIT` to `true`. Everything is completly automatic,
so all you need to do is to enable this feature.

| Settings key | Data type | Info / Possible values |
| ------------ | --------- | ---------------------- |
| `RiotAPI::SET_CACHE_RATELIMIT` | `bool` | `true`, `false` |

**Library initialization**:
```php
use RiotAPI\RiotAPI;

$api = new RiotAPI([
	// ...
	RiotAPI::SET_CACHE_RATELIMIT => true,
	// ...
]);
```