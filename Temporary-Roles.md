# What is a temporary role ?
In the context of Discord, a temporary role is a role that is assigned to a user for a limited period of time, after which it is automatically removed. Temporary roles can be useful for special events or activities where users need temporary permissions or access to certain channels or features.

# Features
* R4 may add roles to other users for a time periode in days
* <s>R4 may remove given role from one user</s>
* <s>Users can select roles for Hell events to get notifications or notify other people that a specific event is happening in game</s>
* <s>Users can get temporary roles from allowed list</s>

# How it works (R4) 
Currently only one command is available it's the add_role_to. This will give a role to selected user. Only Members with Manage Role permission are allowed to use it. In order to revoke a role set on a user you may enter a duration of 0. Will be corrected in next the version. 
The command is the following : 
`/add_role_to [username] [role] [duration]`
* Minimum duration is 0 and maximum is 2^31
* 0 Meaning it will clear the role immediately
* It can be executed in any channel