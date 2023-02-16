# Opening and using the wheel

By default, the emote wheel is bound to the letter `G`. This can be changed by going to `Options -> Customize Controls -> Emotes -> Emote Wheel`. Alternatively, you can bind `+emotewheel` in the console.

To emote, simply press the emote wheel keybind, drag the mouse to the relevant emote, and then let go of the keybind to emote.

# Changing the emotes on the wheel

By default, the emote config menu is bound to the letter `H`. This can be changed by going to `Options -> Customize Controls -> Emotes -> Emote Config Menu`. Alternatively, you can bind `+emotemenu` in the console.

To modify the emote wheel, simply press the emote config menu keybind, click one of the desired emotes, and then click on the wheel slot to replace. You can remove emotes from the wheel by clicking the big red X with the words "Remove Emote" in the list of emotes. You are also allowed to put the same emote in multiple wheel slots. 

Your emote configuration should persist between servers. Be aware that if servers do not share the same emote packs, the custom emotes will not appear in the wheel (instead showing as blank).

# Configuring the emote system

Players have the following clientside options to tailor their emote experience:
```c
bool emotesystem_client_disabled = false;      // Disable seeing emotes
bool emotesystem_client_disablesounds = false; // Disable emote sounds
```
You can configure the exact same options in the emote config menu covered in the [Changing the emotes on the wheel](#changing-the-emotes-on-the-wheel) section by clicking the checkboxes on the bottom of the menu.