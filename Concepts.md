- Ownership
- GUIDs

# Main Dispatch
This is the process that Fragment uses to send a rendered page to the user agent. The process executes the following tasks in order:

Order |Process Executed                      | Event Raised
------|--------------------------------------|--------------
1     |                                      | `dispatch_initialized`
2     | Check URI for page name              |  
3     |                                      | `before_settings_load`
4     | Load Global Settings                 |   
5     |                                      | `after_settings_load`
6     | If no page name in URI, get `home` from settings|
7     |                                      | `before_theme_choose`
8     | If no `$GLOBALS[fragment-theme]`, load it from settings|
9     |                                      | `after_theme_choose`
10    |                                      | `before_page_load`
11    | Load [Page](/menendezpoo/Fragment/wiki/Page) record|
12    |                                      | `after_page_load`
13    | If no page was loaded, or its offline (and you can't view it) Dispatch Error| 
13.1  | (If error)                           | `before_dispatch_error`
13.2  | Include `_error.php` if present      | `before_dispatch_error`
13.3  | (If error)                           | `after_dispatch_error`
13.4  | (Jumps to `dispatch_finalized`)      | 
14    | Load `$GLOBALS[parent]`| 
15    | Load `$GLOBALS[fragments]`| 
16    | Load `$GLOBALS[settings]` (With page settings)| 
17    | Load `$GLOBALS[settings_json]`| 
18    | Load `$GLOBALS[config]`| 
19    | Load `$GLOBALS[template]`| 
20    |                                      | `before_head_include` (Cancellable)
21    | Include `_head.php` if existent| 
22    |                                      | `after_head_include` 
23    |                                      | `before_template_include` (Cancellable)
24    | Include theme template| 
25    |                                      | `after_template_include` 
26    |                                      | `before_foot_include` (Cancellable)
27    | Include `_foot.php` if existent| 
28    |                                      | `after_foot_include`
29    |                                      | `dispatch_finalized`