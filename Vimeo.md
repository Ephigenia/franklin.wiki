# Vimeo

## Vimeo Video

This test uses the [Vimeo Simple API](http://vimeo.com/api/docs/simple-api)
to record various values for a single video.

* `id` Vimeo Video ID, get this from the embed code or link to the video
* `key` Property that should be recorded. `plays`,
  `likes` or `comments`

## Vimeo User

This test can record various numbers of any user account on vimeo. Like the Vimeo Video test it also uses the [Vimeo Simple API](http://vimeo.com/api/docs/simple-api) provided by vimeo. All you need is the username and the key of the value that you want to record.

* `username`
* `key` Property which should be recorded: `videos_uploaded`, `videos_appears_in`, `videos_liked`, `contacts`, `albums` or `channels`
