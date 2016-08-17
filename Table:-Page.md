This table stores pages of the system.

Pages are composed of fragments.

#Table Structure

Column Name | Type              | Description
------------|-------------------|------------
idpage      |int AUTO_INCREMENT | Id of page
idparent    |int                | Id of parent page
idgroup     |int                | Id of page group
iduser      |int                | Id of owner of the page
guid        |varchar(50)        | GUID of page
key         |varchar(200)       | URL key of page
trash       |int                | Flag to indicate if page is in trash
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

#Page Class

##`search($page)`
Searches for pages of public access.

This is one of the most powerful tools around in Fragment. Use this method to retrieve pages with different criteria. This method will use the best tools around and use as less resources as possible to bring good results.

**Options**

Option      | Type              | Description
------------|-------------------|------------------------------------------------------
idparent    |number or number[] | Returns the children of the specified page (or pages)
settings    |string[]           | Returns the specified settings of the pages
fragments   |string[]           | Returns the specified fragments of the pages
filters     |filter[]           | Filters the result using the specified `filter`
page        |number             | Page Index (Of paginated result) to retrieve
pageSize    |number             | Page Size (Of paginated result), limited by `Page::SEARCH_MAX_PAGESIZE`
sortBy      |string             | Sorts by the specified field. If no a field of `page` table, setting will be used.

**Filter**
<br>Filters may be passed as options to the `search` method. Filters are translated as `WHERE` clauses on a query. They are passed as non-associative arrays for code readability.

Option      | Type              | Default  | Description
------------|-------------------|----------|--------------------------------------------------------------
a           |string             |(Required)| Name of A operand (May be name of setting)
operator    |string             |`=`       | `=`, `!=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `LIKE`, `&`, `|`
b           |string             |(Required)| Name of B operand
c           |string (optional)  |          | Name of C operand (Applies for: `BETWEEN`, `&`, `|`)
type        |string (optional)  |`float`   | `integer`, `float`, `date`, `datetime`

**Example 1**. Filter by a page value
```php
<?php
  
  // Search pages modified after January 1, 2016
  $result = Page::search(array(
    'filters' => array(
       array('modified', '>', '2016-01-01')
    )
  ));
```

**Example 2**. Filter using B and C operands
```php
<?php
  
  // Search pages modified between January 1 and 30 of 2016
  $result = Page::search(array(
    'filters' => array(
       array('modified', 'BETWEEN', '2016-01-01', 'c' => '2016-01-30')
    )
  ));
```

**Example 3**. Filter by a setting value
```php
<?php
  
  // Search pages where the smartphone setting is iPhone
  $result = Page::search(array(
    'filters' => array(
      // Page table has no smartphone column, so it will be assumed that 'smartphone' is a setting
      array('smartphone', '=', 'iPhone')
      )
    )
  ));
```
