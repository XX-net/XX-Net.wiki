Block is part of the new protection mechanism in 1.11.2

## protection mechanism
The reason is that certain ip connections are set as honeypots, and after being detected, they will be blocked for a short time.
On the one hand, these IPs need to be blacklisted internally, and on the other hand, the Internet needs to be suspended for a period of time.

At present, GFW seldom uses honeypots, but uses other shielding strategies instead. But the situation varies from place to place.
But the Block status basically indicates that there is a problem with the connectivity with the GAE server.

## If it is in the countdown state of Block for a long time
I suggest you take a look at XX-Net/data/goagent/bad_ip2.txt
If there are already seven or eight items, it is recommended that you submit the content of this file, as well as your region and network status to Issue
Example: https://github.com/XX-net/XX-Net/issues/247