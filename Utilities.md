**Status**

This page is loosely called Status as it merely identifies whether or not the database file exists. If the database file exists, additional file information will be displayed. It will also display GAM version and GAM executable path, as well as installed PHP version.

**Gather Data**

STEP (1): use the specified GAM command to gather your device data and store it as a CSV file.`<br>`
STEP (2): upload the CSV file generated from the previous step to create the SQLite database.

**Manage Data**

This page - also known as "Step 2" - is used for importing COLLECTION.CSV into the MySQL database. Click this button to perform the import, which is ridiculously fast. This step has several success messages: connecting to MySQL, database creation, table creation, and data import. If you receive error messages, you may need to consider the following step.

**Help**

The Help sub-menu contains basic help information and also links back to this wiki page.