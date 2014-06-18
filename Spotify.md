# Spotify

## Spotify ArtistPopularity

The Artist Popularity on [Spotify](https://www.spotify.com/) represents an aggregation on everything that is happening to or with this artist on the platform. It Ranges from `0` to `100`.

* `id` The Id of the artist which can be a bit difficult to optain. You can use the Spotify Search API for searching the id using a search query like this:
  https://api.spotify.com/v1/search?q=iron maiden&type=artist

## Example Configuration

When you have optained the `id` you can add the shit to the franklin config:

```php
<?php
array(
    'test' => 'Spotify\ArtistPopularity',
    'config' => array(
        'id' => '<insert-id-here>',
    ),
),
?>
```