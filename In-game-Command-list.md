## Built-in Commands
> These commands are parsed clientside, then put into a packet before being sent to the server. For example, /speed sends a ``P_CL2FE_GM_REQ_PC_SET_VALUE`` packet with iSetValueType equal to 6. Some of these built-in commands do not interact with the server at all, such as /viewcol, /hideui and /viewloc.

| Command | Description | Implemented? |
| --- | --- | --- |
| /speed | Sets movement speed to the specified value | :heavy_check_mark: |
| /rateT | Changes rate at which you receive Taros | :white_check_mark: |

## Custom Commands
> Custom commands are parsed and handled by the OpenFusion server. When a chat message is received that starts with the command prefix (default: `/`), instead of sending that chat to other players the server intercepts the message. Account levels are separate from the normal player level, and determine which commands they have access to - a lower number being more permissive.

| Command | Description | Required Acclevel |
| --- | --- | --- |
| /players | Print all players on the server | 30 |