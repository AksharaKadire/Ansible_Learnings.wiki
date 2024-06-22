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