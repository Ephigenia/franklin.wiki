# Playstation Network

# PSNetwork\Trophies

This tests scrapes the [playstaion network website](http://us.playstation.com/) and stores the number of all trophies, specific trophies or the level of a user.

### Parameters

* `username` (string)  
	username of the user (usaully referred as usertag)
* `key` (string, [`total`, `platinum`, `gold`, `silver`, `bronze`, `level`])  
	name of the value that should be stored, default ist: `total`

### Example

	array(
		'test' => 'PSNetwork\Trophies',
		'config' => array(
			'username' => 'mypsnusername',
			'key' => 'bronze',
		),
	),