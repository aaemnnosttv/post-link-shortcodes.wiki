## Basic Formula

All Post Link Shortcodes follow the same basic formula:

```
[{type}_{request} {post identifier} {optional: control attributes} {optional: html attributes}]
```

**`type`** : the post type name.  See [Reserved Post Types](http://codex.wordpress.org/Function_Reference/register_post_type#Reserved_Post_Types) for a list of the built-in post types that are available out of the box.  By default, only types which are registered with `show_ui => true` are made available.  This is configurable via the `pls/types` filter.

**`request`** : possible values are:

- `url`
- `link`
- `archive_url` (post types registered with `has_archive => true` only)
- `archive_link` (post types registered with `has_archive => true` only)
- `src` (`attachment` and post types that support `thumbnail` only)
- `img` (`attachment` and post types that support `thumbnail` only)

**`post identifier`**  
Identifies which post you are targeting.  Available attributes: `post_id` or `slug` (`post_name`)  
`post_id` is the most reliable, as the slug can be changed, however slugs are more readable.  
You may also use a [[shorthand syntax|shorthand]] for the post identifier.  
> _Not required for_ `archive` _targets_

**`control attributes`** (optional)

A few attributes are reserved for controlling the returned output:

- `post_id`
- `slug`
- `inner` or `text`
- `size` (`src` requests only)

**`html attributes`** (optional)

Any non-reserved attribute will be added to the HTML element for those requests which generate HTML.
> Note: For hyphenated HTML attributes, use an underscores in the attribute name in place of hyphens.  Shortcodes are known to have problems with hyphens in the attribute name (values are fine).  The underscore will be converted to a hyphen.

