Trek2There can log trek information for analysis post travel. Data that is logged comes from the positionSource and will vary depending on what information is available from your device. Information that can be saved is:

- timestamp
- pos_lat
- pos_long
- pos_dir
- klat
- klong
- az_to
- dist_to
- degrees_off

This information is saved to a sqlite database on your device. You can copy this file to your desktop for analysis after completing your trek.

In version 1.0 of Trek2There there is no UI in the app to enable logging. 

If you require logging you must edit the app settings file on your device. Once enabled and after treking to a location, you will see a .sqlite database in the settings folder of your device. You can copy this file off your device for analysis. Trekking to each new location, will add a new table of data to this file. This file can be deleted reclaim memory on your device. If you delete the .sqlite file, a new one will be created next time you chose a destination to trek to.

## Edit settings file to enable logging
 - Browse to ArcGIS > AppStudio > Settings on your device
 - Open (or copy to your desktop for editing) 12cbc447e1d44f1881155.json 
 - change "logTreks":false to "logTreks":true and save the file

Some Android devices allow editing of this kind of file directly on the device. On others you may have to copy the file to your desktop, edit it, copy it back to your device.

On iOS, connect your device to your desktop to computer using iTunes or another iOS device browser (eg: iExplorer). Browse to the Trek2There app, and copy the enter ArcGIS folder to your desktop. Edit the settings file on your desktop and copy the entire folder back to the device.

## View trek log information
 - Browse to ArcGIS > AppStudio > Data on your device
 - Copy the .sqlite file to your desktop
 - Open the .sqlite database in a database editor. An example editor is DB Browser for SQLite.
 - If you are using DB Browser for SQLite, look at 





