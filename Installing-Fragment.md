This is a guide for manually installing Fragment.

- [1. Understanding the File Structure](#)
- [2. Copying `fragment/` Folder](#)
- [3. Creating a `config.php` file](#)
- [4. Copying the `.htaccess file`](#)

#Understanding the File Structure
Fragment is delivered on a single folder, called `fragment`. A typical public html folder would look like this:
```
📁 html/                 Your public html folder
  📁 fragment/           Fragment installation folder
  📄 .htaccess           Works the redirection magic
```

The `fragment/` folder contains all the files fragment needs to run, with one exception: `.htaccess` file. This file is usually created by the [Install Wizard](https://github.com/menendezpoo/Fragment/wiki/3-Minute-Install), depending on permissions.

```
📁 html/                 Your public html folder
  📁 fragment/           Fragment installation folder
    📁 files/            Files: Upload, Installation and others
    📁 latte/            Latte Core
    📁 plugins/          Plugins Folder
    📁 themes/           Themes Folder
    📄 config.php        Configuration File
    📄 index.php         Backend
  📄 .htaccess           Works the redirection magic
```

## The `.htaccess` File
This file has all the *mod_rewrite* instructions to make fragment work at request level. It basically asks this question:

**Does the file being requested physically exists?**
- If yes, then send the physical file.
- If no, then use the [Fragment Dispatch](https://github.com/menendezpoo/Fragment/wiki/Writing-a-Theme#dispatch)

## The `config.php` File
This file stores the most basic configuration data Fragment needs in order to run. When this file is not present or incomplete, the [Install Wizard](https://github.com/menendezpoo/Fragment/wiki/3-Minute-Install) will be launched.

A typical `config.php` file would look like this:
```php
**
 * Fragment Configuration File
 * Automatically created: $stamp
 */

/** MySQL database name */
define('FG_DB_NAME', 'database_name');

/** MySQL database name */
define('FG_DB_USER', 'username');

/** MySQL database name */
define('FG_DB_PASSWORD', 'password');

/** MySQL database name */
define('FG_DB_HOST', 'host');

/** Language to use in fragment */
define('FG_LANG', 'en');");
```

## The `fragment/` Folder
## The `latte/` Folder
## The `plugins/` Folder
## The `themes/` Folder

