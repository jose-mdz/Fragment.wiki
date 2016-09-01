Themes are composed by all the files that give the site visual presentation. This files are usually PHP, CSS and JavaScript files. Themes are located in the following path of your installation:

`/fragment/themes/name-of-your-theme`

The theme presents `page` objects by using *Templates* which are PHP files with instructions about rendering of pages. A pretty simple template would look like this:

```html
<!DOCTYPE html>
<html>
  <head>
    <?php head(); ?>
  </head>
  <body>
    <?php page(); ?>
  </body>
</html>
```

**⚠️ Collision on `<head>` tags**
<br>We **strongly** suggest to review the `head()` specification to avoid tag collision or misuse.

#Available API on templates

##Global variables
For convenience, there key data is available through the `$GLOBALS` array of PHP.

###`page`
`Page` being rendered.
```html
<!DOCTYPE html>
<html>
  <body>
    <h1><?=$page->title?></h1>
  </body>
</html>
```

###`fragments`
Associative Array of `Fragment` objects with fragments of the page. The array is indexed by the `name` property of the `Fragment`.

###`settings`
Associative Array of `Setting` objects with settings of the page. The array is indexed by the `name` property of the `Setting`

###`config`
Associative Array containing the configuration of the page.

##Functions

###`fragment($key)`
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

###`head()`
Prints the following tags:
- `<title>` for title of page
- `<meta http-equiv="Content-Type">` for UTF-8 encoding
- `<script>` for Google Analytics Account

###`page()`
Prints the following tags:
- `<h1>` with title of page
- `<tag>` for each fragment of page (calls `fragment($key)` function)

###`register_stylesheet($path)`
Registers a stylesheet to dump in head