### Configuration (Part 1)
To follow these steps, make sure you are running VMWare Workstation, and that you have a fair amount of space available. I had to use about 80-150 GBs of space to support a handful of VMs (listed at [[Current System Inventory]]).

Realistically, there was not a whole lot to do because I just went through using ISOs (supplied either by the websites themselves or if you have access to some ISOs through Champlain, you can obtain them there). Compared to using vCenter/SuperMicro and other related software, you do not have to run through the same instructions found in [[Older System Configuration]]. Here are some basic steps:

## Adding a VM + Configurations (Part 2) 
First thing's first-- creating a new VM requires you to hit File --> New Virtual Machine (as shown below):

![image](https://user-images.githubusercontent.com/54783242/166299290-a18e283c-7dfc-4ded-aea8-15a5e4af090f.png)

In this case, we want to follow these steps:

1) Choose Typical (You can choose Custom in other cases, but this only covers Typical)
2) If you have an installer disk, you can use that-- but in this case `Installer disc image file (iso)` is what we want to choose (if not already preselected).
3) Browse to where the ISO is (whichever you want to deploy), and on the next screen, give it a name (either one that identifies it and a project you are working on, or just an identifier if you aren't working on one)
4) On the next page, I personally have used a maximum disk size of somewhere between 20-30 GBs, and personally, split it into multiple files. 
5) You can either choose to `Finish` or change/add/delete some Hardware (beef up how much memory, change the Network Adapter, add or decrease the number of processors, et cetera)
6) Voila! Just wait for it to start, and you have a VM.

As for the configuration portion, I threw these on VMNet 0 so that each box could communicate-- which is a far cry from actually setting it up the way I had done in [[Older System Configuration]]. The IPs had all been put on a 10.0.0.xxx/24 address range. With fewer moving parts, there is less to write about, refer to all the IPs as listed earlier at [[Current System Inventory]]. There really isn't much extra to throw in as this doesn't require as much work (going from an OVA, setting datastores, et cetera). Another thing to note is how to set the network adapter (in our case) to VMnet0:

![image](https://user-images.githubusercontent.com/54783242/166336229-3826b16b-a571-46fb-9c54-b9f311454f0c.png)

1) Right click ==> Settings

2a) In Virtual Machine Settings, go to Network Adapter:

![image](https://user-images.githubusercontent.com/54783242/166336401-9e9edcc1-f77e-404a-b8d9-b7f565376a5d.png)

2b) You can also get to the same page by clicking here:

![image](https://user-images.githubusercontent.com/54783242/166336626-a47f5e24-b69c-4ebd-98d6-6af26eb7cfbe.png)

Either way, you should end up on the same page under step 2a.


Again, there is less to show here than the System Configurations document. There would, however, be a bit more work if I had done:

1) Created an Active Directory box to make a domain/domain controller
2) Added a firewall (vyos or pfsense, for example)
3) Remained on the remote system had it not gone down. If you would like to build your environment that way, please refer to [[Older System Configuration]]

For any other questions, please refer to [VMWare Documentation](https://docs.vmware.com/en/VMware-Workstation-Pro/index.html), and select the version that you are currently running (mine is VMWare Workstation 15 Pro).
