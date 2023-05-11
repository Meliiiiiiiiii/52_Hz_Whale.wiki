> # 2.1 Virtual Test Network Plan
The vulnerable network design is a simplified version of the network found in Pascal Ackerman’s book titled Industrial CyberSecurity. The basic network consists of five machines (Kali Linux from a public WAN, a pfSense firewall, an IT Windows 7 Workstation, an OT Windows 7 Workstation and an OT Modbus Server), which are contained within three zones that are the public WAN, the IT Network and the OT Network. 

The Modbus Server will represent the Industrial plant floor and industrial processes in the control system. The OT Engineering Workstation represents the control operator's workstation and is the connection between the plant floor/Modbus Server and the public internet. 

The IT Workstation is a simplified version of the IT Network that represents the Enterprise Zone. These three devices reside behind a pfSense Firewall that is the primary line of defense in and out of the IT/OT Networks. 

The firewall will block public traffic from entering our network by default, but will allow our internal networks to reach the public network. The Kali Linux machine represents the threat actor that will exploit our network vulnerabilities.
> # 2.2 Virtualization Software
We chose to use VmWare Workstation Pro, as we are most comfortable with its Network Configuration menus and options. Also, it allows us to simplify creating a common network and virtual machines that we can share among our group members. We chose to use Docker to create our containers and virtualize our industrial plant floor in our hardened network.

