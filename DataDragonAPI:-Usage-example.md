# Usage example
  1. [Champion loading](#champion-loading)
  2. [Spells](#spells)
  3. [Old items](#old-items)
  4. [Custom attributes](#custom-attributes)
  4. [Using RiotAPI objects](#using-riotapi-objects)

## Champion loading
Let's show Orianna's loading screen image without skin and with Dark Star skin.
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

## Using RiotAPI objects
