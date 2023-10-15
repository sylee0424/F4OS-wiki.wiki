
## Where is my outfit preset saved?
That's here. {mod_location}\F4SE\Plugins\F4OS\Outfits.

There is at least one file, PipboyAddition.f4oss. Contents is same to below.  
```
Fallout4.esm|1b9b87|0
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
`Fallout4.esm|1b9b87|0`  
This is example Apparel line. This line means "Vault 81 Pipboy, no mesh change, no material swap.", syntax is {plugin_name}|{form_id_hex}|{addon_index}[|{matswap1plugin_name},{matswap1form_id_hex}|{matswap2plugin_name},{matswap2form_id_hex}|{matswap3plugin_name},{matswap3form_id_hex}|...]

### keep_original
This is same to [overwrite option](https://github.com/sylee0424/F4OS-wiki/wiki/Interface-help-and-general-usage#2-do-not-overwrite-option).

### player_invisible
This line make this outfit to invisible in interface. If you already open interface in game, you find no outfit was there except "default". This option is explain why didn't see this.

### Comment
Comment is can write by #. if text is after #, it is ignored. there is no multiline comment.
