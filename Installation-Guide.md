# PHP-Calendar Installation Guide

This guide is for PHP-Calendar 2.0.14, the current release. If you run into a problem that isn't covered
here, please [open an issue](https://github.com/sproctor/php-calendar/issues). If you include an error
message, put it in a code block so its punctuation is kept.

## Requirements

  * PHP 8.1 or later, with the `mysqli` extension
  * MySQL 5.5.3 or later, or MariaDB
  * A web server that runs PHP. On Apache, the included `.htaccess` files protect the private files; on
    nginx, see [Securing the private files](#securing-the-private-files) below.

## Installation

  1. Download `php-calendar-2.0.14.zip` or `.tar.gz` from the
     [releases page](https://github.com/sproctor/php-calendar/releases/latest) and extract it (on Linux:
     `tar -zxf php-calendar-2.0.14.tar.gz`).
  2. Upload the files to your web server, in the folder you want the calendar in (for example
     `calendar`, for `https://www.example.com/calendar/`).
  3. Create a database and a database user for the calendar. The installer doesn't create them. With a
     MySQL command line, for example:

     ```sql
     CREATE DATABASE calendar CHARACTER SET utf8mb4;
     CREATE USER 'calendar'@'localhost' IDENTIFIED BY 'your password';
     GRANT ALL ON calendar.* TO 'calendar'@'localhost';
     ```

     On shared hosting, use your host's control panel (e.g. cPanel's "MySQL Databases") instead.
  4. Open `install.php` in your browser (for example `https://www.example.com/calendar/install.php`) and
     follow the steps: enter the database details, then create the administrator account.
  5. Delete `install.php`.

The installer writes your settings to `config.php`. Make sure only your web server can read it.

### Securing the private files

Everything except `index.php` and the `static` folder is private. On Apache, the included `.htaccess`
files block direct access to `src/` and `config.php`. On nginx, add rules like these to the server block:

```nginx
location ~ /\. { deny all; }
location ~ ^/calendar/(src|locale|config\.php|composer\.(json|lock)|vendor)(/|$) { deny all; }
```

(Replace `/calendar` with the folder the calendar is in, or leave it out if the calendar is at the root
of the site.)

## Upgrading

  1. Back up your database and your existing PHP-Calendar files.
  2. Upload the new version over the old one, keeping your `config.php`.
  3. Open `install.php` in your browser and choose **Upgrade** to update the database.
  4. Delete `install.php`.

To upgrade from a version older than 2.0.0, upgrade to
[2.0.13](https://github.com/sproctor/php-calendar/releases/tag/v2.0.13) first.

## Translations

The release packages include compiled translations, so every language works without any setup.

If you installed from a copy of the Git repository instead, compile the translations once: log in as an
administrator, open the **Admin** page, and click **Translate** (or run
`msgfmt -o messages.mo messages.po` in each `locale/<language>/LC_MESSAGES` folder). See the
[Translation Guide](Translation-Guide) for working on translations.

## Errors

### Blank page

Something went wrong in PHP. Check that your server meets the requirements above, and look in your web
server's error log for the message. Adding `define('PHPC_DEBUG', 1);` to `config.php` shows the errors on
the page; remove it again afterwards.

### Access denied for user 'username'@'localhost'

The database user name or password is wrong. Check `SQL_USER` and `SQL_PASSWD` in `config.php`, or ask
your host or administrator for the right ones.

### Access denied … to database 'databasename': CREATE TABLE phpc_events

The database user isn't allowed to create tables. Grant it permission on the calendar's database (see
step 3 of the installation).

### Couldn't select database

The database name is wrong. Check `SQL_DATABASE` in `config.php`, and that `SQL_PREFIX` matches the
prefix of your tables (`phpc_` by default).
