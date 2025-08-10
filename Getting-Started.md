# Requirements

* A webserver that can handle PHP
* GAM7 installed on that same webserver
* The files from this repository

# An Example

Let's assume you have the necessary requirements for this project. Once the files are downloaded and stored in a folder accessible on your webserver, all you need to do is edit the variables.php file.

* Find the line `$DBname = "YourFileNameHere.db";` and replace YourFileNameHere with your own custom filename. Leave the quotes and leave the .db extension as is.
* Find the next line `$GAMpath = "YourGAMexecutableHere";` and replace YourGAMexecutableHere with the exact location to your GAM executable. Examples are included in the variables.php file.
* > $GAMpath = "/usr/local/bin/gam"; Linux example
* > $GAMpath = "C:\GAMADV\gam.exe"; Windows example

* Uncomment out the appropriate date_default_timezone_set from the list given at the end of the file. Uncomment means remove the leading slashes from the particular line you need.