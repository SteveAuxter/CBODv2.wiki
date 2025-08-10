# Requirements

* A webserver that can handle PHP
* GAM7 installed on that same webserver
* The files from this repository

# Basic Example

Let's assume you have the necessary requirements for this project. Once the files are downloaded and stored in a folder accessible on your webserver, all you need to do is edit the variables.php file.

* Find the line `$DBname = "YourFileNameHere.db";` and replace _YourFileNameHere_ with your own custom filename. Leave the quotes and leave the .db extension as is.
* Find the next line `$GAMpath = "YourGAMexecutableHere";` and replace _YourGAMexecutableHere_ with the full path location to your GAM executable. Examples are included in the variables.php file:
  * $GAMpath = "/usr/local/bin/gam"; Linux example
  * $GAMpath = "C:\GAMADV\gam.exe"; Windows example

* Uncomment the appropriate _date_default_timezone_set_ from the list given at the end of the file. Uncomment means remove the leading slashes from the particular line you need. If your timezone exists outside the US, there is a text file named **timezones.txt** that you can use to find the correct choice.

Now, load your website and you will probably see an error message indicating the database doesn't exist and "Please go Utilities > Gather Data to upload your CSV and create the database." Follow those instructions to use GAM to export your Chromebook data from Google and then import into the local database. Once that is completed, you can use all the functionality of CBODv2.