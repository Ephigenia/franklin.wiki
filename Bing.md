# Bing

## Bing\IndexedPages

Scrape the number of indexed pages for a specific `host` found in the [bing](http://www.bing.com) index.

### Parameters

* `host`: string

### Example

	// example configuration
	array(
		'test' => 'Bing\IndexedPages',
		'config' => array(
			'host' => 'marceleichner.de',
		),
	),

### Bing\Results

Scrape the number of results found for a specific Query (`q`)`.

### Parameters

* `q`: string

### Example

	// example configuration
	array(
		'test' => 'Bing\Results',
		'config' => array(
			'q' => 'yellow submarine',
		),
	),