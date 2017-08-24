The backend can be extending by using the `backend_render` hook:

```php
<?php

  event_register('backend_render', 'do_extend');

  function do_extend(){
    echo "<script>" . PHP_EOL;
    echo "alert('This is an extension of the backend!')" . PHP_EOL;
    echo "</script>" . PHP_EOL;
  }

```