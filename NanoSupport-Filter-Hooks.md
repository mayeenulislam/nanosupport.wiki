> _this page is under construction and soon will be available in all details (inshALLAH)_

## `ns_template_path`
```php
apply_filters( 'ns_template_path', 'nanosupport/' )
```
Override the template directory path.

**Parameters**
* _(string)_ directory name

<br>

## `nanosupport_get_template_part`
```php
apply_filters( 'nanosupport_get_template_part', $template, $slug, $name )
```
Override 3rd party plugin filter template part

**Parameters**
* **`$template`**: _(string)_ page template to call
* **`$slug`**: _(string)_ slug of the page
* **`$name`**: _(string)_ name of the page

<br>

## `nanosupport_copied_content`
```php
apply_filters( 'nanosupport_copied_content', get_post($ticket_id, 'ARRAY_A') )
```
Filter hook to override the default setup for the copied ticket to save as a Knowledgebase doc.

**Parameters**
* _(array)_ The copied post object as an associative array