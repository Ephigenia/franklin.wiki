## Ebuzzing\Score

Ebuzzing (formally Wikio) is a website that gives scores to websites based on visitors, comments and activity. It scrapes the content of the detail page and records the numeric score. You just need to get the right uri part of the url.

### Parameters

* `uri` (string)
	source-id of the ebuzzing source, for `http://labs.ebuzzing.de/top-blogs/source/ignant.de-PqY8` it would be
  `ignant.de-PqY8`

### Example

	array(
		'test' => 'Ebuzzing\Score',
		'config' => array(
			'uri' => 'ignant.de-PqY8',
		),
	),