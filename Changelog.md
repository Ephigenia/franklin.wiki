# Changelog

* 2014-06-22 0.5.0
	* Adds Wordpress plugin stats test

* 2014-06-18 0.4.0
	* Adds Spotify ArtistPopularity test

[..gap..in...the.changelog...sorry]

* 2012-04-15
	* added xbox 360 gamerscore test

* 2012-04-07
	* Added Battlefield3\Score test that counts various metrics for a bf3 user
	* Added Flattr\Flattrs test that counts the number of flattr of a url or
	flattr profile
	* Added Yahoo\Finance\Quote Test that can record the quotes of a symbol.
	* Added Mite\TimeEntries Test that stores minutes or revenue from a mite
	account.
	* Added graph rendering and detail pages for graphs
	* Added some more examples to the config file
	* Fixed Feedburner Metric Test
	* Added generic XML Test that loads xml files (also from remote) and 
	stores values from nodes or attributes by their xpath
	* renamed FlatFile storage to CSV because it’s a CSV Storage actually

* 2012-03-18
	* Added GitHub UserInfo and RepoInfo that can check information from a
	github user or organisation and GitHub RepoInfo that gets information about
	a repository.
	* Added Facebook Talking About test that tracks the newly added "people
	talking about" of a facebook page

* 2012-03-12
	* Added Soundcloud TrackInfo test that acquires information about a single
	  track on soundcloud and Soundcloud Artist Info which does the same thing
	  for artists on soundcloud.

* 2012-03-11
	* Removed Yahoo Backlinks and IndexedPages Tests because yahoo site
	  explorer was merged with bing webmaster tools.
	* Fixed all tests that were using "horrorblog.org" as tests were values
	  would be empty.
	* Wikio rename to EBuzzing
	* Added Vimeo Video Info and User Info Test

* 2011-08-31
	* Added Klout Score test that scrapes the klout score for a specific
	  twitter username

* 2011-08-12
	* Added Sistrix Sichtbarkeitsindex Test that records the current
	  "Sichtbarkeitsindex" defined by sistrix.

* 2011-07-03
	* Added GooglePlus Count test that can get the number of googleplus shares
	  on a single URL

* 2011-06-05
	* Added Bing Results Count and IndexedPages Test
	* Added Compete Rank/Visists/Unique visits test
	* Added Yahoo Indexed Pages and Backlink Counter
	* Added Google Pagerank test that works again with php 5.2+
	* Refactored all other tests to new structure in the library and
	  added tests for every tests (PHPUnit)
* 2010-10-28
	* Added Youtube Video Views Test that records the number of views of a
	youtube video

* 2010-10-25
	* Enforcing default theme "light" when no or broken theme is set

* 2010-10-23
	* Added Wikio Score test that records the score from wikio.de for a
	specific id

* 2010-10-19
	* Added Test using Vimeo Api that can record number of plays, likes and
	comments of a video
	
* 2010-10-17
	* added night and fancy_dark theme
	* removed grid color from themes cause it wasn’t used

* 2010-10-16
	* Devided Back and Frontend, set your webroot to `/html/` directory! Also
	take care that the data directory change, copy your data files there!
	* Refactored project structure to have one public html directory
	* Refactored theming and added 3 themes!
	* Added Twitter Search API Results counter for recording number of
	twitter followers, mentions and other stuff.
	* Added Google Analytics Data API Test for recording pageViews and
	visits on a google analytics profile
	* Fixed Feedburner Tests by accessing data that is 2 days old instead of
	1 day old which was just 0 all the time

* 2010-10-07
	* made sure a filename for the data files only contains valid characters

* 2010-08-21
	* Added possibility to add display configiration for tests
	* Some tests have `number` as their default display (rollover shows
	chart)
	* chart data is shiftet to minimum to see progress zoomed

* 2010-06-21
	* Fixed bug in Google SERP Test where name of test was set after
	  constructing class and same file used, so test was ignoring interval

* 2010-06-20
	* Added google SERP (Search Engine Results Page) Test that can test on
	  which position your site is on when you search for a term in a country
	  and language, see the example on how to configure it.
	* Also added a very simple and static Log class that logs the results of
	  all tests when in DEBUG_DEBUG or larger, modify your Franling::$debug
	  if you want to surpress the messages.
	* Fixed bug where chart was not rendered when chart title inclueded a
	  quotation mark, now escaped with urlencode

* 2010-06-16
	* Added Test that records the number of facebook group members
	* Fixed Twitterfollowers Regexp
	* Added some documentation for some of the most used Tests

* 2010-06-15
	* Fixed bug when no data available (empty charts)
	* Deleted old charting classes in `lib/chart`

* 2010-06-09
	* Updated all charts to use google chart API instead of own library
	* Added light and dark skin that can be changed by hand

* 2010-05-15
	* Fixed Google Results Count Test using Google Ajax REST API now
	* Fixed Alexa Site Rank test

* 2010-03-06
	* Added Test fro lesercharts.de
	* Fixed Alexa Traffic Rank for country
	* Cron now reports how many tests checked and runned

* 2009-10-17
	* Added Test for Twitter Follower Counting
	+ Added Test for recording Alexa Traffic Rank values
	* Changed code style to Zend Framework coding-guidelines

* 2009-06-19
	* Fixed nothing, just set up the first release on sourceforge.net
	* also put up a small website for franlin on sourceforge
