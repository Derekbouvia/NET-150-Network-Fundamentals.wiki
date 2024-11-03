# Brief Summary of Lab
In this lab we configured two routers and and multiple subnets using static routes.

## **Tech Journal Questions**

### When a router receives a packet, what steps does it go through to decide where to send the packet to next?

Routers utilize Routing tables to forward a packet either to another router or into their network. Routing tables contain the network ID and the IP of the next router in that direction (they don't need to know exactly how a packet gets there, just the next 'hop' in the right direction). When a router receives a packet, it inspects the packet for the network ID of the IP address and uses that information to forward it to the appropriate router. If there are static route entries, the computer is told which router to forward a packet to. When the destination router receives the packet, it is directed to the proper end device. The alternative to static routing is dynamic routing, however that method hasn't been covered yet. Although many paths to a destination are possible, the best route is stored in the **Forwarding Table**. Routing Tables feed into the Forwarding Table