Extending the backend may be a non-trivial task, specially if you are not familiar with the [Latte](/menendezpoo/Latte) technology.

A simple JavaScript intervention to the Backend is an easy task, but extending core functionality usually involves more complex tasks, like defining new entities to be stored in database and managed in the backend.

For this tutorial we will extend the functionality of the backend by adding a "Book" entity, in order to manage, well, books.

We will break this down to the following steps:

- [Defining the plugin files](#defining-the-plugin-files)
- [Adding JavaScript to Backend](#adding-javascript-to-the-backend)
- [Creating the database table](#creating-the-database-table)
- [Defining the DataRecord](#defining-the-datarecord)
- Client side DataRecord
- Defining the ExplorerItem
- Defining the ExplorerItemDataRecord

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
    ?>
    window.addEventListener('load', function(){
      alert("Page loaded")!
    });
    <?php
  }

```

This simple plugin will add a `<script>` tag to the page of the backend. You can use any code you want to intervene the functionality of the backend.

# Creating the Database Table
In order to avoid interference with fragment tables, it is an established *best practice* to prepend an underscore `_` to the table name.

Since we are managing books, we will create a very simple table named `_book`

Column Name | Type       | Extra
------------|------------|---------------
idbook      |int         |auto_increment
name        |varchar(50) | -

Because of Latte ways of doing things, it is important to define the `idbook` field as *auto_increment*.

# Defining the DataRecord

The DataRecord is the class that will support the server side data functionality of the entity.

```php
<?php

  /**
   * File: /fragment/plugins/my-plugin/_Book.php
   *
   * _Book Entity
   */

  class _Book extends DataRecord {

    //MANDATORY. Columns of the table
    public $idbook, $name;

    /**
     * MANDATORY. Gets the names of the table for SQL
     * @return array()
     */
    public static function all($t = "_book"){ return array(
        "$t.idbook AS '$t.idbook'",
        "$t.name AS '$t.name'"
    ); }

    /**
     * MANDATORY. Gets the name of the table
     * @return string
     */
    public static function gettable(){ return "_book"; }

    /**
     * MANDATORY. Gets the name of the key who is auto_increment
     * @return array()
     */
    public function getAutoKey(){ return array( "idbook" => $this->idbook ); }

    /**
     * MANDATORY. Gets the names of the keys who are not auto_increment
     * @return array()
     */
    public function getKeys(){ return array(  ); }

    /**
     * MANDATORY. Gets the names of all the fields in the table
     * @return array()
     */
    public function getFields(){ return array(
        'idbook' => $this->idbook,
        'name' => $this->name
    ); }
    public function getModule(){ return 'fragment'; }

    /**
     * MANDATORY. Gets a value indicating if the record is currently inserted
     * @return boolean
     */
    public function isInserted(){ return isset($this->idbook); }

    /**
     * Gets the full catalog of books
     * @remote
     * @return _Book[]
     */
    public static function catalog(){
        return DL::arrayOf('_Book', "
            SELECT #COLUMNS
            FROM _book
        ");
    }
}
```
⚠️ **Important**. Take note that the elements marked `MANDATORY` are required by the internal Latte engine. They must match with the fields of your **actual database table**.


