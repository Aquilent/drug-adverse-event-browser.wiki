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
5. Extract the `drug-adverse-event-browser-master.zip` file to the newly created branches directory, e.g. `C:\Project\DAEB\branches\drug-adverse-event-browser-master`.
6. Rename the branch directory from `drug-adverse-event-browser-master` to `master`
7. Create a file `daeb.cmd` in the Project Home bin directory (e.g. `C:\Project\DAEB\bin\daeb.cmd`) with the following contents:
```
@echo off

set PROJECT_HOME=/path/to/daeb/installation/directory
REM e.g. set PROJECT_HOME=C:/Project/DAEB
set PROJECT_NAME=DAEB

set GIT_HOME=/path/to/git/installation/directory
REM e.g. set GIT_HOME=C:/Program Files (x86)/git
set VAGRANT_HOME=/path/to/vagrant/installation/directory
REM e.g. set VAGRANT_HOME=C:/Programs Files (x86)/Vagrant

set PATH=%PATH%;%GIT_HOME:/=\%\bin;;%VAGRANT_HOME:/=\%\bin

set BRANCH_NAME=master
set BRANCH_HOME=%PROJECT_HOME%/branches/%BRANCH_NAME%

REM Uncomment the following line if you are using a Virtual workspace, such a AWS Workspaces
REM set DEFAULT_VAGRANT_BOX=chef/centos-6.6-i386

echo Change directory to %BRANCH_HOME%
C:
cd %BRANCH_HOME%/bin

vagrant-up default
```
8. Run the newly create script. This will bring up your virtual machine, and setup all the necessary software on that virtual machine, as well as the application.
9. Once the script completes running. When the script finishes it will show the following (or similar) output: