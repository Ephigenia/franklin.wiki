## Alexa\TrafficRank

This test scrapes the [Alexa](http://www.alexa.com) website for a specific `host` and stores the traffic rank value if found.

### Parameters

* `host`: string
* `country_code` string (optional)
	country code of the country whichs traffic rank should be tracked
	
### Example

	array(
		'test' => 'Alexa\TrafficRank',
		'config' => array(
			'host' => 'spiegel.de',
			'country_code' => 'DE',
		),
	),