In this lab, I was tasked with capturing and analyzing ARP requests. I was able to do this by using Wireshark, an application that monitors network activity. 

Some useful commands used in this lab were, "ping", "arp -d", and "IP route show". 

A problem that I found while running this lab was reading where the MAC address was on certain ARP interceptions. 

To dump the ARP cache on Linux, open a terminal and run the command "arp -d". This will dump the ARP cache. If this command does not work, try running the command "netsh interface ip delete arpcache". 