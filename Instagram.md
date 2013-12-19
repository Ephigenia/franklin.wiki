## Instagram

## UserInfo

The test can track the followers, following and posts of a specific instagram user.

### Parameters

* `username`  
  *Required* **string**  
  Username of the instagram user that should be used
* `key`  
  *Required* **string**  
  Indicates the metric that should be stored. There are multiple options:
  	* `posts`
  	* `followers` (default)
  	* `following`

### Example Configuration

The following configuration will track the number of posts of the [ephigenia user](http://instagram.com/ephigenia) on instagram.

```php
<?php
array(
	'test' => 'Instagram\UserInfo',
	'config' => array(
		'username' => 'ephigenia',
		'key' => 'posts',
	),
),
?>
```