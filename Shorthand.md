As described in the [[basic usage]], all references to an individual post (of any type) require an identifier.

This is provided either with the `post_id` or `slug` shortcode attributes.

As an alternative, you may also omit this attribute by providing the same value without the attribute name.  
If used, the shorthand value must be the _first keyless_ shortcode attribute if any others are used (eg. boolean attributes).

**Eg:**
```
[post_url hello-world]
```
This would produce the same result as:
```
[post_url slug=hello-world]
```
or
```
[post_url post_id=1]
```