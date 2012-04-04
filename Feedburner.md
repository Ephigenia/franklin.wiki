## Feedburner\Metric

This test uses the [Feedburner](http://www.feedburner.com)-API to store the number of subscribers (`circulation`) or `hits` on a feedburner feed.

### Parameters

* `uri`	(string)  
	URI for the Feedburner RSS Feed
* `type` (string, [`circulation`, `hits`]

### Example

	array(
		'test' => 'Feedburner\Metric',
		'config' => array(
			'uri' => 'ephigenia-12345',
			'type' => 'circulation',
		),
	),