## Flipboard User Info

### Parameters

* `username`  
  *Required* **string**  
  The username who should be tracked.
* `key`  
  *Required* **string**  
    * `followers` (default) number of followers in total
    * `articles` number of all articles flipped in all magazines
    * `magazines` number of magazines created

### Example Configuration

The following configuration will record the number of articles (total) of the [ephigenia](https://flipboard.com/profile/ephigenia).

```php
<?php
array(
    'test' => 'Flipboard\UserInfo',
    'config' => array(
        'username' => 'ephigenia',
        'key' => 'articles',
    ),
),
?>
```