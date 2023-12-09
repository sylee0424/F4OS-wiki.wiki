
## Before anything
You must install [MCM](https://www.nexusmods.com/fallout4/mods/21497).

## MCM is Necessary?
It's not necessary if you can complie papyrus or type console command each time. If not, MCM is necessary.  

## Where is option?
Press [Esc] will display pause menu, there are "Mod Config" button, click it. Now you are in MCM menu, press "Fallout 4 Outfit System" at left list will display option.

## Interface option

### Hotkey for Interface Start
It is as you read. Press [Hotkey] will display interface as target faced npc or player self.

### Big button text size, Small button text size, List text size, Label text size
It is as you read too. Change text size in Interface. default value is 48, 36, 30, 20.

### Anchor position
If you want move interface, this option will provide fixed point for [X Posistion] and [Y Posistion]. those two options are work move away from fixed point. default value is Top-Left.

### X Posistion, Y Posistion
Setting for how long away from [Anchor position]. default value is 0, 0.

### Interface scale
Stretch interface to scale. 1 is full screen (in 16:9 ratio screen). default value is 1.

### Background opacity
Set opacity of left and right list. Not affect in other component. default value is 1 (opaque).

### Text color, Base background color, Base border color, Highlight background color, Highlight border color
Set color of Interface. Only hexadecimal number is aqquired. ex) FF0000(red), 00FF00(green), 0000FF(blue).

## Debug

### Hotkey for Debug
Same to Hotkey for Interface Start, but this target only picked reference in console. If that's not npc or container, not work.

### Display only overrided
When on this option, mod checks your real outfit and apply only you already worn parts. default value is off.

### Disable NPC outfit lookup
This mod have lookup feature for automaticaly apply outfit, but this option will stop lookup feature.  
For detail, this option stop "save" lookup. so if you want remove every lookup, you need to remove contents of [Lookups.txt](https://github.com/sylee0424/F4OS-wiki/wiki/Lookups.txt)

### NPC outfit lookup type
Set type of outfit data for npc. default value is Reference.

### Save outfit for temp ref
Enable save outfit for temporal reference (a references who created by script or quest). default value is off.

### Remove underarmor scaling
Disable underarmor scaling. This will prevent skin inflation, but can cause visual glitch.

### Track Not Assigned Actor
Option for when "NPC outfit lookup type" is not "Reference". This will apply changes for duplicated npc at immidiate, but can cause rag and pause.

### Disable Power Armor Support
2.5.0.0 and after version contains power armor support, but someone want revert back it. This will disable support, so make simmilar experience.

### Armor Reequip Enable
Option for compatibility to [HHS](https://www.nexusmods.com/fallout4/mods/39850). If on, reequip some armor after apply outfit, and that action will make HHS correct actor's height.

### Armor Reequip Delay (millisecond)
Option for adjust delay from apply outfit to reequip armor when "Armor Reequip Enable" is on. If too small, HHS can't correct height, so never set too small.

### Interface Language
Set interface's translation file. Translation file is located [{mod_location}\F4SE\Plugins\F4OS\L10N](./L10N). If there are no specified file, mod will try game language file. If still no file, this will work as "en" (= load en.txt file).