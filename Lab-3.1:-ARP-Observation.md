# **Brief Summary of Lab**
In this lab we observed Address Resolution Protocol (ARP) operations and drew conclusions on how layer 2 (MAC) and Layer 3 (IP) addresses interoperate. We learned how ARP is used between hosts on a LAN, recognize the basic flow of ARP, and identify the role of broadcasts with ARP.
# Commands
`ipconfig /all` was used to identify the **Default Gateway** and `netsh interface ip delete arpcache` was the primary command used in this lab to clear the ARP Cache.
# **Tech Journal Questions:**
##  **How do you open an Admin command prompt** 
In Windows 10, you can open the command prompt as an administrator by selecting the search bar and typing _cmd_ into it. When the Command Prompt is shown, select the option "**Run as Administrator**". You should be prompted by the computer to allow or deny the service to make changes to the computer, click "**Accept**". This will then launch the Command Prompt with admin access. 
## **How do you clear the arp cache** 
In the command window type `netsh interface ip delete arpcache`
## **How can you filter a packet capture in Wireshark to view just ARP packets?** 
Click in the apply a display filter box in the top left corner and type arp in the filter bar and hit enter 
## **Any other Wireshark info that is useful?** 
click on number tab in top right to put the captures in order
## **Any Issues you ran into and how they were resolved** 
NA