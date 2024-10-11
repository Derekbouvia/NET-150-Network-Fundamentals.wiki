# **Brief Summary of Lab**
In this lab we observed traffic in a simple lan. We also learned the role of MAC addresses in a lan communication, observed ARP communication, and were introduced to the basic features of wireshark and traffic analysis.
# Commands
`ipconfig /all` is the quickest way to determine your default gateway on a Windows computer, by entering the Command Prompt and entering this into the terminal.
The filter feature on wireshark allows the user to locate a specific packet quickly if the internet protocol is known.
# **Tech Journal Questions:**
## **How did you find the Ethernet interface to use for Wireshark?** 
Run 'ipconfig' in your command prompt and look for the interface with an IP address assigned.
## **Did you use any filters to find your ping packets?** 
ICMP which stands for Internet Control Message Protocol is a network layer protocol used by network devices to diagnose network communication issues.Using this filter made it easier to find the desired packets as opposed to searching through countless packets.
## **Where did you find the MAC addresses within the network packets?** 
In the Ethernet II packet before source and destination

