# Youtube

## Youtube Channel / User Information

Scrapes the number of followers or views (in total) of a specific youtube user / channel.

### Parameters
* `username` (string)  
	id or username of the youtube user / channel who’s views or followers should get tracked
* `key` (string)  
        type of information to store, should be either `followers` or `views`. Default is `followers`

### Example

	array(
		'test' => 'Youtube\ChannelInfo',
		'config' => array(
			'username' => 'officalpsy',
			'key' => 'followers',
		),
	),

## Youtube Video Views

Simple test that records the number of views of a video on
 [Youtube](http://www.youtube.com).

* `id` id of the video on youtube, get this from the url of the video
* `key` either `rating`, `likeCount`, `ratingCount`, `viewCount`, `favoriteCount` or `commentCount`