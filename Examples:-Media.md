By default, `src` and `img` [[request types]] are registered for the `attachment` post type, as well as any other post type which supports `thumbnail`, ([Post Thumbnails](https://codex.wordpress.org/Post_Thumbnails) aka "Featured Image").

## `url` / `src`

The `url` request type returns the permalink to the identified post. For attachments, this will return the url for the attachment page.  More often than not, this is probably not what is desired.  Rather than breaking convention for attachments, there is a dedicated request type for fetching an image/attachment's url: `src`.

## Getting the URL for an image

```
[attachment_src 5231]
```
Returns the url to the attachment with ID `5231`.  Defaults to the url for the full size.

```
[post_src hello-world]
```
Returns the URL for the featured image set on the _Hello World_ post, if any where `post` could be any post type which supports `thumbnail`.

## Getting the URL for an attachment (of any type)
```
[attachment_src post_id=5231]
```

## HTML Images

Image HTML is generated using the `img` request type.  Because images require an `src`, image requests are treated similarly to `src` request types.

```
[attachment_img 5231]
```
Returns HTML like:
```html
<img src="{image url}">
```

## Image Sizes

Use the reserved `size` attribute for `src` type requests
```
[attachment_src 5231 size=thumbnail]
```
Returns the url to the `thumbnail` image size, where `size` can be any registered image size.

## Linking to an `src`

By default, a `link` request type uses the permalink for the anchor's `href`.  To link to an image/attachment's `src` instead, simply set **`href=src`**.