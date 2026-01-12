This add-on is not intended to provide an opinionated ‘look’ to the Bluesky feed. Instead it gives you all the options you might need to display such a feed in a manner you see fit. In other words, you get to style it or even keep it plain text.

Use the options and tags below to see what is possible and what you might need. The only compulsory tag is `{{ handle }}` but the add-on does not break if you do not provide it. It simply falls back to the @bsky.app account instead. All other tags have sensible defaults.

## Options

This add-on provides a number of useful options best presented in a glanceable table:

| **Option** | **Default** | **Values**           | **Description**                                                |
|:-----------|:------------|:---------------------|:---------------------------------------------------------------|
| handle     | bsky.app    | Various              | Provide a handle without the ‘@’                               |
| limit      | 7           | Any number           | —                                                              |
| cache      | `false`     | `true` `false` `###` | Set `true` for a 5 min cache, or provide the number of seconds |
| replies    | `true`      | `true` `false`       | Include replies in the feed?                                   |
| images     | `true`      | `true` `false`       | Fetch and prepare images? (see tags below)                     |
| external   | `true`      | `true` `false`       | Fetch and prepare external links? (see tags below)             |
| only_posts | `false`	   | `true` `false`       | Only show original posts, no reposts, replies or quotes        |
| boost      | `false`     | `true` `false`       | See [edge cases](https://github.com/vhbelvadi/bluesky-feed#edge-cases) |

The options displayed above are to be set within templates. But in each case an option `foo` can also be set in the `.env` file as `BLUESKY_FOO` as well. It is recommended, unless you prefer to set up multiple different feeds, that you set your options in your `.env` file to make both options and templates simpler.

## Tags

As in the above minimal set-up template, this add-on provides the two scopes `{{ bluesky }} ... {{ /bluesky }}` and `{{ items }} ... {{ /items }}` to make possible the use of a couple of tags:

| **Tag**                      | **Scope**        | **Description**                                                               |
|:-----------------------------|:-----------------|:------------------------------------------------------------------------------|
| `{{ handle }}`               | `{{ bluesky }}`  | Displays the handle                                                           |
| `{{ count }}`                | `{{ bluesky }}`  | Displays the limit                                                            |
| `{{ follow_url }}`           | `{{ bluesky }}`  | Displays a link to the Bluesky profile<sup>*</sup>                            |
| `{{ verified }}`             | `{{ bluesky }}`  | Is `true` for verified accounts                                               |
| `{{ name }}`                 | `{{ bluesky }}`  | Displays the account name                                                     |
| `{{ description }}`          | `{{ bluesky }}`  | Displays the profile bio                                                      |
| `{{ text }}`                 | `{{ items }}`    | Displays the original or reposted post content                                |
| `{{ type }}`                 | `{{ items }}`    | Returns `post`, `repost`, `reply` or `quote` type                             |
| `{{ url }}`                  | `{{ items }}`    | Link to the post                                                              |
| `{{ date }}`                 | `{{ items }}`    | Date and time when an original or reposted post was made                      |
| `{{ original:handle }}`      | `{{ items }}`    | The handle of the poster to whom this post was in reply, quoting or reposting |
| `{{ images }}`               | `{{ items }}`    | Block/scope for displaying images (no images are shown by default)            |
| `{{ thumb }}`                | `{{ images }}`   | URL of the image in original posts and reposts                                |
| `{{ alt }}`                  | `{{ images }}`   | Alt text of the image                                                         |
| `{{ external }}`             | `{{ items }}`    | Block/scope for displaying external links                                     |
| `{{ external:url }}`         | `{{ external }}` | URL to the external page                                                      |
| `{{ external:title }}`       | `{{ external }}` | Title of the external page                                                    |
| `{{ external:description }}` | `{{ external }}` | Description of the external page                                              |
| `{{ original:text }}`        | `{{ items }}`    | Displays the content belonging to a quoted post                               |
| `{{ original:avatar }}`      | `{{ items }}`    | Displays the avatar belonging to a quoted post                                |
| `{{ original:date }}`        | `{{ items }}`    | Displays the date of a quoted post                                            |
| `{{ original:thumb }}`       | `{{ items }}`    | Displays the image belonging to a quoted post                                 |

<sup>*</sup>Since Bluesky does not allow API-led follow buttons (yet), this is the next best thing.

**NB** The `{{ original:poster }}` tag has `{{ original:handle }}` as an alias.

For more about these tags, please see the example templates provided.