> # 1.1 INTRODUCTION  
This document is a project proposal for our INCS (Industrial Network Cybersecurity) culminating project at BCIT. Our goal is to design, assess, test, expose, secure and reassess an IACS (Industrial Automation Communication System).  
> # 1.2 Schedule/Tasks (See Gantt Chart)
We have just under a month from the time the course began April 24th to presentation day, May 25th, to complete and present the outlined project in this report. Therefore, it is necessary to break down and assign tasks to each group member based on their strengths, what they wanted to learn, and what they wanted to do.

There are approximately five major phases of work that will need to be completed. The initiation phase, which requires the group to meet and brainstorm what our ideas are for the project and what we can feasibly achieve given our deadline. This phase will be completed by the end of the first week, or by April 28th.

The planning phase, where we define the scope of our project, define our course of action for completion and assign group members their responsibilities. This phase will ideally be completed by April 30th or May 1st. This phase will involve breaking down all the project tasks, assigning them to group members, creating a work breakdown structure, a gantt chart (for creating timeline for task and project deliverable completion), and our general guidelines, focus and motivations for completing the project goals. 

Also, during the planning phase, we will design our vulnerable network that will act as the proof of concept for our vulnerability assessment and as the logical topology that we will utilize the ISA/IEC 62443 standard for improving its security posture. We will also plan how we are going to improve the vulnerable network, plug the vulnerability gap we expose in the pfSense firewall, a legacy Windows 7 machine, or the Modbus server.

The planning phase will also require us to create a plan for the network topology diagram for the vulnerable network and hardened network we are going to create. Additionally, it will require us to plan our firewall configurations.

The executing phase is where we set out and complete our actionable objectives for the project, ideally on time and to a quality standard. This phase will require the most time and will be where the bulk of the project deliverables will be finished. Therefore, it is difficult to predict exactly when it will be complete. However, it absolutely must be complete before May 25th when the project is presented. 

The monitoring/controlling phase, where we continuously ensure that the objectives are being met according to schedule and that our responsibilities and expectations are aligned between ourselves, the group members, and the faculty advisor. 

Finally, the closing phase, where we finalize and prepare the project for presentation, provide a proof of concept, and successfully convince ourselves, fellow classmates and faculty members that our project succeeded to meet its objectives. This will require us to create a presentation for our project deliverables, provide a physical proof of concept, and rehearse the presentation so it is performed professionally, concisely and informatively.  
> # 1.3 Team Coordination & Task Allocation   
We will be communicating through Discord and sharing documents on Google Docs.

Everyone will participate in designing, configuring, creating the vulnerable network and an exploit for the vulnerable network. However, Steven, Melina and Behgol will focus on locating the vulnerability and taking advantage of the exploit in our vulnerable network. They will do research and brainstorm ideas for how it is going to take place and whether it is feasible for our project. 

Docker networking and containerization will be handled by Milan and the rest of the group once their responsibility of finding an exploit and vulnerability is complete. Milan wants to grow his strength in Docker and his use of project management skills creating the schedule, gantt chart and planning objectives.

Everyone will be responsible for contributing to the creation and configuration of the updated windows virtual machines from windows 7 to 10 and the updated AAA server, as we all want to have access to the updated network so we are aware of each other’s progress. 

However, Behgol will be primarily responsible for creating and configuring the Windows 10 machines and Melina will be responsible for installing and configuring the AAA server. Therefore, Behgol and Melina will be growing their strengths in these areas.

Adhering and implementing the ISA/IEC 62443 will be led by Milan, but will be the responsibility of the entire group. We intend to focus primarily on network segmentation, but will also require the entire group to contribute to establishing zero trust access, privilege segmentation and a secure password policy.

Stephen will be responsible for configuring the improved PfSense firewall configurations. He wants to improve as a project manager and lead projects, so he will be monitoring each group member's progress by checking in with them periodically.  
> # 1.4 Project Scope/Goal
The project involves designing a simple virtual IACS (Industrial Automated Control System) network that shows how vulnerabilities in outdated, unpatched and unmonitored control networks can be taken advantage of. We will use ISA/IEC 62443 standards as a guide for hardening our vulnerable network. We intend to expose a vulnerability in Windows7/Modbus/Windows Server/PfSense and exploit it from a WAN connected Kali Linux virtual machine. 

Then, we will use the ISA/IEC 62443 standard as a guide to harden the network, establish zones and conduits, install a firewall, utilize an IDMZ (Industrial Demilitarized Zone), and configure a SIEM (Security Information and Event Management) system. Additionally, we will use Docker to containerize the engineering workstation, industrial plant floor, and the enterprise server to decrease the amount of necessary local computing power to operate the network. 

