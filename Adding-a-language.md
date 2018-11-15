## Pull new languages

If there are new languages, pull those resources:
```
> tx pull -r 'scratch-editor.*' -l <locale>
```

_You will need to run the command above for each new language being added._

For the most part Scratch avoids having languages with locales. If you do add a language with locale you will need to edit the `.tx/config` file. In Transifex locale codes are of the form `lang_LOC`, for example `pt_BR`. Browsers expect the locale codes to be of the form `lang-loc`, with a dash instead of underscore. In the tx/config file there is a mapping from the transifex code to the one that we want for the browser. Currently the line looks like:
```
lang_map = zh_CN:zh-cn, zh_TW:zh-tw, pt_BR:pt-br, es_419:es-419, aa_DJ:aa-dj
```
If you add a new language with locale, add it to this line to define the new filename.

#### Confirm new languages

Confirm language addition by examining the contents of `editor/<blocks, or another project>/<locale>.json`.

#### Update the supported locales

When a language reaches 100% translated, it can be added to the menu. 

1. Edit `src/supported-locales.js`, to add
  * an entry for the language in the `locales` const. (ordered phonetically, e.g. Finnish, is 'Suomi' in Finnish, so it is before Swedish (Svenska), not French (Français))
  * an entry in the `localeMap` if the language includes locale
  * an entry in customLocales if the locale is not included in the react-intl (See Note 2)
  * an entry in `rtlLocales` if the language is right-to-left

_Note 1: always use the name of the language **as written in the language itself, using the language's most common scrip_**. Example: Amharic is written 'አማርኛ'. We may need to contact the translators for this; Wikipedia is also useful. (If it's a language that has been translated on www, the name should be in the `wwwLocales` object already.) [Omniglot language names](https://www.omniglot.com/language/names.htm) is also helpful._

2. Edit `src/index.js`, to add
  1. an 'import' line, and
  2. an entry in the `localeData` array

_Note 2: check that the react-intl library includes your locale. If it doesn't define a new custom locale, using a locale that is in react-intl as the parent locale. Include the parent locale in the localeData array if it isn't already there._