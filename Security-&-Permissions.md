In order to regulate access to pages and its contents, permissions were designed in similarity to unix-style file permissions.

#Users & Groups
All pages in the CMS have a user owner and a group. By default all pages are assigned to the "System" group.

##Top Privileges
Users may acquire two privileges: 
 - **Root**. The user who can do everything on the system.
 - **SysAdmin**. If combined with **root**, enables system configuration.

#Permissions on Pages
Every page on the system have four type of permissions:

- **Owner**. Apply to the owner of the file. 
- **Group**. Apply to users on the group of the file.
- **Other**. Apply to every other user on the system.
- **World**. Apply to the web in general.


