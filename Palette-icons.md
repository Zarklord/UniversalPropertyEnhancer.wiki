Palette icons are a two step process:
1. Creating the icon data.
2. Applying the icon to the parts page.

## Creating the icon data
Create a prop file inside the folder paletteicons(create the folder also).
Name it whatever you would like, but you should probably name it whatever your mod is named.
Inside that file put the following:
```
key paletteSetButtonBackgroundIcon common~!bgicon.png #path to the bgicon
key paletteSetButtonIcon common~!icon.png #path to the icon
key paletteSetButtonLayout layouts~!0x98F661C7.layout #instanceID of the layout file to use
#usually, the default layout file is what you want.
texts paletteSetName
	(0x0!0x0) "" #name that shows when you mouseover the icon
end
int32 paletteSetSequenceNumber 1025 #determines the ordering of the paletteicons(not the ordering of the pages!)
```
## Applying the icon to the parts page
to apply the icon to your parts, in all editor keys, and palette pages put this line:
```
int32 palettePageSetId hash(MODNAME) #replace MODNAME with whatever the name of icon prop file is.
```