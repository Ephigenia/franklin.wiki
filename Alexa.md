## Alexa\TrafficRank

This test scrapes the [Alexa](http://www.alexa.com) website for a specific `host` and stores the traffic rank value if found.

### Parameters

* `host`: string

### Example

	array(
		'test' => 'Alexa\TrafficRank',
		'config' => array(
			'host' => 'spiegel.de',
		),
	),