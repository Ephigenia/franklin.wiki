# iTunes Application Information

Uses the itunes search API to record some metrics about an app from the app store.

* `id`  
  *Required* **integer** or **string**  
  This should be the applications’s id. You can get you applications’s id f.e. from the store URLs. Alternativly you can specify a search term string. If multiple results are found the first one is taken.
* `key`  
  *Required* **string**
  This is the metric that you want to track. There are multiple options:
     * `price` (default)
     * `averageUserRating`
     * `averageUserRatingForCurrentVersion`
     * `userRatingCount`
     * `userRatingCountForCurrentVersion`
* `country`  
  *Required* **string*, default: `de`
  The country code which should be used when searching for the application.

## Example Config Snippet

The following example will track the `averageUserRating` for the Instagram Application: 

```php
<?php
array(
    'test' => 'Itunes\ApplicationInfo',
    'config' => array(
        'id' => 389801252, // instagram’s app store id
        'country' => 'us',
        'key' => 'averageUserRating',
    ),
),
?>
```