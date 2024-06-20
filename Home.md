Welcome to the Ansible_Learnings wiki!


# Trouble shooting Ansible-

![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/6b67e106-49ad-4965-bda7-32e6a94a5a4a)
dump commands tell how the gathering was changed to explicit

# inventory
![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/c77e65ac-5fb6-4d9f-a151-10d29cef0653)
![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/ae8f2a10-0ea2-433e-a8d3-074662240e18)

Let us now create a group of groups. Create a new group called all_servers and add the previously created groups web_servers and db_servers under it.

[all_servers:children]
web_servers
db_servers

![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/e5abf86e-fe22-4a66-950b-71a379cf9e2c)
![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/4a163b8a-b563-40d2-bdcb-97d9937d2640)
![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/01636b81-f798-409c-a080-ad852a9d774f)
![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/10d19d87-2c80-408b-a6c8-794e0c5c3435)
![image](https://github.com/AksharaKadire/Ansible_Learnings/assets/173362581/9c6a6c3c-debb-4965-9444-65f923e2a71a)






