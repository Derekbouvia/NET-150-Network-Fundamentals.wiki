# **Brief Summary of Lab**
In this lab we learned how to gain a better understanding of how to configure and troubleshoot RIP version 2 in this lab we configured a basic lab topology, enabled RIPv2 on the routers and configure them to advertise their networks.

## Tech Journal Questions

### **How do you enable RIP V2 on a router?**

In order to setup the CLI to use RIP v2 you need to enter the following commands in order for each router you configure: `enable`, `config terminal`,
 `router rip version 2`, and then you can enter commands to broadcast networks.


### **What networks should a RIP enabled router advertise?**

Any networks that are directly connected.

### **What command do you use to advertise a network?**

you type `network` and then specify the IP address

### **How do you view the PDU details of a packet in Simulation mode?**

Switch to simulation mode by clicking stopwatch in lower left, Under event list filters click show all none, then click edit filters then select RIP
Find a packet for RIP V2, Click the colored info box to display packet details, Click the _inbound PDU details_ tab