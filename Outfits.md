
## Where is my outfit preset saved?
That's here. {mod_location}\F4SE\Plugins\F4OS\Outfits.

There is at least one file, PipboyAddition.f4oss. Contents is same to below.  
```
Fallout4.esm|1b9b87
keep_original
player_invisible
```  
This will use for example in this document.

## .F4OSS file?
.f4oss file is just text file. But this special exension make find preset file easier and reduce miss read non-preset file.

## File Structure

### File name
File name is used for outfit name. So if you change file name, it affect to in-game outfit name (at restart).

### Apparel line
`Fallout4.esm|1b9b87`  
This is example Apparel line. This line means "Vault 81 Pipboy, no object modification, no custom name.", syntax is {plugin_name}|{form_id_hex}[|{omod1plugin_name},{omod1form_id_hex}|{omod2plugin_name},{omod2form_id_hex}|{omod3plugin_name},{omod3form_id_hex}|...][|:{custom_name_base64}]

### keep_original
This is same to [overwrite option](https://github.com/sylee0424/F4OS-wiki/wiki/Interface-help-and-general-usage#2-do-not-overwrite-option).

### player_invisible
This line make this outfit to invisible in interface. If you already open interface in game, you find no outfit was there except "default". This option is explain why didn't see this.

### power_armor
This line mean "This outfit is only for powerarmor.". If you want manually create power armor outfit, you must add this line.

### Comment
Comment is can write by #. if text is after #, it is ignored. there is no multiline comment.
