## Foursquare

### Parameters

* `venue`  
  *Required* **string**  
  The venue identifier, this is a bit difficult to get, best is to navigate to the venue page on [foursquare.com](https://www.foursquare.com) and copy the last to parts.
* `key`  
  *Required* **string**  
    * `checkins` (default)
    * `people`
    * `herenow`

### Example Configuration

The following configuration will record the number of checkins (total) in the foobugs office in berlin indicated by it’s venue identifier:

```php
<?php
array(
    'test' => 'Instagram\UserInfo',
    'config' => array(
        'venue' => 'foobugs/4e9834e1c2ee4857b0660e93',
        'key' => 'checkins',
    ),
),
?>
```