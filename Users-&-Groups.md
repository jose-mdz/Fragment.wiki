Fragment handles a user based role system for granting access to different features.

- About Users
  - How to Create a new User
  - How to Change the Password of a User
  - How to Ban a User
  - User Privileges
  - User Flags
- About Groups
  - How to Create A Group
  - Adding Users to a Group
  - Removing Users from a Group
  - Deleting a Group
- Example 1: Settings for a simple Blog
- Example 2: Settings for a News Blog
- Example 3: Settings for a Product Catalog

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
- When inserting users, the *May Use Backend* attribute is automatically granted.

###Changing Passwords
- **Root** users are able to change password of any user.
- Other users may only change their own password.

#Groups
Groups of users may be constructed in order to control access in a more granular way. 

¿How groups help manage access?
- Groups may contain users
- Files may belong to a group
- Files have a special set of permissions specially for its group
- Only **root** users may create groups and manage them.
