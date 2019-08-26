> Version v3.0.0-rc.1

  1. [Champion loading](#champion-loading)
  2. [Spells](#spells)
  3. [Old items](#old-items)
  4. [Custom attributes](#custom-attributes)
  5. [Using RiotAPI objects](#using-riotapi-objects)


## Champion loading
Let's show Orianna's loading screen image without skin and with Dark Star skin.

**Source**:
```php
echo DataDragonAPI::getChampionLoading('Orianna');
echo DataDragonAPI::getChampionLoading('Orianna', 7);
```

**Output**:
```html
<img alt="Orianna" class="dd-icon dd-loading" src="http://ddragon.leagueoflegends.com/cdn/img/champion/loading/Orianna_0.jpg">
<img alt="Orianna" class="dd-icon dd-loading" src="http://ddragon.leagueoflegends.com/cdn/img/champion/loading/Orianna_7.jpg">
```

**Render**:

![Orianna](http://ddragon.leagueoflegends.com/cdn/img/champion/loading/Orianna_0.jpg)
![Dark Star Orianna](http://ddragon.leagueoflegends.com/cdn/img/champion/loading/Orianna_7.jpg)


## Spells
Now, let's take a look at some spells:

**Source**:
```php
use RiotAPI\DataDragonAPI\DataDragonAPI;

DataDragonAPI::initByCdn();
echo DataDragonAPI::getSpellIcon('SummonerFlash');
echo DataDragonAPI::getSpellIcon('OriannaDetonateCommand');
echo DataDragonAPI::getSpellIcon('EzrealR');
```

**Output**:
```html
<img alt="SummonerFlash" class="dd-icon dd-spell" src="http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/SummonerFlash.png">
<img alt="OrianaDetonateCommand" class="dd-icon dd-spell" src="http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaDetonateCommand.png">
<img alt="EzrealR" class="dd-icon dd-spell" src="http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/EzrealR.png">
```

**Render**:

![SummonerFlash](http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/SummonerFlash.png)
![OrianaDetonateCommand](http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaDetonateCommand.png)
![EzrealTrueshotBarrage](http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/EzrealR.png)


## Old items
...a bit of nostalgia?

**Source**:
```php
use RiotAPI\DataDragonAPI\DataDragonAPI;

DataDragonAPI::initByVersion('0.151.2');
echo DataDragonAPI::getItemIcon(3132);
echo DataDragonAPI::getItemIcon(3126);
echo DataDragonAPI::getItemIcon(3138);
```

**Output**:
```html
<img alt="3132" class="dd-icon dd-item" src="http://ddragon.leagueoflegends.com/cdn/0.151.2/img/item/3132.png">
<img alt="3126" class="dd-icon dd-item" src="http://ddragon.leagueoflegends.com/cdn/0.151.2/img/item/3126.png">
<img alt="3138" class="dd-icon dd-item" src="http://ddragon.leagueoflegends.com/cdn/0.151.2/img/item/3138.png">
```

**Render**:

![Heart of Gold](http://ddragon.leagueoflegends.com/cdn/0.151.2/img/item/3132.png)
![Madred's Bloodrazor](http://ddragon.leagueoflegends.com/cdn/0.151.2/img/item/3126.png)
![Leviathan](http://ddragon.leagueoflegends.com/cdn/0.151.2/img/item/3138.png)


## Custom attributes
By specifying `DataDragonAPI::SET_CUSTOM_IMG_ATTRS`, we can add attributes to all generated `<img>` tags.

By specifying `$attributes` as well (specified when calling the function), we can override values set in `DataDragonAPI::SET_CUSTOM_IMG_ATTRS`. Only `class` attribute is concatenated and not overridden.

**Source**:
```php
use RiotAPI\DataDragonAPI\DataDragonAPI;

DataDragonAPI::initByCdn([
    DataDragonAPI::SET_CUSTOM_IMG_ATTRS => [
        'class'       => 'class1 class2',
        'data-toggle' => 'tooltip',
        'title'       => 'Default title',
    ]
]);

// no extra attributes
echo DataDragonAPI::getSpellIcon('SummonerFlash');

// one more class
echo DataDragonAPI::getSpellIcon('SummonerFlash', [
    'class' => 'class3',
]);

// overriding preset attributes
echo DataDragonAPI::getSpellIcon('SummonerFlash', [
    'alt'   => 'Spell Flash',
    'title' => 'Flash',
]);
```

**Output**:
```html
<img alt="SummonerFlash" class="dd-icon dd-icon-spell" src="https://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/SummonerFlash.png">

<img alt="SummonerFlash" class="dd-icon dd-icon-spell class3" src="https://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/SummonerFlash.png">

<img alt="Spell Flash" title="Flash" class="dd-icon dd-icon-spell" src="https://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/SummonerFlash.png">
```

**Render**:

![SummonerFlash](https://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/SummonerFlash.png)
![SummonerFlash](https://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/SummonerFlash.png)
![Spell Flash](https://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/SummonerFlash.png)


## Using RiotAPI objects
`DataDragonAPI` can use result objects from `RiotAPI` to easily render some assets.

**Source**:
```php
use RiotAPI\LeagueAPI\LeagueAPI;
use RiotAPI\DataDragonAPI\DataDragonAPI;

$api = new LeagueAPI([...]);
DataDragonAPI::initByApi($api); // you can init by anything else

$orianna = $api->getStaticChampion(61, true);
echo DataDragonAPI::getChampionSplashO($orianna);
echo "<br>";

foreach($orianna->spells as $spell)
    echo DataDragonAPI::getChampionSpellIconO($spell);
```

**Output**:
```html
<img alt="Orianna" class="dd-icon dd-icon-champ  " src="https://ddragon.leagueoflegends.com/cdn/8.24.1/img/champion/Orianna.png">
<br>
<img src="http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaIzunaCommand.png" class="dd-icon dd-spell" alt="OrianaIzunaCommand">
<img src="http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaDissonanceCommand.png" class="dd-icon dd-spell" alt="OrianaDissonanceCommand">
<img src="http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaRedactCommand.png" class="dd-icon dd-spell" alt="OrianaRedactCommand">
<img src="http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaDetonateCommand.png" class="dd-icon dd-spell" alt="OrianaDetonateCommand">
```

**Render**:

![Orianna](https://ddragon.leagueoflegends.com/cdn/8.24.1/img/champion/Orianna.png)
<br>
![OrianaIzunaCommand](http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaIzunaCommand.png)
![OrianaDissonanceCommand](http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaDissonanceCommand.png)
![OrianaRedactCommand](http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaRedactCommand.png)
![OrianaDetonateCommand](http://ddragon.leagueoflegends.com/cdn/8.24.1/img/spell/OrianaDetonateCommand.png)

More usage examples for DataDragonAPI can be found [here](https://github.com/dolejska-daniel/riot-api/blob/master/examples/DataDragonAPI/README.md).