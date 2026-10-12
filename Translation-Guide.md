# Translation Guide

This guide is for PHP-Calendar 2.0.14. The next version, 3.0, is translated on
[Weblate](https://hosted.weblate.org/engage/php-calendar/), which is where new translation work is most
useful.

## Using the translations

The release packages include compiled translations, so nothing needs to be set up. The administrator
sets each calendar's default language in the calendar settings, and logged-in users can choose their own
language under **Settings**.

If you installed from a copy of the Git repository instead, compile the translations once from the
**Admin** page by clicking **Translate**.

## Fixing or updating a translation

The translations are standard gettext files, at `locale/<language>/LC_MESSAGES/messages.po`.

  1. Edit the language's `messages.po` file, with [Poedit](https://poedit.net/) or a text editor.
  2. Compile it, from the **Admin** page with **Translate**, or with
     `msgfmt -o messages.mo messages.po` in that folder.
  3. Please send your changes back as a
     [pull request](https://github.com/sproctor/php-calendar/pulls) against the `v2.0` branch (or attach
     the file to an [issue](https://github.com/sproctor/php-calendar/issues)), so they're included in
     the next release.

The template with every string to translate is
[`messages.po`](https://github.com/sproctor/php-calendar/blob/v2.0/messages.po) on the `v2.0` branch of
the Git repository (it isn't in the release packages). When strings in the code change, regenerate it in
a copy of the repository with `./generate_messages.sh`, then merge it into a translation with
`msgmerge -U locale/<language>/LC_MESSAGES/messages.po messages.po`.

## Adding a language

  1. Create the folder `locale/<language>/LC_MESSAGES`, where `<language>` is the language code (for
     example `de`, or `pt_BR` for a regional variant).
  2. Download the [template](https://github.com/sproctor/php-calendar/blob/v2.0/messages.po) into it as
     `messages.po`, translate it, and compile it as above.
