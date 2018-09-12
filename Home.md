# Jekyll Webmention.io

This gem includes a suite of tools for managing [webmentions](https://indieweb.org/Webmention) in Jekyll, using the [the webmention.io service](https://webmention.io):

* **[Tags](/aarongustafson/jekyll-webmention_io/wiki/Tags)**
  * [Count of webmentions](/aarongustafson/jekyll-webmention_io/wiki/webmention_count) (filterable)
  * [All webmentions](/aarongustafson/jekyll-webmention_io/wiki/webmentions) (filterable)
  * [Bookmarks](/aarongustafson/jekyll-webmention_io/wiki/webmention_bookmarks)
  * [Likes](/aarongustafson/jekyll-webmention_io/wiki/webmention_likes)
  * [Links](/aarongustafson/jekyll-webmention_io/wiki/webmention_links)
  * [Posts](/aarongustafson/jekyll-webmention_io/wiki/webmention_posts)
  * [Replies](/aarongustafson/jekyll-webmention_io/wiki/webmention_replies)
  * [Reposts](/aarongustafson/jekyll-webmention_io/wiki/webmention_reposts)
  * [RSVPs](/aarongustafson/jekyll-webmention_io/wiki/webmention_rsvps)
  * [Contents for the `head` of your pages](/aarongustafson/jekyll-webmention_io/wiki/webmentions_head)
  * [JavaScript enhancements](/aarongustafson/jekyll-webmention_io/wiki/JavaScript-Enhancements)
* **[Commands](/aarongustafson/jekyll-webmention_io/wiki/Commands)** - Send webmentions you’ve made
* **[Generators](/aarongustafson/jekyll-webmention_io/wiki/Generators)** - Collect webmentions from Webmention.io and gather sites you’ve mentioned

Other topics you might be interested in:

* **[Configuration](/aarongustafson/jekyll-webmention_io/wiki/Configuration)** - How to configure yoru installation
* **[Performance Tuning](/aarongustafson/jekyll-webmention_io/wiki/Performance-Tuning)** - How to speed up (or at least manage) your build time
* **[Debugging](/aarongustafson/jekyll-webmention_io/wiki/Debugging)** - Print debugging info to the command line

## Supported webmentions

All inbound webmentions of your posts are collected (see below for [info on adding pages & collections into the mix](/aarongustafson/jekyll-webmention_io/wiki/Configuration#whats-checked)). The following are able to be distilled and handled separately:

* bookmarks,
* links,
* likes,
* posts,
* replies,
* reposts, and
* RSVPs.