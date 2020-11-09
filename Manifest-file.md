`manifest.txt` is the only and most necessary file for mod-sdk to list a mod. It holds all the data necessary to display and retrieve information about a mod.<br />

An example of manifest.txt contents:<br />
`[MOD]`<br />
`Name = BIOHAZARD: SPEEDRUNNER EDITION`<br />
`Title = BIOHAZARD(R) PC`<br />
`Module = test.dll`<br />
`OldTimer = 1`<br />
`Japanese = 1`<br />
`Quickturn = 0`<br />
`SavePath = mod\save`<br />
## Name
Name of the mod in the Mod Selector dialog.<br />
## Title
What appears on the title bar of the game window. Leave empty for default game title.<br />
## Module
Name of the DLL containing any extra code. Leave empty if there is no custom code.<br />
## Japanese
Optional, overrides INI option and can force the game to work in Japanese or English.<br />
## SavePath
Optional, overrides path used to store save files. Enable this and point it to a valid folder in order to have your mod use separate save data from the main game.<br />
## RdtUseXml
Optional, forces mod to use text data coming from RDT files instead of XML. This effectively overrides also XML data which triggers from the Classic REbirth DLL in English mode.