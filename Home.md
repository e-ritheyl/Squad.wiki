# Aliases
### Toggle
SQUAD to enable/disable trigger package
### Designate Leader
SQL|SQL [name] to become combat lead, or manually set in the event you join the group after it has already been called
### Designate Second
SQS [name] for combat lead to designate second in command, who will take over in the event the leader falls
### Squad Target
SQT (note, without argument) sets your target to match the leader's
### Group Up
GRP to follow the leader if you're standing near them, or path track/auto-follow
## Pyromancer (add-on)
### Designate Melder
SQMELD to mark yourself as the primary melder<br>
Presently this is only to echo the current usage, coordinating missile strikes.<br>
Future releases are planned to include integrated meld callouts for movement, node hits and more.
### Missile Target
SQM enables/disables auto-missile per primary melder's calls
### Melder Missile
SMT to call out for auto-missile prep, SMT [name] to fire


# Triggers
### Set Lead
When combat lead is designated, will begin capturing their target calls and prompts to gather/follow

`"Squad lead\: (\w+) \- group up on me at \((\d+)\)!`
### Set Second
Second in command declare- if it's you, you'll be made doubly aware

`(\w+) says, "Designating (\w+) as second in command."`
### Target Assist
Captures leader's target and prompts to adjust with SQT if needed

`(\w+) say(s?), \"TARGET (\w+)\."`
### Room Check
Routine for auto-follow, disables upon meeting condition

`return isPrompt()`
### Prompt String
Appends prompt line with leader/target names

`return isPrompt()`
### Pass Command
Tells designated second in command to take over the squad

`^You have been slain by`
### Command Passed
Other half of the above, takes over if you are the designated second

`(.*) "I'm down, take over!"$`


# Scripts
### Squad Echo
Cosmetic for package echoes, short and customizable
