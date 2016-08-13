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

#Permissions