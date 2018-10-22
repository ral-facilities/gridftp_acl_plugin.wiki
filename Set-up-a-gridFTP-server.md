The gridFTP server and globus toolkit can be automatically installed by provisioning your Vagrant box.
To do this, create a new Ansible yaml file to the "dev-environment/roles/tasks/" directory called "globus.yml":

```
---
- name: Check if globus toolkit installed with stat
  stat:
    path: /usr/bin/globus-version
  register: globus_stat

- name: Download globus toolkit
  get_url:
    url: http://www.globus.org/ftppub/gt6/installers/repo/globus-toolkit-repo-latest.noarch.rpm
    dest: /tmp/globus-toolkit.rpm
    validate_certs: false
  become: true
  when: globus_stat.stat.exists == False

- name: Install globus toolkit
  yum:
    name: /tmp/globus-toolkit.rpm
    state: present
  become: true
  when: globus_stat.stat.exists == False

- name: Install globus toolkit additions and gridFTP server
  yum:
    name: "{{ packages }}"
    state: present
  become: true
  when: globus_stat.stat.exists == False
  vars:
    packages:
    - globus-data-management-client
    - globus-gridftp-server
    - globus-gridftp-server-progs
```

You now need to include this file in the main yaml build process. To do this add:

`include globus.yml`

to the "main.yml" file present in the same directory.

The gridFtp server now needs to be started (you can ssh into the box to do this).

Start your server in anonymous mode, using port 5000:

`$globus-gridftp-server -control-interface 127.0.0.1 -aa -p 5000 &`

Create a test file:

`$echo "test" > ~/test.txt`

And use globus-url-copy to test the server is working:

`$globus-url-copy -list file:///home/${USER}/`

* should list "user" directory"

`$globus-url-copy -v file:///home/${USER}/test.txt ftp://localhost:5000/tmp/`

* should copy this file to /tmp/ folder
