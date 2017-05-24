Welcome to the Cloud_Computing wiki!
Iteration 1- Getting Started

Table of Contents
•	1Iteration Objectives
•	2Task 1 - OpenStack Architecture
•	2.1 1.1 Building an OpenStack Cloud
•	2.2 1.2 Getting Started with OpenStack
•	3Task 2 - Tutorial: Setup a Cloud with OpenStack via Mirantis using VirtualBox
•	3.12.1: Download and install the latest version of Virtual Box:
•	3.22.2: Download Mirantis OpenStack 7.0:
•	3.32.3: Install the Fuel ISO
•	3.3.12.3.1 Setup the Master Node VM
•	3.3.22.3.2 Start the Fuel Install
•	4Demo Signup & Prep
•	4.12.4 Configure the Master VM
•	4.22.5 Validate that Fuel UI is Running
•	4.32.6 Setup Slave Node VMs
•	4.42.7: Access the Fuel UI and Setup a OpenStack Environment
•	5Demo
 
Iteration Objectives
 Learn the fundamentals of configuring and architecting Cloud computing solutions.
•	Learn the Cloud Computing Architecture used in OpenStack
•	Learn the fundamentals of the Cloud physical layer
•	Setup a default Cloud using VirtualBox and Mirantis OpenStack
•	Learn how to navigate the Fuel and Horizon dashboards
 
Task 1 - OpenStack Architecture
This task provides a basic understanding of the OpenStack Cloud components that can be configured as a cloud environment.
The two links below will provide this overview. The first is a video introduction and the second is documentation on OpenSatck.org.
 1.1 Building an OpenStack Cloud
 1.2 Getting Started with OpenStack
 
Task 2 - Tutorial: Setup a Cloud with OpenStack via Mirantis using VirtualBox
NOTE: If any issues are encountered during your installation process, additional information can be found at https://docs.mirantis.com/openstack/fuel/fuel-6.1/virtualbox.html .
2.1: Download and install the latest version of Virtual Box:
 
Ensure Administrative Privileges: this step requires admin privileges on the computer. You may have to call the HelpDesk and request these privileges if you don't have them already.
Download Virtual Box : get the latest VirtualBox (5.x) and the extensions from the link below (the company standard is VirtualBox 4.3.18; you may want to apply for an exception). We have not tested VirualBox 4.3.18: 
{+} https://www.virtualbox.org/wiki/Downloads
•	Select the appropriate download link (based on your computer's OS) under the VirtualBox platform packages section on the page.
•	Install the Virtual Box extensions under the VirtualBox 5.x Oracle VM VirtualBox Extension Pack section on that page.
•	Be sure you can run VirtualBox on a stable host system; we recommend 64-bit host OS, 8 GB memory (minimum, 16 GB is recommended).
Enable hardware virtualization: start the BIOS and enable Virtualization Technology (VTx) (or the UEFI for Win 8). 
Install Virtual Box: we recommend that you install VirtualBox from the commandline. Open the command prompt window, navigate to the directory where you have placed downloaded executable and execute the following command (make sure you RUN AS ADMIN or have ADMIN privileges) – this command installs VirtualBox with the older network driver NDIS5:  [enter downloaded virtualbox exe here] -msiparams NETWORKTYPE=NDIS5.
  

Reboot the computer.
 
2.2: Download Mirantis OpenStack 7.0:
Download Mirantis Openstack 7.0 from the link below: 
{+} https://www.mirantis.com/software/openstack/releases/
This image will be used to specify the startup disk when creating the virtal machine (VM). You may want to copy the image file (.iso) to a directory of your choosing. 
Configure the VirtualBox Network Adapters.
Procedure:
•	In VirtualBox, click File > Preferences > Network.
•	Select Host-only Networks.
•	Create three VirtualBox Host-Only Network Adapters by clicking the Create icon.
•	VirtualBox creates new Host-Only Network Adapters. For the purpose of example, adapters' names are:
•	vboxnet0
•	vboxnet1
•	vboxnet2
Note: these names may be different depending on your version of VirtulBox.
•	Modify the settings of the vboxnet0 adapter:
•	Configure the host-only interface vboxnet0. Please note that depending in the version of VirtualBox, this may be called 'VirtualBox Host-Only Adapter'. Click on File -> Preferences -> Network.

 
•	Then on the Host-only Networks tab click the screwdriver icon:
•	IP address: 10.20.0.1
•	Network mask: 255.255.255.0
•	DHCP Server: disabled
 

 

 
 
•	Create vboxnet1 adapter as above with the following setting:
•	IPv4 Address: 172.16.0.254
•	IPv4 Network mask: 255.255.255.0
•	DHCP Server: disabled
•	Create vboxnet2 adapter as above with the following setting:
•	IPv4 Address: 172.16.1.1
•	IPv4 Network mask: 255.255.255.0
•	DHCP Server: disabled
 
2.3: Install the Fuel ISO
2.3.1 Setup the Master Node VM
•	Create a VM for the Fuel Master node with the following parameters
•	OS Type: Linux
•	Version: Ubuntu (64bit)
•	RAM: 2048 MB recommended
•	HDD: 50 GB with dynamic disk expansion  
 
•	Modify your VM 
•	Enable Adapter 1 and select Host-only Adapter dropdown, select the Name of your adapter (e.g. 'vboxnet0'). 
•	Enable Adapter 2 and select Host-only Adapter dropdown, select the Name of your adapter (e.g. 'vboxnet1'). 
•	Enable Adapter 3 and select NAT network adapter dropdown. 
2.3.2 Start the Fuel Install
Start the VM in order to start the installation. Choose your Mirantis ISO when prompted to select start-up disk. Wait for the Welcome message with all information needed to login into the UI of Fuel.
 

 
 Once you see the FUEL Boot Set screen, select "Save and Quit". "Save and Quit" runs built-in tests first. If test passed successfully - saves the current settings from all sections. 

 
Note: The PXE settings must not be changed after deployment as it will lead to master node failure. Option to change PXE settings remains active for those who are familiar with master node manual settings.
Please be patient at this point. This setup process could take over an hour. If the screen goes blank in the VM, just tap any key.
 
2.4 Configure the Master VM
When the fuel master boots verify the contents of below files; modify the files if needed. I had to modify eth1 and eth2 files. You might have to add the lines that are with bolded text. Navigate to the /etc/sysconfig/network-scripts directory in order to see the files. Once updated reboot the master node.
 
[root@fuel network-scripts]# cat ifcfg-eth0
BOOTPROTO=none
IPADDR=10.20.0.2
DEVICE=eth0
ONBOOT=yes <- add this line 
PREFIX=24 <- add this line 
GATEWAY=10.20.0.1 <- add this line
[root@fuel network-scripts]# cat ifcfg-eth1
DEVICE=eth1
HWADDR=08:00:27:6B:D3:85
TYPE=Ethernet
UUID=477744bb-0c88-461b-a695-2bffc1c60f7f
ONBOOT=yes <- add this line 
NM_CONTROLLED=no <- add this line 
BOOTPROTO=static <- add this line 
IPADDR=172.16.0.1 <- add this line 
NETMASK=255.255.255.0 <- add this line 
 
[root@fuel network-scripts]# cat ifcfg-eth2
HWADDR=08:00:27:C7:6C:36
UUID=6397c620-e640-4e83-a313-46e0ae76a66b
DEVICE=eth2
TYPE=Ethernet
ONBOOT=yes <- add this line 
NM_CONTROLLED=no <- add this line 
BOOTPROTO=dhcp <- add this line 
PEERDNS=no <- add this line
Once the master node re-boots run the below commands:
•	iptables -t nat -A POSTROUTING -s 172.16.0.0/24 ! -d 172.16.0.0/24 -j MASQUERADE
•	iptables -I FORWARD 1 --dst 172.16.0.0/24 -j ACCEPT
•	iptables -I FORWARD 1 --src 172.16.0.0/24 -j ACCEPT
•	service iptables save
•	service network restart
 
This screen tells you the fuel services have initiated successfully:

 
2.5 Validate that Fuel UI is Running
Before configuring the slaves, ensure that you can successfully connect to the web interface ( https://10.20.0.2:8443 ). 
If your connection is challenged, select the Advanced button the select the Add Exception… button. 

On the next screen, select the Confirm Security Exception button. These instructions are for Firefox. Internet Explorer or other browsers may have different procedures. 

In this case, you would enter https://10.20.0.2:8443 in the address bar. The UI Login should be displayed as shown below.

Use Admin/Admin to log in. 

Do not go any further at this time in the UI.
Note: these screen shots are for the FireFox browser which is recommended. If the UI doesn't come up after waiting for 30 minutes try running the following commands:
•	dockerctl destroy nailgun
•	dockerctl start nailgun
•	dockerctl restart keystone
 
2.6 Setup Slave Node VMs
Next, create 2 additional Vms for the Slave nodes where OpenStack needs to be installed.
•	Use the following parameters:
•	OS Type: Linux
•	Version: Ubuntu (64bit)
•	RAM: 1536 MB
•	HDD: 64 GB with dynamic disk expansion
  
•	Modify your VM Settings
•	Enable Adapter 1 and select Host-only Adapter dropdown, select the Name of your adapter (e.g. 'vboxnet0'). 
•	Enable Adapter 2 and select Host-only Adapter dropdown, select the Name of your adapter (e.g. 'vboxnet1'). 
•	Enable Adapter 3 and select Host-only Adapter dropdown, select the Name of your adapter (e.g. 'vboxnet2'). 
•	For all adapters, expand the Advanced link:
•	Set Promiscuous mode to Allow All 
•	Set Adapter Type to Intel PRO/1000 MT Desktop 
•	Check Cable connected
3. Set Network as the only item in the boot order for all slaves (need screen capture):
 
 

4. Start up the slave nodes. Note: Before starting up the slave nodes, ensure that you can successfully connect to the web interface ( https://10.20.0.2:8443 ).
 
2.7: Access the Fuel UI and Setup a OpenStack Environment
The FUEL UI can be accessed through your browser. The local address to enter in the address bar is shown on the Fuel root login screen. So:

 
In this case, you would enter https://10.20.0.2:8443 in the address bar.
The UI Login should be displayed as shown below.

 
Use Admin/Admin to log in. 

 
Click on the Cloud to start creating a new OpenStack environment.
 
Note: You can enter any name for the OpenStack environment. Please use default values on all configuration screens.

 
Create a name for your network, then press the Next arrow. 

 
Press Next (use the default settings). 

 
Press Next.

 
Press Next.

 
Press Next. 

 
Press the Create button to initiate the creation of your OpenStack network.

 
You are now ready to add your network nodes. Press the Add Nodes button.
Note: your slave VMs must be running in order to view/ add nodes.

 
The screen contains two sections. The top section displays the available roles. The bottom section shows your two network nodes. You need to assign roles for each of the two nodes. 
For your first node, select the Controller role, the select the first node.
You may also want to rename the node. Double click on the name in the node area and enter your preferred name. Press <ENTER> to save the new node name. 

 
Notice that when you made the section, the Apply Changes button comes on at the top right of the screen. Press the Apply Changes button.

 
You have added the first node name. 
Press the Add Nodes button to add the role for the second node.
Select the remaining node, 

Select the Compute and Storage – Cinder roles.
Note. In OpenStack, the Controller and Compute roles cannot exist in the same node. 

You have finished assigning roles to your network nodes. Select the Networks tab near the top.

 
Scroll down to the bottom of the screen. 

 
Click the Verify Networks button.
The Network Verification Checks will be performed (this may take several minutes).  When Network Verification is occurring, you will see dashes moving between the nodes
If Network verification is completed successfully, the indication is shown in the green bar at the screen bottom. 

 
To start network deployment, from the Networks tab, press the Deploy Changes button. 

The Deployment in progress is shown. This may take over an hour.
 
Note: If the initial deployment fails, please retry Deploy Changes. You might have to try it once or twice.

  



