Step to change to 3 decimal places

1. Change all decimal(25,2) to decimal(25,3) in app/Plugin/Webzash/Config/Schema.Mysql.sql

2. Change all decimal(25,2) to decimal(25,3) in app/Plugin/Webzash/Config/Triggers.Mysql.sql

3. Update validation rules in function to change : isAmount() { }
app/Plugin/Webzash/Model/Entry.php
app/Plugin/Webzash/Model/Ledger.php
app/Plugin/Webzash/Model/Entryitem.php

4. Change all bcadd() function third parameter to 3 in, multiply 1000 (line no 100, 101) and divide by 1000 (line no 154), change function toCurrency() -> number_format() from 2 to 3 in

app/Plugin/Webzash/Config/bootstrap.php