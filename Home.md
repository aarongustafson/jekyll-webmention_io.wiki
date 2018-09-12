# Jekyll Webmention.io

This gem includes a suite of tools for managing [webmentions](https://indieweb.org/Webmention) in Jekyll, using the [the webmention.io service](https://webmention.io):

* **[Tags](#tags)**
  * [Count of webmentions](#webmention_count) (filterable)
  * [All webmentions](#webmentions) (filterable)
  * [Bookmarks](#webmention_bookmarks)
  * [Likes](#webmention_likes)
  * [Links](#webmention_links)
  * [Posts](#webmention_posts)
  * [Replies](#webmention_replies)
  * [Reposts](#webmention_reposts)
  * [RSVPs](#webmention_rsvps)
  * [Contents for the `head` of your pages](#webmentions_head)
  * [JavaScript enhancements](#javascript-enhancements)
* **[Commands](#commands)** - Send webmentions you’ve made
* **[Generators](#generators)** - Collect webmentions from Webmention.io and gather sites you’ve mentioned

There are also a few [JavaScript enhancement features](#javascript-enhancements) available.

## Supported webmentions

All inbound webmentions of your posts are collected (see below for [info on adding pages & collections into the mix](#whats-checked)). The following are able to be distilled and handled separately:

* bookmarks,
* links,
* likes,
* posts,
* replies,
* reposts, and
* RSVPs.