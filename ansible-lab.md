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
has context menu




