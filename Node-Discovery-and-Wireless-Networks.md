## TL;DR

**If you can't discover devices over wireless networks, check to make sure that IPv6 is supported and IPv6 multicast packets are not blocked. By default most wireless access points/routers will filter IPv6 multicast packets. Try dd-wrt with IPv6 multicast filtering disabled.**

## Discovery Overview

Robot Raconteur is capable of discovery nodes on an IPv4, network, IPv6 network, local transport node, or hardware node (USB, PCIe). While the other transports can discover nodes automatically, discovery on IPv4 and IPv6 networks is more difficult.

IPv4 and IPv6 discovery has three steps:

* Clients starting discovery send out three "Discovery Request" packets in quick succession to broadcast (IPv4) or multicast (IPv6). (See below for more details)
* Nodes respond with "Discovery" packets that contain the NodeID, NodeName, and ConnectionURL for the Service Index. Nodes will passively send out discovery packets every 55 seconds to keep clients "refreshed". If a discovery packet is not received after 60 seconds, it is assumed the node is dead.
* Clients interrogate the Service Index to determine what services are available on the node. The Service Index is a special service that runs on all nodes, and contains information about the services available on the node along with various metadata. The robdef for the service is "RobotRaconteurServiceIndex"

Detecting devices on an IP network can be very tricky, since IP networks are normally point-to-point connections. Two forms of one-to-many are supported in IP: "broadcast" which is sent to every device on the network, and "multicast" where IP clients can "subscribe" to addresses within a special address range to receive relevant multicast packets.

Robot Raconteur uses UDP port `48653` (officially assigned by IANA) for discovery packets. For IPv4, broadcast `255.255.255.255` is used. For IPv6, multicast address `FF01::BA86` is used for "node local", `FF02::BA86` is used for "link local", and `FF05::BA86` is used for "site local". IPv6 discovery only attempts to find "link local" addresses for devices, which start with `FE80::` and are based on the MAC address of the adapter. These link local addresses are guaranteed to be permanently static.

**By default, Robot Raconteur will only attempt discovery on `FF02::BA86` site local IPv6 address using port `48653`**

This can be changed using the node setup classes or the `EnableNodeAnnounce` and `EnableNodeDiscoveryListening` functions in `TcpTransport`. There are three reasons that only the selected multicast address is used for discovery:
* Reduce network traffic by only attempting discovery on one address range
* IPv6 link local addresses are based on the adapter MAC address and are permanently static, eliminating the need for most network configuration
* "Node Local" and "Site Local" IPv6 multicast are not useful for the type of discovery Robot Raconteur attempts. "Node Local" is only within the computer itself, and "Site Local" will attempt to be routed which does not work using link local addresses.

## Network Configuration for Discovery

Because Robot Raconteur uses IPv6 for discovery, minimal network configuration is required:
1. All devices that want to use discovery must support IPv6 and have IPv6 link local addresses
2. The network must not filter IPv6 packets
3. The network must not filter IPv6 multicast packets

1 and 2 are true for virtually all modern networks and devices, but 3 can be tricky for wireless networks.

## Wireless Networking and Discovery

By default, most wireless access points are configured to filter IPv6 multicast data. This is intended to reduce the amount of wireless traffic. Unfortunately this also prevents Robot Raconteur from discovering devices.

There are two solutions to this problem:
* Disable IPv6 multicast filtering on the wireless access point/router if the option is available, or, if there is no option
* Install dd-wrt and make sure that multicast is not filtered on the local network.

When running dd-wrt as an access point (and NOT a NOT firewall) make sure that the **Block WAN Requests** on the **Security** -> **Firewall** page are all unchecked.

If you still are having trouble, please leave a message on the [Robot Raconteur Forum](https://www.robotraconteur.com/forum) or an [Issue on GitHub](https://github.com/robotraconteur/robotraconteur/issues).



