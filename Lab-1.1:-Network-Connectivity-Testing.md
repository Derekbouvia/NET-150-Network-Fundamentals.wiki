# **Brief Summary of Lab**
In this lab we tested simple network connectivity using common command-line tools like ping, tracert, and nslookup.  We also looked at concepts of IP addresses and hostnames.
# **Commands**
## **IP Config Command**
### ipconfig 
* The ipconfig command is a fast way of viewing information about each adapter on the computer. Here you can determining your computer's IP address (v4 and v6), the subnet mask, default gateway and media state if these things are applicable. 
* The ipconfig /all command will give you additional information like the physical address as well as the DHCP (Dynamic Host Configuration Protocol) details.
* Entering ipconfig into your command prompt should bring up a list of your adapters on the computer. The IPv4 address and default gateway given can be used to along with the ping command to test connectivity.
* When using the ipconfig /all command more information will be given, notably the physical or MAC address associated with the respective adapter. My active adapter is "Wireless LAN adapter Wi-Fi:"
* The ultimate goal of using ipconfig is to attain more information about how the device communicates by utilizing the command via Windows Command Prompt.
## **Ping Command**
### ping "IPV4 Address" ex: ping "192.168.0.1"
The ping command is used to test connectivity to an internet destination.
## **Tracert Command**
### tracert "website" ex: tracert "www.google.com"
Traceroute is used to track in real-time a pathway taken by a packet on an IP network from source to destination it also reports the IP addresses of all the routers it pinged in between. It also records the time taken for each hop that the packet makes during its route to the destination.
## **NS Lookup Command**
### ns lookup then ">" appears then type "www.google.com"
This command line tool is used to obtain domain name or IP address mapping or for any other specific DNS record.
# To open a command prompt in windows
Type cmd in Search bar at bottom of screen