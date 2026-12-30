# Network Infrastructure

### Network Architecture Diagram

I used Oracle VirtualBox for my home lab to host two virtual machines on my Windows workstation. Kali Linux serves as the security analysis workstation, while the Ubuntu Server serves as an endpoint using Linux for system administration, security monitoring, and incident investigation. An internal network, CyberLab, provides private communication between endpoints. A separate NAT adapter on each machine provides internet connection as needed for software installation and system updates. External connectivity can be disabled as needed for security exercises within an isolated virtual environment.

![Network architecture diagram](diagrams/network-architecture.drawio.svg)

*Figure 1: Network architecture diagram illustrating internal network segmentation, static IP assignments, and independent NAT connectivity.*

### Kali Linux Network Configuration

I used NetworkManager (nmcli) to assign a static IPv4 address to the internal network interface in order to maintain consistent endpoint identification throughout the lab environment. The NAT interface continued using its DHCP configuration to provide internet connectivity for software updates.

![Kali Linux network configuration](screenshots/01-kali-network-configuration.png)

*Figure 2: Kali Linux interface configuration showing static IPv4 addressing and routing through the NAT gateway.*

### Ubuntu Linux Network Configuration


![Ubuntu Linux network configuration](screenshots/02-ubuntu-network-configuration.png)

*Figure 3: Ubuntu Server interface configuration showing internal network address and default route.*

### Ubuntu Netplan Configuration

![Ubuntu netplan configuration](screenshots/03-ubuntu-netplan-configuration.png)

*Figure 4: 

### Kali Network Connectivity Validation

![Kali network connectivity validation](screenshots/04-kali-network-connectivity-validation.png)

*Figure 5:

### Ubuntu Network Connectivity Validation

![Ubuntu network connectivity validation](screenshots/05-ubuntu-network-connectivity-validation.png)

*Figure 6:
