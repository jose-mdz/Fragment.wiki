- Make a Fork
- [Making a Release](https://github.com/menendezpoo/Fragment/wiki/How-to-Contribute#Making-a-Release)

#Making a Release
- Download or clone the project. This is important so you don't have tainted files.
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