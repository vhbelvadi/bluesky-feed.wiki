## Installation and removal

Install this add-on via Composer:

``` bash
composer require vhbelvadi/bluesky-feed
```
To remove it, use Composer again:

``` bash
composer remove vhbelvadi/bluesky-feed
```

For more, please consult the [Statamic docs](https://statamic.dev/addons).

## Features

- Fetch from one Bluesky account site-wide or from multiple Bluesky accounts across different instances of this add-on
- Limit to the last *n* posts (7 by default)
- Disregard replies and only show posts, quotes and reposts (everything is shown by default)
- Disregard everything except original posts
- Show images in posts using a custom tag
- Show details of external links in posts (title and link using custom tags)
- Show verified status (or not)
- Link to the profile in lieu of a follow button (which the Bluesky API currently does not support)
- Cache fetched posts (or not) and for any specified period of time (or 5min by default)