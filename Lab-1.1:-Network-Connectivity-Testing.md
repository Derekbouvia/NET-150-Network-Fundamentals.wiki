# **Brief Summary of Lab**
In this lab we tested simple network connectivity using common command-line tools like ping, tracert, and nslookup.  We also looked at concepts of IP addresses and hostnames.
# **Commands**
## **IP Config Command**
### `ipconfig`
* The `ipconfig` command is a fast way of viewing information about each adapter on the computer. Here you can determining your computer's IP address (v4 and v6), the subnet mask, default gateway and media state if these things are applicable. 
* The `ipconfig /all` command will give you additional information like the physical address as well as the DHCP (Dynamic Host Configuration Protocol) details.
* Entering `ipconfig` into your command prompt should bring up a list of your adapters on the computer. The IPv4 address and default gateway given can be used to along with the ping command to test connectivity.
* When using the `ipconfig /all` command more information will be given, notably the physical or MAC address associated with the respective adapter. My active adapter is "Wireless LAN adapter Wi-Fi:"
* The ultimate goal of using ipconfig is to attain more information about how the device communicates by utilizing the command via Windows Command Prompt.
## **Ping Command**
### ping "IPV4 Address" ex: `ping "192.168.0.1"`
* The `ping` command is used to test connectivity to an internet destination by sending packets to the specified ip address or url. The ping command displays the number of packets sent and received, along with how long it took in milliseconds.

### Example of ping commands
* `ping 10.0.1.1`
 how i ping my default gateway, which is how i communicate outside of the LAN.
* `ping www.google.com` is another way to ping, which pings the IP address of the given website, in this case google.com
* The results of these pings will read something like the following:

<br>Pinging 10.0.1.1 with 32 bytes of data:
<br>Reply from 10.0.1.1: bytes=32 time=2ms TTL=255
<br>Reply from 10.0.1.1: bytes=32 time=2ms TTL=255
<br>Reply from 10.0.1.1: bytes=32 time=2ms TTL=255
<br>Reply from 10.0.1.1: bytes=32 time=1ms TTL=255

<br>Ping statistics for 10.0.1.1:
<br>Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
<br>Approximate round trip times in milli-seconds:
<br>Minimum = 1ms, Maximum = 2ms, Average = 1ms> 
## **Tracert Command**
### tracert "website" ex: `tracert "www.google.com"`
* Traceroute is used to track in real-time a pathway taken by a packet on an IP network from source to destination it also reports the IP addresses of all the routers it pinged in between. Up to 30 "hops" cna be traced and It also records the time taken for each hop that the packet makes during its route to the destination. This is useful in identifying all of the stes involved in sending information back and forth, and may help with troubleshooting to find where issues and/or vulnerabilities could arise.
* When using `tracert`, you need to specify the site you are looking to trace route. For example if I want to trace the route of packets that were sent to google, I woulf enter the command `tracert www.google.com`. Once completed there will be a table generated with one "hop" per row. The time in milliseconds and the address will be shown, providing insight into locations that packets are sent to/through while en route. Once completed with the trace route "Trace Complete" will be shown.
## **NS Lookup Command**
### ns lookup "website" ex: `nslookup www.google.com`
* The `nslookup` command is entered through the Windows Command prompt console which is discussed at the bottom of this page.
* The nslookup command is used to view information about a site, specifically what IP addresses are assigned to the site as well as what the actual name of the site is along with any alias'. It also shows the connected server. 
* This is a useful tool that provides more information about a site and can be used for troubleshooting DNS (Domain Name System) issues. 
* When i enter `nslookup www.google.com` into the console, i recieve the server name and address first, in this case the server is unknown and the address is 10.0.1.1. Beneath this is the _Non-Authoritative answer:_; which provides the sites real address (in this case it is the same www.google.com and  the addresses are listed as  2607:f8b0:4009:80a::2004
          142.250.190.68
# To open a command prompt in windows
## Command Prompt
### Type `cmd` in Search bar at bottom of screen
* Navigate to magnifying glass, type `cmd` into the search bar and then _Run as Administrator._ The computer will prompt you with a question confirming you want to make changes to the computer. Select "yes". This will launch the Windows terminal environment.