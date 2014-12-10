## Steps to update from Webzash v1 to v2

Step 1 : This is the most important step. Take a full backup of the setup and database !

Step 2 : Download Webzash v2 and extract it to a separate folder. Do no overwrite or delete existing Webzash v1 setup.

Step 3 : Setup the database connection from Administrator Dashboard > Manage accounts > Add Account Config for the existing Webzash v1 databases (do not use Create Account).

Step 4 : Create users from Administrator Dashboard > Manage users > Add users

Step 5 : Update each account database by running the following update script against it. If this step fails you will loose all your data, so better make sure you have a full backup of the database. The update process will take time, so please be patient with it. The script can be executed after selecting the database from command line or from phpMyAdmin panel - "SQL" tab (next to "Structure" tab).

Script file (Click on "RAW" button) :

https://github.com/prashants/webzash/blob/master/Config/Migrate/Migrate.v4.to.v5.MySQL.sql

Step 6 : Once the account database update is completed, you can activate the account and check whether everything works.

If you face any problems with the update, open a bug report below
https://github.com/prashants/webzash/issues
