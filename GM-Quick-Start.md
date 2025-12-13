For an explanation of the options you can set, see the [Options Menu](Options-Menu).  
Reference the below photo with explanations of how the console works.  
  
Apply modifiers as desired using the modifier box in the lower left of your desktop.  
  
To send a roll you can either:
1. Select characters
2. Select the appropriate option from a combo box
3. Set the DC as appropriate
4. Click the die button to Request the Roll   

Or :   
1. Select the appropriate option from a combo box
2. Set the DC as appropriate
3. Drag the die button onto the target of choice to Request the Roll. These can also be dragged directly to the combat tracker.  

# Main Console
![Console Showing Callouts for Various Features](images/MainTab.png)
## My Pending Rolls (1)
Click this button to show rolls that are currently available for the GM if you closed the window.
## Selector Windows (2)
You can select each character currently available in the Combat Tracker. You can hover over a character to get the name. (Names don't update until you have opened the Combat Tracker during the session.)  
A green frame indicates a character is selected. The dragon PC and skeleton NPC are currently selected.  
A red dot indicates that character has rolls to make. The dragon PC has rolls to make.
A yellow dot indicates the character currently active in the combat tracker.  
  
Right click on a portrait to see options for that character
* Make All Rolls
* Cancel All Rolls
* Select Same Targets - Selects the same targets as the character you clicked
* Open Character Sheet
  
You can drag effects and rolls from the combat tracker onto character portraits as well for those rolls to be triggered.  
You can use the buttons next to the PCs and NPCs label to, from left to right, select all characters, select a random character, or deselect all characters.
## Expander Trays (3)
**Tip** Editing a DC is the same as editing at the bottom.
* The Check tray is open, but nothing has been selected to be shown.
* The Save tray is currently collapsed.
* The Skill tray is open and you can click the roll you want.
* The Die tray is currently hidden.  
## Settings (4)
**Hidden Rolls** When the eye is selected, all players see the roll results. If it is set to hidden, when the player makes a roll, it will go through the tower so that only the GM sees the results.  
**Click Expander Tray to Roll** When selected, clicking on a button in the expander tray sends that roll immediately. Normally, they only select the roll.  
**Link DC Fields** When selected, editing any DC field automatically edits them all. Normally, they are set on a per roll basis.  
**Auto Roll for GM** When selected, automatically rolls for all rolls sent to a GM controlled character and no popup is shown.  
**Clear Targets When Rolls Are Sent** When selected, clears selected characters after every roll.  
**Copy Active Targets from CT** Clears the selection and then selects the same targets as the currently active character in the CT.  
**Target All Characters Proficient in Current Skill**  Clears the current targeting and sets it to be all PCs and NPCs that are proficient or better in the skill currently selected in the combo box.  
## Roll Combo Boxes (5)
These boxes are largely self explanatory. Click the button with a die on it, to send the roll of the selected type.

***

# Options Page

For the four main roll types, you can add custom named rolls.
For each roll type, you can set the width of the boxes you want for the large buttons.
If you set the button to Hidden on Console, it will hide the expander tray of large buttons for that type.
For each entry, there are four pieces of information.
* Show in Combobox: If selected, you can pick it in the main comboboxes.
* Show in Big Buttons: If selected, it will show up as one of the large buttons.
* Name: The exact name of the roll to be done.
* Short Name: (optional) If present, this will be displayed in the expander trays instead of the full name.

**Tip** Enter subskills with the pattern "Skill (Subskill)" i.e. Knowledge (Squiggle). Do not use parentheses unless you are indicating a subskill. The skill still needs to be entered on each PC character sheet or a generic roll will be done.  
**Tip** Most dice expressions are supported. For example, (3d4+2d6)kl2, 1d6+3, 2d6d1, d4+d20 all work, but (3*2)d6 does not.


![Console Showing the Options Menu](images/OptionsTab.png)

# Staged Rolls
I will use Bardic Inspiration as an example. Follow along in the picture.
1. Click on the green plus to add a new roll.
2. Click to to open the details.
3. Enter the name of the identifier and its type. In this case, BardicInspiration and Effect. This means that when a character has the effect "BardicInspiration" they will get the popup. If there are no spaces in the identifier, players can put a colon and then a dice string such as "BardicInspiration:1d6". If you would like spaces in your identifier, it will look for exact matches only.
4. Place a checkmark by the rolls types you would like the popup to show for. You can add additional roll types by manually typing them in - must match the case insensitive internal ruleset name - or drag a roll onto the sheet of the type that you would like to add. e.g. drag a skill roll onto the window instead of the chat.  

Now if the character has the correct identifier and their character makes one of the prescribed rolls, they will get a green popup in the manual rolls window.

See [Player Quick Start](Player-Quick-Start) for how to use this feature for your own characters.  
![Explanation of Setting Up Staged Rolls](images/StageRollGMGuide.png)

# Contest Rolls - 5E only
After you add a contest roll, it will show up on player and NPC character sheets automatically. After adding an entry, click on the gear to configure it.
1. Identifier - give it a name, e.g., grapple
2. Select which type of roll it is, e.g., check, save, skill
3. Add roll sub types as applicable, some roll types do not have sub types.
4. For each sub type, you will enter whether the originator or the target can roll that specific sub type. See below for how you could set up grappling for DnD 5E 2014.

![Contest Roll Grapple Example](images/contestRollExample.png)

# Chat command for rolls
The command can be typed and then dragged to the hotkey bar for easy access
The command will look something like this   
/RRcmd type:check|subType:charisma|DC:10|secret:true|target:Bing|target:Bong

Each argument is separated by a |. Each argument consists of a key value pair separated by a colon. The target parameter may be repeated.
Possible keys are as follows.
* **type**: the general category of the roll, e.g. save, check, skill, dice, init are typically available
* **subType** (optional): additional info needed for the roll, e.g. charisma, wisdom, 3d6.
* **secret** (optional, default=false): the word true or false. If true the roll will happen in the dice tower.
* **DC** (optional): for rulesets where the GM sets the DC, they may specify the target here
* **targetType** (optional): must be all, PC, or NPC to select all characters of that type
* **target** (optional, repeatable, default uses the RR console selection): the value for this is the display name of the character desired. If the name is not unique, it will make all of the characters with that name roll. If the target value is not passed, the roll will be sent to whoever is selected on the console.

# Ruleset specific /RRcmd types
5E: /RRcmd type:concentration ...

SFRPG: /RRcmd type:init|subType:skill ... where "skill" is the name of the skill you would like it to use, e.g., Stealth