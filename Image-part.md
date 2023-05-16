[`Home`](Home)  

Parts of the images are images of buttons or unique parts of the screen that allow the bot to determine some state of the game or locate the button  

All parts of the images are located in the Source directory, in predefined subdirectories and must be in PNG format  

File naming rule for part of the image  
`filename {option1, option2}.png`  

Where _options_ are the optional part that helps the bot to optimize the quality and speed of image recognition
The options set 2 parameters.
1) **TLR** - image part searching tolerance. Default value is 0.98 (_if the parameter is not set_)
2) **LOC** or **AREA** - search area limitation. If the parameter is not set, the search is performed on the whole screen. Location variations: `B` - bottom, `T` - top, `L` - left, `R` - right. At least one direction is required. See the examples for understanding

Examples:  
**LOC_TL40** _40% of the top left of the screen_  
![image](https://github.com/yaldabaoth444/Asphalt9win/assets/25618671/2a3dd0df-21a1-4cf9-9fe9-4ec99df2d86b)

**AREA_X390Y110W280H60** _a rectangle with dimensions 280x60 with coordinates 390x110_  
![image](https://github.com/yaldabaoth444/Asphalt9win/assets/25618671/de422915-4644-43c0-94ed-9b10490461bd)

