- [Make a Fork](#make-a-fork)
- [Making a Release](#making-a-release)

# Make a Fork
We will be reviewing all [pull requests](https://help.github.com/articles/about-pull-requests/) and issues on the project. 

Feel free to contact us in http://facebook.com/FragmentCMS

# Making a Release

**Prequisites**
- [MySQL](http://mysql.org/downloads)
- [Fragment dummy database](https://github.com/menendezpoo/Fragment/blob/master/html/fragment/files/install/fragment.sql)
- [Node.js](https://nodejs.org/en/)
- [xlatte tool installed](https://www.npmjs.com/package/xlatte)

Prepare a file named `connection-cms.json`:
```json
{
  "user": "database_username",
  "password": "database_password",
  "database": "database_name",
  "host": "127.0.0.1"
}
```

**Ready to compile**
- Download or clone the project. This is important so you don't have tainted files or directories.
- Place a file named `connection-cms.json` outside the project's folder.
- Compile using `xlatte --force --release fragment`.
- The `fragment` folder inside the `html` folder **is your release folder**.

The contents of the `connection-cms.json` should look like the following:
```json
{
  "user": "database_username",
  "password": "database_password",
  "database": "database_name",
  "host": "127.0.0.1"
}
```