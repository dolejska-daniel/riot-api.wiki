> Version v3.0.0-rc.1

Below you can find table of implemented API endpoints and the version in which they are currently implemented.

| Resource         | Status |
| ---------------- | ------ |
| [Champion](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#champion-) | ![Champion resource implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Champion Mastery](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#champion-mastery-) | ![Champion Mastery resource implemented version](https://img.shields.io/badge/implemented_version-v4-brightgreen.svg) |
| [League](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#league-) | ![League resource implemented version](https://img.shields.io/badge/implemented_version-v4-brightgreen.svg) |
| Masteries | ![Masteries resource implemented version](https://img.shields.io/badge/implemented_version-deprecated-red.svg) |
| [Match](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#match-) | ![Match resource implemented version](https://img.shields.io/badge/implemented_version-v4-brightgreen.svg) |
| Runes | ![Runes resource implemented version](https://img.shields.io/badge/implemented_version-deprecated-red.svg) |
| [Spectator](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#spectator-) | ![Spectator resource implemented version](https://img.shields.io/badge/implemented_version-v4-brightgreen.svg) |
| [Static Data](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#static-data-) | ![Static Data resource implemented version](https://img.shields.io/badge/implemented_version-_working-brightgreen.svg) |
| Stats | ![Stats endpoint implemented version](https://img.shields.io/badge/implemented_version-deprecated-red.svg) |
| [Status](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#status-) | ![Status resource implemented version](https://img.shields.io/badge/implemented_version-v3-brightgreen.svg) |
| [Summoner](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#summoner-) | ![Summoner resource implemented version](https://img.shields.io/badge/implemented_version-v4-brightgreen.svg) |
| [Third Party Code](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI%3A-Resources-and-endpoints#third-party-code-) | ![Third Party Code endpoint implemented version](https://img.shields.io/badge/implemented_version-v4-brightgreen.svg) |
| [Tournament](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#tournament---tournament-stub-) | ![Tournament resource implemented version](https://img.shields.io/badge/implemented_version-v4-brightgreen.svg) |
| [Tournament Stub](https://github.com/dolejska-daniel/riot-api/wiki/LeagueAPI:-Resources-and-endpoints#tournament---tournament-stub-) | ![Tournament Stub resource implemented version](https://img.shields.io/badge/implemented_version-v4-brightgreen.svg) |

## Resources and endpoints

Below you will find tables containting `endpoint` functions for each `resource`. `resources`
are only important when you want to use `resource` specific [[Call caching|LeagueAPI:-Call-caching]].
Otherwise they doesn't play any significant role.

Parameters with specified default value are optional.

### Champion
All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_CHAMPION`. See [usage examples for Champion resource](https://github.com/dolejska-daniel/riot-api/tree/master/examples/LeagueAPI/Champion) for more details.

### Champion Mastery
All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_CHAMPIONMASTERY`. See [usage examples for ChampionMastery resource](https://github.com/dolejska-daniel/riot-api/tree/master/examples/LeagueAPI/ChampionMastery) for more details.

### League
All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_LEAGUE`.

### Match
All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_MATCH`.

### Spectator
All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_SPECTATOR`.

### Static Data
All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_STATICDATA`.

### Status
All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_STATUS`. See [usage examples for Status resource](https://github.com/dolejska-daniel/riot-api/tree/master/examples/LeagueAPI/Status) for more details.

### Summoner
All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_SUMMONER`.

### Third Party Code
All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_THIRD_PARTY_CODE`.

### Tournament
All tournament `endpoints` are instead of `LeagueAPI::SET_KEY` using `LeagueAPI::SET_TOURNAMENT_KEY`. Please make sure, you set them correctly.

All these functions are `endpoints` of `resource` `LeagueAPI::RESOURCE_TOURNAMENT`. When using `interim mode`
`resource` `LeagueAPI::RESOURCE_TOURNAMENT_STUB` will be used instead.

**Only these functions are available in** `interim mode`:
- `createTournamentCodes`
- `createTournamentProvider`
- `createTournament`
- `getTournamentLobbyEvents`

Other functions will throw [`Exceptions\RequestException`](https://github.com/dolejska-daniel/riot-api/blob/master/src/LeagueAPI/Exceptions/RequestException.php)
when used in `interim mode`.

**Using special objects in requests**:

[`Objects\TournamentCodeParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/LeagueAPI/Objects/TournamentCodeParameters.php) and [`Objects\SummonerIdParams`](https://github.com/dolejska-daniel/riot-api/blob/master/src/LeagueAPI/Objects/SummonerIdParams.php):

```php
//  ...
$codeParams = new Objects\TournamentCodeParameters([
	'allowedSummonerIds' => [ "...", ... ],
	'mapType'       => 'SUMMONERS_RIFT',
	'pickType'      => 'ALL_RANDOM',
	'spectatorType' => 'ALL',
	'teamSize'      => 5,
]);

$codes = $api->createTournamentCodes($tournament_id, $count, $codeParams);
```

[`Objects\TournamentCodeUpdateParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/LeagueAPI/Objects/TournamentCodeUpdateParameters.php):

```php
//  ...
$codeParams = new Objects\TournamentCodeUpdateParameters([
	'allowedParticipants' => implode(',', [ "...", ... ]),
	'mapType'             => 'SUMMONERS_RIFT',
	'pickType'            => 'ALL_RANDOM',
	'spectatorType'       => 'ALL',
	'teamSize'            => 5,
]);

$api->editTournamentCode($tournament_code, $codeParams);
```

[`Objects\ProviderRegistrationParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/LeagueAPI/Objects/ProviderRegistrationParameters.php):

```php
//  ...
$providerParams = new Objects\ProviderRegistrationParameters([
	'region' => Region::EUROPE_EAST,
	'url'    => $callback_url,
]);

$provider_id = $api->createTournamentProvider($providerParams);
```

[`Objects\TournamentRegistrationParameters`](https://github.com/dolejska-daniel/riot-api/blob/master/src/LeagueAPI/Objects/TournamentRegistrationParameters.php):

```php
//  ...
$tournamentParams = new Objects\TournamentRegistrationParameters([
	'providerId' => $provider_id,
	'name'       => $tournament_name,
]);

$tournament_id = $api->createTournament($tournamentParams);
```