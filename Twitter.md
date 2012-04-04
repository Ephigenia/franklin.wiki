# Twitter

## Twitter Followers Count

Detect the number of followers of a twitter user

* `username` name of the twitter user to check, not the real name of the user
  name is the uri part in the twitter profile url.  
  f.e. `www.twitter.com/horrorblogorg` -> `username` would be `horrorblogorg`

## Twitter Search API Results Count

This test uses the [Twitter Search API](http://apiwiki.twitter.com/Twitter-Search-API-Method%3A-search) to search
the twitter site for a specific query (`q`). You can limit the results by date
(`since`) or location (`locale`, `geocode`). The test will always record the
number of results found.

* `q` Query search, parameter, check the Twitter Search API for examples
* `since` Since parameter to limit search results for since a date, a week
  or some days are recommended.
* `geocode`
* `locale`