Themes are composed by all the files that give the site visual presentation. This files are usually PHP, CSS and JavaScript files. 

Themes are located in the following path of your installation:

`html/themes/name-of-your-theme`

The theme presents `page` objects by using *Templates* which are PHP files with instructions about rendering of pages. A pretty simple template would look like this:

```html+php
<!DOCTYPE html>
<html lang="<?php lang(); ?>">
  <?php head(); ?>
  <body>
    <?php body(); ?>
  </body>
</html>
```