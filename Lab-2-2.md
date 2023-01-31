With wireshark and the command terminals, we start to learn about ARP communication and the role that MAC addresses have in LAN communication.

ipconfig /all - gives information on the windows ip configuration and on the ethernet used with the device, also including ip address of teh default gateway (for windows)

ip route show- basically ipconfig for linux and kali 

ping (ip address) -  tests connectivity

no issues occurred while performing the lab. 

What is a MAC address and what are its components?
A MAC address is a 12 digit hexadecimal number that is used to identify for a NIC. 

How to get a MAC address.
In this lab, the MAC address was listed in the source or destination of pings on Wireshark. 

What is Wireshark and how to use it. 
Wireshark is a packet analyzer as it notifies pings and the packets in the pings. First, check which network the pings are coming from, then see the pings and protocols from the network. 

How to find a protocol in Whireshark.
To find a protocol, there is a search bar to limit the search time of the protocol wanted. To check for the protocol wanted, you can check the source and destination of the pings in the protocol. 

