**Find & Sort**

The Find & Sort option only searches the local database. It is intended to find your device(s) as fast as possible. Specifically, Find & Sort will return results based on full/partial Asset ID (GAM:annotatedAssetId), full/partial Serial Number (GAM:serialNumber), or anything in the Notes (GAM:notes) fields. The search box queries across all of these fields simultaneously.

There is a radio button selection for changing the preferred sorting method from Asset ID, to Serial Number, or to the Notes field. The default is always Asset ID.

If you want to show the entire database of devices, leave the search box empty and click the Search button. Wildcard searches are also available. You can use the percent (%) to represent zero, one, or multiple characters. You can use the underscore (_) to represent exactly one character.

* Searching for D%G would return results like DOG, DIG, DUG, DING, DANG, DEBUG, DURING, DINING ... anything that begins with D and ends with G, including multiple characters in between.
* Searching for D_G would only return results like DOG, DIG, DUG ... anything that begins with D and ends with G, but only a single character between them.

You may notice that the Asset ID, Serial Number, and Device ID fields are hyperlinked for each individual device. Clicking these will lead to other pages or sites. More specifically:

* Clicking the hyperlinked Asset ID will lead you to Asset ID > Device Info in your local CBOD installation
* Clicking the hyperlinked Serial # will lead you to Serial Number > Device Info in your local CBOD installation
* Clicking the hyperlinked Device ID will send you to Google Admin Console > Devices > Chrome > Devices > (serialNumber)

At times, if you need to edit or locate a specific device in the Google Admin Console, it is considerably faster to find the device in CBOD and then click the Device ID hyperlink.

**Help**

The Help sub-menu contains basic help information and also links back to this wiki page.

**Screenshots**

[[https://github.com/SteveAuxter/CBODimages/blob/main/CBOD-search-main-php-230112.png|alt=Search results]]
