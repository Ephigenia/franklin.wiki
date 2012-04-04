## GitHub\UserInfo

This test can track data of a github user. You can use this to track the number of followers, following users or public repositories of a single github user. The username can also be a organsiation’s name. This test uses SSL.

### Parameters

* `username` (string)  
	github username or organisation name
* `key` (string, [`followers`, `following`, `public_repo`, `public_gist`])  
	The name of the metric of this user which should be tracked.
	
### Example

	array(
		'test' => 'GitHub\UserInfo',
		'config' => array(
			'username' => 'ephigenia',
			'key' => 'followers',
		),
	),

## GitHub\RepoInfo

This test records information like te number of forks, open issues, watchers or size of a github repository. The `sloc` key also tracks the total number of code lines in the repository.

### Parameters

* `username` (string)  
	github username or organisation
* `repository` (string)  
	name of the repository
* `key` (string, [`open_issues`, `watchers`, `forks`, `size`, `sloc`])  
	The name of the metric of the repository which should be track.
	
### Example

	array(
		'test' => 'GitHub\UserInfo',
		'config' => array(
			'username' => 'ephigenia',
			'repository' => 'franklin',
			'key' => 'size',
		),
	),