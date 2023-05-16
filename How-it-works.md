[`Home`](Home)  

The work of the bot is based on the execution of preprogrammed [tasks](Tasks), such as MP1, MP2, Hunt, Race, etc.  
All bot [tasks](Tasks) can be divided into game and service [tasks](Tasks).
The bot can perform different [tasks](Tasks) in sequence, each [task](Tasks) a specified number of times. The bot is made as a console application. Operation parameters are set using the [command line arguments](Command-line-arguments).  

The bot navigates the game using three tools.
1) [pixel](Pixel) - describes a point on the screen (sometimes only the coordinates are used)
2) [image part](Image-part) - buttons, text describing some unique state
3) [hash](Hash) - calculated hash of some area of the screen (used for identification of cars and tracks)  

All settings are stored in configuration files with the extension .ini, which are divided into sections.  
Some settings require periodic adjustments when game events change. You may also need to adjust some of the default settings due to differences in hardware, drivers, game platforms, or operating system versions.