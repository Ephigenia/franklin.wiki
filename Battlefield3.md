# Battlefield 3

## Battlefield3\Score

This test uses the [BF3Stats.com API](http://bf3stats.com/) for getting different metrics of a single [Battlefield3](http://www.battlefield.com/de/battlefield3) User.

### Parameters

* `platform` (string, either [`360`, `ps3`, `pc`])  
	string that specifies the platform the player is playing on
* `username` (string)  
	name of the battlefield user on the plattform 
* `key` (string, [`score`, `spm`, `rounds`, `wins`, `losses`, `skill`, `kills`, `deaths`, `headshots`, `accuracy`, `elo`, `wlratio`, `kdratio`])  
	The name of the metric of this user which should be tracked.

### Example

The following example will scrape the Accuracy value for the `ephBox` user who’s playing on an XBox 360.

	array(
		'test' => 'Battlefield3\Score',
		'config' => array(
			'username' => 'ephBox',
			'platform' => '360',
			'metric' => 'accuracy',
		),
	),