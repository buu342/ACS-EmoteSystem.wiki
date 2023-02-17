Adding emotes is relatively easy and is just three steps: 
1) Adding the assets
2) Adding the DECORATE code
3) Adding the ACS code. 

You can use the default emotes WAD as a base for your own WAD.

### Emote asset requirements

The only requirements for your emotes are the following:
* Emote sprite sizes should be 120x120. Not smaller nor larger. This is to ensure that all emotes look correct in both the wheel and the config menu.
* Emote sprites should have their offset sets to 60 and 112 respectively. You can do this quickly by right clicking the sprites in SLADE and selecting `Modify GFX Offsets`, and choosing `Monster` in `Automatic Offsets`.

That is basically it.

### Creating emote DECORATE code

The core WAD provides an EmoteBase class which you can derive from if you want (it's not required, you can do them as you please). The only major requirement for an emote is that it is clientside, which is set with the `+CLIENTSIDEONLY` flag.

You can use the following code from the default emotes WAD for your own emotes, obviously changing `XXXX` to match your emote sprites and `NAMEHERE` to whatever the emote should be called.
```
ACTOR Emote_NAMEHERE : EmoteBase
{
	States
	{
		Spawn:
			XXXX A 1 Bright
			XXXX AAAAAAA 1 Bright A_ChangeVelocity(0, 0, -1, CVF_RELATIVE)
			XXXX A 10 Bright A_ChangeVelocity(0, 0, 0, CVF_REPLACE)
			XXXX AAAAAAAAAA 1 Bright A_FadeOut(0.1)
			Stop
	}
}
```

### Registering emotes in ACS

Lastly, you need some ACS code to actually register the emotes for users to access them. This is done by calling the `DoomEmotes_RegisterEmote` script in an `OPEN CLIENTSIDE` script. I recommend using `ACS_NamedExecuteAlways` for the task.

The first argument of the `DoomEmotes_RegisterEmote` is a string with the name of the DECORATE entity to spawn, the second is a string with the emote sprite to use for the wheel/config menu, and the third argument is a string with the sound to play when the emote is created (the sound must be registered in an `SNDINFO` lump). You can skip any one of these arguments by using the empty string `""`.

Lastly, the script should be compiled as a library, placed between `A_START` and `A_END` lumps, and called in a `LOADACS` lump. 

#### Example
I create the following code to register two emotes:
```
#library "myemotes"
#include "zcommon.acs"

Script "DoomEmotes_InitializeMyCustomEmotes" OPEN CLIENTSIDE
{
	ACS_NamedExecuteAlways("DoomEmotes_RegisterEmote", 0, "Emote_Custom1", "EMC1A0", "CustomEmotes/Name1");
	ACS_NamedExecuteAlways("DoomEmotes_RegisterEmote", 0, "Emote_Custom2", "EMC2A0", "CustomEmotes/Name2");
}
```
Since I have used `myemotes` for the `#library` name, the compiled ACS lump *must* be called `MYEMOTES`, and it must be placed between `A_START` and `A_END` lumps. Finally, for the code to actually execute ingame, a lump called `LOADACS` must be created (it can be anywhere in your WAD, I usually place it at the very top next to the `DECORATE`, `SNDINFO`, etc...) which contains the following code:
```
MYEMOTES
```
That's all. Now, if you load the core WAD and your custom WAD, and you open the emote config menu, your custom emotes should show up and are ready to be placed on the wheel (and used).