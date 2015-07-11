Depending on what kind of returned information is desired, the right shortcode will need to be used and some attributes may be required.

## URLs `url`
```
[{type}_url {post identifier}]
```
Returns the permalink to the post 

## Links `link`
```
[{type}_link {post identifier}]
```
Returns an HTML anchor using the permalink to the post

## Post Type Archive `archive_url` `archive_link`

```
[book_archive_url]
```

Returns a (`url`|`link`) for the given post type's archive page. 
> Post type must be registered with `has_archive => true`.


## Source URL `src`

> Available for `attachment` and post types which support `thumbnail` only

**Attachments**
Returns the attachment url.
```
[attachment_src 5241]
```
**Featured Images**
Returns the url for the identified post's featured image.
```
[post_src hello-world]
```

> Images sizes are made available by using the `size` shortcode attribute

## Images `img`

Returns an HTML `<img>` element for the identified post's `src`