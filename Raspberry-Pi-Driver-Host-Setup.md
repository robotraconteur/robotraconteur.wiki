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

## Image SD Card

Image the SD card using the Raspberry Pi Imager: https://www.raspberrypi.com/software/

The following are specific instructions for imaging the SD card. See https://www.raspberrypi.com/documentation/computers/getting-started.html#raspberry-pi-imager for a general overview of imaging the SD card.

Use a Micro SD to USB adapter to connect the SD card to a computer.

Follow these steps to install Ubuntu 22.04:

- Choose Device: Raspberry Pi 4
- Choose OS: "Other General Purpose OS" -> "Ubuntu" -> "Ubuntu Server 22.04.3 LTS (64-bit)"
- Choose Storage: Select your blank SD card
- Click "Next"
- "Edit Settings" for OS customization settings
  - Set Hostname: Select a useful name for the device
  - Set Username and Password: Set a username and password (write this down if working in an organization!)
  - Set Locale: Set to your time zone
  - Do not enable wireless
  - Under "Services", enable SSH
  - Click "Save"
- Click "Yes" to apply OS customization settings
- Click "Yes" to continue erasing SD card
- Wait for imaging to complete (this may take several minutes)

Remove the card from computer and insert into the Raspberry Pi.

## Connect to the Raspberry Pi

Install the SD card into the Raspberry Pi, connect the built-in Ethernet to the network, and connect power. It is necessary to connect to the Raspberry Pi using SSH. This requires knowing the local IP address of the device on the network. This can be done by connecting a mouse and keyboard and using the "ip a" command, or by using a variety of network scanning or hostname lookup techniques. These techniques all have varying levels of reliability. See https://www.raspberrypi.com/documentation/computers/remote-access.html and https://community.blokas.io/t/raspberry-pi-find-raspberry-pis-ip-address/596 . An application like Putty can be used to connect to the Raspberry Pi using SSH (https://www.putty.org/). WinSCP can be used to transfer files (https://winscp.net/eng/index.php).

Connect the USB Ethernet adapter to the Raspberry Pi and the device to be controlled.

## Update all packages

Run the following commands to update all packages:

```
sudo apt update
sudo apt dist-upgrade -y
```

## Determine USB Adapter name

Run `ip a` on the device. There should be `lo` for the loopback, `eth0` for the built-in Ethernet, `wlan0` for the built-in WiFi, and a long alphanumeric name like `enx0050b6f3b85d` for the USB adapter. This name will be different for each device. Write down or copy this name to a text file. In future steps use this in place of `<adapter name>`

## Configure Static IP address for the USB adapter

See https://www.linuxtechi.com/static-ip-address-on-ubuntu-server/ for general instructions for setting the IP address. For the Raspberry Pi edit 50-cloud-init.yaml.

Edit the file `/etc/netplan/50-cloud-init.yaml`. Using nano,

```
sudo nano /etc/netplan/50-cloud-init.yaml
```

Add a static IP address for the USB adapter. In this example, 192.168.55.1/24 is used. If your system network uses the 192.168.55.x, choose a different subnet.

For the example device, the file looks like:

```
network:
    ethernets:
        eth0:
            dhcp4: true
            optional: true
        enx0050b6f3b85d: # Replace with <adapter name>
          addresses:
            - 192.168.55.1/24
    version: 2
```

Use your `<adapter name>` in place of `enx0050b6f3b85d`.

Reboot the device:

```
sudo reboot
```

## Configure DHCP for USB adapter (optional)

Optionally configure DHCP for the USB adapter. This will make it easier to configure the device in future steps.

Install `ics-dhcp-server`:

```
sudo apt update
sudo apt install isc-dhcp-server -y
sudo systemctl stop isc-dhcp-server.service
sudo systemctl stop isc-dhcp-server6.service
sudo systemctl disable isc-dhcp-server6.service
```
Stop the DHCP server immediately so it doesn't pollute the system network!

Configure the service to only assign IP addresses on the USB interface. Edit `/etc/default/isc-dhcp-server`

```
sudo nano /etc/default/isc-dhcp-server
```

Enter these values:

```
INTERFACESv4="enx0050b6f3b85d"
INTERFACESv6=""
```

Edit `/etc/dhcp/dhcpd.conf`:

```
sudo nano /etc/dhcp/dhcpd.conf
```
Delete or disable all the options, and replace with:

```
default-lease-time 600;
max-lease-time 7200;
ddns-update-style none;

subnet 192.168.55.0 netmask 255.255.255.0 {

        option subnet-mask              255.255.255.0;
        option domain-name-servers      1.1.1.1;
        option ntp-servers              us.pool.ntp.org;
        option routers                  192.168.55.1;
        range                           192.168.55.100 192.168.55.200;
        default-lease-time              600;
        max-lease-time                  7200;
}
```


Now enable and start the service:

```
sudo systemctl enable isc-dhcp-server.service
sudo systemctl start isc-dhcp-server.service
```

Use your `<adapter name>` in place of `enx0050b6f3b85d`.

## Configure NAT for USB adapter (optional)

A NAT (Network Address Translation) will allow for the devices on the private network to access the system network, and if the system network is connected, the Internet. This step is optional, and may not be desirable depending on the device being controlled.

Enable forwarding:

```
sudo sysctl -w net.ipv4.ip_forward=1
```

Edit `/etc/sysctl.conf` and uncomment the line `net.ipv4.ip_forward=1`. Use `sudo nano /etc/sysctl.conf`.

Run the following commands to enable the NAT. Use your `<adapter name>` in place of `enx0050b6f3b85d`:

```
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE --random
sudo iptables -A FORWARD -i enx0050b6f3b85d -o eth0 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o enx0050b6f3b85d -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
sudo iptables -A FORWARD -j DROP
```

The NAT should be operational. The USB adapter network side should be able to access the Internet.

Persist the settings:

```
sudo apt install iptables-persistent
```

Select "yes" when prompted to save the current iptables v4 rules.

## Configure Device

At this point, the networking setup for the Raspberry Pi is complete. The device should now be configured to operate on the 192.168.1.x subnet, and have a static IP address configured. The USB side network can be connected to an Ethernet switch, with the device and a laptop connected to the network. The laptop can be used to configure the device if necessary. The switch can be removed later and the device directly connected to the USB adapter.

The device will need a static IP address. This can be configured using the device itself, or using the DHCP server on the Raspberry Pi. The DHCP server is typically the easier way to configure the static IP. See https://askubuntu.com/questions/406792/list-all-mac-addresses-and-their-associated-ip-addresses-in-my-local-network-la for examples of finding the MAC address of a device.

First, determine the MAC address of the device. This is the address used by Ethernet for communication. The MAC address is often listed on the device itself with a sticker and a barcode. 

Use `nmap` to find the MAC address of the device. Install using `sudo apt install nmap` if not already installed.

```
sudo nmap -sn 192.168.55.0/24
```

An example output:

```
Starting Nmap 7.80 ( https://nmap.org ) at 2024-01-05 15:46 EST
Nmap scan report for 192.168.55.100
Host is up (0.00073s latency).
MAC Address: 8C:04:BA:85:62:D7 (Dell)
Nmap scan report for rr-driver-test (192.168.55.1)
Host is up.
Nmap done: 256 IP addresses (2 hosts up) scanned in 2.97 seconds
```

In this example, the Dell laptop on the USB network is seen.

Modify`/etc/dhcp/dhcpd.conf` to add a static IP address for the device:

```
sudo nano /etc/dhcp/dhcpd.conf
```

Modify adding the `host mydevice` entry:

```
default-lease-time 600;
max-lease-time 7200;
ddns-update-style none;

subnet 192.168.55.0 netmask 255.255.255.0 {

        option subnet-mask              255.255.255.0;
        option domain-name-servers      1.1.1.1;
        option ntp-servers              us.pool.ntp.org;
        option routers                  192.168.55.1;
        range                           192.168.55.100 192.168.55.200;
        default-lease-time              600;
        max-lease-time                  7200;
        host mydevice { 
            hardware ethernet <mac address>; 
            fixed-address 192.168.55.10;
        }
}
```

Replace <mac address> with the mac address of the device, for example `8C:04:BA:85:62:D7`.

Now restart the service:

```
sudo systemctl restart isc-dhcp-server.service
```

It may be necessary to restart both the device and Raspberry Pi.

## Configure the Robot Raconteur driver software

The driver software can now be installed as normal. Docker is recommended; see if a container is available for the driver and for arm64. The device will have IP address `192.168.55.10`. The Raspberry Pi will have IP address `192.168.55.1`. Robot Raconteur uses IPv6 for discovery, so no configuration should be required for the connection to the device if autodiscovery is used on the system network. If a direct address is required, IPv6 can still be used. For example, the IPv6 address (found using `ip a` command) for `eth0` is `fe80::dea6:32ff:fec4:34cf`. (Link local addresses start with `fe80::` and can be used for local networking). In this case, an example URL for Robot Raconteur would be `rr+tcp://[fe80::dea6:32ff:fec4:34cf]:55555?service=myservice`. Replace the port `55555` and service name `myservice` with the port and service name for the actual driver. See the Robot Raconteur documentation for more information on Robot Raconteur URL formats.

