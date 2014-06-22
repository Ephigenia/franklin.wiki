# Wordpress

## Wordpress Plugin Stats

### Parameters

* `slug`  
  *Required* **string**  
  The slug which identifies the plugin whose stats shoudl get recorded
* `key`  
  *Required* **string**  
    * `total_downloads` (default)
    * `average_downloads` this should be the average downloads per week or so
    * `hits` should be the number of visits to the plugin’s info page
    * `num_ratings` number of ratings received for the plugin by users
    * `rating` calculated rating for the plugin. The website is showing 0-5 stars but internally they seem to store a value from 0 - 100.

### Example Configuration

This configuration will store the number of downloads (total) of the [bbtpress](https://wordpress.org/plugins/bbpress/) plugin:

```php
<?php
array(
    'test' => 'Wordpress\Plugin',
    'config' => array(
        'slug' => 'bbpress',
        'key' => 'total_downloads',
    ),
),
?>
```