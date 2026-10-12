# PHP-Calendar Installation Doc

The advice in this installation guide are based on the input received from other users on different systems.  If you encounter installation issues that are not mentioned here, please notify us either by updating this page, or sending an email to the mailing list or the maintainer. If you post an error message in the comments, please put it in a verbatim code block, so the punctuation in the message is maintained. See wiki markup help for syntax.

## Requirements

  * PHP 8.1 or later for PHP-Calendar 2.0.14+, 8.3 for PHP-Calendar 3.0
  * MySQL 4.1.2 or greater or MariaDB

## Installation

Instruction for people that are installing on a web host or some computer other than the one that they are working on are indicated with "remote host only"

Make sure you have fulfilled all of the requirements listed above. Make sure PHP and MySQL server are properly installed and running on your server.

  1. extract the files from the archive (on Linux: tar -zxf php-calendar-x.y.tar.gz)
  2. (Remote server only) Use FTP to connect the server your webpage is stored on and create a new directory where you want to store the calendar (example: 'calendar' for www.mydomain.com/calendar).  You can call it whatever you want.
  3. Open up a browser window and navigate to the file install.php in your calendar folder of your webpage (example:
   http://www.mydomain.com/calendar/install.php)
  4. Follow the directions given by the installer.

## Update
  1. Backup your database and existing php-calendar files
  2. Move your php-calendar directory out of the way
  3. Upload the new version of php-calendar
  4. Run the install script. ex. http://www.example.com/calendar/install.php
  5. Click the upgrade button and follow the instructions

## Errors

### Blank page

Solution: If you are getting a blank page, it is because of some error in PHP. Please verify that you have the requirements fulfilled. If you don't, please let us know which requirement was causing the error, so we can test for it appropriately. Check your error logs and post the error up here, if appropriate.

### Message: ERROR  db:1044: Access denied for user: 'MySQLusername@localhost'

Solution: Make sure you have your MySQL username and password correct in the
config.php file.  Contact your host or administrator if you don't know what
they should are.

### Message: ERROR  create db:1044: Access denied for user: 'username@localhost'
to database 'databasename': CREATE TABLE phpc_events

Solution: You do not have the abilty to create tables. You need to grant
permission to create tables on the user that you're using for the calendar.

### Message: ERROR  Software error  Couldn't select database

Solution: Make sure the name of you MySQL database is correct in the config.php
file.  Contact your host or administrator if you don't know what the database
name is. Make sure the SQL_PREFIX is set to 'phpc_', or whatever the prefix of
your tables is, in the config.php file

## Translation

No setup is required with 3.0. For 2.0, follow the instructions below.

### Requirements

You will need to have the locales for the desired languages installed. This is very much system dependent. On Debian run 'dpkg-reconfigure locales' as root and select the desired locales.

### Automatic Translation

Log in as an admin, go to the Admin page, translation tab, and click generate translations.

### Manual Translation

You will need to generate the messages.mo files for each language. In the LC_MESSAGES directory for each language you will need to run the command 'msgfmt -o messages.mo messages.po'