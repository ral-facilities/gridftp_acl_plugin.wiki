# Set-up a development VM
VirtualBox is used to a create base image from which we can install globus and gridFTP tools.
Therefore you will first need to install [VirtualBox](https://www.virtualbox.org/wiki/Downloads).

Once installed you will need to install the following ISO images:
* [CentOS](http://isoredirect.centos.org/centos/7/isos/x86_64/CentOS-7-x86_64-Minimal-1804.iso)
* [VirtualBox Guest Additions](https://download.virtualbox.org/virtualbox/5.2.18/)

## Install OS
To install centOS, open the VirtualBox app and select "New". Enter a name for you development machine, select "Linux" for type and "Other Linux (64-bit) for version. If only 32-bit versions are available you may need to switch off hyper-v on your Windows machine first.

Select next, give the machine about 8Gb of RAM, select next again and select "Create a virtual hard disk now".
Click next, ensure "VDI" is selected, click next again, ensure "Dynamically allocated" is selected, click next and give the machine a suitable amount of memory- for testing I put this at 2TB. Memory is only assigned as it is needed and it is easier to add the memory now than give it more later on, so this shouldn't cause issues unless you actually start using up all of the 2TB allocated. Select "create".

With you newly created image selected, click on "Settings" from the top menu, select storage. Select the "Controller: IDE" and add the centOS image you downloaded earlier by selecting the image of a disc with a plus on it. Once added, click ok and continue to start the machine, which will now boot using the ISO image.

Run through the installation instructions.
System- Installation Destination seemed to constantly have a warning over it when doing this, but if you select this option and unselect, then reselect the hard disk on the page which opens, and confirm this, the warning should go away.
Set a root password and create a user when the options appear.
The machine should reboot once set-up is complete.
Log into the machine and then add your user to the sudo-ers list as follows:
* log in as root

$su

* add your user to the wheel group which has admin rights

$usermod -aG wheel myuser

* switch back to your user

$su myuser

Enable internet access by adding the following settings to: /etc/sysconfig/network-scripts/ifcfg-enp0s3
DNS1=8.8.8.8
DNS2=8.8.4.4
ONBOOT=yes  
(may need to restart your network/machine for these settings to take effect)

## Install Guest additions
Power off the machine and navigate to settings, storage, and add your guest additions iso to the controller using the button with a picture of a disc with a plus on it. Once added, re-start your machine and log in.
Run the following commands:

$sudo yum install kernel*
$reboot
$sudo mkdir /media/VirtualBoxGuestAdditions
$sudo mount -r /dev/cdrom /media/VirtualBoxGuestAdditions
$sudo rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
$sudo yum install gcc kernel-devel kernel-headers dkms make bzip2 perl
$export KERN_DIR=/usr/src/kernels/3.10.0-693.17.1.el7-x86_64/build
$cd /media/VirtualBoxGuestAdditions
$sudo ./VBoxLinuxAdditions.run
$reboot

Download the globus toolkit from [here](http://toolkit.globus.org/toolkit/docs/latest-stable/admin/install/) 
To load it onto your virtual machine, you will have to create and add a shared folder from the settings options (ensure "auto-mount" is selected and the machine is powered down when you do this).
Mount the shared folder using:

$sudo mount -t vboxsf windows_folder ~/vbox_folder

Copy over your rpm file and install it on your VBox machine:

$cp ~/vbox_folder/globus-toolkit-repo-latest.noarch.rpm ~/
$sudo rpm -hUv globus-toolkit-repo-latest.noarch.rpm
$sudo yum install globus-data-management-client

## Install your gridftp server:

$sudo yum install globus-gridftp-server globus-gridftp-server-progs

Start your server in anonymous mode, using port 5000:

$globus-gridftp-server -control-interface 127.0.0.1 -aa -p 5000

Create a test file:

$echo "test" > ~/test.txt

And use globus-url-copy to test the server is working:

$globus-url-copy -list file:///home/user/

* should list "user" directory"

$globus-url-copy -v file:///home/user/test.txt ftp://localhost:5000/tmp/

* should copy this file to /tmp/ folder


 













