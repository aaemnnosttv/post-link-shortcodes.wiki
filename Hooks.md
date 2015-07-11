## Filters
The following filters are available for controlling and customizing shortcode output.
> Each filter passes at least 2 arguments to the callback, some pass more.  
See the source for more information about each filter.  It's well documented!

* `pls/types` - the post type objects shortcodes will be generated for
* `pls/object` - the target object
* `pls/url` - the target url/src
* `pls/single_text` - inner text for anchor for a single post
* `pls/archive_text` - inner text for anchor for a post archive page
* `pls/link_text` - inner text for anchor
* `pls/inner` - html element's inner html
* `pls/link` - link markup
* `pls/img` - image markup
* `pls/{type}/{request}` - type-request-specific output
* `pls/output` - final returned output
* `pls/output/not_found` - markup to return in the event the target is not found. Default: `''` (empty string)

**Link Attribute Control:**

By default, all html attributes are allowed in link shortcodes.  If you wish to restrict those that can be used, there are 2 filters for doing so.

* `pls/{request}/attributes/allowed` - indexed array of all allowed attribute names.  All others are stripped out with the exception of the primary URL attribute.

* `pls/{request}/attributes/disallowed` - indexed array of attribute names NOT to allow.

> These two filters may be used together.

## Actions
* `pls/conflicts` - Reports shortcodes which were not registered due to an existing shortcode by the same name.  No output is configured for this yet.
