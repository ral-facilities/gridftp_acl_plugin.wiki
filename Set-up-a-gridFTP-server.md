The gridFTP server and globus toolkit can be automatically installed by provisioning your Vagrant box.
To do this, copy the following lines into your Vagrantfile:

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

The gridFtp server now needs to be started (you can ssh into the box to do this).

Start your server in anonymous mode, using port 5000:

$globus-gridftp-server -control-interface 127.0.0.1 -aa -p 5000

Create a test file:

$echo "test" > ~/test.txt

And use globus-url-copy to test the server is working:

$globus-url-copy -list file:///home/user/

* should list "user" directory"

$globus-url-copy -v file:///home/user/test.txt ftp://localhost:5000/tmp/

* should copy this file to /tmp/ folder
