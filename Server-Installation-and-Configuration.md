This page covers everything a server owner needs to enable and configure the emote system.

### What WADs do I need?

You need at least two WADs. First, you'll need one of the core WADs. This usually follows the name of `EmoteSystem-CorePORTNAMEHERE-v#.wad` (where `PORTNAMEHERE` refers to the source port which the given core is compatible with, and `#` being the WAD version), and it contains the base code to get the emote system working. The second WAD you'll need is a collection of emotes for the Emote System to use. An example emote system is provided by this very repository, under the name `EmoteSystem-DefaultEmotes-v#.wad`, which should work on any of the source ports supported by the cores.

You can load as many emote packs as you want. You should always load the core first, and then the emote packs (as they are reliant on the core).


### What sort of configure options do I have?

By default, the emote system does not let users spam them to be annoying. The cooldown between emotes, as well as punishments for spamming, can be controlled by the following CVARs:
```c
int   emotesystem_server_spammax = 5;          // Max amount of emotes a player can spam before being punshed (0 disables the anti-spam system)
float emotesystem_server_spamregentime = 3.0;  // Time it takes for 1 amount of spammax to regen (in seconds)
float emotesystem_server_cooldowntime = 1.0;   // Time between successive emotes (in seconds)
float emotesystem_server_spampunishtime = 5.0; // Time that a player is punished for when they run out of spammax (in seconds) 
```