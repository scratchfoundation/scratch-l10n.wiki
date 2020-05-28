# Translating the Scratch Help project
The Scratch Help project on Transifex contains the help articles from our FreshDesk knowledge base. You can see the help articles in context on the [Contact Us](https://scratch.mit.edu/contact-us/) page. After clicking the Get Help button, you can search for a term in the article to show a list of related articles. In the example below, all the articles that mention password were found after searching for `password`. In other languages, you would search for the term in that language, not English.

<img src="https://github.com/LLK/scratch-l10n/blob/master/images/contact-us.png" width="600"/>

Internally the help articles are organized into categories ([categoryNames_json](https://www.transifex.com/llk/scratch-help/categoryNames_json/)) and folders ([folderNames_json](https://www.transifex.com/llk/scratch-help/folderNames_json/)). They are not visible on the site, so translation of these items is not critical, but the structure of the knowledge base requires that they exist for all translations.

There are currently two categories: **General** and **Technical Help**. These are divided into folders as follows:
* General:
  * Creating Scratch Projects
  * FAQ
  * General Questions
  * Inappropriate Content
  * Licensing/Permissions
  * My Account
  * Remixing/Copying
  * Scratch in Schools
  * Translation
* Technical Help:
  * Editor
  * General Technical Help
  * Scratch Extensions

Translations must be unique among categories and folders. That is, we will get an error when we try to upload your translations to the knowledge base if you use identical translations for different folders, such as using the same translation for  "FAQ" and "General Questions". 