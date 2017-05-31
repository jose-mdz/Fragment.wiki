These files should be placed directly on the theme folder, and have special usage.

File Name                               | Use
----------------------------------------|---------------------------------------------------
[_head.php](#_headphp--_footphp)        | Automatically included before dispatching a page
[_foot.php](#_headphp--_footphp)        | Automatically included after dispatching a page
[_error.php](#_errorphp)                | Used instead of template when HTTP error occurred
[_include.php](#_includephp)            | Automatically included everywhere

# _head.php & _foot.php
Used on the [Main Dispatch](/menendezpoo/Fragment/wiki/Concepts#main-dispatch) to be included on every dispatch process. Practical to make includes like `register_stylesheet` or `register_script`

#### ⚠️ We strongly suggest not to echo any content on `_head.php` or `_foot.php`
While this may not throw an error, it's considered a bad practice.

**Example 1**: `_head.php`
```php
<?php

   // Register stylesheets
   register_stylesheet('css/my-styles.css');
   register_stylesheet('css/bootstrap.css');
   register_stylesheet('css/plugin.css');

   // Register scripts
   register_script('js/bootstrap.js');
   register_script('js/myscript.js');

```

# _include.php
This file will be included in every call made to the server. Its included in the very initialization process of fragment, right after including the `fragment` [Latte](/menendezpoo/Latte) module.

**⚠️ Warning: Do not echo any content on `_include.php`**. 
Since it's include in the initialization process of the hole application this will lead to errors all over the backend.

**Example 2**: `_include.php`
```php
<?php

   // Initialize our very special code
   $myCode = new CodeModuleByMe();
   $myCode->initializeSomething();

```

# _error.php
Currently, this file is included to the output whenever an HTTP 404 error occurs.

When this page is included, the following globals are included:

Variable Name      |  Type    |  Description
-------------------|----------|----------------
`error-type`       |`string`  | Types of error: `html`
`error-code`       |`number`  | Code of error
`error-description`|`string`  | Description of error


**Example 3**: `_error.php`
```html
<!DOCTYPE html>
<html>
<head>
    <?php head(); ?>
</head>
<body>
    <h1><?=$GLOBALS['error-code']?></h1>
    <p><?=$GLOBALS['error-description']?></p>
</body>
</html>
```