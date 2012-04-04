## Facebook\PageLikes

Detect the number of fans of a facebook page. This uses the open
graph API and therefore the page must be public (not set to private and no
age-restriction).

### Parameters
* `id` (string)  
	id or name of the facebook page (copy the id or name from  the uri when you’re on the facbeook page)

### Example

	array(
		'test' => 'Facebook\PageLikes',
		'config' => array(
			'id' => 'foobugs',
		),
	),

## Facebook\PageTalkingAbout

The Same like the Page Likes count test but tracking the "people talking about" number that facebook introduced 2010.

### Parameters

* `id` (string)  
	id or name of the facebook page (copy the id or name from  the uri when you’re on the facbeook page)

### Example

	array(
		'test' => 'Facebook\PageTalkingAbout',
		'config' => array(
			'id' => '1234567890',
		),
	),

## Facebook\URLLikes

Track the number of likes on facebook for a specific `url`.

### Parameters

* `url` The URLs who’s number of likes should be tracked

### Example

	array(
		'test' => 'Facebook\URLLikes',
		'config' => array(
			'url' => 'http://www.spiegel.de',
		),
	),
