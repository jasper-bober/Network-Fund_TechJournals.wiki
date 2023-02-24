With the use of ARP and ICMP, pings through LAN workstations can be made from one workstation to another workstation using wireshark and command prompt. 

ping ___ : requests MAC address and reply sends of the MAC address from the ip address 

Problem:
The main issue of the lab showed up in part 2 and onward when the use of the partner's workstation is needed. When trying to ping them on both the workstation and the virtual machine, both were timed out and lost. Even when running the ping as an administrator on command prompt, it did not work. Using the professor's workstation worked yet, due to not being able to see the other side of the ping through the professor's workstation, comparing the MAC addresses is not possible here. With what I had on me, the screenshots are what I can do best at the moment.

Questions:

On your partner's workstation, what is the source and destination MACs from the pings?
I can't get this due to the workstation not showing the other side of the ping. Since the neighbor's ping did not work, using the professor's workstation worked, but since they are not doing the lab with me, the "partner's workstation" pings are unavailable to me. 

Why do you think they are different?
Unsure of difference due to lack of seeing the other side of the ping. 
 
arp broadcasts are meant to find MAC addresses from IP addresses when a ping is made with an IP address. 

packets can be viewed with the help of Wireshark as the line of communication can be chosen and the type of broadcast being shown whether it be icmp or arp. 