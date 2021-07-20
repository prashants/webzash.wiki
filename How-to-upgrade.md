# Steps to upgrade from Webzash v2.x to Webzash v3.0

Step 1 : This is the most important step. Take a full backup of the website setup and database !

Step 2. This is the most important step. Make a copy of the app/Plugin/Webzash/Database/webzash.sqlite file somewhere safe outside of the webzash directory.

Step 3. This is again an important step. Make a copy of the app/Config/core.php file somewhere safe outside of the webzash directory. It contains the security hash strings.

Step 4. Delete the previous Webzash setup.

Step 5. Download and extract the latest release.

Step 6. Open Webzash in browser. It should open the installer page. Select the "Upgrade from 2.x" option.

Step 7. Create a new MySQL database eg : wz_setup and enter the database details along with the webzash.sqlite as backed up in Step 2 above in the installer and click on "Upgrade".

You are done !

# Step to upgrade from Webzash v2.x to Webzash v2.10

Step 1. This is the most important step. Make a copy of the app/Plugin/Webzash/Database/webzash.sqlite file somewhere safe outside of the webzash directory.

Step 2. This is again an important step. Make a copy of the app/Config/core.php file somewhere safe outside of the webzash directory. It contains the security hash strings.

Step 3. Delete the previous Webzash setup.

Step 4. Download and extract the latest release.

Step 5. Replace the app/Plugin/Webzash/Database/webzash.sqlite from backup taken in step 1.

Step 6. Replace the app/Config/core.php from backup taken in step 2.

##### These steps are for those who want to update just the Webzash plugin

## Step to upgrade Webzash v2.x plugin using git

Step 1. This is the most important step. Make a copy of the app/Plugin/Webzash/Database/webzash.sqlite file somewhere safe outside of the webzash directory.

Step 2. Delete the app/Plugin/Webzash folder.

Step 3. Setup the git repository using

`git clone https://github.com/prashants/webzash.git app/Plugin/Webzash`

Step 4. Replace the app/Plugin/Webzash/Database/webzash.sqlite from backup taken in step 1

You are done !
