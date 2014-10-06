# Youtube

## Youtube Channel / User Information

Scrapes the number of followers or views (in total) of a specific youtube user / channel.

### Parameters

* `username` (string)  
	id or username of the youtube user / channel who’s views or followers should get tracked
* `key` (string)  
        type of information to store, should be either `followers` or `views`. Default is `followers`

### Example

The following example will track the number of followers of the official [Psy Youtube Channel](https://www.youtube.com/channel/UCrDkAvwZum-UTjHmzDI2iIw)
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

### Parameters

* `id` (integer)  
      id of the video on youtube, get this from the url of the video
* `key` (string) 
      either `rating`, `likeCount`, `ratingCount`, `viewCount`, `favoriteCount` or `commentCount`, default is 'likeCount'

### Example

The following example will track the average rating value of [Psy Gangam Style Video](https://www.youtube.com/watch?v=9bZkp7q19f0) every day.

	array(
		'test' => 'Youtube\VideoInfo',
		'config' => array(
			'id' => '9bZkp7q19f0',
			'key' => 'rating',
		),
	),

