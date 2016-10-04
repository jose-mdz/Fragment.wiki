- Make a Fork
- [Making a Release](https://github.com/menendezpoo/Fragment/wiki/How-to-Contribute#Making-a-Release)

#Making a Release

**Prequisites**
- [MySQL](http://mysql.org/downloads)
- [Fragment dummy database](https://github.com/menendezpoo/Fragment/blob/master/html/fragment/files/install/fragment.sql)
- [Node.js](https://nodejs.org/en/)
- [xlatte tool installed](https://www.npmjs.com/package/xlatte)

**Ready to compile**
- Download or clone the project. This is important so you don't have tainted files or directories.
- Place a file named `connection-cms.json` outside the project's folder.
- Compile using `xlatte --force --release fragment`.
- The `fragment` folder inside the `html` folder is your release folder.

The contents of the `connection-cms.json` should look like the following:
```json
{
  "user": "database_username",
  "password": "database_password",
  "host": "127.0.0.1",
  "database": "database_name"
}
```