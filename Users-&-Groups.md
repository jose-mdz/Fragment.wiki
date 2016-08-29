Fragment handles a user based role system for granting access to different features.

#Users
As in any other system, users are the mechanism for granting permissions and controlling roles.

##Privileges
Users may acquire two privileges:
 - **Root**. The user who can do everything on the system.
 - **SysAdmin**. If combined with **root**, enables system configuration.

##Flags
Users may be flagged with the following attributes:
- **May Use Backend**. Grants the user permissions to login into the Fragment backend.
- **Is Banned**. Login is forbidden for the user.
- **In Trash**. User is no longer in use.

##Managing Users
- Only **root** users may manage the users catalog.
- When inserting users, the *May User Backend* attribute is granted.

###Changing Passwords
- **Root** users are able to change password of any user.
- Other users may only change their own password.

#Groups
Groups of users may be constructed in order to control access in a more granular way. 

Only **root** users may create groups and manage them.