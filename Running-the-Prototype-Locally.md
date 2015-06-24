# Introduction
This page describes how to download and run the drug-adverse-event-browser on your local machine using Vagrant and Oracle VirtualBox

# Description
Vagrant is a tool that can be used to provision virtual machines via a Ruby configuration file. It can provision Virtual Box, VMWare and AWS virtual machine. Vagrant makes it extremely simple to create, configure destroy, and recreate Virtual Machines. Vagrant configuration includes network settings and mounting of local directories to the VM. All of this configuration is handled via the configuration text file, the Vagrantfile. Using a text file enables versioning and sharing of your VM configuration.

# Prerequisites
1. Download and install VirtualBox from https://www.virtualbox.org/wiki/Downloads
2. Download and install Vagrant from http://www.vagrantup.com/downloads.html
3. Download and install Git for Windows (for its ssh implementation) from http://git-scm.com/download/win

# Caveats
When using a Virtual Machine, or Virtual Workspace (such as AWS Workspaces) to run Virtual Box this may not work, as some virtualization software can block or prevent further (nested) virtualization. Sometimes you need to downscale the architecture from 64-bits to 32-bits, when running in a 64-bit virtual environment. See instructions below how to down-scale.

# Installation
Take the following steps to setup for running the drug-adverse-event-browser in a Virtual Machine on Windows:

1. Create The Project Home directory, e.g. `C:\Project\DAEB`. You will install the project code into this directory
2. Create a `bin` subdirectory in the Project Home directory, e.g. `C:\Project\DAEB\bin`
3. Create a `branches` subdirectory in the Project Home directory, e.g. `C:\Project\DAEB\branches`
4. Download the master branch from https://github.com/Aquilent/drug-adverse-event-browser by using clicking "Download ZIP" and saving the file locally.