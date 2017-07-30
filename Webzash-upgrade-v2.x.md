##### These steps are for those who want to upgrade from Webzash version 2.0, 2.1, 2.2, 2.3 to 2.4, 2.5, 2.6 to 2.7. This is not applicable for those who want to upgrade from version 1.x. If you wish to upgrade from v1.x then checkout this guide https://github.com/prashants/webzash/wiki/Webzash-update-from-v1-to-v2

## Step to upgrade Webzash v2.x

Step 1. This is the most important step. Make a copy of the app/Plugin/Webzash/Database/webzash.sqlite file somewhere safe outside of the webzash directory.

Step 2. This is again an important step. Make a copy of the app/Config/core.php file somewhere safe outside of the webzash directory. It contains the security hash strings.

Step 3. Delete the previous Webzash setup.

Step 4. Download and extract the latest release.

Step 5. Replace the app/Plugin/Webzash/Database/webzash.sqlite from backup taken in step 1.

Step 6. Replace the app/Config/core.php from backup taken in step 2.

You are done !