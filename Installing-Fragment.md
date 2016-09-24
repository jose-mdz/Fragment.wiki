- This is a guide for manually installing Fragment. 
- You can get it done automatically using our [3 Minute Install](https://github.com/menendezpoo/Fragment/wiki/3-Minute-Install).

- [1. Understanding the File Structure](#)
- [2. Copying `fragment/` Folder](#)
- [3. Copying the `.htaccess file`](#)
- [4. Creating a `config.php` file](#)
- [5. Installing Database](#)

#Understanding the File Structure
Fragment is delivered on a single folder, called `fragment`. A typical public html folder would look like this:
```
📁 html/                 Your public html folder
  📁 fragment/           Fragment installation folder
  📄 .htaccess           Works the redirection magic
```

The `fragment/` folder contains all the files fragment needs to run, with one exception: `.htaccess` file. This file is usually created by the [Install Wizard](https://github.com/menendezpoo/Fragment/wiki/3-Minute-Install), depending on permissions.

Inside the `fragment/` folder you will find a well planned structure of directories that helps keep things organized:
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

## The `fragment/` Folder
This is the only folder you need in your site in order to run fragment. Its contents are specially crafted to host different parts of the system.

## The `config.php` File
This file stores the most basic configuration data Fragment needs in order to run. When this file is not present or incomplete, the [Install Wizard](https://github.com/menendezpoo/Fragment/wiki/3-Minute-Install) will be launched.

This file is creating automatically when running the Install Wizard, but you may create or modify it by hand.

## The `latte/` Folder
This folder contains all the scripts and code needed to run the fragment core. [Latte](com/menendezpoo) is a robust application framework that allows Fragment developers to be efficient and productive.

## The `themes/` Folder
Themes are the way you customize the website. A theme must be contained in a directory, which will be the theme's name.

Learn more about
- [Installing Themes](https://github.com/menendezpoo/Fragment/wiki/Installing-Themes)
- [Writing Plugins](https://github.com/menendezpoo/Fragment/wiki/Writing-a-Theme)

## The `plugins/` Folder
This is the folder where plugins are located. A plugin must be contained in a directory, which will be the plugin's name. 

Learn more about
- [Installing Plugins](https://github.com/menendezpoo/Fragment/wiki/Installing-Plugins)
- [Writing Plugins](https://github.com/menendezpoo/Fragment/wiki/Writing-a-Plugin)

# Copying the fragment/ Folder
- A typical release is a *zip* file containing a folder named *fragment*.
- Copy this folder to your public html folder.
- Make sure PHP has write permissions on this folder.

# Copying the .htaccess File
- You can find the source for the .htaccess in
  - /fragment/files/install/htaccess_original.txt
- Be careful when editing this file, try to rely on fragment's dispatch feature model.
- **Note** Some operating systems will automatically hide files which starts with a period. This files may get lost in copies or transfers.

# Creating a config.php File
It goes directly in the `fragment/` folder.

A typical `config.php` file would look like this:
```php
<?php
/**
 * Fragment Configuration File
 * Automatically created: 00/Jan/0000 00:00
 */

/** MySQL database name */
define('FG_DB_NAME', 'database_name');

/** MySQL database user name */
define('FG_DB_USER', 'username');

/** MySQL database password */
define('FG_DB_PASSWORD', 'password');

/** MySQL database host */
define('FG_DB_HOST', 'host');

/** Language to use in fragment */
define('FG_LANG', 'en');");
```

# Installing Database
There are two files of SQL that should be run after initial setup:

Both files are located in `fragment/files/install/`
- `fragment.sql` Contains tables structure
- `initial.sql` Contains initial records 

