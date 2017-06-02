- Theme Folder
- The Dispatch
- Register Stylesheets and Scripts
- Templates
  - Example 1: Loading Options
  - Example 2: Loading List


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

Of course, the not-very-exciting output would be something like this:
```html

<!DOCTYPE html>
<html>
<head>
  <title>Home</title>
  <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
</head>
<body>
 <h1>Home</h1>
 <div class="fragment body">Lorem Ipsum</div>
</body>
</html>
```

**⚠️ Collision on `<head>` tags**
<br>We **strongly** suggest to review the `head()` specification to avoid tag collision or misuse.

# Templates
Templates are PHP documents that are used to render a specific page. You may have as many templates as you want in your theme, and the name of the template must match the one in the `page` record on the database.

# Main Dispatch
The Dispatch is the process of printing out HTML to form a page. This process is called automatically every time a web page is requested. 

The `.htaccess` of the default Fragment installation declares that **every resource that is not physically present** will be sent to *the dispatch*.

When writing a template you have access to a inherent API that allows you to handle and control the HTML output of the page.

Read more about the [Main Dispatch](/menendezpoo/Fragment/wiki/Concepts#main-dispatch)
