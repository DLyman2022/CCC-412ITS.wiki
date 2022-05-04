### Setting up pfSense and configuring it. 
We had to configure this by using vCenter and deploying this from an .iso file. To do this, we are going to quickly go through the steps to configure pfSense. 

1) Using either vCenter (or Supermicro ESXi... take your pick) ==> Select the ``Virtual Machines`` tab, and click ``Create/Register VM``. Since we are working with the pfSense iso for this one, we will create this VM with the following settings:
   * When selecting compatibility, choose ESXi 6.5, click "Other" for the Guest OS family
   * When selecting the version, choose FreeBSD (64-bit)
   * When selecting storage, put this on datastore2 (you might not have to do this if you're not doing it in an enterprise, but that's what I had to do)
   * Put at least 2 GiB (Gigabytes) of RAM (2000 MB)
   * Under Hard disk 1, maximize the options and select Thin Provision over Thick Provision
   * Add a second network adapter, putting the first on VM Network and the second on 350-Internal.
   * CDROM should use the ISO file and point to the pfSense ISO.
   * If done correctly, it should look like this:
![image](https://user-images.githubusercontent.com/54783242/153786121-a717156b-5dbb-4a6c-83a9-5f1ff58e0d94.png)
* You mostly need to deal with pfSense default configurations, but you will point the CD drive to the host device afterward. Do a snapshot, call it Base (or otherwise), in case any issues happen along the way. 
* Afterwards, before we can configure this in a web browser, we need to set the following (to comply with [[Old System Inventory]]):
1) em0 should have a DHCP address. If your interfaces aren't assigned already, make sure WAN is em0 and LAN is em1.
2) For WAN/em0, set a static IP (Using 192.168.3.X, where X is a number you choose) with a /24 Subnet. Set the gateway to 192.168.3.250 when prompted.
3) For LAN/em1, set the static IP to 10.0.17.5 with a /24 Subnet-- but make sure you select no for DHCP at this point in time. The rest of the configuration will begin after we start configuring management (mgmt1).
### pfSense configuration through GUI
Afterward, assuming there is access to http://10.0.17.5, use the basic pfSense credentials (typically provided by default passwords by your professor or otherwise). 

Going through the Setup Wizard and do the following: 
1) Hostname will be set to pfSense
2) Domain (if you have it set): yourname.local
3) Primary DNS Server: 1.1.1.1 (If we get one created, we will eventually change this)
4) Uncheck the box that restricts RFC1918 Private Networks (Typically checked by default)
5) Make sure the admin password you set/create is copied down somewhere and secure (don't do password123)

### Setting up Ubuntu and CentOS
Firstly, we will work with Ubuntu-- we would normally do this from a .iso file, but we have converted the initial VMs to OVA/OVF templates, so these will be the following instructions: 
1) Named it capstone-Ubuntu
2) Linux Guest OS ==> Enter a name in Clone/Deploy Wizard for computer name
3) (If a domain has been created for you to set) Domain name ==> damion.local (or yourname.local), Area will be US + Location ==> Eastern.
4) Set hardware clock to UTC, avoid using the customization script, and manually select custom settings for our Network.
5) Edit NIC1 to prompt the user for an IPv4 address when specified to do so-- don't touch IPv6 though.
6) Make sure you set primary DNS to 1.1.1.1, and a search path to add is damion.local (if it's available).

Deploying it from a template: 
1) Select New Virtual Machine ==> Deploy from template ==> Sys350 for Data Center ==> Select freshly made Ubuntu template
2) Select it, name it capstone-Ubuntu (or similar), select sys350 again (for the location), super7.damion.local
3) Datastore2 for storage + Thin provisioning
4) Customize operation system ==> Select ubuntu.20.04 as the custom Guest OS, and then you can set the computer name to capstone-Ubuntu as well.
5) Shouldn't need to do that much extra, but make sure you set an IP (10.0.17.X)-- the default gateway + DNS should be set previously.
6) Check the summary and make sure nothing was configured incorrectly. 

For CentOS 7, it is more-or-less the same: 
1) Creating the VM from scratch will require CentOS 7 64-bit Guest OS , Datastore pointing to the .iso file, and thin provisioning on the disk/drive. 
2) The defaults will be fine for the rest. 
3) Afterwards, go through the installation process as you would normally. This means configurations being more-or-less defaulted in the installation process, although ubuntu-centos7 should be the hostname, the time should be Americas/New York or US/Eastern. 
4) Make the deployer account with a strong password, and make it an administrative user.
5) Normally, you would also run a few commands before disconnecting the CD drive (Client Device) and setting everything up to configure a screenshot named Base. The commands (normally) would be: ``sudo yum update`` ``sudo yum install`` ``open-vm-tools`` ``sudo yum install perl`` ``history -w -c`` ``sudo shutdown``. For your configuration, you may not have to do any of this, but that's just what had to be done prior to template deployment.

Deploying the template for CentOS 7: 
1) Select New Virtual Machine ==> Deploy from template ==> Sys350 for Data Center ==> Select CentOS7
2) Select it, name it capstone-centos7 (or similar), select sys350 again (for the location), super7.damion.local (or super(X)) for compute resource.
3) Datastore2 for storage + Thin provisioning
4) Customize operation system ==> Select CentOS7 (64-bit/x64) as the custom Guest OS, and then you can set the computer name to capstone-centos7 as well.
5) Shouldn't need to do that much extra, but make sure you set an IP (10.0.17.X), but the default gateway + DNS should be set previously.
6) Check summary for misconfiguration.

It should look something like this:

![image](https://user-images.githubusercontent.com/54783242/153788568-f222aa43-ad5f-493e-8203-d0d08b3967f9.png)
