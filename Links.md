## `href` Attribute

Because the `href` attribute will contain the dynamically generated URL for the identified resource, it will be overridden if added as a shortcode attribute - with **one exception**: linking to an `src`.

Post Link Shortcodes refers to an `src` as the URL to an image, or attachment of any other type.
By default, a `{type}_link` shortcode will use the target's _permalink_ as the URL.  For targets with a featured image, or attachments where you want to create a link to the target's src, simply use the special **`href=src`** attribute pair.  That's it!

E.g. `[attachment_link 5234 href=src text="Download the PDF manual" class="pdf" download]`

This would generate an html anchor with the href pointing to the file URL for the attachment with ID 5234, which might look something like this:
```html
<a href="http://example.com/wp-content/uploads/2015/06/user-manual.pdf" class="pdf" download>Download the PDF manual</a>
```

> Note the keyless/boolean `download` attribute.  This is an HTML5 attribute which modern browsers understand that the target url is to be downloaded, rather than navigated to.  Try it!  Great for file downloads like the above example.


## Link Text / Inner Content

Link text (inner html) is set by either:

**Dynamic**

* `[{type}_link]` defaults to target post title (post title filters are applied)
* `[{type}_archive_link]` defaults to {type} `name` label

**Static** (in order of dominance)
* `[{type}_link]this is link text[/{type}_link]`
* `[{type}_link inner="this is link text"]`
* `[{type}_link text="this is link text"]`

> Link text supports shortcodes.