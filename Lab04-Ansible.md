This week's lab was installing and configuring Ansible on a controller system and using it to control two "deployed" systems to allow pushing software and configurations to many devices at once, allowing mass control and deployment of these devices, using ssh. 

***

Windows, I needed to run a few commands to install the OpenSSH feature, and make power shell the default window for SSH, The following are the commands I used:
* Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
* Start-Service sshd
* Set-Service -Name sshd -StartupType 'Automatic'
* Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
* New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType * String -Force

On linux I just needed to create a configuration file "/etc/sudoers.d/sys265 and add "_username_     ALL=(ALL)      NOPASSWD: ALL" to the first line to allow sudo elevation without password, and use ssh-copy-id _keyname_ _user_@_host_ to set up automatic password-less ssh.

***

Below are the steps taken to install Ansible:
1. First I preformed a routine setup of the tree new devices using nmtui on the cent and rocky boxes to configure the local DNS server, and a static IP, and Gateway. After this I created DNS records for the use of the host-names of the devices over the network. 
2. Next i installed Ansible using _sudo apt install Ansible sshpass.python3-paramiko_
3. Next I after verifying network connections on all the devices and resolution I began the installation of Ansible on the controller system. I created a Directory in the deployer users home directory called Ansible, and created a .txt file in that directory which contained the names off all the systems, additionally this file contains the groups that each system is a member for access, and software customization between systems. In this file separate groups using "[_groupname_]", and also the same format for additional arguments, in this case specifying windows power-shell as default for windows group. 
4. For windows systems I quickly ssh'd into the system's once to add their fingerprint to a know system database. also note: -u to specify username for windows systems, and --ask-pass for password prompt for windows boxes. Additionally I created in the Anisble directory a Ansible.cfg file for Ansible configurations.

***

Overall a very tedious but fun, and powerful lab. I can see the use of this service and how it could be used to allow one person to configure and deploy to thousands of systems. 