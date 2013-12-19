# iTunes Store Application

## Application Information

Scrapes the detail page of an applicatoin from the google play store and tracks average user rating or user rating count.

### Parameters 

* `bundleIdentifier`  
  *Required* **string**  
  The bundleidentifier of the application. You can take this from the URL when you have the detail page of the application in the play store. It looks like a revers domain name. Something like `com.company.appname`
* `key`  
  *Required* **string**  
  This is the metric that you want to track. There are multiple options:
     * `userRatingCount` (default)
     * `averageUserRating`
* `country`  
  *Required (default: `de`)* **string** 
  The country code which should be used when searching for the application.

## Example Config Snippet

The following example will track the `averageUserRating` for the Instagram Application in the german google play store: 

```php
<?php
array(
    'test' => 'PlayStore\ApplicationInfo',
    'config' => array(
        'bundleIdentifier' => 'com.instagram.android',
        'country' => 'de',
        'key' => 'averageUserRating',
    ),
),
?>
```