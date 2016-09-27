In order to regulate access to pages and its contents, permissions were designed similar to unix-style file permissions.

- About Page Security
  - Page Owner
  - Page Group
- About Permissions
  - Levels of Permissions
  - Access Modes
  - Default Permissions
  - How Pages Inherit Permissions
- Example 1: Settings for a Simple Blog
- Example 2: Settings for a News Blog
- Example 3: Settings for a Product Catalog
- Example 4: Settings for a Site with Private Content for Members

All pages have a user *owner* and a *group*. By default all pages are assigned to the "System" group; and belong to the user who created them.

#Page Group
- Pages must be members of a user group. 
- Only **root** users may change the group of a page.

#Page Owner
- Pages are always owned by a user.
- Only **root** users may change the owner of a page.


#Permissions on Pages
Permissions are checked when doing certain actions around the system.

##Permission Levels
Every page on the system have four type of permissions:
- **Owner**. Permissions for the owner of the file. 
- **Group**. Permissions for users on the group of the file.
- **Other**. Permissions for every other user on the system.
- **World**. Permissions for the out world, the web in general.

##Permissions
The following permissions may be specified for the permission levels:
- **Read**. Allows the user to read the page.
- **Write**. Allows the user to make changes to the page.
- **Delete**. Allows the user to send the page to the trash.
- **Insert Child**. Allows the user to insert a child page into the page.
- **Read Children**. Allows the user to know the children of the page, besides child where user is owner.

###World Level Permissions
Only the **Read** and **Read Children** permissions may be specified for *world* level.

###When User is Owner and doesn't Have Write Permissions
There is a special case when a user is owner of a page and doesn't have write permissions. In this case, the user may be able to make changes to the page as long as the page is **not online**. Once the page becomes online, the owner will not longer be able to modify its contents.

##Default Permissions
Default permissions of pages may be specified using the [configuration of the page](https://github.com/menendezpoo/Fragment/wiki/Page-Configuration), although if none specified, the following permissions are the default:

Permission      | Owner | Group | Other | World
----------------|-------|-------|-------|-------
Read            |   ✅  |  ✅    | ✅     |✅ 
Write           |   ✅  |  ✅    |       |
Delete          |   ✅  |       |       |
Insert Child    |   ✅  |       |       |
Read Child      |   ✅  |  ✅   | ✅     |✅ 

