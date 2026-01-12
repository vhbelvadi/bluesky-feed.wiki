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

## Minimal set-up

Once this add-on is installed, you can use it right away in a template:

```
{{ bluesky }}
	{{ items }}
		{{ text }}
	{{ /items }}
{{ /bluesky }}
```

Of course this will not *look* good, and the styling is always going to be up to you, but what this template does is display seven of the latest posts from the official @bsky.app account.

Nobody really wants that, so to set it up with your own account @myaccount.bsky.social you can either supply the handle in the template or via the `.env` file. In your template specify the `handle` and `limit` parameters:

```
{{ bluesky handle="myaccount.bsky.social" limit="4" }}
	{{ items }}
		{{ text }}
	{{ /items }}
{{ /bluesky }}
```

Alternatively, you can specify these in your `.env` file found at the root of your Statamic installation:

```
BLUESKY_HANDLE=myaccount.bluesky.com
BLUESKY_LIMIT=4
```

This can be especially helpful if you want to display the the same bluesky feed at multiple different places across your site. It can also be helpful as your own fallback. **The parameters specified in the template take precedence over those set in the `.env` file** which means you can set up multiple feeds for multiple accounts with different limimts (and other options) across your site with ease while also having your own sensible fallbacks.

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