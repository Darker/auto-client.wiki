I'm going to add answers to any questions users had in the past.

##I can't click on start button! It's disabled!  
  The start button is only enabled when PVP.net Client is running. It wouldn't do anything anyway when the game is not running, so I decided to disable it to make that clear. Further more, the program is currently using `PVP.net` string to find the window so you might need to turn the client to english. If the PVP.net client **is running** but the button is **still disabled** please [file an issue](https://github.com/Darker/auto-client/issues/new).

##The program is not doing anything!
  Typically, this happens because you're running PVP.net Client in Administrator mode. For security reasons, OS protects Administrator's windows from non-administrator programs, such as mine. If you want to run PVP.net Client as administrator, you will also have to run the AutoClient as administrator. It is recommended that you do so using [this batch file](https://github.com/Darker/auto-client/blob/master/release_aditional_files/run-as-admin.bat). In version 3, this will be handled automatically for you.