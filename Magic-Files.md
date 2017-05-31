These files should be placed directly on the theme folder, and have special usage.

File Name                     | Use
------------------------------|---------------------------------------------------
[_include.php](#_includephp)  | Automatically included everywhere
_error.php    | Used instead of template when HTTP error occurred
_head.php     | Automatically included before dispatching a page
_foot.php     | Automatically included after dispatching a page

# _include.php

This file is useful for making global includes or calls, like `register_stylesheet` or `register_module`