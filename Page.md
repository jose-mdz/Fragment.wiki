This table stores pages of the system.

Pages are composed of fragments.

# Table Structure

Column Name | Type              | Description
------------|-------------------|------------
idpage      |int AUTO_INCREMENT | Id of page
idparent    |int                | Id of parent page
idgroup     |int                | Id of page group
iduser      |int                | Id of owner of the page
guid        |varchar(50)        | GUID of page
key         |varchar(200)       | URL key of page
flags       |int                | Flags of the page
online      |int                | Flag to indicate if page is online
template    |varchar(20)        | Name of template for page
created     |datetime           | Date of creation
modified    |datetime           | Date of modification
title       |varchar(128)       | Title of page
description |varchar(255)       | Description of page
order       |int                | Order of page in parent
sort        |varchar(20)        | Sorting algorithm to use for children
powner      |int                | Permissions of owner
group       |int                | Permissions of group
pother      |int                | Permissions of other
pworld      |int                | Permissions of world

**Flags of the page**

The `flags` field of the database is used for binary flags.

Name        | Value             | Description
------------|-------------------|----------------------------------------------------
Is Home Page|1                  | Indicates the page is the start page or homepage.
In Trash    |1024               | Indicates the page is currently in the trash.


# Page Class

## Static Methods
Name                        | Return value      | Description
----------------------------|-------------------|----------------------------------------------------
`byUrlQ($q:string)`         | Page              | Gets a page by Id or Guid
`generateGUID()`            | string            | Generates a random GUID
`rootPages()`               | Page[]            | Gets the root pages of the site
[`search($options)`](#searchoptions)| PageResult<Page>  | Powerful search of pages

## Methods
Name                        | Return value        | Description
----------------------------|---------------------|----------------------------------------------------
`getAllFragments()`         | `array`             | Returns an associative array with fragment metadata & records
`getAllSettings()`          | `Setting[]`         | Gets the applicable settings (including specified by parent)
`getConfiguration()`        | `string`            | Gets the configuration of the page 
`getConfigurationArr()`     | `array`             | Gets the configuration of the page
`getFragments()`            | `Fragment[]`        | Gets the fragments of the page
`getPages($page = 1)`       | `PageResult<Page>`  | Gets the child pages of the page
`getParent()`               | `Page`              | Gets the parent page 


## `search($options)`
Searches for pages of public access.

This is one of the most powerful tools around in Fragment. Use this method to retrieve pages with different criteria. This method will use the best tools around and use as less resources as possible to bring good results.

**Options**

Option      | Type              | Description
------------|-------------------|------------------------------------------------------
idparent    |number or number[] | Returns the children of the specified page (or pages)
settings    |string[]           | Returns the specified settings of the pages
fragments   |string[]           | Returns the specified fragments of the pages
filters     |filter[]           | Filters the result (See About Filters)
page        |number             | Page Index (Of paginated result) to retrieve
pageSize    |number             | Page Size (Of paginated result), limited by `Page::SEARCH_MAX_PAGESIZE`
sortBy      |sort[]             | Sorts the result (See About SortBy)
randomize   |boolean            | Randomizes the result (Ignores `sortBy`)

**About Fragments**

The `fragments` option is useful to specify what fragments should the page should have loaded by the time the result arrives.

- The `fragments` option must be an array.
- The contents of the array must be the name of the fragments to load.
- Beware that fragments usually contain **large** portions of data. 
- Asking for many fragments may impact the performance of the site.
- The fragments are loaded in an *associative array* property called `fragments`.
- The `fragments` property may be an empty array, but never `null`.

**Fragments Example 1**. Retrieve children of current page with `photos` fragment
```php
<?php

   // Get children with fragment named 'photos'
   $result = Page::search(array(
     'idparent' => $page->idpage,
     'fragments' => array('photos')
   ));

   // Scan result to print fragment contents
   foreach($result['records'] as $page){

     // Check if page has fragment, (It won't if user haven't saved it)
     if(isset($page->fragments['photos'])){

       // Prints the photos fragment
       echo $page->fragments['photos']->value;
     }
   }

```

**About Filters**
<br>Filters may be passed as options to the `search` method, they are useful, powerful ways for delimitating page search through conditions.

Option      | Type              | Default  | Description
------------|-------------------|----------|--------------------------------------------------------------
a           |string             |(Required)| Name of `A` operand (May be name of setting)
operator    |string (optional)  |`=`       | `=`, `!=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `LIKE`, `&`, `|`
b           |string             |(Required)| Value of `B` operand
c           |string (optional)  |          | Value of `C` operand (Applies for: `BETWEEN`, `&`, `|`)
type        |string (optional)  |`string`  | `integer`, `float`, `date`, `datetime`

- The filters represent *comparison* operations where the operands are denominated `A`, `B`, and `C` when operation is ternary. 
- The `A` operator may be the name of a column in the `page` table, or the name of a `setting` related to the `page`. 
- Currently, `B` and `C` operands may be only constants. They can't be names of settings or columns.
- The `type` field is about casting. Because the values of the settings are stored as text in the database, its important to specify the correct `type` of casting so the comparison is performed correctly. 
- Always use `type` casting when comparing non-strings, such as numbers and dates, times and so on.
- If you set the `type` field to `date` or `datetime`, make sure the contents of the setting are in MySQL `date` or `datetime` formats.

To improve readability, you may pass filters as both *associative arrays* or *indexed* arrays. When processing *indexed* arrays, the number of elements in the filter array will be treated as follows:

- **2 elements**: Will be taken as operands `A` and `B` respectively. Operator will be taken as `=`
- **3 elements**: Will be taken as `A`, `operator`, and `B`, respectively.
- **4 elements**: Will be taken as `A`, `operator`, `B` and `C`, respectively.
- **5 elements**: Will be taken as `A`, `operator`, `B`, `C` and `type`, respectively.

**Filters Example 1**. Get pages where the value of the `gadget` setting is equals to `smartphone`
```php
<?php
  // Get pages about smartphones
  $result = Page::search(array(
    'filters' => array(
       array('gadget', 'smartphone')
    )
  ));
```

**Filters Example 2**. Find pages modified after a certain date
```php
<?php
  // Search pages modified after January 1, 2016
  $result = Page::search(array(
    'filters' => array(
       array(
        'a' => 'modified', 
        'operator' => '>', 
        'b' => '2016-01-01', 
        'type' => 'date')
    )
  ));
```

**Filters Example 3**. Filter using B and C operands
```php
<?php
  // Search pages modified between January 1 and 30 of 2016
  $result = Page::search(array(
    'filters' => array(
       array('modified', 'BETWEEN', '2016-01-01', '2016-01-30', 'date')
    )
  ));
```

**Filters Example 4**. Same as example 2, but in indexed array format
```php
<?php
  // Search pages modified after January 1, 2016
  $result = Page::search(array(
    'filters' => array(
       // We pass null as the C operator because it's not needed
       array('modified', '>', '2016-01-01', null, 'date') 
    )
  ));
```
**Filters Example 5**. Several filters concatenates with an `OR` behavior
```php
<?php
  // Get pages about smartphones and pages about smartwatches
  $result = Page::search(array(
    'filters' => array(
       array('gadget', 'smartphone')
       array('gadget', 'smartwatch')
    )
  ));
```

**Filters Example 6**. You can use the `group` special filter for creating an `AND` behavior
```php
<?php
  // Get pages about smartphones of brand apple
  $result = Page::search(array(
    'filters' => array(
       array(
         'group' => array(
           array('gadget', 'smartphone')
         )
       ),
       array(
         'group' => array(
           array('brand', 'apple')
         )
       ),
    )
  ));
```



**About SortBy**

SortBy is composed as strings that indicates how to sort the result of the search. Sorting the result may involve casting as well, when the sort criteria is the name of a setting. 

Specified in the format `field ASC Cast`, splitted by white spaces:

Index       | Content           | Default  | Description
------------|-------------------|----------|--------------------------------------------------------------
0           |Field to sort      |(Required)| Name of the column or setting to order
1           |Sort Direction     |`ASC`     | The keyword `ASC` or `DESC`
2           |Cast Type          |`string`  | Cast type: `integer`, `float`, `date`, `datetime`

SortBy may be passed as a string or an array.

- If passed as a string, string will be taken as the only sort criteria.
- If passed as an array, many sort criteria will be recognized.
- If no direction is specified, `ASC` value will be assumed.
- If no casting is specified, no casting will be performed.
- No casting is necessary for `page` table columns.
- The default sort criteria is `created DESC`.

**SortBy Example 1**. Sort the result by modification date.
```php
<?php

  // Search children of page 100
  $result = Page::search(array(
    'idparent' => 100,
    'sortBy' => 'modified DESC'
  ));

```

**SortBy Example 2**. Sort the result by the value of the setting named `likes`.
```php
<?php

  // Sort by number of likes.
  $result = Page::search(array(
    // Casting to integer is necessary.
    'sortBy' => 'likes DESC integer'
  ));

```


**SortBy Example 3**. Sort the result by `likes` and then the title of the page.
```php
<?php

  // Sort by number of likes.
  $result = Page::search(array(
    'sortBy' => array(
         'likes DESC integer',
         'title ASC'
     )
  ));

```