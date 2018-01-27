  1. [Champion loading](#champion-loading)
  2. [Spells](#spells)
  3. [Old items](#old-items)
  4. [Custom attributes](#custom-attributes)
  4. [Using RiotAPI objects](#using-riotapi-objects)

## Champion loading
Let's show Orianna's loading screen image without skin and with Dark Star skin.

**Source**:
```php
echo DataDragonAPI::getChampionLoading('Orianna');
echo DataDragonAPI::getChampionLoading('Orianna', 7);
```

**Output**:
```html
<img src="http://ddragon.leagueoflegends.com/cdn/img/champion/loading/Orianna_0.jpg" class="dd-icon dd-loading" alt="Orianna">
<img src="http://ddragon.leagueoflegends.com/cdn/img/champion/loading/Orianna_7.jpg" class="dd-icon dd-loading" alt="Orianna">
```
**Render**:

![Orianna](http://ddragon.leagueoflegends.com/cdn/img/champion/loading/Orianna_0.jpg)
![Dark Star Orianna](http://ddragon.leagueoflegends.com/cdn/img/champion/loading/Orianna_7.jpg)

## Spells
Now, let's take a look at some spells:

**Source**:
```php
DataDragonAPI::iniByCdn();
echo DataDragonAPI::getSpellIcon('SummonerFlash');
echo DataDragonAPI::getSpellIcon('OriannaDetonateCommand');
echo DataDragonAPI::getSpellIcon('EzrealTrueshotBarrage');
```

**Output**:
```html
<img src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/SummonerFlash.png" class="dd-icon dd-spell" alt="SummonerFlash">
<img src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/OrianaDetonateCommand.png" class="dd-icon dd-spell" alt="OrianaDetonateCommand">
<img src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/EzrealTrueshotBarrage.png" class="dd-icon dd-spell" alt="EzrealTrueshotBarrage">
```

**Render**:

![SummonerFlash](http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/SummonerFlash.png)
![OrianaDetonateCommand](http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/OrianaDetonateCommand.png)
![EzrealTrueshotBarrage](http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/EzrealTrueshotBarrage.png)

## Old items
...a bit of nostalgia?

**Source**:
```php
DataDragonAPI::iniByVersion('0.151.2');
echo DataDragonAPI::getItemIcon(3132);
echo DataDragonAPI::getItemIcon(3126);
echo DataDragonAPI::getItemIcon(3138);
```

**Output**:
```html
<img src="http://ddragon.leagueoflegends.com/cdn/0.151.2/img/item/3132.png" class="dd-icon dd-item" alt="3132">
<img src="http://ddragon.leagueoflegends.com/cdn/0.151.2/img/item/3126.png" class="dd-icon dd-item" alt="3126">
<img src="http://ddragon.leagueoflegends.com/cdn/0.151.2/img/item/3138.png" class="dd-icon dd-item" alt="3138">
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
DataDragonAPI::iniByCdn([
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
<img class="dd-icon dd-spell class1 class2" alt="SummonerFlash" data-toggle="tooltip" title="Default title" src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/SummonerFlash.png">

<img class="dd-icon dd-spell class1 class2 class3" alt="SummonerFlash" data-toggle="tooltip" title="Default title" src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/SummonerFlash.png">

<img class="dd-icon dd-spell class1 class2" alt="Spell Flash" data-toggle="tooltip" title="Flash" src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/SummonerFlash.png">
```

## Using RiotAPI objects
`DataDragonAPI` can use result objects from `RiotAPI` to easily render some assets.

**Source**:
```php
$api = new RiotAPI([...]);
DataDragonAPI::iniByApi($api); // you can init by anything else

$orianna = $api->getStaticChampion(61, null, null, 'all');
echo DataDragonAPI::getChampionSplashO($orianna);

foreach($orianna->spells as $spell)
    echo DataDragonAPI::getChampionSpellIconO($spell);
```

**Output**:
```html
<img src="http://ddragon.leagueoflegends.com/cdn/img/champion/splash/Orianna_0.jpg" class="dd-icon dd-splash" alt="Orianna">

<img src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/OrianaIzunaCommand.png" class="dd-icon dd-spell" alt="OrianaIzunaCommand">
<img src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/OrianaDissonanceCommand.png" class="dd-icon dd-spell" alt="OrianaDissonanceCommand">
<img src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/OrianaRedactCommand.png" class="dd-icon dd-spell" alt="OrianaRedactCommand">
<img src="http://ddragon.leagueoflegends.com/cdn/8.2.1/img/spell/OrianaDetonateCommand.png" class="dd-icon dd-spell" alt="OrianaDetonateCommand">
```
