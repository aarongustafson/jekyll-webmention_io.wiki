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

Other topics you might be interested in:

* **[Configuration](#configuration)** - How to configure yoru installation
* **[Performance Tuning](#performance-tuning-your-build)** - How to speed up (or at least manage) your build time
* **[Debugging](#debugging)** - Print debugging info to the command line