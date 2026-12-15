# Multi-VM Infrastructure Lab

## Overview
This project demonstrates the use of Vagrant and VirtualBox to provision and manage a multi-virtual-machine environment.

The environment simulates a simple infrastructure setup with multiple web servers and a database server.

## Infrastructure Architecture

| VM Name | Operating System | Private IP | Role |
|---|---|---|---|
| web01 | Ubuntu 20.04 | 192.168.56.31 | Web Server |
| web02 | Ubuntu 20.04 | 192.168.56.40 | Web Server |
| web03 | Ubuntu 20.04 | 192.168.56.47 | Web Server |
| db01 | CentOS 7 | 192.168.56.42 | Database Server |

## Technologies Used
- Vagrant
- VirtualBox
- Ubuntu 20.04
- CentOS 7
- Linux
- Shell Provisioning
- MariaDB

## Automation and Provisioning

The `db01` virtual machine uses a shell provisioner to:

- Install wget and unzip.
- Install MariaDB server.
- Start the MariaDB service.
- Enable MariaDB to start automatically at boot.

## Networking

Each virtual machine is configured with:
- A hostname.
- A static private IP address.
- A private network interface.

## Learning Objectives

Through this project, I practised:

- Managing multiple virtual machines with Vagrant.
- Configuring Linux server environments.
- Assigning static private IP addresses.
- Automating software installation with shell provisioning.
- Managing Linux services with systemctl.
- Using Git and GitHub for version control.

## Running the Project

1. Install VirtualBox and Vagrant.
2. Clone this repository.
3. Navigate into the project directory.
4. Run:

```bash
vagrant validate
vagrant up
vagrant status
```

To stop the virtual machines:

```bash
vagrant halt
```

## Author
**Tayobillz**

DevOps and Infrastructure Learning Project.
