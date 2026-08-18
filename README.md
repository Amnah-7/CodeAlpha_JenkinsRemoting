 CodeAlpha Jenkins Remoting

 Overview

This project was completed as part of the CodeAlpha DevOps Internship.

The objective of this project was to configure Jenkins Remoting and connect a remote Ubuntu Linux machine as a Jenkins agent.

 Project Objective

The main objectives of this project were:

1. Configure a Jenkins controller.
2. Configure a remote Ubuntu Jenkins agent.
3. Establish communication between the controller and agent.
4. Use WebSocket communication for the remote agent.
5. Verify that the remote agent is successfully connected.
6. Demonstrate remote Jenkins execution capabilities.

 Technologies Used

* Jenkins
* Ubuntu Linux
* Windows
* Java
* Jenkins Remoting
* WebSocket
* VMware Workstation
* GitHub

 Architecture

  text
Windows
Jenkins Controller
       |
       | WebSocket
       |
       v
Ubuntu Linux VM
Jenkins Agent
Ubuntu-Agent-2
