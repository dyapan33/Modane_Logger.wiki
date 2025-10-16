# Welcome to the Modane_Logger wiki!
## Getting Started
### Init
This is how to initialise the logger!** By the way make sure you have built this project before initialising.**
***
`Logging::Logger MyLogger;`
***
This line of code is required.
***
`MyLogger.Init(true, true, true);`
***
For your information on the Init function, the first 'true' is for whether you want Debug logging level to be supported, the second 'true' is for whether you want Trace logging level to be supported, and the final 'true' is for whether you want to have saving the log enabled.
***
`MyLogger.ClearLogFile("Log.txt");`
***
Only include this into your code if you have saving enabled.
***
`MyLogger.Save("Log.txt");`
***
Only include this into your code if you have saving enabled.
***
Now you can use any function you want from this library!