> Archive url/link shortcodes are only generated for post types which were registered with `has_archive => true`.  By default, none of the built-in post types support archives.  For these examples, we'll use a hypothetical `book` custom post type.

> Note: no post type slug/id is required, only the post type is needed.

### URL

Generate a url to the post type archive.

```
[book_archive_url]
```

### Link

```
[book_archive_link]
```
Returns
```html
<a href="{archive url}">Books</a>
```
where _Books_ is the registered post type `name` label (plural).

> Custom HTML attributes are also possible.