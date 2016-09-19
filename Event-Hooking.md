Fragment plugins allows you to hook to system events.

Event Name                   | Cancellable | Occurs
-----------------------------|-------------|------------------------------------
after_page_load              | No          | After `$page` object has loaded
after_render_head            | No          | After `head()` ends printing
after_page_load              | No          | Before `$page` object is loaded
before_render_head           | No          | Before `head()` starts printing

