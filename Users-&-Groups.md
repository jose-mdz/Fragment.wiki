Fragment handles a user based role system for granting access to different features.

#Users
As in any other system, users are the mechanism for granting permissions and controlling roles.

##Privileges
Users may acquire two privileges:
 - **Root**. The user who can do everything on the system.
 - **SysAdmin**. If combined with **root**, enables system configuration.

##Managing Users
Only **root** users may manage the users catalog.

#Groups
Groups of users may be constructed in order to control access in a more granular way. 

Only **root** users may create groups and manage them.