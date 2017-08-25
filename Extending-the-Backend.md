Extending the backend may be a non-trivial task, specially if you are not familiar with the [Latte](/menendezpoo/Latte) technology.

A simple JavaScript intervention to the Backend is an easy task, but extending core functionality usually involves more complex tasks, like defining new entities to be stored in database and managed in the backend.

For this tutorial we will extend the functionality of the backend by adding a "Book" entity, in order to manage, well, books.

We will break this down to the following steps:

- [Defining the plugin files](#defining-the-plugin-files)
- [Adding JavaScript to Backend](#adding-javascript-to-the-backend)
- [Creating the database table](#creating-the-database-table)
- [Defining the Server Side DataRecord](#defining-the-server-side-datarecord)
- [Client the Client Side DataRecord](#defining-the-client-side-datarecord)
- [Defining the Explorer Items](#defining-the-explorer-items)
- [Defining the Explorer Folder](#defining-the-explorer-folder)
- [Handling Explorer Initialization](#handling-explorer-initialization)
- [All Together](#all-together)
- [Give It a Try](#give-it-a-try)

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
        |   
        +--📄 _Book.php
```

The plugin contains two files:

- `my-plugin.php` This is the main entry of the plugin. The file name must match the plugin name.
- `_Book.php` This file contains the `_Book` class that will be defined as our `DataRecord`.

# Adding JavaScript to the Backend
The backend output can be altered by using the `backend_render` hook:
```php
<?php

  /**
   * File: /fragment/plugins/my-plugin/my-plugin.php
   *
   * Render a JavaScript Block on the Backend
   */
  require_once "_Book.php";

  // Hook event
  event_register('backend_render', 'do_extend');

  // Function executed when hook is activated
  function do_extend(){
    ?>
    <script>
      window.addEventListener('load', function(){
        alert("Page loaded!")
      });
    </script>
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

**Insert some books!**
Now manually insert some books in order to have some data to work with. A few books will do.

# Defining the Server Side DataRecord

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

# Defining the Client Side DataRecord
Now its time to declare the record at JavaScript level. 

```JavaScript
/*
 * NOTE: This code must be inside the "window loaded" function
 */

// MANDATORY. Declare _Book class
function _Book(){
    this._recordType = '_Book';
    this._moduleName = 'fragment';
}

// MANDATORY. Inherit from data record
_Book.prototype = new latte.DataRecord();

// MANDATORY. Fields overrider
_Book.prototype.onGetFields = function(){
    return {
        idbook: this.idbook,
           name: this.name
        }
     };

// MANDATORY. Id overrider
_Book.prototype.onGetRecordIdName = function(){
    return 'idbook';
};

// MANDATORY. Override metadata
_Book.prototype.getMetadata = function(){
    return {
        fields:{
            idbook: {
                text: 'Id Of Book',
                readOnly: true
            },
            name: {
                text: 'Name'
            }
        }
    }
};

// MANDATORY: Append class to latte namespace
latte._Book = _Book;

```
⚠️ **Important**. Take note that the elements marked `MANDATORY` are required by the internal Latte engine. They must match with the fields of your **actual record**. For further reference on creating Latte records, check the [Latte Wiki](/menendezpoo/Latte/Wiki)

# Defining the Explorer Items
The explorer items are the individual items inside the explorer folder named "Books"

```JavaScript
// Declare item
function BookExplorer(r){
    this.loadsChildren = false;
    this.loadsChildrenFolders = false;
    if(r) this.record = r;
}

// Extend from ExplorerItem
BookExplorer.prototype = new latte.ExplorerItemDataRecord();

// Name of item
BookExplorer.prototype.getItemForColumn = function(){
    return new latte.LabelItem(this.record.name);
};

// Columns
BookExplorer.prototype.getColumns = function(){ return ['name'] };

// Icon
BookExplorer.prototype.getIcon = function(){ return latte.LinearIcon.list };
```
The structure of the `BookExplorer` item matches a very specific architecture of the `ExplorerItem` class in the Latte framework. Although not documented here, you can infer how to extend simple things. For further reading take a look to [Latte > Wiki > ExplorerItem Overridables](/menendezpoo/Latte/wiki/ExplorerItem-Overridables)

# Defining the Explorer Folder
The explorer folder will show directly on the backend explorer.

```JavaScript
// Declare item
function BooksExplorer(){
    this.loadsChildrenFolders = false;
}

// Extend from ExplorerItem
BooksExplorer.prototype = new latte.ExplorerItem();

// Name
BooksExplorer.prototype.getName = function(){ return "Books" };

// Icon
BooksExplorer.prototype.getIcon = function(){ return latte.LinearIcon.list };

// Children Loader
BooksExplorer.prototype.getChildrenLoader = function(){
    var _this = this;

    // Make call to server's _Book::catalog method
    return (
      new latte.RemoteCall('fragment', '_Book', 'catalog', {})
    ).withHandlers(function(response){

        // Append items to folder
        response.forEach(function(r){
            _this.children.add(new BookExplorer(r))
        });
    });
};

// Column headers
BooksExplorer.prototype.getColumnHeaders = function(){
    return [new latte.ColumnHeader("Name", 100)];
};
```
The structure of the `BooksExplorer` item matches a very specific architecture of the `ExplorerItem` class in the Latte framework. Although not documented here, you can infer how to extend simple things. For further reading take a look to [Latte > Wiki > ExplorerItem Overridables](/menendezpoo/Latte/wiki/ExplorerItem-Overridables)

Note that in this step we are declaring `BooksExplorer` in plural. This is *best practice* in latte for declaring folders of entities.

# Handling Explorer Initialization
We hook to the Explorer initialization to add our "Books" item to the explorer system.

```JavaScript
// Handle Explorer initialization
latte.UaEvents.initializedExplorer.add(function(e){

    // Add the Books item as a root item
    e.addRootItem(new BooksExplorer());

});
```

The code above just handles the explorer initialization using the UaEvents class in Fragment, and adds a *root item* using our `BooksExplorer` class.


# All Together
All the JavaScript code should be placed inside the window load event, by replacing the code specified by the comments.:

```php
<?php

  /**
   * File: /fragment/plugins/my-plugin/my-plugin.php
   *
   * Render a JavaScript Block on the Backend
   */

  require_once "_Book.php";

  event_register('backend_render', 'do_extend');

  function do_extend(){
    ?>
    <script>
      window.addEventListener('load', function(){

         // Place Code: Client Side DataRecord

         // Place Code: Defining the Explorer Items

         // Place Code: Defining the Explorer Folder

         // Place Code: Handling Explorer Initialization

      });
    </script>
    <?php
  }

```

# Give It a Try
Save the files and reload your backend. 

- You should be able to see the "Books" Item in the explorer after all other items.
- Click the "Books" item.
- The books you inserted in the database should be loaded in the items side of the explorer.
- Select a Book.
- You should be able to change the book name by entering the name in the text box and clicking the *Save* button.

