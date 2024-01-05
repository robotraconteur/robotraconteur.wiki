A Raspberry Pi can be used as standalone a driver host to run one or more Robot Raconteur drivers. Using a dedicated device has several advantages, including flexible/consistent network configuration, modularity, and performance. Typically the Raspberry Pi will be configured with two network interfaces. One network interface will be connected to the device being controlled, and the other network interface will be connected to the system network. The device network can be fully isolated from the rest of the network, allowing the (typically insecure) proprietary communication to the device to be protected.

## Required Equipment

Any modern 64-bit Raspberry Pi versions 3B, 4B, or 5B should work fine. At the time of this writing Raspberry Pi 5 are hard to acquire, so a Raspberry Pi 4 is used for the equipment list. The second Ethernet port can be implemented using a USB adapter or using a Compute Module (CM4) carrier with an Ethernet adapter. Some carrier boards use a PCIe based Ethernet adapter which is preferable due to the lower latency and better performance compared to a USB Ethernet adapter. A BOM for both configurations are included:

### Raspberry Pi 4 with USB Adapter

| Manufacturer | Manufacturer Number | Vendor | Vendor Number | Description |
| ---  | --- | --- | --- | --- |
| Raspberry Pi | SC0193(9) | Digikey | 2648-SC0193(9)-ND | Raspberry Pi 4 Model B |
| Raspberry Pi | SC0445 | Digikey | 2648-SC0445-ND | Power Supply |
| Raspberry Pi | SC0229 | Digikey | 2648-SC0229-ND | Case |
| SparkFun | COM-19041 | Digikey | 1568-COM-19041-ND | SD Card |
| Tripp Lite | U336-000-GBW | Digikey | TL1863-ND | USB 3.0 to Ethernet adapter |

### Raspberry Pi CM4 with PCIe Carrier Adapter

Raspberry Pi CM4 carriers with dual Ethernet jacks often use USB 3.0 chipsets for the Ethernet adapters, which provide no benefit over using the USB to Ethernet adapters described in the previous section. Only certain models use a PCIe chipset. The following suggested BOM uses the "WaveSHare Mini Dual Gigabit Ethernet Base Board" which uses a Realtek RTL8111H PCIe chipset.

| Manufacturer | Manufacturer Number | Vendor | Vendor Number | Description |
| ---  | --- | --- | --- | --- |
| Raspberry Pi | SC0685 | Digikey | 2648-SC0685-ND | Raspberry Pi CM4 4 GB RAM |
| SparkFun | COM-19041 | Digikey | 1568-COM-19041-ND | SD Card |
| WaveShare | CM4-DUAL-ETH-MINI-BOX | WaveShare | CM4-DUAL-ETH-MINI-BOX | Mini Dual Gigabit Ethernet Mini-Computer Kit Designed for Raspberry Pi Compute Module 4 |

## System Network Isolation

It is HIGHLY recommended that the overall system network be isolated from the local wide-area network! This can be accomplished using a standard home cable router or enterprise solution. A device that uses OpenWRT or DD-WRT is recommended since they provide more flexibility than routers with proprietary firmware. Most routers support OpenVPN connections, which allow for a client to securely access the network if necessary from the WAN.

Suggested devices with preinstalled firmware are listed on the OpenWRT website: https://openwrt.org/docs/guide-user/installation/openwrt-as-stock-firmware . OpenWRT can also be installed on a Raspberry Pi: https://openwrt.org/toh/raspberry_pi_foundation/raspberry_pi . A second Ethernet adapter is required. See the previous section for suggested hardware configurations.