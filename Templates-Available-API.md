When writing a template you have access to a inherent API that allows you to handle and control the HTML output of the page.

**Global Variables**

Name                         | Type          | Description
-----------------------------|---------------|-------------
[`$config`](#config)         |`array`        | Configuration of the page
[`$fragments`](#fragments)   |`array`        | Fragments of page 
[`$fragment_theme`](#fragment_theme)|`string`       | Name of theme in use
[`$page`](#page)             |[Page](/menendezpoo/Fragment/wiki/Page)|The page being rendered
[`$parent`](#parent)         |[Page](/menendezpoo/Fragment/wiki/Page)|The parent of page being rendered
[`$settings`](#settings)     |`array`        |Settings of the page
[`$settings_json`](#settings_json)|[Page](/menendezpoo/Fragment/wiki/Setting)| Settings Configuration
[`$template`](#template)     |`string`       | Template being used for dispatch



**Functions**

Name                                  | Returns       | Description
--------------------------------------|---------------|-------------
[`fragment($key)`](#fragmentkey)      | void          | Renders the given fragment
[`fragments`](/)                      | void          | Renders all the fragments of the page
[`head()`](/)                         | void          | Renders tags for <head>
[`heading()`](/)                      | void          | Renders the heading title `<h1>`
[`page()`](/)                         | void          | Renders the page (`heading`, `fragments`, `scripts`)
[`register_stylesheet($path)`](/)     | void          | Registers a stylesheet for rendering
[`register_script($path)`](/)         | void          | Registers a script file for rendering
[`register_script_source($script)`](/)| void          | Registers JavaScript to be executed
[`register_module($name)`](/)         | void          | Registers a [Latte](/menendezpoo/Latte) module on the page
[`scripts`](#)                        | void          | Renders the scripts of the document
[`styles`](#)                         | void          | Renders the styles of the document

# Global variables
For convenience, there key data is available through the `$GLOBALS` array of PHP.

## `$config`
The [configuration of the page](https://github.com/menendezpoo/Fragment/wiki/Page-Configuration) as an associative array. The configuration of a page is a JSON object stored in the `settings` table.

You may change page configuration using the "Configuration" tab when the page is selected in the backend explorer.

```html
<!DOCTYPE html>
<html>
  <body>
    <h1>This is the Page Configuration</h1>
    <pre>
    <? var_export($config); ?>
    </pre>
  </body>
</html>
```

## `$fragments`
Associative Array of [Fragment](/menendezpoo/Fragment/wiki/Fragment) objects with fragments of the page. The array is indexed by the `name` property of the `Fragment`.

**Example 1**. Get a fragment named `product-photos` and print its value.
```php
// Gets the gallery fragment
$gallery = $fragments['product-photos']['record'];

// Print the fragment
echo $gallery->value;
```

## `$fragment_theme`
This variable has the name of the theme being used to dispatch the page.

**Example 1**. Print theme in use.
```html
<!DOCTYPE html>
<html>
  <body>
    <h1>Theme in Use</h1>
    <p>This page is rendered using the theme: <?=$fragment_theme?></p>
  </body>
</html>
```

## `$page`
[Page](/menendezpoo/Fragment/wiki/Page) being rendered.

**Example 1**. Print page title.
```html
<!DOCTYPE html>
<html>
  <body>
    <h1><?=$page->title?></h1>
  </body>
</html>
```

## `$parent`
Parent of the [Page](/menendezpoo/Fragment/wiki/Page) being rendered. This variable will be null if page being dispatched is home.

**Example 1**. Print title of parent.
```html
<!DOCTYPE html>
<html>
  <body>
    <h1><?=$page->title?></h1>
    <p>My parent is: <?=$parent->title?></p>
  </body>
</html>
```

## `$settings`
Associative Array of `Setting` objects with settings of the page. The array is indexed by the `name` property of the `Setting`.

**Example 1**. Assume this is the configuration of the page.
```json
{
 "settings": [
  {
   "key": "device-type",
   "name": "Device Type",
   "type": "string" 
  },
  {
   "key": "brand",
   "name": "Brand Name",
   "type": "string"
  }
 ]
}
```
This is the code that could happen in the template:
```html
<!DOCTYPE html>
<html>
  <body>
    <h1><?=$page->title?></h1>
    <p>This is an article about: <?=$settings['device-type']->value?></p>
  </body>
</html>
```
## `$settings_json`
This object contains all the settings of the page, including those who were inherited from a parent page, even if there is no value for the setting.

**Example 1**. Print all the settings of the page.
```php
// Scan settings in json
foreach($settings_json as $json){

  // Key of setting (i.e., "brand")
  $key = $json['key'];

  // Get value
  if(isset($settings[$key])){
    $value = $settings[$key]->value;
  }else{
    $value = "(none)";
  }

  // Print setting and value
  echo $json['name'] . ' = ' . $value;

}
```

## `$template`
Contains the name of the template being used to dispatch the page.

**Example 1**. Print the template in use.
```html
<!DOCTYPE html>
<html>
  <body>
    <h1><?=$page->title?></h1>
    <p>Template being used: <?=$template?></p>
  </body>
</html>
```

# Functions

### `fragment($key)`
Prints the fragment of the specified key (if present on `$fragments` array). 
- Fragments are printed as a `<div>`, unless the tag specified in the page configuration says otherwise.
- The class `fragment` along with the fragment's `key` is attached as a class of the element.

e.g.
```html
<!-- Rendered fragment of key: "body" -->
<div class="fragment body">
 <!-- Contents of the fragment go here -->
</div>
```

## `fragment($key)`

## `head()`
Prints the following tags:
- `<title>` for title of page
- `<meta http-equiv="Content-Type">` for UTF-8 encoding
- `<script>` for Google Analytics Account

## `page()`
Prints the following tags:
- `<h1>` with title of page
- `<tag>` for each fragment of page (calls `fragment($key)` function)

## `register_script($path, $relative)`
Registers a script path to be rendered at the bottom of the body.

## `register_script_source($path)`
Registers script code to be rendered at the bottom of the body.

## `register_stylesheet($path, $relative)`
Registers a stylesheet to be rendered in the head of the document.

## `scripts()`
