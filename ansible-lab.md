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
Server Alias | Server Name | OS | User | Password
sql_db1 | sql01.xyz.com | Linux | root | Lin$Pass
sql_db2 | sql02.xyz.com | Linux | root | Lin$Pass
web_node1 | web01.xyz.com | Win | administrator | Win$Pass
web_node2 | web02.xyz.com | Win | administrator | Win$Pass
web_node3 | web03.xyz.com | Win | administrator | Win$Pass

<html>
<body>
<!--StartFragment-->
Group | Members
-- | --
db_nodes | sql_db1, sql_db2
web_nodes | web_node1, web_node2, web_node3
boston_nodes | sql_db1, web_node1
dallas_nodes | sql_db2, web_node2, web_node3
us_nodes | boston_nodes, dallas_nodes

<!--EndFragment-->
</body>
</html>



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