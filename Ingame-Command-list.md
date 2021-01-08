## Custom Commands
> Custom commands are parsed and handled by the OpenFusion server. When a chat message is received that starts with the command prefix (default: `/`), instead of sending that chat to other players the server intercepts the message. Account levels are separate from the normal player level, and determine which commands they have access to - a lower number being more permissive.

| Command | Description | Required Acclevel |
| --- | --- | --- |
| /help | List all unlocked server-side commands. | 100 |
| /access | Print your access level. | 100 |
| /hide | Hide yourself from the global player map. | 100 |
| /unhide | Un-hide yourself from the global player map. | 100 |
| /population | Check how many players are online. | 100 |
| /redeem | Redeem a code item. | 100 |
| /refresh | Teleport yourself to your current location. | 100 |
| /unwarpable | Prevent buddies from warping to you. | 100 |
| /warpable | Re-allow buddies to warp to you. | 100 |
| /buff | Give yourself a buff effect. | 50 |
| /lair | Get the required mission for the nearest fusion lair. | 50 |
| /level | Change your character's level. | 50 |
| /levelx | Change your character's level (academy build). | 50 |
| /registerall | Register all SCAMPER and MSS destinations. | 50 |
| /unregisterall | Clear all SCAMPER and MSS destinations. | 50 |
| /whois | Describe nearest NPC. | 50 |
| /instance | Print or change your current instance. | 30 |
| /mss | Edit Monkey Skyway routes. | 30 |
| /npcr | Rotate the nearest NPC to face you. | 30 |
| /npci | Move the nearest NPC across instances. | 30 |
| /summonW | Permanently summon NPCs. | 30 |
| /unsummonW | Delete permanently summoned NPCs. | 30 |
| /toggleai | Enable/disable mob AI. | 30 |
| /flush | Write all gruntwork to file. | 30 |
| /minfo | show details of the current mission and task. | 30 |
| /egg | Permanently summon a coco egg. | 30 |
| /tasks | list all active missions and their respective task ids. | 30 |
| /notify | Toggle receiving a message whenever a player joins the server. | 30 |
| /players | Output all players on the server to the chat. | 30 |
| /summonGroup | Summon group NPCs. | 30 |
| /summonGroupW | Permanently summon group NPCs. | 30 |

## Built-in Commands
> These commands are parsed clientside, then put into a packet before being sent to the server. For example, /speed sends a ``P_CL2FE_GM_REQ_PC_SET_VALUE`` packet with iSetValueType equal to 6. Some of these built-in commands do not interact with the server at all, such as /viewcol, /hideui and /viewloc. Also note that ID and UID are one in the same in OpenFusion.

| Command | Description | Implemented? |
| --- | --- | --- |
| /chwarp | TODO: Add description | :white_check_mark: |
| /chnum | TODO: Add description | :white_check_mark: |
| /chinfo | TODO: Add description | :white_check_mark: |
| /qinven | TODO: Add description | :white_check_mark: |
| /emote | TODO: Add description | :white_check_mark: |
| /dance | TODO: Add description | :white_check_mark: |
| /motd | TODO: Add description | :white_check_mark: |
| /announce, /bcast | TODO: Add description | :heavy_check_mark: |
| /nano_equip | TODO: Add description | :heavy_check_mark: |
| /nano_unequip | TODO: Add description | :heavy_check_mark: |
| /nano_active | TODO: Add description | :heavy_check_mark: |
| /speed | Sets movement speed to the specified value | :heavy_check_mark: |
| /jump | TODO: Add description | :heavy_check_mark: |
| /warp | TODO: Add description | :heavy_check_mark: |
| /goto | TODO: Add description | :heavy_check_mark: |
| /warptopc | TODO: Add description | :heavy_check_mark: |
| /itemN | TODO: Add description | :heavy_check_mark: |
| /itemQ | TODO: Add description | :white_check_mark: |
| /mapwarp | TODO: Add description | :white_check_mark: |
| /nano | TODO: Add description | :heavy_check_mark: |
| /nanoArr | TODO: Add description | :heavy_check_mark: |
| /summon | TODO: Add description | :heavy_check_mark: |
| /groupsummon | TODO: Add description | :white_check_mark: |
| /summonshiny | TODO: Add description | :white_check_mark: |
| /unsummon | TODO: Add description | :heavy_check_mark: |
| /nanoskill | TODO: Add description | :heavy_check_mark: |
| /mission | TODO: Add description | :white_check_mark: |
| /task | TODO: Add description | :white_check_mark: |
| /unstick_n | TODO: Add description | :heavy_check_mark: |
| /unstick_i | TODO: Add description | :heavy_check_mark: |
| /unstick_ui | TODO: Add description | :heavy_check_mark: |
| /locate_i | Locates a player by ID. | :heavy_check_mark: |
| /locate_ui | Locates a player by UID. | :heavy_check_mark: |
| /locate_n | Locates a player by first and last name. | :heavy_check_mark: |
| /teleport2me_n | TODO: Add description | :heavy_check_mark: |
| /teleport2me_i | TODO: Add description | :heavy_check_mark: |
| /teleport2me_ui | TODO: Add description | :heavy_check_mark: |
| /teleportXYZ_i | TODO: Add description | :heavy_check_mark: |
| /teleportXYZ_ui | TODO: Add description | :heavy_check_mark: |
| /teleportXYZ_n | TODO: Add description | :heavy_check_mark: |
| /teleportMapXYZ_i | TODO: Add description | :heavy_check_mark: |
| /teleportMapXYZ_n | TODO: Add description | :heavy_check_mark: |
| /teleportMapXYZ_ui | TODO: Add description | :heavy_check_mark: |
| /teleport_i_i | TODO: Add description | :heavy_check_mark: |
| /teleport_ui_ui | TODO: Add description | :heavy_check_mark: |
| /teleport_i_n | TODO: Add description | :heavy_check_mark: |
| /teleport_n_n | TODO: Add description | :heavy_check_mark: |
| /kick_i | Kick a player by ID. | :heavy_check_mark: |
| /kick_ui | Kick a player by UID. | :heavy_check_mark: |
| /kick_n | Kick a player by first and last name. | :heavy_check_mark: |
| /invisible | Makes your player character invisible and disables mob aggro. Note: can be buggy. | :heavy_check_mark: |
| /invulnerable | Makes players unable to interact with you, and disables mob aggro. | :heavy_check_mark: |
| /health | Sets your health to the amount specified. Max health does not change. | :heavy_check_mark: |
| /batteryW | Modifies the amount of Weapon Boosts that you have. | :heavy_check_mark: |
| /batteryN | Modifies the amount of Nano Potions that you have. | :heavy_check_mark: |
| /fusionmatter | Modifies the amount of Fusion Matter that you have. | :heavy_check_mark: |
| /taros | Modifies the amount of Taros that you have. | :heavy_check_mark: |
| /gmmarker | TODO: Add description | :heavy_check_mark: |
| /equipitem | TODO: Add description | :white_check_mark: |
| /viewloc | Toggles display of coordinates and other attributes (clientside). | :heavy_check_mark: |
| /mute_i_on | Mute a player by ID. | :heavy_check_mark: |
| /mute_i_off | Unmute a player by ID. | :heavy_check_mark: |
| /mute_ui_on | Mute a player by UID. | :heavy_check_mark: |
| /mute_ui_off | Unmute a player by UID. | :heavy_check_mark: |
| /mute_n_on | Mute a player by first and last name. | :heavy_check_mark: |
| /mute_n_off | Unmute a player by first and last name. | :heavy_check_mark: |
| /hideui | Hides all UI elements (clientside). | :heavy_check_mark: |
| /viewcol | Highlight all collision hulls (clientside). | :heavy_check_mark: |
| /shwarp | TODO: Add description | :white_check_mark: |
| /viewid | TODO: Add description | :white_check_mark: |
| /rateF | Adjusts rate at which you receive Fusion Matter. | :white_check_mark: |
| /rateT | Adjusts rate at which you receive Taros. | :white_check_mark: |
| /tasklog | Prints all active tasks to debug logfile (clientside). | :heavy_check_mark: |