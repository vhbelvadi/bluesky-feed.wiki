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