Themes are composed by all the files that give the site visual presentation. This files are usually PHP, CSS and JavaScript files. 

Themes are located in the following path of your installation:

`html/themes/name-of-your-theme`

The theme presents `page` objects by using *Templates* which are PHP files with instructions about rendering of pages. A pretty simple template would look like this:

```html+php
<!DOCTYPE html>
<html>
  <?php head(); ?>
  <body>
    <?php page(); ?>
  </body>
</html>
```

**Avoid Declaring `header` Tags**

We encourage Fragment developers to use the `head()` function to avoid misuse or error prone tags.

#Available API on templates

##Global variables
For convenience, there key data is available through the `$GLOBALS` array of PHP.

###`page`
`Page` being rendered.
```php
<!DOCTYPE html>
<html>
  <?php head(); ?>
  <body>
    <h1>$page->title</h1>
  </body>
</html>
```

###`fragments`
Associative Array of `Fragment` objects with fragments of the page. The array is indexed by the `name` property of the `Fragment`.

###`settings`
Associative Array of `Setting` objects with settings of the page. The array is indexed by the `name` property of the `Setting`
