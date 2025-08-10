# Requirements

* A webserver that can handle PHP
* GAM7 installed on that same webserver
* The files from this repository

# An Example

Let's assume you have the necessary requirements for this project. Once the files are downloaded and stored in a folder accessible on your webserver, all you need to do is edit the variables.php file.

* Find the line `$DBname = "YourFileNameHere.db";` and replace YourFileNameHere with your own custom filename. Leave the quotes and leave the .db extension as is.
* Find the next line `$GAMpath = "YourGAMexecutableHere";` and replace YourGAMexecutableHere with the exact location to your GAM executable. Examples are included in the variables.php file.