Extending the backend may be a non-trivial task, specially if you are not familiar with the [Latte](/menendezpoo/Latte) technology.

The backend can be extending by using the `backend_render` hook:

# Adding JavaScript to Backend
```php
<?php

  /**
   * File: /fragment/plugins/my-plugin/my-plugin.php
   *
   * Render a JavaScript Block on the Backend
   */

  event_register('backend_render', 'do_extend');

  function do_extend(){
    echo "<script>" . PHP_EOL;
    echo "alert('This is an extension of the backend!')" . PHP_EOL;
    echo "</script>" . PHP_EOL;
  }

```

This simple plugin will add a `<script>` tag to the page of the backend. You can use any code you want to intervene the functionality of the backend.