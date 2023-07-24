These raw numerics were manually collected by eXonyte during MSN's operation. It is not an exhaustive list, but does include all of the numerics that were likely to be found day-to-day as a normal user.

| Numeric | Description                              | Raw data                                                                           |
| ------- | ---------------------------------------- | ---------------------------------------------------------------------------------- |
| 600 series |
| 613 | /finds reply (room was found)            | :server 613 [yournick] :newserver newport                                          |
| 641 | /findu reply (find a friend list header) | :server 641 [yournick] :Nick Server Channel                                        |
| 642 | /findu reply (find a friend list)        | :server 642 [yournick] foundnick newserver newroom                                 |
| 643 | End of /findu reply                      | :server 643 [yournick] :End of /FINDU                                              |
| 700 series |
| 701 | Category not found (room creation)       | :server 701 [yournick] :Category not found                                         |
| 702 | /finds reply (room not found)            | :server 702 [yournick] :Channel not found                                          |
| 705 | /finds reply (room already exists)       | :server 705 [yournick] :Channel with same name exists                              |
| 706 | Invalid room name (room creation)        | :server 706 [yournick] :Channel name is not valid                                  |
| 708 | Input Flooding                           | :server 708 [yournick] :Input flooding. Closing link.                              |
| 709 | /findu reply (nickname not found)        | :server 709 [yournick] :Nickname not found                                         |
| 800 series |
| 800 | IRCX support info                        | :server 800 [yournick] [IRCX flags]                                                |
| 801 | Access entry added                       | :server 801 [yournick] [target] [type] [hostmask] [minutes] [youruserid] :[reason] |
| 802 | Access entry deleted                     | :server 802 [yournick] [target] [type] [hostmask]                                  |
| 803 | Start of access list                     | :server 803 [yournick] [target] :Start of access entries                           |
| 804 | Access list entry                        | :server 804 [yournick] [target] [level] [mask] [minutes] [setby] :[reason]         |
| 805 | End of access list                       | :server 805 [yournick] [target] :End of access entries                             |
| 818 | /prop [target] reply                     | :server 818 [yournick] [target] [propname] [value]                                 |
| 819 | End of /prop [target] reply              | :server 819 [yournick] [target] :End of properties                                 |
| 820 | Access cleared                           | :server 820 [yournick] [target] [type] :Clear                                      |
| 821 | User returning from away                 | :user 821 :User unaway                                                             |
| 822 | User going away                          | :user 822 :[reason]                                                                |
| 900 series |
| 902 | Badly formed parameters                  | :server 902 [yournick] :Badly formed parameters                                    |
| 906 | /mode target is non-subscriber           | :server 906 [yournick] [target] :Cannot make host due to admin restriction         |
| 908 | No permission                            | :server 908 [yournick] :No permissions to perform command                          |
| 909 | User already authenticated               | :server 909 [yournick] :Already Authenticated                                      |
| 910 | Gatekeeper authentication failed         | :server 910 * GateKeeper :Authentication failed                                    |
| 913 | No access                                | :server 913 [yournick] [target] :No access                                         |
| 914 | Duplicate access entry                   | :server 914 [yournick] :Duplicate access entry                                     |
| 915 | Unknown access entry                     | :server 915 [yournick] :Unknown access entry                                       |
| 923 | Whispers not permitted                   | :server 923 [yournick] [target] :Does not permit whispers                          |
| 924 | No such object (invalid target)          | :server 924 [yournick] [target] :No such object found                              |
| 927 | Already in the room                      | :server 927 [yournick] [roomname] :Already in the channel.                         |
| 932 | Profanity not permitted                  | :server 932 [yournick] [target] [badword] :Profanity not permitted                 |
| 934 | Channel closed by server                 | :server 934 [yournick] [roomname] :Channel moved due to regroup                    |
| 999 | Unknown error                            | :server 999 [yournick] :Unknown error code [errorcode]                             |