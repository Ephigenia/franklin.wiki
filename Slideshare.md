## Slideshare

## UserInfo

This test can track information about a specific slideshare user.

### Parameters

* `username`  
  *Required* **string**  
  Username of the user profile on slideshare that should be scraped.
* `key`  
  *Required* **string**  
  Sets the metric that should be tracked. There are some options:
    * `followers` (default)
  	* `slides`

### Example Configuration

The following example tracks the number of slides of a ephigenia1 user on slideshare.

```php
<?php
array(
	'test' => 'Slideshare\UserInfo',
	'config' => array(
		'username' => 'ephigenia1',
		'key' => 'slides',
	),
),
?>