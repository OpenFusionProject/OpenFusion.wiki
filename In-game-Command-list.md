## Custom Commands
> Custom commands are parsed and handled by the OpenFusion server. When a chat message is received that starts with the command prefix (default: `/`), instead of sending that chat to other players the server intercepts the message. Account levels are separate from the normal player level, and determine which commands they have access to - a lower number being more permissive.

| Command | Description | Required Acclevel |
| --- | --- | --- |
| /players | Print all players on the server | 30 |

## Built-in Commands
> These commands are parsed clientside, then put into a packet before being sent to the server. For example, /speed sends a ``P_CL2FE_GM_REQ_PC_SET_VALUE`` packet with iSetValueType equal to 6. Some of these built-in commands do not interact with the server at all, such as /viewcol, /hideui and /viewloc.

| Command | Description | Implemented? |
| --- | --- | --- |
| /chwarp | TODO: Add description | :white_check_mark: |
| /chnum | TODO: Add description | :white_check_mark: |
| /chinfo | TODO: Add description | :white_check_mark: |
| /qinven | TODO: Add description | :white_check_mark: |
| /emote | TODO: Add description | :white_check_mark: |
| /dance | TODO: Add description | :white_check_mark: |
| /motd | TODO: Add description | :white_check_mark: |
| /announce | TODO: Add description | :white_check_mark: |
| /bcast | TODO: Add description | :white_check_mark: |
| /nano_equip | TODO: Add description | :white_check_mark: |
| /nano_unequip | TODO: Add description | :white_check_mark: |
| nano_active | TODO: Add description | :white_check_mark: |
| /speed | Sets movement speed to the specified value | :heavy_check_mark: |
| /jump | TODO: Add description | :white_check_mark: |
| /warp | TODO: Add description | :white_check_mark: |
| /goto | TODO: Add description | :white_check_mark: |
| /warptopc | TODO: Add description | :white_check_mark: |
| /itemN | TODO: Add description | :white_check_mark: |
| /itemQ | TODO: Add description | :white_check_mark: |
| /mapwarp | TODO: Add description | :white_check_mark: |
| /nano | TODO: Add description | :white_check_mark: |
| /nanoArr | TODO: Add description | :white_check_mark: |
| /summon | TODO: Add description | :white_check_mark: |
| /groupsummon | TODO: Add description | :white_check_mark: |
| /summonshiny | TODO: Add description | :white_check_mark: |
| /unsummon | TODO: Add description | :white_check_mark: |
| /nanoskill | TODO: Add description | :white_check_mark: |
| /mission | TODO: Add description | :white_check_mark: |
| /task | TODO: Add description | :white_check_mark: |
| /unstick_n | TODO: Add description | :white_check_mark: |
| /unstick_i | TODO: Add description | :white_check_mark: |
| /unstick_ui | TODO: Add description | :white_check_mark: |
| /locate_i | TODO: Add description | :white_check_mark: |
| /locate_ui | TODO: Add description | :white_check_mark: |
| /locate_n | TODO: Add description | :white_check_mark: |
| /teleport2me_n | TODO: Add description | :white_check_mark: |
| /teleport2me_i | TODO: Add description | :white_check_mark: |
| /teleport2me_ui | TODO: Add description | :white_check_mark: |
| /teleportXYZ_i | TODO: Add description | :white_check_mark: |
| /teleportXYZ_ui | TODO: Add description | :white_check_mark: |
| /teleportXYZ_n | TODO: Add description | :white_check_mark: |
| /teleportMapXYZ_i | TODO: Add description | :white_check_mark: |
| /teleportMapXYZ_n | TODO: Add description | :white_check_mark: |
| /teleportMapXYZ_ui | TODO: Add description | :white_check_mark: |
| /teleport_i_i | TODO: Add description | :white_check_mark: |
| /teleport_ui_ui | TODO: Add description | :white_check_mark: |
| /teleport_i_n | TODO: Add description | :white_check_mark: |
| /teleport_n_n | TODO: Add description | :white_check_mark: |
| /kick_i | TODO: Add description | :white_check_mark: |
| /kick_ui | TODO: Add description | :white_check_mark: |
| /kick_n | TODO: Add description | :white_check_mark: |
| /invisible | TODO: Add description | :white_check_mark: |
| /invulnerable | TODO: Add description | :white_check_mark: |
| /health | TODO: Add description | :white_check_mark: |
| /batteryW | TODO: Add description | :white_check_mark: |
| /batteryN | TODO: Add description | :white_check_mark: |
| /fusionmatter | TODO: Add description | :white_check_mark: |
| /taros | TODO: Add description | :white_check_mark: |
| /gmmarker | TODO: Add description | :white_check_mark: |
| /equipitem | TODO: Add description | :white_check_mark: |
| /viewloc | TODO: Add description | :white_check_mark: |
| /mute_i_on | TODO: Add description | :white_check_mark: |
| /mute_i_off | TODO: Add description | :white_check_mark: |
| /mute_ui_on | TODO: Add description | :white_check_mark: |
| /mute_ui_off | TODO: Add description | :white_check_mark: |
| /mute_n_on | TODO: Add description | :white_check_mark: |
| /mute_n_off | TODO: Add description | :white_check_mark: |
| /hideui | TODO: Add description | :white_check_mark: |
| /viewcol | TODO: Add description | :white_check_mark: |
| /shwarp | TODO: Add description | :white_check_mark: |
| /viewid | TODO: Add description | :white_check_mark: |
| /rateF | TODO: Add description | :white_check_mark: |
| /rateT | TODO: Add description | :white_check_mark: |
| /tasklog | TODO: Add description | :white_check_mark: |