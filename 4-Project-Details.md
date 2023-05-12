> # 4.1 Milestones
Our very first milestone was to tell Victor our group name, which is 52hz Whale. Our first real milestone will be the design and creation of our vulnerable network with VmWare Workstation Pro 16. We will set up the required virtual machines for our vulnerable network and standardize the network addressing scheme we intend to use. This way, each group member can replicate it and understand the network foundation of our project. 
> # 4.2 Draft Potential Vulnerabilities
Vulnerabilities in our initial network may include a pfSense firewall with the default configuration, that allows communication into and out of our virtual network. This means that all open traffic will be allowed by default in and out of the network. Our virtual network will include legacy Windows 7 machines that are inherently vulnerable as a result of being unpatched for future updated versions of Windows. 

Additionally, our vulnerable network will contain a Modbus Server that has no inherent protection or hardening in place and is therefore vulnerable to any attacker that has gained access to the rest of the network by bypassing the firewall. Our pfSense firewall will also use the default username and password as a vulnerability. Our network will not use an authentication server for monitoring, updating, configuring, or authenticating user privilege and access.
 > # 4.3 Draft Security Implementation
We intend to improve our original network design by adding and establishing zones and conduits between our networks, hardening the network with an authentication server, adding group policy objects for managing users and computers, adding an additional firewall that separates the industrial zone from the enterprise zone i.e. IDMZ (Industrial Demilitarized Zone), and by adding a SIEM (Security Information and Event Management) system. 

The firewall rules will be updated to abide by a zero-trust policy, or deny-by-default. An authentication server will be used to authorize access to devices and software based on user privilege, which will be the Windows or Linux server in the IDMZ. 

We intend to further secure our network with Docker by containerizing the OT Network Modbus servers, which will enable patching and rollbacks to take place from the cloud.

Although these are our security implementation goals, there may be alterations to the end product due to the time allotted for the project and what can be finished, our skills, and what we are able to understand and implement. We may end up needing to avoid the Docker containerization process and install and configure a Honey Pot instead depending on how the group decides to differentiate our project based on our strengths and limitations.

> # 4.4 Resource Limitations
Considering we do not have full access to the Lab resources at all times, we will likely be limited by our own personal hardware when we are collaborating remotely from our homes.