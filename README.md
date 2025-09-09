# windows-wsl-ubuntu-guide

WSL + Ubuntu Setup on Windows 10/11

A step-by-step guide to enable Windows Subsystem for Linux (WSL) and install Ubuntu on Windows 10 or Windows 11, allowing you to run Linux commands and applications directly on your Windows machine.

Table of Contents

Overview

Prerequisites

Step 1: Enable WSL

Step 2: Install WSL 2 (Linux Kernel Update)

Step 3: Set WSL 2 as Default

Step 4: Install Ubuntu

Step 5: Launch Ubuntu

Step 6: Install Apache (Optional)

Troubleshooting

Overview

WSL allows you to run Linux distributions on Windows without using a virtual machine.
Ubuntu is a popular Linux distribution perfect for learning Linux commands, development, and server software like Apache.

Prerequisites

Windows 10 version 2004 or later (Build 19041+) or Windows 11

Administrative privileges on your Windows machine

Internet connection

Check your Windows version:

winver

Step 1: Enable WSL

Open PowerShell as Administrator

Run the following commands:

dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart


Restart your computer

Step 2: Install WSL 2 (Linux Kernel Update)

Download and install the latest Linux kernel update package from Microsoft:
WSL2 Linux kernel update package

Step 3: Set WSL 2 as Default

After reboot, open PowerShell (Admin) and run:

wsl --set-default-version 2

Step 4: Install Ubuntu

Open Microsoft Store

Search for Ubuntu (recommended: 20.04 LTS or 22.04 LTS)

Click Install

Launch Ubuntu and set a username and password

Step 5: Launch Ubuntu

Open Windows Terminal or PowerShell and type:

wsl


You are now inside Ubuntu, ready to run Linux commands like:

ls
pwd
sudo apt update && sudo apt upgrade -y

Step 6: Install Apache (Optional)

To learn web server basics:

Update packages:

sudo apt update
sudo apt upgrade -y


Install Apache2:

sudo apt install apache2 -y


Start Apache:

sudo service apache2 start


Test in browser:

http://localhost


Your default Apache page should appear.

Troubleshooting

WSL not recognized: Make sure you ran PowerShell as Administrator and restarted after enabling features.

Error 740 (elevated permissions required): Open PowerShell as Administrator.

Older Windows version: Update to Windows 10 version 2004 or later to use WSL 2.