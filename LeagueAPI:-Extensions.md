Using extensions for ApiObjects is useful tool, allowing implementation
of your own methods into the ApiObjects itself. Extensions are enabled by
using settings option `RiotAPI::SET_EXTENSIONS` when initializing the library.

Any extending class must implement `Objects\IApiObjectExtension`. Only class names
are provided, no instances required. Extension will be initialized (instantiated)
when object is being initialized.

## Library initialization

```php
use RiotAPI\RiotAPI;
use RiotAPI\Objects;
use RiotAPI\Extensions;

$api = new RiotAPI([
	// ...
	RiotAPI::SET_EXTENSIONS => [
		Objects\MasteryPagesDto::class => Extensions\MasteryPagesDtoExtension::class,
		//  API_OBJECT_TO_BE_EXTENDED  => EXTENDING_CLASS,
	],
	// ...
]);
```

And from now on, on any `MasteryPagesDto` object returned to you by the API, you can
use methods declared in your extension class. Just like this:

```php
$masteryPages = $api->getMasteriesBySummoner(30904166);

if ($masteryPages->pageExists('MasterPageName'))
	echo "Mastery page exists.";
	
if ($page = $masteryPages->getPageByName('MasterPageName'))
{
	echo $page->id;
	echo $page->name;
}
```

On initialization the extension class is provided with `Objects\IApiObject` reference
(in example case above it would be `Objects\MasteryPagesDto`) and `RiotAPI` instance
reference.