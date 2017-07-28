Below you can find table of implemented API endpoints and the version in which they are currently implemented.

| Endpoint         | Status |
| ---------------- | ------ |
| [Champion](#champion-) | ![Champion endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Champion Mastery](#champion-mastery-) | ![Champion Mastery endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [League](#league-) | ![League endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Masteries](#masteries-) | ![Masteries endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Match](#match-) | ![Match endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Runes](#runes-) | ![Runes endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Spectator](#spectator-) | ![Spectator endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Static Data](#static-data-) | ![Static Data endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| Stats            | ![Stats endpoint implemented version](https://img.shields.io/badge/implemented_version-removed-red.svg) |
| [Status](#status-) | ![Status endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Summoner](#summoner-) | ![Summoner endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Tournament](#tournament---tournament-stub-) | ![Tournament endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Tournament Stub](#tournament---tournament-stub-) | ![Tournament Stub endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |

## Resources and endpoints

Below you will find tables containting `endpoint` functions for each `resource`. `resources`
are only important when you want to use `resource` specific [[Call caching|LeagueAPI:-Call-caching]].
Otherwise they doesn't play any significant role.

Parameters with specified default value are optional.

### Champion ![Champion endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_CHAMPION`. See [usage examples for Champion resource](https://github.com/dolejska-daniel/riot-api/tree/master/examples/LeagueAPI/Champion) for more details.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getChampions` | `bool $only_free_to_play = null` | [`Objects\ChampionListDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/ChampionListDto.php) |
| `getChampionById` | `int $champion_id` | [`Objects\ChampionDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/ChampionDto.php) |

### Champion Mastery ![Champion Mastery endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_CHAMPIONMASTERY`. See [usage examples for ChampionMastery resource](https://github.com/dolejska-daniel/riot-api/tree/master/examples/LeagueAPI/ChampionMastery) for more details.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getChampionMastery` | `int $summoner_id`, `int $champion_id` | [`Objects\ChampionMasteryDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/ChampionMasteryDto.php) |
| `getChampionMasteries` | `int $summoner_id` | [`Objects\ChampionMasteryDto[]`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/ChampionMasteryDto.php) |
| `getChampionMasteryScore` | `int $summoner_id` | `int` |

### League ![League endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_LEAGUE`.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getLeaguesForSummoner` | `int $summoner_id` | [`Objects\LeagueListDto[]`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/LeagueListDto.php) |
| `getLeaguePositionsForSummoner` | `int $summoner_id` | [`Objects\LeaguePositionDto[]`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/LeaguePositionDto.php) |
| `getLeagueChallenger` | `string $game_queue_type` | [`Objects\LeagueListDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/LeagueListDto.php) |
| `getLeagueMaster` | `string $game_queue_type` | [`Objects\LeagueListDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/LeagueListDto.php) |

### Masteries ![Masteries endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_MASTERIES`.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getMasteriesBySummoner` | `int $summoner_id` | [`Objects\MasteryPagesDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/MasteryPagesDto.php) |

### Match ![Match endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_MATCH`.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getMatch` | `int $match_id`, `int $for_account_id = null` | [`Objects\MatchDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/MatchDto.php) |
| `getMatchByTournamentCode` | `int $match_id`, `string $tournament_code` | [`Objects\MatchDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/MatchDto.php) |
| `getMatchIdsByTournamentCode` | `string $tournament_code` | `int[]` |
| `getMatchlistByAccount` | `int $account_id` | [`Objects\MatchlistDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/MatchlistDto.php) |
| `getRecentMatchlistByAccount` | `int $account_id` | [`Objects\MatchlistDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/MatchlistDto.php) |
| `getMatchTimeline` | `int $match_id` | [`Objects\MatchTimelineDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/MatchTimelineDto.php) |

### Runes ![Runes endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_RUNES`.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getRunesBySummoner` | `int $summoner_id` | [`Objects\RunePagesDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/RunePagesDto.php) |

### Spectator ![Spectator endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_SPECTATOR`.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getCurrentGameInfo` | - | [`Objects\CurrentGameInfo`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/CurrentGameInfo.php) |
| `getFeaturedGames` | - | [`Objects\FeaturedGames`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/FeaturedGames.php) |

### Static Data ![Static Data endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_STATICDATA`.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getStaticChampions` | `string $locale = null`, `string $version = null`, `bool $data_by_id = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticChampionListDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticChampionListDto.php) |
| `getStaticChampion` | `int $champion_id`, `string $locale = null`, `string $version = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticChampionDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticChampionDto.php) |
| `getStaticItems` | `string $locale = null`, `string $version = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticItemListDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticItemListDto.php) |
| `getStaticItem` | `bool $item_id`, `string $locale = null`, `string $version = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticItemDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticItemDto.php) |
| `getStaticLanguageStrings` | `string $locale = null`, `string $version = null` | [`StaticData\StaticLanguageStringsDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticLanguageStringsDto.php) |
| `getStaticLanguages` | - | `string[]` |
| `getStaticMaps` | `string $locale = null`, `string $version = null` | [`StaticData\StaticMapDataDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticMapDataDto.php) |
| `getStaticMasteries` | `string $locale = null`, `string $version = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticMasteryListDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticMasteryListDto.php) |
| `getStaticMastery` | `bool $mastery_id = null`, `string $locale = null`, `string $version = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticMasteryDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticMasteryDto.php) |
| `getStaticProfileIcons` | `string $locale = null`, `string $version = null` | [`StaticData\StaticProfileIconDataDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticProfileIconDataDto.php) |
| `getStaticRealm` | - | [`StaticData\StaticRealmDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticRealmDto.php) |
| `getStaticRunes` | `string $locale = null`, `string $version = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticRuneListDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticRuneListDto.php) |
| `getStaticRune` | `int $rune_id`, `string $locale = null`, `string $version = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticRuneDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticRuneDto.php) |
| `getStaticSummonerSpells` | `string $locale = null`, `string $version = null`, `bool $data_by_id = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticSummonerSpellListDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticSummonerSpellListDto.php) |
| `getStaticSummonerSpell` | `int $summoner_spell_id`, `string $locale = null`, `string $version = null`, `string`&#124;`string[] $tags = null` | [`StaticData\StaticSummonerSpellDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/StaticData/StaticSummonerSpellDto.php) |
| `getStaticVersions` | - | `string[]` |

### Status ![Status endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_STATUS`. See [usage examples for Status resource](https://github.com/dolejska-daniel/riot-api/tree/master/examples/LeagueAPI/Champion) for more details.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getStatusData` | `string $override_region = null` | [`Objects\ShardStatus`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/ShardStatus.php) |

### Summoner ![Summoner endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_SUMMONER`.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `getSummoner` | `int $summoner_id` | [`Objects\SummonerDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/SummonerDto.php) |
| `getSummonerByName` | `string $summoner_name` | [`Objects\SummonerDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/SummonerDto.php) |
| `getSummonerByAccount` | `int $account_id` | [`Objects\SummonerDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/SummonerDto.php) |

### Tournament ![Tournament endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) & Tournament Stub ![Tournament Stub endpoint implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg)

All these functions are `endpoints` of `resource` `RiotAPI::RESOURCE_TOURNAMENT`. When using `interim mode`
`resource` `RiotAPI::RESOURCE_TOURNAMENT_STUB` will be used instead.

**Only these functions are available in** `interim mode`:
- `createTournamentCodes`
- `createTournamentProvider`
- `createTournament`
- `getTournamentLobbyEvents`

Other functions will throw [`Exceptions\RequestException`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Exceptions/RequestException.php)
when used in `interim mode`.

| Function name | Parameters | Return type |
| ------------- | ---------- | ----------- |
| `createTournamentCodes` | `int $tournament_id`, `int $count`, [`Objects\TournamentCodeParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/TournamentCodeParameters.php) | `string[]` |
| `editTournamentCode` | `string $tournament_code`, [`Objects\TournamentCodeUpdateParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/TournamentCodeUpdateParameters.php) | - |
| `getTournamentCodeData` | `string $tournament_code` | [`Objects\TournamentCodeDto`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/TournamentCodeDto.php) |
| `createTournamentProvider` | [`Objects\ProviderRegistrationParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/ProviderRegistrationParameters.php) | `int` |
| `createTournament` | [`Objects\TournamentRegistrationParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/TournamentRegistrationParameters.php) | `int` |
| `getTournamentLobbyEvents` | `string $tournament_code` | [`Objects\LobbyEventDtoWrapper`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/LobbyEventDtoWrapper.php) |

**Using special objects in requests**:

[`Objects\TournamentCodeParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/TournamentCodeParameters.php) and [`Objects\SummonerIdParams`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/SummonerIdParams.php):

```php
//  ...
$codeParams = new Objects\TournamentCodeParameters([
	'allowedSummonerIds' => new Objects\SummonerIdParams([
		'participants' => [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 ],
	]),
	'mapType'       => 'SUMMONERS_RIFT',
	'pickType'      => 'ALL_RANDOM',
	'spectatorType' => 'ALL',
	'teamSize'      => 5,
]);

$codes = $api->createTournamentCodes($tournament_id, $count, $codeParams);
```

[`Objects\TournamentCodeUpdateParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/TournamentCodeUpdateParameters.php):

```php
//  ...
$codeParams = new Objects\TournamentCodeUpdateParameters([
	'allowedParticipants' => implode(',', [ 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 ]),
	'mapType'             => 'SUMMONERS_RIFT',
	'pickType'            => 'ALL_RANDOM',
	'spectatorType'       => 'ALL',
	'teamSize'            => 5,
]);

$api->editTournamentCode($tournament_code, $codeParams);
```

[`Objects\ProviderRegistrationParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/ProviderRegistrationParameters.php):

```php
//  ...
$providerParams = new Objects\ProviderRegistrationParameters([
	'region' => Region::EUROPE_EAST,
	'url'    => $callback_url,
]);

$provider_id = $api->createTournamentProvider($providerParams);
```

[`Objects\TournamentRegistrationParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/RiotAPI/Objects/TournamentRegistrationParameters.php):

```php
//  ...
$tournamentParams = new Objects\TournamentRegistrationParameters([
	'providerId' => $provider_id,
	'name'       => $tournament_name,
]);

$provider_id = $api->createTournament($tournamentParams);
```
