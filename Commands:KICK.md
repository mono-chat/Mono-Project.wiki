## KICK

Command: `KICK`<br>
Parameters: `<channel> <user> [<comment>]`

The KICK command can be  used  to  forcibly  remove  a  user  from  a channel.
It 'kicks them out' of the channel (forced [[PART]]).

Only a channel operator may kick another user out of a channel.
Each server that receives a KICK message checks that it is valid (ie the sender is actually a channel operator) before removing the victim from the channel.

## Numeric Replies:
* ERR_NEEDMOREPARAMS
* ERR_NOSUCHCHANNEL
* ERR_BADCHANMASK
* ERR_CHANOPRIVSNEEDED
* ERR_NOTONCHANNEL

## Changes
### IRCX
The channel operator may only remove a user who has the same level as them or lower.

Examples:
* A channel operator may not remove a channel owner.
* A server administrator may remove a channel operator.