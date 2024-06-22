# Create an Ansible configuration file under /home/bob/playbooks directory and disable the SSH host key checking for Ansible.
Run below command:
vi /home/bob/playbooks/ansible.cfg
Add below lines in it and save:
[defaults]
host_key_checking = False

# Create an Ansible inventory file called inventory for host node01 under /home/bob/playbooks directory.
Below are the details of node01:
Hostname: node01
User: bob
Password: caleston123

Create an inventory file:
vi /home/bob/playbooks/inventory
Add below content in this file:
node01 ansible_host=node01 ansible_ssh_pass=caleston123
You can test it out using Ansible ping:
cd /home/bob/playbooks
ansible -i inventory node01 -m ping -v

# We already have an inventory file /home/bob/playbooks/inventory. Add an alias for node02 host in it. Find the below details for the node02 host:
Hostname: node02
User: bob
Password: caleston123

Run below command:
vi /home/bob/playbooks/inventory
Add below lines in it and save:
node02 ansible_host=node02 ansible_ssh_pass=caleston123
You can test it out using Ansible ping:
cd /home/bob/playbooks
ansible -i inventory node02 -m ping -v

# Represent the below given data in Ansible Inventory format in /home/bob/playbooks/inventory_table file
![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/bbaa66db-fa55-4dff-96d8-70e046d9dd41)
![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/28ff4f62-164f-411d-9278-2dc3806d0334)



Run below command:

vi /home/bob/playbooks/inventory_table
Add below given data in it and save:

#Web Servers
web_node1 ansible_host=web01.xyz.com ansible_connection=winrm ansible_user=administrator ansible_password=Win$Pass
web_node2 ansible_host=web02.xyz.com ansible_connection=winrm ansible_user=administrator ansible_password=Win$Pass
web_node3 ansible_host=web03.xyz.com ansible_connection=winrm ansible_user=administrator ansible_password=Win$Pass

#DB Servers
sql_db1 ansible_host=sql01.xyz.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Lin$Pass
sql_db2 ansible_host=sql02.xyz.com ansible_connection=ssh ansible_user=root ansible_ssh_pass=Lin$Pass

#Groups
[db_nodes]
sql_db1
sql_db2

[web_nodes]
web_node1
web_node2
web_node3

[boston_nodes]
sql_db1
web_node1

[dallas_nodes]
sql_db2
web_node2
web_node3

[us_nodes:children]
boston_nodes
dallas_nodes

# Create a playbook called /home/bob/playbooks/command.yml which should execute the command to display the contents of file /etc/resolv.conf on localhost. Make sure to use command module to complete this task.

Run below command:
vi /home/bob/playbooks/command.yml
Add below contents in it:
---
- name: Execute a command on localhost
  hosts: localhost
  connection: local
  tasks:
    - name: Execute a command
      command: cat /etc/resolv.conf

Try to run the playbook:

cd /home/bob/playbooks
ansible-playbook -i localhost, command.yml -vv

# Create a playbook callled perm.yml under /home/bob/playbooks directory on student-node, an inventory file called inventory is already present under /home/bob/playbooks directory itself. Using this playbook perform below mentioned tasks: 
# 1. Create an empty file called blog.txt under /opt/news/ directory on node01. Change its group owner to sam .
# 2. Create an empty file called story.txt under /opt/news/ directory on node02. Change its user owner to sam .

Run below command:
vi /home/bob/playbooks/perm.yml
Add below given code in it:
---
- hosts: node01
  become: true
  tasks:
    - name: Creating blog.txt file
      file:
        path: /opt/news/blog.txt
        state: touch
        group: sam

- hosts: node02
  become: true
  tasks:
    - name: Creating story.txt file
      file:
        path: /opt/news/story.txt
        state: touch
        owner: sam

Run the playbook:
cd /home/bob/playbooks
ansible-playbook -i inventory perm.yml

With become: true, the playbook instructs Ansible to escalate privileges for the tasks within that play. This ensures that the necessary permissions are available to create the file in /opt/news.

#Create a playbook called file.yml under /home/bob/playbooks/ directory and use this playbook to create a file called /opt/file.txt on node01 host. The contents of the file must be This file is created by Ansible!

Run below command:


vi /home/bob/playbooks/file.yml



Add below code in it and save:


---
- hosts: node01
  become: true
  tasks:
    - name: create a file
      copy:
        dest: /opt/file.txt
        content: "This file is created by Ansible!"



Run the playbook using below command:


cd /home/bob/playbooks
ansible-playbook -i inventory file.yml

# (dont use file and touch command like the prev question as file command doesnt support to write contents in file)
# Create a playbook called copy.yml under /home/bob/playbooks/ directory to copy /usr/src/blog/index.html file to both nodes i.e node01 and node02 at location /opt/blog

Run below command:


vi /home/bob/playbooks/copy.yml



Add below code in it and save:


---
- hosts: all
  become: true
  tasks:
    - copy:
        src:  /usr/src/blog/index.html
        dest: /opt/blog
        remote_src: yes



Run the playbook using below command:


cd /home/bob/playbooks
ansible-playbook -i inventory copy.yml

#In Ansible, remote_src is an optional parameter used in file-related modules (such as copy, template, assemble, unarchive, etc.) to indicate whether the source file path (src) is on the Ansible control node (local machine where Ansible is executed) or on the target remote host itself.
• Local Source (remote_src: no): This is the default behavior. When remote_src is not specified or set to no, Ansible assumes that the src file path is on the control node (where Ansible is running). Ansible will then transfer the file from the control node to the target hosts.
• Remote Source (remote_src: yes): When remote_src is explicitly set to yes, Ansible expects the src file to already exist on the target remote host. In this case, Ansible will not attempt to transfer the file from the control node but will use the file directly from the specified src path on the remote host.

---
#Write a playbook called replace.yml under /home/bob/playbooks/ directory on student-node host, an inventory file called inventory is already present under /home/bob/playbooks directory. Perform below given tasks using this playbook.

1. We have a file called /opt/music/blog.txt on node01. Using Ansible replace module replace string Kodekloud with Ansible in that file.
2. We have a file called /opt/music/story.txt on node02. Using Ansible replace module replace the string Ansible with Kodekloud in that file.

Run below command:


vi /home/bob/playbooks/replace.yml



Add below code in it and save`:


---
- hosts: node01
  become: true
  tasks:
    - replace:
        path: /opt/music/blog.txt
        regexp: 'Kodekloud'
        replace: 'Ansible'

- hosts: node02
  become: true
  tasks:
    - replace:
        path: /opt/music/story.txt
        regexp: 'Ansible'
        replace: 'Kodekloud'



Run the playbook using below command:


cd /home/bob/playbooks
ansible-playbook -i inventory replace.yml



#The playbook /home/bob/playbooks/banana.yml has a variable defined called fruit. There are two tasks written in this playbook to print a text.
Use the when conditional to print I am a Banana if the value of fruit is banana otherwise it should print I am not a Banana.

Edit the playbook:


vi /home/bob/playbooks/banana.yml



Modify the /home/bob/playbooks/banana.yml playbook as below:


---
- name: 'Am I a Banana or not?'
  hosts: localhost
  connection: local
  vars:
    fruit: banana
  tasks:
    - command: 'echo "I am a Banana"'
      when: fruit == "banana"

    - command: 'echo "I am not a Banana"'
      when: fruit != "banana"



Run the playbook in verbose as below:


cd /home/bob/playbooks
ansible-playbook -i localhost, banana.yml -vv

#The playbook /home/bob/playbooks/fruits.yml currently runs an echo command to print a fruit name. Add a loop directive (i.e with_items) in the task to print all fruits defined under the fruits variable.

Edit the playbook:


vi /home/bob/playbooks/fruits.yml



Modify the playbook /home/bob/playbooks/fruits.yml as below:


---
- name: 'Print fruits'
  hosts: localhost
  connection: local
  vars:
    fruits:
      - Apple
      - Banana
      - Grapes
      - Orange
  tasks:
    - command: 'echo "{{ item }}"'
      with_items: '{{ fruits }}'



Run the playbook in verbose mode as below:


cd /home/bob/playbooks
ansible-playbook -i localhost, fruits.yml -vv

#Create a playbook called package.yml under /home/bob/playbooks/ directory to install vim-enhanced package on student-node.

Run below command:


vi /home/bob/playbooks/package.yml



Add below code in it:


---
- name: 'Install the required package'
  hosts: localhost
  become: yes
  connection: local
  tasks:
    - yum: 
        name: vim-enhanced
        state: present



Run below command:


cd /home/bob/playbooks
ansible-playbook -i localhost, package.yml

#There is a playbook /home/bob/playbooks/copy_file.yml on student-node. It is supposed to perform below tasks but needs some modification, modify this playbook to add some conditions so that below tasks can be performed:
#1. Copy blog.txt file present under /usr/src/condition directory on student-node to node01 under /opt/condition directory. Its user and group owner must be bob and its permissions must be 0640.
#2. Copy story.txt file present under /usr/src/condition directory on student-node to node02 under /opt/condition directory. Its user and group owner must be sam and its permissions must be 0400.

Run below command:


vi /home/bob/playbooks/copy_file.yml



Add below code in it:


---
- hosts: all
  become: true
  tasks:
    - name: Copy file with owner and permissions on node01
      copy:
        src: /usr/src/condition/blog.txt
        dest: /opt/condition/blog.txt
        owner: bob
        group: bob
        mode: "0640"
      when: inventory_hostname == "node01"

    - name: Copy file with owner and permissions on node02
      copy:
        src: /usr/src/condition/story.txt
        dest: /opt/condition/story.txt
        owner: sam
        group: sam
        mode: "0400"
      when: inventory_hostname == "node02"



Run the playbook with below command:


cd /home/bob/playbooks/
ansible-playbook -i inventory copy_file.yml

#We already have an inventory file called inventory under /home/bob/playbooks directory on student-node. Write a playbook called lineinfile.yml under /home/bob/playbooks directory. Perform below given tasks using this playbook :
On node01, a file called /var/www/html/index.html is available. It already has some content. Using Ansible lineinfile module add the below given content in it:
Welcome to KodeKloud Labs!
Also make sure to preserve the existing content and this new line must be added at the top of the file.

Run below command:


vi /home/bob/playbooks/lineinfile.yml



Add below code in it:


---
- hosts: node01
  become: true
  tasks:
  - lineinfile:
      path: /var/www/html/index.html
      line: 'Welcome to KodeKloud Labs!'
      state: present
      insertbefore: BOF



Run the playbook with below command:


cd /home/bob/playbooks/
ansible-playbook -i inventory lineinfile.yml

#a. On student-node create an Ansible playbook called service.yml under /home/bob/playbooks/ directory. Further configure it to install vsftpd package on both nodes i.e node01 and node02.
#b. The playbook must start the vsftpd service on both nodes.
#c. The inventory /home/bob/playbooks/inventory is already there on student-node.

Run below command:


vi /home/bob/playbooks/service.yml



Add below code in it:


---
- hosts: all
  become: true
  tasks:
  - name: Install httpd package
    yum: name=vsftpd state=installed

  - name: Start service
    service:
      name: vsftpd
      state: started



Run the playbook with below command:


cd /home/bob/playbooks/
ansible-playbook -i inventory service.yml

#Create a playbook called archive.yml under /home/bob/playbooks directory on student-node, an inventory file called inventory is already placed under /home/bob/playbooks directory`. Perform below task using this playbook:
Create an archive of /usr/src/ecommerce/ directory present on each node ie. node01 and node02. The archive name must be demo.tar.gz (make sure that archive format is tar.gz) and save it under /opt/ecommerce/ directory on each node itself.

Run below command:


vi /home/bob/playbooks/archive.yml

#Using Ansible galaxy, install an Ansible role called geerlingguy.nodejs under /home/bob/playbooks/roles directory.

Run the below command to install ansible role geerlingguy.nodejs under location /home/bob/playbooks/roles:

ansible-galaxy install geerlingguy.nodejs -p /home/bob/playbooks/roles

#Create an Ansible role called package under /home/bob/playbooks/roles directory on student-node. It should install a package called nginx and should start its service as well.
Further consume this role in /home/bob/playbooks/role.yml playbook so that this role can be applied on node01.

Run below commands:


cd /home/bob/playbooks/roles/
ansible-galaxy init package
vi /home/bob/playbooks/roles/package/tasks/main.yml



Add below code in this task:


---
# tasks file for nginx
- name: Install Nginx
  ansible.builtin.package:
    name: nginx 
    state: latest
- name: Start Nginx Service
  ansible.builtin.service:
    name: nginx 
    state: started



Now modify the /home/bob/playbooks/role.yml playbook so that it looks like as below:


---
- hosts: node01
  become: true
  roles:
    - roles/package



Run the playbook with below command:


cd /home/bob/playbooks/
ansible-playbook -i inventory role.yml
