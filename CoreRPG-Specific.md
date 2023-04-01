CoreRPG is special. Unlike the other systems that typically have 4 to 5 roll types, CoreRPG only has "dice" rolls (no checks and saves). You can use dice (d4, etc...) rolls work just like in the other rulesets.  
The skill roll entries are composed of 2 to 3 entries separated by `~`. These can look up information on the character sheet to roll specific dice or modifiers. For example, to look up what dice or modifier to use for a character with a major heading of "Attack", an entry of "Melee", and a default roll of a d20, the entry would be `Attack~Melee~d20`. The last `~` and dice expression is optional.  
This lookup only works on PCs (not NPCs). If the requested skill is not available on the specific character, it will roll the default dice roll entered if present. Otherwise, it will present a message that the roll is not defined for the given character.  
Other example rolls   
`Stats~Strength`  
`Weapon~Crossbow~d12+1`  
`Strength~Strength`