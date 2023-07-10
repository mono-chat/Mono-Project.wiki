## KICK

Command: `KICK`<br>
Parameters: `<channel> <user> [<comment>]`

The KICK command can be  used  to  forcibly  remove  a  user  from  a channel.
It 'kicks them out' of the channel (forced [[PART|Commands:Part]]).

Only a channel operator may kick another user out of a channel.
Each server that receives a KICK message checks that it is valid (ie the sender is actually a channel operator) before removing the victim from the channel.

## Numeric Replies:
* [ERR_NEEDMOREPARAMS](Numerics#ERR_NEEDMOREPARAMS)
* [ERR_NEEDMOREPARAMS](Numerics#ERR_NEEDMOREPARAMS)
* [ERR_NOSUCHCHANNEL](Numerics#ERR_NOSUCHCHANNEL)
* [ERR_BADCHANMASK](Numerics#ERR_BADCHANMASK)
* [ERR_CHANOPRIVSNEEDED](Numerics#ERR_CHANOPRIVSNEEDED)
* [ERR_NOTONCHANNEL](Numerics#ERR_NOTONCHANNEL)