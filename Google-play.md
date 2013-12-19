# Google Play Store Application

This test can track the votes and score of a specified android application that is listed in the google play store.

### Parameters

* `bundleIdentifier`  
  *Required* **string**  
  The bundle identifier of the application. You should know the bundle identifier of your application. Otherwise search in the play store and take it from the url.
* `country`  
  *Required* **string**  
  The two-letter country code of the country which should be used. `de` is the default value.
* `key`  
  *Required* **string**  
  The name of the value that should be tracked. There are different options:
  	* `userRatingCount` (default)
  	* `averageUserRating`

### Example Configuration

The following example will track the average user rating of the Instagram Android Application scraped from the google play store page.

```php
<?php
array(
	'test' => 'PlayStore\ApplicationInfo',
	'config' => array(
		'bundleIdentifier' => 'com.instagram.android',
		'key' => 'averageUserRating',
	)
),
?>
```