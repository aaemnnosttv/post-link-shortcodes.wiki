> The following examples assume the default post "Hello World" (ID 1) and page "Sample Page" (ID 2) present in a fresh install of WordPress.

### URL

Get a URL for a given post of any type.

```
[post_url slug=hello-world]
```
Returns the permalink to a `post` with slug `hello-world`.

```
[page_url post_id=2]
```
Returns the permalink to a `page` with the `post_id` of `2` (Sample Page)

### Link (anchor)

Generate an HTML anchor `<a href=""></a>` to a given post of any type.

```
[post_link hello-world]
```
Returns
```html
<a href="{permalink}">Hello World</a>
```

***

```
[page_link sample-page class="btn btn-info" target=_blank]
```
Returns
```html
<a href="{permalink}" class="btn btn-info" target="_blank">Sample Page</a>
```