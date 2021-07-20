Steps to update from Webzash v2.x to v3.x

Step 1 : This is the most important step. Take a full backup of the website setup and database !

Step 2. This is the most important step. Make a copy of the app/Plugin/Webzash/Database/webzash.sqlite file somewhere safe outside of the webzash directory.

Step 3. This is again an important step. Make a copy of the app/Config/core.php file somewhere safe outside of the webzash directory. It contains the security hash strings.

Step 4. Delete the previous Webzash setup.

Step 5. Download and extract the latest release.

Step 6. Open Webzash in browser. It should open the installer page. Select the "Upgrade from 2.x" option.

Step 7. Create a new MySQL database eg : wz_setup and enter the database details along with the webzash.sqlite as backed up in Step 2 above in the installer and click on "Upgrade".

You are done !