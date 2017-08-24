Extending the backend may be a non-trivial task, specially if you are not familiar with the [Latte](/menendezpoo/Latte) technology.

A simple JavaScript intervention to the Backend is an easy task, but extending core functionality usually involves more complex tasks, like defining new entities to be stored in database and managed in the backend.

For this tutorial we will extend the functionality of the backend by adding a "Book" entity, in order to manage, well, books.

We will break this down to the following steps:

- [Defining the plugin files](#defining-the-plugin-files)
- [Adding JavaScript to Backend](#adding-javascript-to-the-backend)
- [Creating the database table](#creating-the-database-table)
- Defining the DataRecord

# Defining the plugin files
This plugin will use two files: 

```
+--📁 fragment
  |
  +--📁 plugins
     |
     +--📁 my-plugin
        |
        +--📄 my-plugin.php
        +--📄 _Book.php
```

# Adding JavaScript to the Backend
The backend output can be altered by using the `backend_render` hook:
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

# Creating the Database Table
In order to avoid interference with fragment tables, it is a established *best practice* to prepend an underscore `_` to the table name.

Since we are managing books, we will create a very simple table named `_book`

Column Name | Type | Extra
------------+------+------
idbook      |int   |auto_increment
name        |varchar(50)| 

sddsdfsfd
