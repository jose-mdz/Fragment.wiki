Fragment plugins allows you to hook to system events.

Event Name                   | Cancellable | Occurs
-----------------------------|-------------|------------------------------------
after_page_load              | No          | After `$page` object has loaded
after_render_head            | No          | After `head()` ends printing
after_scripts_print          | No          | 
after_settings_print         | No          |
after_theme_choose           | No          | After the theme is selected
before_page_load             | No          | Before `$page` object is loaded
before_render_head           | No          | Before `head()` starts printing
before_scripts_print         | No          | 
before_settings_print        | No          |
before_theme_choose          | No          | Before the theme is selected
dispatch_initialized         | No          | Dispatcher has been initialized


##before_theme_choose
You can use this event to alter the way Fragment chooses a theme. You just have to alter the `$GLOBALS['fragment-theme']` variable.

