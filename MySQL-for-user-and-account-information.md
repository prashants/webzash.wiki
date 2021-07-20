**THIS IS NO LONGER APPLICABLE SINCE WEBZASH 3.x DIRECTLY SUPPORTS MySQL FOR USER AND ACCOUNT INFORMATION !**

Step 1. Create a separate database for users in MySQL and import the "app/Plugin/Webzash/Config/MasterSchema.MySQL.sql" schema

Step 2. Edit the "app/Plugin/Webzash/Config/MasterConfig.php" with the MySQL database details. Example MySQL config is shown in the comments section of the same file.