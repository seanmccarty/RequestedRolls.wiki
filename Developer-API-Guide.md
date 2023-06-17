Check out the [Issue Tracker](https://github.com/seanmccarty/RequestedRolls/issues) for current ideas and issues.

## Popup saving throws   
### You can register your roll types to show as popups by default. If 
1. Processing happens on host side
2. and it needs to be sent to the client for display
3. and it has a unique roll type (i.e. `rRoll.sType`)  

Then you should use `RRActionManager.registerRollType(sNewRollType)`.  
The equivalent function to remove the roll type is `unregisterRollType(sType)`.  

###  You can also register the starting string of a save description. If
1. It is a saving throw that defines `rRoll.sSaveDesc`
2. and your `sSaveDesc` always starts with the same string  

This part will work regardless of whether the roll originates on host or client.  
Then you should use `RRActionManager.registerSaveDescription(sNewDesc)`, where `sNewDesc` is the what your `rRoll.sSaveDesc` starts with.  
The equivalent function to remove the roll description is `unregisterSaveDescription(sDesc)`.  

For example, `RRActionManager.registerRollType("concentration")` and `RRActionManager.registerSaveDescription("[SAVE VS")`
