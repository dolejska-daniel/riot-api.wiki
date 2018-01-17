This feature allows you to automatically link static data related to your request. Because of RiotAPI's StaticData endpoint low rate limits, this feature also requires [[call caching|LeagueAPI:-Call-caching]] to be enabled. __It is strongly recommended to use long chaching times__ for `static-data` `resource`.

| Settings key | Data type | Info / Possible values |
| -------- | --------- | --------------- |
| `RiotAPI::SET_STATICDATA_LINKING` | `bool` | `true`, `false` |
| `RiotAPI::SET_STATICDATA_LOCALE` | `string` | _Optional._ Language in which will will static data be returned. Supports only languages supported by region. |
| `RiotAPI::SET_STATICDATA_VERSION` | `string` | _Optional._ Game version - when not provided newest version is used. You can get version list using `getStaticVersions` function. |

Only objects shown in table below will be used for automatic static data linking.

| Linkable object | Link target |
| --------------- | ----------- 
| [`Objects\BannedChampion`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/BannedChampion.php) | `StaticChampion` |
| [`Objects\ChampionDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/ChampionDto.php) | `StaticChampion` |
| [`Objects\ChampionMasteryDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/ChampionMasteryDto.php) | `StaticChampion` |
| [`Objects\CurrentGameParticipant`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/CurrentGameParticipant.php) | `StaticChampion` |
| [`Objects\Mastery`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/Mastery.php) | `StaticMastery` |
| [`Objects\MasteryDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/MasteryDto.php) | `StaticMastery` |
| [`Objects\MatchReferenceDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/BannedChampion.php) | `StaticChampion` |
| [`Objects\Participant`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/BannedChampion.php) | `StaticChampion` |
| [`Objects\ParticipantDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/BannedChampion.php) | `StaticChampion` |
| [`Objects\Rune`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/BannedChampion.php) | `StaticRune` |
| [`Objects\RuneDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/BannedChampion.php) | `StaticRune` |
| [`Objects\RuneSlotDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/BannedChampion.php) | `StaticRune` |
| [`Objects\TeamBansDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/BannedChampion.php) | `StaticChampion` |

## Library initialization

```php
use RiotAPI\RiotAPI;

$api = new RiotAPI([
	// ...
	RiotAPI::SET_STATICDATA_LINKING => true,
	// ...
]);
```

And from now on, static data will be automatically linked to some specific objects
shown above. You can easily access static data properties for these objects like this:

```php
//  ...

//  this call returns Objects\ChampionDto
$champion = $api->getChampionById(61);

//  accessing Objects\ChampionDto's property
echo $champion->id; // 61
echo $champion->freeToPlay; // false
echo $champion->rankedPlayEnabled; // true

//  accessing static data property by magic method
//  (this will only work when static data property name
//    you want to access is not already in use by original object)
echo $champion->name; // Orianna

//  accessing static data through special property
echo $champion->staticData->name; // Orianna
```