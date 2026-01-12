Bluesky is a social media website built on the Authenticated Transfer Protocol (Atproto), a decentralized protocol for large-scale social web applications. In the spirit of an open web where users keep control of their data, Atproto-based apps like Bluesky allow users permanent decentralized identifiers (DIDs) for their accounts which preserves their social graphs independent of the social platforms (app views) on which they engage. Users can further own their data by [hosting their own PDS](https://vhbelvadi.com/bluesky-atproto-pds).

**This add-on lets you fetch the latest posts from a Bluesky account – the Bluesky feed of that account – and display it on your Statamic-powered website.** It fetches data from Bluesky and prepares a number of antlers tags for use in your templates, which you can use as simply (plain text) or extensively (replicating the Bluesky feed) as you prefer. Note that all styling is up to you, so you can make it look almost exactly like Bluesky itself or, better yet, make it harmoious with your own website.

## Features

- Fetch from one Bluesky account site-wide or from multiple Bluesky accounts across different instances of this add-on
- Limit to the last *n* posts (7 by default)
- Disregard replies and only show posts, quotes and reposts (everything is shown by default)
- Disregard everything except original posts
- Show images in posts using a custom tag
- Show details of external links in posts (title and link using custom namespace)
- Show details of quoted posts (using custom namespace)
- Show verified status &#x2713;
- Link to the profile in lieu of a follow button (which the Bluesky API currently does not support)
- Cache fetched posts (or not) and for any specified period of time (or 5min by default)

## Live demo

There is a live demo available for this add-on which, to some extent, draws on the original Bluesky feed as an attempt to show the complete feature set of this add-on. Note, however, that depending on what recent posts the account in the demo page has made, not all features may be visible immediately.

### [View live demo &rarr;](https://vhbelvadi.com/bluesky-feed)

The raw code powering the live demo is also available but is not plug-and-play since it uses Tailwind CSS classes. However, it should be a short step away from usage if you strip away some of those classes or install Tailwind yourself.

[View raw code for live demo &rarr;](https://gist.github.com/vhbelvadi/ccb59db0430c5c555247846c7a449249)