# Localizing Scratch

## Updating the current translations
Pull new translations for current resources from Transifex:
```
> tx pull -a -s
```
This can only be run by someone with developer credentials on Transifex

## Setting up a new repository

There are two parts to localizing a new repository, extracting the source strings to be translated and syncing them with transifex, and pulling translations from transifex to be incorporated into the component.

### Extracting source strings in React source files

Strings in the source are localized by using the `FormattedMessage` jsx component or calling `formatMessage`, and they can also be defined with `defineMessages`

## Adding new translations to the l10n repo

Assuming that source strings have been extracted and sync'd to transifex here are the steps to add translations.
1. Add the new resource to `.tx/config` - for example, adding the pen extension strings:
```
[experimental-scratch.pen]
file_filter = pen/<lang>.json
source_file = pen/en.json
source_lang = en
type = CHROME
```
2. Run `tx pull -a -s` to pull down all translations and the source file. [Note: this will also update other resources that have new translations. If you only want to update the new resource add `-r 'experimental-scratch.pen'` (i.e. the resource slug) to the command]
3. Add the new component to the list of components in `build-data.js` The script assumes that the name of the component is the name of the folder that contains the translations. 

