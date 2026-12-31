# Boosted language packs

Translations of [Boosted](https://moodle.org/plugins/theme_boosted), a theme for Moodle. The theme itself only includes English.

| Code | Language | Instructions |
|---|---|---|
| `ca` | Catalan | [Català](ca/README.md) |
| `de` | German | [Deutsch](de/README.md) |
| `es` | Spanish | [Español](es/README.md) |
| `fr` | French | [Français](fr/README.md) |
| `it` | Italian | [Italiano](it/README.md) |
| `pt_br` | Brazilian Portuguese | [Português do Brasil](pt_br/README.md) |

## Install a language

1. Install the language in Moodle, if it is not there yet: *Site administration > Language > Language packs*.
2. Copy the folder of the language (for example `es`) to `theme/boosted/lang/` in your Moodle, so that the file is
   `theme/boosted/lang/es/theme_boosted.php`.
3. Purge all caches: *Site administration > Development > Purge all caches*.

Copy it again after updating the theme, if the update replaces its folder.

## Add or correct a language

Each language has one file, `<code>/theme_boosted.php`, with the same strings as `lang/en/theme_boosted.php` of the theme.
Translate only the texts, not the keys.

## License

GNU GPL v3 or later, as the theme: https://www.gnu.org/licenses/gpl-3.0.html
