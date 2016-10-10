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

This information is saved to a sqlite database on your device.

In version 1.0 there is no UI to enable logging. If you require logging you must edit the file xx saved in yy. Once enabled and after treking to a location, you will see a .splite database in the folder zz of your device. You can copy this file off your device for analysis. Logging will add a new table to this file. This file can be deleted reclaim memory on your device.



