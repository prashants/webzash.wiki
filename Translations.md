### Steps to translate Webzash into your own language

##### Lets assume you are going to translate the application in "French" (fra)

Step 1: Create a folder for your language in the app/Plugin/Webzash/Locale folder called "fra"

$mkdir app/Plugin/Webzash/Locale/fra

Step 2: Create a folder called "LC_MESSAGES" inside the above (Step 1) folder.

$mkdir app/Plugin/Webzash/Locale/fra/LC_MESSAGES

Step 3: Create a translation file from the default translation template inside the above folder (Step 2). This is done by copying app/Plugin/Webzash/Locale/webzash.pot to app/Plugin/Webzash/Locale/fra/LC_MESSAGES/webzash.po

*Note that the file extension for the above template is .pot and the file extension for the translation file is .po*

$cp app/Plugin/Webzash/Locale/webzash.pot app/Plugin/Webzash/Locale/fra/LC_MESSAGES/webzash.po

http://book.cakephp.org/2.0/en/console-and-shells/i18n-shell.html

http://book.cakephp.org/2.0/en/core-libraries/internationalization-and-localization.html

http://www.localizingjapan.com/blog/2011/11/10/localizing-a-cakephp-application/

$Console/cake i18n extract --plugin Webzash

To translate in  a particular language eg : jpn

app/Plugin/Webzash/Locale/jpn/LC_MESSAGES/default.po