The globus toolkit can be downloaded from [here](http://toolkit.globus.org/toolkit/docs/latest-stable/admin/install/).
To install it onto your virtual machine you can run the following commands:

$wget http://www.globus.org/ftppub/gt6/installers/repo/globus-toolkit-repo-latest.noarch.rpm
$sudo rpm -hUv globus-toolkit-repo-latest.noarch.rpm
$sudo yum install globus-data-management-client

## Install your gridFtp server:
The griFtp server can be setup using the following commands:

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

To automate this process, copy the following lines into the Vagrantfile:

$install_globus_tools = <<-SCRIPT
wget http://www.globus.org/ftppub/gt6/installers/repo/globus-toolkit-repo-latest.noarch.rpm
rpm -hUv globus-toolkit-repo-latest.noarch.rpm
yum install -y globus-data-management-client
yum install -y globus-gridftp-server globus-gridftp-server-progs
yum install -y globus-gridftp-server globus-gridftp-server-progs
rm -rf globus-toolkit-repo-latest.noarch.rpm
SCRIPT
 
And within the configuration block of code for the Vagrant box, run this script with the following command:

machine.vm.provision "shell", inline: $install_globus_tools

The gridFtp server now needs to be started.











