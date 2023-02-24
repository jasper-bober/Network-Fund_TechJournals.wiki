In this lab, the process for arp requests and replies was tested as broadcasts were made between hosts in a LAN.

arp -d: to clear arp cache, clearing space of past broadcasts 

The main issue encountered during the lab was clearing the arp cache. The command would only work if the command terminal ran as the administrator. Another issue encountered was the last broadcast did not appear as an arp but rather an ICMP broadcast. 

Make sure to document among other things, how to dump your arp cache in Linux.
To dump the arp cache in Linux, type "ip -s -s neigh flush all" in the command line. (the video is not shown in module 2)