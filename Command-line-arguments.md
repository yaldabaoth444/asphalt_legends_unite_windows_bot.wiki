[`Home`](Home)  
| **Argumnent**     | **Short**         | **Description**  |
| ------------- |:-------------:|:-----|
| -task         |-t | Single task name |
|-repeat        |-r | Number of repetitions of a single task |
|-param         |-p | String parameter for a single task | 
|-car           |-c | Cars preset for a single task like Hunt |
|-nav           |   | Forced navigation setting |
|-file          |-f | Path to the script file |
|-delay         |-d | Pre-start pause in seconds (default = 0) |
|-windowName    |   | Target window name (default «Asphalt 9: Legends») |
|-windowX       |-x | Set the window to the specified X coordinate (default = 0) |
|-windowY       |-y | Set the window to the specified X coordinate (default = 0) |
|-windowWidth   |-w | Set the specified window width (default = 1056) |
|-windowHeight  |-h | Set the specified window height (default = 521) |

Examples:  
>`.\bin\BCompiler2.exe -t MP1 -r 100`  
>Run 100 races in the multiplayer World Series  

>`.\bin\BCompiler2.exe -t DailyEvent -r 5 -param Hunt -car B4 -nav "The Caribbean: ISLET RACE"`  
>Drive 5 hunt races (daily event called Hunt) using the navigation with the name "The Caribbean: ISLET RACE" and Class B cars with an open 4 stars or higher

>`.\bin\BCompiler2.exe -f EveryDay.txt`  
>Running a task sequence from the script file