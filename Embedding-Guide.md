# Embedding Guide

This guide is for PHP-Calendar 2.0.14. You can show the calendar inside one of your own PHP pages, so it
uses your site's layout.

## Example page

```php
<?php include 'path/to/php-calendar/src/embed_setup.php'; ?>
<html>
  <head>
    <title>Example Embedded Page</title>
  </head>
  <body>
    <h1>Example Page Header</h1>
    <?php include 'path/to/php-calendar/src/embed.php'; ?>
  </body>
</html>
```

`path/to/php-calendar` is the calendar's folder on the server, either relative to your page or an
absolute path. The calendar must already be installed (see the
[Installation Guide](Installation-Guide)).

## Notes

  * Include `embed_setup.php` **before** any HTML or other output. It sets up the session and login
    cookies, which have to be sent before the page content; otherwise people may not be able to log in.
  * Include `embed.php` where you want the calendar to appear. It adds the calendar's stylesheet and
    scripts there too.
  * The calendar loads its own CSS and JavaScript from a `static` folder next to your page. Copy the
    calendar's `static` folder there (or create a symbolic link to it).
  * Links in the calendar point back to your page, so visitors stay on it as they move between months,
    days and events.
  * The embedded calendar shows calendar 1. To embed a different calendar, copy `embed_setup.php` and
    change `$default_calendar_id` in the copy to that calendar's number, then include the copy instead.
