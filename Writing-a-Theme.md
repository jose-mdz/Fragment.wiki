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

