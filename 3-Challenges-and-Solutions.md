> # Challenges
Foremostly, the greatest challenge will be the time limit to complete the project. Additionally, we will be challenged to organize time to work remotely, manage multiple virtualized resources and a virtual control network that we still do not have extensive experience on how to implement, manage, virtualize, or create. Therefore, there is a slight learning curve to even begin creating the entire prototype virtual network without an IDMZ. 

Creating and standardizing the initial vulnerable network among our group had a challenge. Initially, we intended to use preconfigured Kali Linux machines from previous courses and could not figure out why they were not being assigned addresses dynamically, but we realized that we had set static IP addressing to the Kali virtual machine that needed to be changed back to our DHCP pool created in the VmWare network editor.

Configuring the Windows 7 virtual machines for our vulnerable network also had a challenge. Inbound Windows Defender ICMP rules needed to allow traffic to let our pings through to other devices in the network. Once this was changed, we were able to ping devices inside the LAN and out to the WAN.

Installing and configuring Docker networking on a virtual machine proved to be an issue because the ethernet adapter for VirtualBox caused miscommunication between the networks. However, we still have much to learn in Docker networking before our hardened network is complete.

We will be challenged to configure virtual PfSense firewalls, which none of us have done before, and expose a PfSense vulnerability. The firewall configuration will prove a challenge initially, as we intend to leave it in its default configuration as if it was a factory install. This may replicate unknowing network technicians who install a factory default PfSense firewall that acts as a router, but does not have additional security configurations specific to the related network.

Exposing a vulnerability in the PfSense is creating a roadblock. We thought to expose the PfSense by leaving DHCPv6 for IPv6 turned on by an inexperienced System Administrator, but were experiencing difficulties configuring IPv6 on VmWare, so we scrapped that idea. 

It will be difficult to take advantage of any vulnerabilities that are exposed within the simplified network, as we all have limited experience in successfully exploiting vulnerabilities in networks, especially remotely. We have scarce experience in exploiting vulnerabilities in firewalls and windows operating systems. But, we have learned that many exploits are activated on the LAN, so once we gain access through the firewall we should be able to exploit a vulnerability in an outdated Windows or Linux OS end device. This may require us to resort to a phishing email or bad USB in order to compromise the network.

Once we compromise an enterprise end device, we will be challenged to complete a two-stage attack. We will attempt to use the initial vulnerability to penetrate the vulnerable network and horizontally gain access to the Modbus server in the OT system. Although this is a stretch goal, we will first be attempting to take advantage of a vulnerability that permits us access to the LAN from the WAN.

> # Solutions
Drafting, configuring and standardizing our vulnerable network is being approached as a team. Once we chose our network devices and operating systems, we designed a rough vulnerable network topology. Each person attempted to configure the virtual network on their own. We reconvened after we had all attempted to connect our virtual network and standardized our virtual network topology, ensuring all the devices were communicating for each team member so far. 

Our Docker containerization of the Linux and windows machines and servers will have to wait until our vulnerable network topology is complete and the vulnerability is exposed. 

Our PfSense vulnerability roadblock may be solved by utilizing the open ports 80/443, as they need to be kept open for web traffic to flow in and out of the network. This may require us to resort to an HTTP(S) connection into the LAN from the Kali Linux machine in order to deliver our exploit once it is found.

We will be searching through the MITRE ATT&CK tactics, techniques and procedures, IPSec, Vulnerability Hub and other resources for ideas on how to exploit our vulnerable network. Once we have found our vulnerability and an exploit to go along with it, we will likely use Metasploit and Meterpreter to end up gaining access to the exposed machines command line. From an attacker’s perspective, we will use Kali Linux to perform passive and active reconnaissance and search for open ports in the pfSense firewall. This will enable us to communicate with the LAN and open a pathway for us to discover a vulnerability and deliver our payload and exploit our vulnerable network. 
