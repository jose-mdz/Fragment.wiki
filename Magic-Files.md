These files should be placed directly on the theme folder, and have special usage.

File Name                     | Use
------------------------------|---------------------------------------------------
[_include.php](#_includephp)  | Automatically included everywhere
[_error.php](#_errorphp)      | Used instead of template when HTTP error occurred
[_head.php](#_headphp)        | Automatically included before dispatching a page
[_foot.php](#_footphp)        | Automatically included after dispatching a page

# _include.php
This file is useful for making global includes or calls, like `register_stylesheet` or `register_module`

# _error.php
Currently, this file is included to the output whenever an HTTP 404 error occurs.

When this page is included, the following globals are included:

Variable Name      |  Type    |  Description
-------------------|----------|----------------
`error-type`       |`string`  | Types of error: `html`
`error-code`       |`number`  | Code of error
`error-description`|`string`  | Description of error

# _head.php
Used on the Main Dispatch
