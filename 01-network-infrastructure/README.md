# Network Infrastructure

### Network Architecture Diagram

I used Oracle VirtualBox for my home lab to host two virtual machines on my Windows workstation. Kali Linux serves as the security analysis workstation, while the Ubuntu Server serves as an endpoint using Linux for system administration, security monitoring, and incident investigation. An internal network, CyberLab, provides private communication between endpoints. A separate NAT adapter on each machine provides internet connection as needed for software installation and system updates. External connectivity can be disabled as needed for security exercises within an isolated virtual environment.

![Network architecture diagram](diagrams/network-architecture.drawio.svg)

*Figure 1: Network architecture diagram illustrating internal network segmentation, static IP assignments, and independent NAT connectivity.*


### Kali Linux Network Configuration

I used NetworkManager (nmcli) to assign a static IPv4 address to the internal network interface in order to maintain consistent endpoint identification throughout the lab environment. The NAT interface continues using its DHCP configuration to provide internet connectivity for software updates.

![Kali Linux network configuration](screenshots/01-kali-network-configuration.png)

*Figure 2: Kali Linux interface configuration showing static IPv4 addressing and routing through the NAT gateway.*


### Ubuntu Linux Network Configuration

I used Netplan to configure the Ubuntu server with two network interfaces. The internal interface, enp0s8, was assigned a static IPv4 address of 192.168.50.20/24 to maintain communication with Kali Linux. The NAT interface, enp0s3, retains its DHCP configuration for external connectivity. These interface assignments and routing were verified using `ip -br addr` and `ip route`.

![Ubuntu Linux network configuration](screenshots/02-ubuntu-network-configuration.png)

*Figure 3: Ubuntu Server interface configuration showing internal network address and default route.*


### Ubuntu Netplan Configuration

I created a YAML configuration file to preserve the existing network configuration. File permissions were restricted using `chmod 600`, which limited read and write access to the root owner.

![Ubuntu netplan configuration](screenshots/03-ubuntu-netplan-configuration.png)

*Figure 4: Persistent static IPv4 configuration for the internal network interface using Netplan. Displayed is the YAML file.*


### Kali Network Connectivity Validation

I used the command `ping -c 4 192.168.50.20` to send 4 packets from the Kali Linux machine to the Ubuntu server in order to validate the connection and confirm zero packet loss.

![Kali network connectivity validation](screenshots/04-kali-network-connectivity-validation.png)

*Figure 5: Successful ICMP communication from Kali Linux machine to Ubuntu Server.*


### Ubuntu Network Connectivity Validation

Just like above in Figure 5, I used the command `ping -c 4 192.168.50.10` to validate the connection from the Ubuntu Server to the Kali Linux machine.

![Ubuntu network connectivity validation](screenshots/05-ubuntu-network-connectivity-validation.png)

*Figure 6: Successful ICMP communication from Ubuntu Server to Kali Linux machine.*



## Network Isolation Testing


### Objective

Verify that external network communication is prevented by disconnecting external-facing network adapters while connectivity between the two virtual machines is preserved on the internal network.

### Strategy

Baseline connectivity was established using ICMP echo requests and routing table inspection. Both NAT adapters were then disconnected and the same connectivity tests were repeated from each endpoint. 

### Pre-isolation Connectivity

![Pre-isolation connectivity](screenshots/06-pre-isolation-connectivity.png)

*Figure 7: Baseline internal and external connectivity.*

### Kali Network Isolation

![Kali network isolation](screenshots/07-kali-network-isolation.png)

*Figure 8: Kali Linux network isolation validation.*

### Ubuntu Network Isolation

![Ubuntu network isolation](screenshots/08-ubuntu-network-isolation.png)

*Figure 9: Ubuntu Server network isolation validation.*
