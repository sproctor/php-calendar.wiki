(I need to find my old list. Just adding one that I thought belonged on here)

**Q: I'm getting "Secret token mismatch" errors. How can I fix this?**

A: (Courtesy of kryngledaly) Check the permissions for your php session variable folder ( usually /var/lib/php/session ) and make sure your web server has access.

**Q: I have installed php-calendar, tried to change language, but I don't see the text translated.**

A: First go in the locale directory, and check that _messages.mo_ exists in the folder related to the language you're looking for ( ex. it\LC_MESSAGES ). If it doesn't exists, run install\translate.php.
If the file exists, probably you haven't the gettext extension installed in the server. Download [this](https://github.com/sabas/msgfmtPHP/blob/master/gettext.php) file, copy it in the root directory and include it in includes\setup.php.